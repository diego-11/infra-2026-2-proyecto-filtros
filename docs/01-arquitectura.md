# 01 · Arquitectura del servicio

## 1. Visión general

El servicio procesa por lotes imágenes sin compresión: **PPM `P6`** (3 canales) y
**PGM `P5`** (1 canal). La arquitectura separa en tres componentes la
**computación** (replicable) del **almacenamiento** (único), de modo que escalar el
cálculo no obligue a coordinar el acceso a disco.

## 2. Componentes

| Componente | Contenido | Responsabilidad | Estado | ¿Monta almacenamiento? |
|---|---|---|---|---|
| **Trabajador** | Motor C++17 + OpenMP (`motor/`) y una capa HTTP delgada en Python (`trabajador/`) | Recibe una imagen y una cadena de filtros, ejecuta el motor y devuelve el resultado | Sin estado | **No** |
| **Despachador** | Programa en Python (`despachador/`) | Lee el lote, reparte imágenes con concurrencia configurable, recoge las salidas y reporta el throughput | Mantiene el progreso del lote | **Sí** (único) |
| **Almacenamiento** | Volumen con `entrada/` y `salida/` | Conserva el lote de entrada y los resultados | Persistente | Solo el despachador lo monta |

### 2.1 Trabajador

- El procesamiento de imagen ocurre **únicamente en el binario C++** (`motor`). Python no
  procesa píxeles ni usa librerías externas de imagen.
- La capa Python lanza `motor <filtros> - -`: la imagen entra por `stdin` y el
  resultado sale por `stdout` (`leer_flujo` / `escribir_flujo`), **sin archivos temporales**.
- Ante una cadena de filtros inválida o desconocida el motor escribe `motor: <motivo>`
  en `stderr` y sale con código distinto de `0`; la capa Python lo traduce en un error de la petición.
- `motor --salud` imprime `motor ok hilos=<N>` y sale con código `0`; se usa como comprobación de disponibilidad (`/readyz`).
- No guarda estado entre peticiones ni declara volúmenes. Cualquier réplica puede atender cualquier imagen.
- `servidor.py` atiende HTTP y `motor_cli.py` lanza el binario. El contrato está en la sección 6.
- Cada réplica tiene un presupuesto fijo de CPU:
  - ejecuta a lo sumo `MAX_EN_VUELO` procesos del motor a la vez, con un semáforo;
  - cada proceso usa `OMP_NUM_THREADS` hilos;
  - la imagen fija `OMP_NUM_THREADS=2` y `MAX_EN_VUELO=1` (ver la sección 5).

### 2.2 Despachador

Es el único que conoce el lote. Hace lo siguiente:

- lee las imágenes de `entrada/`;
- las reparte con `CONCURRENCIA` peticiones en vuelo;
- escribe las salidas en `salida/`;
- anexa el throughput a `mediciones/servicio.csv`.

El detalle está en la sección 7.

### 2.3 Almacenamiento

Volumen con dos carpetas: `entrada/` (lote de imágenes) y `salida/` (resultados). Se monta **solo** en el despachador.

## 3. Interacción

```mermaid
flowchart LR
    subgraph ALM["Almacenamiento (volumen)"]
        E[("entrada/")]
        S[("salida/")]
    end
    D["Despachador<br/>(Python)"]
    subgraph TR["Trabajadores replicables (sin estado)"]
        T1["Trabajador 1<br/>HTTP + motor C++"]
        T2["Trabajador 2<br/>HTTP + motor C++"]
        TN["Trabajador N<br/>HTTP + motor C++"]
    end
    E -->|"lee el lote"| D
    D -->|"escribe resultados"| S
    D -->|"imagen + filtros"| T1
    D -->|"imagen + filtros"| T2
    D -->|"imagen + filtros"| TN
    T1 -->|"imagen procesada"| D
    T2 -->|"imagen procesada"| D
    TN -->|"imagen procesada"| D
```

```mermaid
sequenceDiagram
    participant A as Almacenamiento
    participant D as Despachador
    participant T as Trabajador
    participant M as motor (C++)
    D->>A: leer entrada/img_k
    D->>T: petición HTTP (imagen, filtros)
    T->>M: stdin = imagen, args = filtros
    M-->>T: stdout = imagen procesada
    T-->>D: respuesta HTTP (imagen procesada)
    D->>A: escribir salida/img_k
```

Cada petición es independiente: el trabajador no necesita saber a qué lote pertenece la imagen ni qué se procesó antes.

## 4. Por qué solo el despachador monta el almacenamiento

1. **Réplicas sin coordinación.** Un trabajador no comparte estado ni archivos con otro, así que se puede añadir o quitar
   réplicas sin protocolos de bloqueo ni nombres de archivo únicos.
2. **Sin contención de disco.** Un solo proceso accede al volumen; los trabajadores solo reciben y devuelven bytes por red.
3. **Fallos y reintentos simples.** Como el trabajador es una función pura de (imagen, filtros), si una petición falla el
   despachador la reenvía a cualquier otra réplica.
4. **Menor superficie.** Los trabajadores no ven el lote completo ni pueden modificar salidas ajenas.

## 5. Modelo de cotas (referencia para las mediciones)

Una imagen sin compresión ocupa $S_{P6} = 3WH + \varepsilon$ bytes (color) o $S_{P5} = WH + \varepsilon$ (grises), con
$\varepsilon$ el tamaño de la cabecera. Sea $c$ la concurrencia del despachador, $R$ el número de réplicas, $m$ las
peticiones simultáneas que atiende cada réplica y $\bar t$ el tiempo medio de servicio de una imagen. El throughput
máximo está acotado por

$$X \le \frac{\min(c,\; R\,m)}{\bar t}$$

Como el motor ya paraleliza con OpenMP, cada réplica ocupa $h \cdot m$ hilos, con $h$ = `OMP_NUM_THREADS` y $m$ = `MAX_EN_VUELO`.
Con $P$ núcleos disponibles, conviene mantener

$$R \cdot h \cdot m \le P$$

para no sobresuscribir la CPU. El trabajador hace cumplir $m$ con un semáforo: la petición número $m+1$ espera un cupo hasta
`ESPERA_COLA_S` segundos, y si no lo consigue recibe `503` con `Retry-After`. Con los valores de la imagen ($h=2$, $m=1$), cuatro
réplicas en la máquina de medición (12 hilos) usan 8.

Esas cotas se contrastaron con las mediciones del servicio ([03-despliegue.md](./03-despliegue.md)
§4.4 y §5.5). Con $c=8$ y $m=1$ el mínimo es $R$, y $\bar t$ es el tiempo medio del motor por imagen
que reporta el despachador (`X-Tiempo-Ms`):

| Escenario | $R$ | $\bar t$ | Cota $R/\bar t$ | $X$ medido | $X$ medido / cota |
|---|---:|---:|---:|---:|---:|
| GKE, 1 réplica | 1 | 48.6 ms | 20.6 imágenes/s | 20.27 | 0.99 |
| Local, 4 trabajadores | 4 | 57.2 ms | 69.9 imágenes/s | 57.04 | 0.82 |
| GKE, 3 réplicas | 3 | 47.5 ms | 63.2 imágenes/s | 48.82 | 0.77 |

Con una réplica el servicio llega a la cota (el reparto por HTTP casi no cuesta). Con varias queda en
el 77 a 82 % de ella: la cota no incluye al despachador, a la red ni a la cola final del lote, que
aportan el resto ([04-conclusiones.md](./04-conclusiones.md) §4). Con 1 trabajador local la cota
(23.3 imágenes/s con $\bar t=43.0$ ms) queda un 4 % por debajo de lo medido (24.08), porque $\bar t$
sale de una corrida adicional y no de la mediana de las cinco.

## 6. Contrato HTTP del trabajador

Cada trabajador escucha en el puerto `PUERTO` (por defecto `8000`) y expone tres rutas. Las imágenes viajan en crudo y
los mensajes de error son texto plano UTF-8.

| Método y ruta | Función | Respuesta correcta |
|---|---|---|
| `POST /procesar?filtros=<f1,f2,...>` | Aplica la cadena de filtros a la imagen del cuerpo | `200`, `application/octet-stream`, imagen resultante en crudo |
| `GET /healthz` | *Liveness*: el proceso está vivo (no consulta el motor) | `200` |
| `GET /readyz` | *Readiness*: el binario `motor` existe y `motor --salud` termina con código `0` | `200` si está listo, `503` si no |
| `GET /salud` | Alias **obsoleto** de `/readyz`, conservado por compatibilidad con una versión anterior | igual que `/readyz` |

### 6.1 `POST /procesar`

**Petición**

- Parámetro de consulta `filtros` (obligatorio, único, no vacío): nombres separados por comas y sin espacios, por ejemplo
  `?filtros=gris,gaussiano,sobel,otsu`. Un parámetro ausente (incluida la forma errónea `?filtros gris,...`, que no contiene `=`),
  vacío, repetido o con otro nombre se rechaza con `400`.
- `Content-Type: application/octet-stream`.
- `Content-Length` obligatorio. El servidor lee **exactamente** esos bytes y no admite `Transfer-Encoding`.
- Cuerpo: imagen PPM `P6` o PGM `P5` sin compresión.

**Respuesta `200 OK`**

| Cabecera | Significado |
|---|---|
| `Content-Type: application/octet-stream` | El cuerpo es la imagen resultante en crudo |
| `X-Tiempo-Ms` | Tiempo de pared de la ejecución del motor en milisegundos (decimal con tres cifras). Incluye el arranque del proceso y la E/S por pipes, y excluye el tiempo HTTP |
| `X-Hilos` | Hilos OpenMP con los que corre el motor (valor `hilos=<N>` de `motor --salud`, que respeta `OMP_NUM_THREADS`) |

**Códigos de estado**

| Código | Causa |
|---|---|
| `200` | Imagen procesada |
| `400` | `filtros` ausente, vacío, repetido, desconocido o mal formado; filtro desconocido o incompatible con los canales de la imagen (p. ej. `sobel` sobre color); cuerpo vacío o incompleto; imagen que no es `P5`/`P6` o que el motor rechaza |
| `404` / `405` | Ruta inexistente / método no permitido (cabecera `Allow`) |
| `408` | El cliente no envió el cuerpo a tiempo |
| `411` | Falta `Content-Length` o se usó `Transfer-Encoding` |
| `413` | Imagen mayor que `MAX_IMAGEN_BYTES` (por defecto 64 MiB); se decide por `Content-Length`, sin leer el cuerpo |
| `415` | `Content-Type` distinto de `application/octet-stream` |
| `500` | Fallo interno del motor (señal, código inesperado, sin salida) |
| `503` | Motor ausente o no ejecutable, o réplica ocupada: los `MAX_EN_VUELO` cupos siguieron ocupados durante `ESPERA_COLA_S` segundos (con `Retry-After: 1`) |
| `504` | El motor superó `MOTOR_TIMEOUT_S` (por defecto 60 s) |

El motor señala la entrada inválida con el código de salida `1` y un mensaje en `stderr`; el trabajador lo traduce en `400`
y reenvía el motivo en el cuerpo. La validez de cada filtro y de su orden la decide únicamente el motor.

```mermaid
flowchart TD
    A["POST /procesar"] --> B{"consulta válida:<br/>filtros presente, único y no vacío"}
    B -- "no" --> E400["400"]
    B -- "sí" --> C{"Content-Type<br/>octet-stream"}
    C -- "no" --> E415["415"]
    C -- "sí" --> D{"Content-Length"}
    D -- "ausente" --> E411["411"]
    D -- "0 o mal formado" --> E400b["400"]
    D -- "excede el máximo" --> E413["413"]
    D -- "válido" --> F["leer exactamente N bytes"]
    F --> FC{"cuerpo completo"}
    FC -- "no" --> E400e["400"]
    FC -- "sí" --> Q{"cupo libre antes de<br/>ESPERA_COLA_S"}
    Q -- "no" --> E503b["503 + Retry-After"]
    Q -- "sí" --> G{"número mágico P5/P6"}
    G -- "no" --> E400c["400"]
    G -- "sí" --> H["ejecutar motor con la cadena de filtros"]
    H --> I{"resultado"}
    I -- "código 0" --> OK["200 + X-Tiempo-Ms + X-Hilos"]
    I -- "código 1 con motivo" --> E400d["400"]
    I -- "tiempo agotado" --> E504["504"]
    I -- "motor ausente" --> E503["503"]
    I -- "otro fallo" --> E500["500"]
```

### 6.2 Sondas

- **`/healthz`** responde `200` mientras el proceso Python atienda peticiones. No consulta el motor, para que un fallo del
  binario no provoque reinicios innecesarios del proceso.
- **`/readyz`** ejecuta `motor --salud`: responde `200` solo si el binario existe y termina con código `0`; en otro caso `503`.
  El `HEALTHCHECK` de la imagen usa esta ruta.

### 6.3 Por qué la imagen viaja en crudo y no en JSON con base64

Una imagen sin compresión ocupa $S = 3WH + \varepsilon$ bytes (`P6`) o $S = WH + \varepsilon$ (`P5`). Base64 codifica cada
grupo de 3 bytes en 4 caracteres:

$$S_{b64} = 4\left\lceil \frac{S}{3} \right\rceil \approx \frac{4}{3}\,S$$

es decir, un **33 % más de bytes**. Para una imagen `P6` de $4000 \times 3000$ píxeles, $S = 36\,000\,000$ B y
$S_{b64} = 48\,000\,000$ B: se transmiten 12 MB adicionales por petición, y otros tantos en la respuesta. Además:

1. **Coste de CPU:** codificar y decodificar es $O(S)$ por petición y por sentido, trabajo que no aporta nada al filtrado.
2. **Memoria:** el *parser* JSON debe materializar la cadena completa y luego decodificarla, con copias extra de decenas de megabytes por petición.
3. **Límites tempranos:** con `Content-Length` el trabajador conoce el tamaño antes de leer y puede responder `413` sin consumir el cuerpo.
4. **Cadena directa:** el cuerpo HTTP se entrega tal cual al `stdin` del motor y la salida de `stdout` vuelve tal cual, sin transformaciones intermedias.
5. **Formato natural:** PPM y PGM ya son flujos binarios autodescritos, y `application/octet-stream` los transporta sin envoltorio.

## 7. Reparto del lote (despachador)

### 7.1 Resolución del destino sin acoplarse al número de réplicas

El despachador envía **todas** las peticiones a una única URL base, `URL_TRABAJADOR` (por defecto `http://trabajador:8000`).
No conoce cuántos trabajadores existen ni sus direcciones: el nombre `trabajador` lo resuelve la capa de red (DNS interno de
Docker Compose o un `Service` de Kubernetes), que elige la réplica. Cambiar $R$ no exige tocar el código del despachador.

La columna `trabajadores` del CSV es una **etiqueta declarada** por quien lanza el experimento (`TRABAJADORES`); no interviene
en el enrutamiento.

Cada petición abre una **conexión nueva** (`Connection: close`). Con conexiones persistentes, cada hilo quedaría fijado a una
réplica mientras viva su conexión y, con $c$ pequeño, el reparto sería desigual. Con conexión por petición la elección ocurre
en cada imagen. El coste del establecimiento TCP es despreciable frente al tiempo de servicio $\bar t$ de una imagen de varios MB.

```mermaid
flowchart LR
    subgraph ALM["Almacenamiento (montado solo en el despachador)"]
        E[("entrada/")]
        S[("salida/")]
        M[("mediciones/servicio.csv")]
    end
    subgraph D["Despachador"]
        L["lee el lote"]
        P["pool de c hilos"]
        R["resumen y fila CSV"]
    end
    N{{"URL_TRABAJADOR<br/>nombre de servicio"}}
    subgraph TR["Trabajadores (R réplicas, sin estado)"]
        T1["Trabajador 1"]
        T2["Trabajador 2"]
        TN["Trabajador R"]
    end
    E --> L --> P
    P -->|"POST /procesar"| N
    N --> T1
    N --> T2
    N --> TN
    T1 -->|"imagen procesada"| P
    T2 -->|"imagen procesada"| P
    TN -->|"imagen procesada"| P
    P -->|"escribe cada salida"| S
    P --> R --> M
```

### 7.2 Concurrencia configurable

El despachador usa un `ThreadPoolExecutor` con `CONCURRENCIA` $= c$ hilos (por defecto 4). Cada hilo lee una imagen, la envía,
espera la respuesta y escribe la salida. Esas esperas son de entrada/salida (disco y socket) y liberan el GIL: Python no
calcula píxeles, solo mueve bytes.

Con $c$ peticiones siempre en vuelo y sin tiempo de reflexión, la ley de Little da

$$X = \frac{c}{W}$$

donde $X$ es el throughput y $W$ la latencia media por imagen medida por el despachador. Mientras $c \le R\,m$ (con $m$ las
peticiones simultáneas que atiende cada réplica, ver sección 5), $W \approx \bar t$ y $X$ crece con $c$. Al superar $R\,m$ las
peticiones esperan en cola, $W$ crece y $X$ se satura en $R\,m/\bar t$. El tiempo del lote es $T \approx N/X$ más un término
de cola, de a lo sumo $c$ imágenes al final.

### 7.3 Ciclo del lote

1. **Preparación** (`PREPARAR_LOTE`). En `auto`, si `entrada/` no tiene imágenes, genera `LOTE_IMAGENES` (64 por defecto) de
   $1024 \times 1024$ con semillas $0 \dots N-1$ (`img_0000.ppm …`), usando `generar`. Nunca sobrescribe imágenes existentes; con
   `solo` completa las que falten y termina. Una limitación: si el proceso se interrumpe mientras genera, al relanzarlo en
   `auto` ya hay imágenes y no completa las faltantes; hay que vaciar `entrada/` o correr antes con `solo`.
2. **Espera**. Consulta `GET /readyz` hasta recibir `200` (máximo `ESPERA_LISTO_S`).
3. **Reparto**. Envía cada imagen con `POST /procesar?filtros=<cadena>` (`FILTROS`, por defecto `gris,gaussiano,sobel,otsu`).
4. **Salida**. Escribe cada resultado en `salida/` con el nombre de la entrada y extensión `.pgm` o `.ppm` según el número mágico
   de la respuesta, mediante archivo temporal oculto y `rename`, de modo que no queden archivos a medias.
5. **Reporte**. Imprime el resumen (imágenes, segundos, throughput, latencia, `X-Tiempo-Ms` medio y `X-Hilos`) y anexa una fila a
   `mediciones/servicio.csv`.

```mermaid
sequenceDiagram
    participant H as Hilo del despachador
    participant A as Almacenamiento
    participant R as Red (nombre de servicio)
    participant T as Trabajador
    H->>A: leer entrada/img_k
    H->>R: POST /procesar?filtros=... (conexión nueva)
    R->>T: reenvía a una réplica
    alt HTTP 200
        T-->>H: imagen + X-Tiempo-Ms + X-Hilos
        H->>A: escribir salida/img_k
    else error de red o 502/503/504
        T-->>H: fallo transitorio
        H->>R: reintento (otra conexión, espera exponencial)
    else 400 o 500
        T-->>H: fallo determinista, sin reintento
    end
```

### 7.4 Fallos y reintentos

Como el trabajador no tiene estado, repetir una petición es seguro. Se reintenta (`REINTENTOS`, por defecto 2, con espera
exponencial) ante error de red y estados `502`, `503` y `504`. Un `400` o un `500` es determinista y no se reintenta.

Si alguna imagen falla definitivamente, el despachador termina con código `1` y **no registra** la fila en el CSV, para que un
lote incompleto no contamine las mediciones.

### 7.5 `mediciones/servicio.csv`

Una fila por lote completado sin fallos. El archivo se crea con cabecera si no existe y se anexa si existe.

| Columna | Significado |
|---|---|
| `entorno` | Etiqueta del entorno de ejecución (`ENTORNO`: `local` para Compose, `gke` para el clúster) |
| `trabajadores` | Número de réplicas declarado (`TRABAJADORES`) |
| `concurrencia` | $c$, valor de `CONCURRENCIA` |
| `imagenes` | Imágenes procesadas con éxito, $N$ |
| `segundos` | Tiempo de pared del lote: desde el envío de la primera imagen hasta la escritura de la última salida; incluye E/S de disco y excluye la preparación del lote y la espera a `/readyz` |

El throughput es $X = \texttt{imagenes}/\texttt{segundos}$. Con las filas de distintos $R$ se calculan la aceleración
$S(R) = X(R)/X(1)$ y la eficiencia $E(R) = S(R)/R$, que se analizan en el apartado de resultados.

## 8. Tecnologías usadas y decisiones que se apartan del enunciado

### 8.1 Qué se usa y qué no

| Parte | Tecnología | Lo que no se usa |
|---|---|---|
| Motor (`motor/`) | C++17, biblioteca estándar y OpenMP (`<omp.h>`); `Makefile` con `-std=c++17 -O2 -Wall -Wextra -fopenmp` | Ninguna biblioteca de imágenes ni de álgebra: la lectura y escritura de PPM y PGM y los seis filtros son código propio |
| Trabajador (`trabajador/`) | Python 3.12 con la biblioteca estándar: `http.server` (`ThreadingHTTPServer`), `subprocess`, `threading`, `re`, `urllib.parse` | Sin `pip`, sin *framework* web, sin bibliotecas de imágenes. No procesa píxeles: pasa los bytes al binario por `stdin` y devuelve su `stdout` |
| Despachador (`despachador/`) | Python 3.12 con la biblioteca estándar: `http.client`, `concurrent.futures`, `csv`, `subprocess` (para el generador en C++) | Igual: sin dependencias externas. Solo lee y escribe bytes y mira el número mágico de la respuesta |
| Imágenes de contenedor | `debian:bookworm-slim` (compilación) y `python:3.12-slim-bookworm` con `libgomp1` (ejecución) | Ningún `pip install` ni paquete de imágenes en las dos imágenes |

Se comprobó recorriendo las importaciones de todos los `.py` del repositorio: solo aparecen módulos
de la biblioteca estándar. El generador de la imagen de medición también está en C++ (`motor/bench/generar.cpp`).

### 8.2 Decisiones que se apartan de lo esperado y su justificación

| Decisión | Por qué | Dónde se detalla |
|---|---|---|
| Perfilado con `/usr/bin/time -v` en lugar de `perf` | `perf` no está instalado en el entorno WSL2 de las mediciones del motor | [02-motor.md](./02-motor.md) §8.2 |
| El motor en C++ **no pasa por el análisis de SonarQube** | La edición Community no analiza C++ (el servidor lo avisa). Se compensa con la compilación `-Wall -Wextra -Werror` y las pruebas byte a byte | [03-despliegue.md](./03-despliegue.md) §7.1 |
| Los dos hallazgos corregidos con antes y después están en manifiestos de Kubernetes, no en Python | El único hallazgo en Python (`python:S5332`, HTTP sin TLS) es una decisión de diseño aceptada para tráfico interno `ClusterIP`, no un defecto que se corrija con un cambio de código | [03-despliegue.md](./03-despliegue.md) §7.4 |
| `-Werror` en el flujo de Actions y en los `Dockerfile`, y no en el `Makefile` | Es más estricto que `-Wall -Wextra`: ninguna imagen ni ejecución del flujo avanza con un aviso. En local el `Makefile` usa las banderas del enunciado | [03-despliegue.md](./03-despliegue.md) §1 y §6.1 |
| Las mediciones salen de tres máquinas distintas (motor, servicio local y GKE) | Cada parte se midió en el entorno que había disponible; por eso solo se comparan tendencias y no cifras absolutas | [02-motor.md](./02-motor.md) §4 y [03-despliegue.md](./03-despliegue.md) §4.4 y §5.5 |
| Nodos privados con Cloud NAT y redes autorizadas en GKE | La política de la organización prohíbe VM con IP pública | [03-despliegue.md](./03-despliegue.md) §5.4 |
| Workload Identity Federation en vez de una llave JSON de cuenta de servicio | Evita guardar una credencial de larga duración en GitHub y en el repositorio | [03-despliegue.md](./03-despliegue.md) §6.3 |
| Una sesión adicional de GKE variando los hilos por réplica (`mediciones/servicio-hilos.csv`) | Responde con datos si conviene más hilos o más réplicas, más allá de los cuatro escenarios pedidos | [03-despliegue.md](./03-despliegue.md) §5.6 |

