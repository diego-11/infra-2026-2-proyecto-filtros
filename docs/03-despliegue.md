# Despliegue

Este archivo describe cómo se construyen y se ejecutan los componentes del
servicio. Distingue lo que ya está en el repositorio y se probó de lo que
falta: lo que se midió lleva sus cifras, y lo que solo se escribió o se probó
sin medir lo dice.

| Parte | Estado |
|---|---|
| Imágenes del trabajador y del despachador (`Dockerfile`) | Hecho y construido |
| Presupuesto de CPU por réplica (`OMP_NUM_THREADS`, `MAX_EN_VUELO`) | Hecho y probado |
| `deploy/local/docker-compose.yml` y medición con 1 y 4 trabajadores | Hecho y medido (§4) |
| Flujo de GitHub Actions (`.github/workflows/ci-cd.yml`) | Ejecutado en GitHub: pruebas, publicación de imágenes y rama «clúster apagado» verificadas (§6.6). Verificada también la corrida con el clúster encendido: acceso por DNS, permisos y `rollout status` (§6.6) |
| SonarQube (`sonar-project.properties`, `calidad/`, `.github/workflows/calidad.yml`) | Análisis local ejecutado antes y después de corregir 2 hallazgos de Kubernetes (§7); C++ no lo analiza la edición Community; el flujo de GitHub (contenedor dentro del ejecutor) ejecutado en GitHub, corrida `47557697725` (§7.6) |
| Manifiestos y scripts de `deploy/nube/` | Desplegados y medidos en GKE con 1 y 3 réplicas y con 1, 2 y 3 hilos por réplica (§5.5 y §5.6); clúster eliminado tras cada sesión. Una tercera sesión repitió la medición con 2 y 3 réplicas (§5.5). Gasto acumulado del tablero: USD 1.11 tras las tres sesiones (§5.5) |

## 1. Imágenes

Las dos imágenes se construyen en dos etapas desde la **raíz** del
repositorio, porque las dos copian `motor/`:

```console
$ docker build -f trabajador/Dockerfile  -t ipd-trabajador  .
$ docker build -f despachador/Dockerfile -t ipd-despachador .
```

| Imagen | Etapa de compilación | Etapa final | Contenido |
|---|---|---|---|
| Trabajador | `debian:bookworm-slim` con `build-essential`; compila `motor` con `-Wall -Wextra -Werror -fopenmp` | `python:3.12-slim-bookworm` con `libgomp1` | `/usr/local/bin/motor`, `servidor.py`, `motor_cli.py` |
| Despachador | Igual; compila `generar` | Igual | `/usr/local/bin/generar`, `despachador.py` |

- El `-Werror` de la compilación hace que la imagen no se construya si
  aparece cualquier aviso.
- Las dos corren con un usuario sin privilegios: `trabajador` y
  `despachador`.
- La imagen final no lleva compilador.
- El trabajador no declara volúmenes. Su `HEALTHCHECK` consulta `GET /readyz`.
- El despachador termina cuando acaba el lote: sale con `0` si todo salió
  bien, `1` si falló alguna imagen y `2` si la configuración no es válida.
- `.dockerignore` deja fuera del contexto `.git`, `docs`, `mediciones`, los
  binarios locales del motor, `__pycache__`, `build` y `datos64`.

## 2. Presupuesto de CPU por réplica

El motor ya paraleliza con OpenMP. Si cada réplica usara todos los núcleos,
varias réplicas en la misma máquina se repartirían los mismos núcleos y la
medición de 1 contra 4 trabajadores mediría la sobresuscripción, no el
reparto. Por eso cada réplica tiene un presupuesto fijo de $h \cdot m$ hilos:

| Variable | Valor en la imagen | Significado |
|---|---|---|
| `OMP_NUM_THREADS` | `2` | $h$: hilos de OpenMP de cada proceso del motor. Llega al cliente en `X-Hilos`. |
| `MAX_EN_VUELO` | `1` | $m$: procesos del motor que una réplica ejecuta a la vez (semáforo en `servidor.py`). |
| `ESPERA_COLA_S` | `30` | Segundos que una petición espera un cupo libre. Si no se libera, responde `503` con `Retry-After: 1` y el despachador la reintenta. |

Con los valores por defecto, cada réplica ocupa 2 hilos. Cuatro réplicas en
la máquina de las mediciones del servicio (6 núcleos físicos y 12 hilos, ver
§4.4) usan 8 hilos, sin sobresuscripción. Esta es
la condición $R \cdot h \cdot m \le P$ del modelo de
[01-arquitectura.md](./01-arquitectura.md) §5. Las tres variables se pueden
cambiar con `-e` en `docker run`, en Compose o en un `ConfigMap`.

El límite se prueba con `python3 trabajador/pruebas_concurrencia.py`, que usa
un motor simulado:

- con `MAX_EN_VUELO=1`, cuatro peticiones simultáneas nunca ejecutan dos
  motores a la vez;
- con `MAX_EN_VUELO=4`, sí se ejecutan en paralelo;
- si la espera supera `ESPERA_COLA_S`, la petición recibe `503` con
  `Retry-After`.

## 3. Ejecución manual con `docker run` (alternativa)

Compose (sección 4) es la forma de levantar el servicio. Esta versión manual
equivale a lo que Compose hace por dentro y sirve para depurar un componente
aislado. El alias `trabajador` hace que el nombre de la URL por defecto del
despachador (`http://trabajador:8000`) se resuelva a las réplicas:

```console
$ docker build -f trabajador/Dockerfile  -t ipd-trabajador  .
$ docker build -f despachador/Dockerfile -t ipd-despachador .
$ docker network create ipd
$ docker run -d --rm --name t1 --network ipd --network-alias trabajador ipd-trabajador
$ docker run --rm --network ipd --user "$(id -u):$(id -g)" \
    -v "$PWD/datos:/datos" -v "$PWD/mediciones:/mediciones" \
    -e ENTORNO=local -e TRABAJADORES=auto ipd-despachador
```

El contrato del trabajador se prueba contra una réplica en ejecución con
`python3 trabajador/pruebas_contrato.py http://localhost:8000`.

## 4. Docker Compose

### 4.1 Una sola orden

Desde la raíz del repositorio, sin ningún paso previo (la carpeta `datos/`
viene versionada vacía y el lote se genera solo):

```console
$ docker compose -f deploy/local/docker-compose.yml up --build \
    --scale trabajador=4 --abort-on-container-exit --exit-code-from despachador
```

- `--scale trabajador=N` crea $N$ réplicas. Cambiar $N$ no exige tocar nada
  más: la columna `trabajadores` del CSV se cuenta sola (ver 4.3).
- `--abort-on-container-exit --exit-code-from despachador` es necesario porque
  el despachador es un trabajo por lotes. Al terminar el lote, Compose baja los
  trabajadores y `up` regresa con el código de salida del despachador (`0` si
  las 64 imágenes salieron bien). Sin estas banderas, `up` no termina nunca
  porque los trabajadores siguen escuchando.
- Los archivos de `datos/` y `mediciones/` los escribe el despachador con el
  usuario `USUARIO_UID:USUARIO_GID` (por defecto `1000:1000`). Si tu usuario no
  es el 1000: `USUARIO_UID=$(id -u) USUARIO_GID=$(id -g) docker compose …`.
- Para limpiar: `docker compose -f deploy/local/docker-compose.yml down -v`.

### 4.2 Arquitectura del despliegue

```mermaid
flowchart LR
    subgraph ANF["Anfitrión (bind mounts)"]
        D[("datos/entrada<br/>datos/salida")]
        M[("mediciones/servicio.csv")]
    end
    subgraph RED["Red de Compose"]
        DESP["despachador<br/>(1 contenedor)"]
        DNS{{"DNS: trabajador"}}
        T1["trabajador 1"]
        T2["trabajador 2"]
        TN["trabajador N"]
    end
    D <--> DESP
    DESP --> M
    DESP -->|"POST /procesar"| DNS
    DNS --> T1
    DNS --> T2
    DNS --> TN
```

| Componente | Servicio de Compose | Almacenamiento | Estado |
|---|---|---|---|
| Trabajador | `trabajador` (escalable, sin `container_name` ni puertos publicados) | Ninguno | Sin estado |
| Despachador | `despachador` | `datos/` y `mediciones/` (**solo aquí**) | Progreso del lote |
| Almacenamiento | Carpetas del anfitrión montadas en el despachador | — | Persistente |

El despachador espera con `depends_on: condition: service_healthy`: el
`HEALTHCHECK` de la imagen del trabajador consulta `GET /readyz`, así que el
lote no empieza hasta que las $N$ réplicas confirman que el motor responde.

### 4.3 El archivo comentado

```yaml
# Servicio completo en local: trabajador(es) + despachador + almacenamiento.
#
# Una sola orden desde la raíz del repositorio (1 o N trabajadores):
#
#   docker compose -f deploy/local/docker-compose.yml up --build \
#       --scale trabajador=4 --abort-on-container-exit --exit-code-from despachador
#
# `--abort-on-container-exit` es necesario porque el despachador es un trabajo
# por lotes: al terminar el lote, Compose baja los trabajadores y `up` regresa
# con el código de salida del despachador (0 si todo salió bien).
#
# Variables opcionales (entorno o archivo .env en la raíz):
#   CONCURRENCIA   peticiones en vuelo del despachador        (8)
#   OMP_NUM_THREADS hilos OpenMP de cada proceso del motor    (2)
#   MAX_EN_VUELO   procesos del motor simultáneos por réplica (1)
#   FILTROS        cadena de filtros          (gris,gaussiano,sobel,otsu)
#   USUARIO_UID / USUARIO_GID  dueño de los archivos que escribe el despachador
#                  en datos/ y mediciones/ (1000/1000; use `id -u` / `id -g`)

name: filtros

services:
  trabajador:
    # Sin container_name ni puertos publicados: así `--scale trabajador=N` crea
    # N contenedores y el nombre `trabajador` resuelve (DNS de Compose) a las N
    # direcciones. No monta ningún volumen: el trabajador no tiene estado.
    build:
      context: ../..                 # la raíz: el Dockerfile copia motor/
      dockerfile: trabajador/Dockerfile
    image: ipd-trabajador:local
    environment:
      # Presupuesto de CPU por réplica: h x m hilos (ver docs/03-despliegue.md §2).
      OMP_NUM_THREADS: "${OMP_NUM_THREADS:-2}"
      MAX_EN_VUELO: "${MAX_EN_VUELO:-1}"
    # El HEALTHCHECK (GET /readyz) viene definido en el Dockerfile.
    restart: "no"

  despachador:
    build:
      context: ../..                 # la raíz: el Dockerfile compila `generar`
      dockerfile: despachador/Dockerfile
    image: ipd-despachador:local
    depends_on:
      trabajador:
        condition: service_healthy   # espera a que /readyz responda 200
    # Solo el despachador monta el almacenamiento y el CSV de mediciones.
    # Escribe como el usuario del anfitrión para que los archivos no queden de root.
    user: "${USUARIO_UID:-1000}:${USUARIO_GID:-1000}"
    volumes:
      - ../../datos:/datos                 # entrada/ y salida/ del lote
      - ../../mediciones:/mediciones       # servicio.csv
    environment:
      URL_TRABAJADOR: "http://trabajador:8000"
      CONCURRENCIA: "${CONCURRENCIA:-8}"
      FILTROS: "${FILTROS:-gris,gaussiano,sobel,otsu}"
      ENTORNO: "local"
      # `auto`: la columna `trabajadores` del CSV se cuenta por DNS, así que
      # basta con --scale y la fila no se puede etiquetar mal.
      TRABAJADORES: "auto"
      # Con entrada/ vacía genera 64 imágenes de 1024x1024 (semillas 0..63).
      PREPARAR_LOTE: "auto"
      LOTE_IMAGENES: "64"
      LOTE_ANCHO: "1024"
      LOTE_ALTO: "1024"
    restart: "no"
```

Decisiones que no se ven a simple vista:

- **`TRABAJADORES: "auto"`.** El despachador no conoce cuántos trabajadores hay
  (envía todo a `http://trabajador:8000`). Para etiquetar la fila del CSV, al
  terminar la espera de `/readyz` cuenta las direcciones IPv4 distintas que
  resuelve el nombre `trabajador`. En Compose hay una por réplica, de modo que
  el valor de `--scale` no se repite a mano y la fila no puede quedar mal
  etiquetada. El valor no interviene en el enrutamiento.
- **Una conexión nueva por petición.** El reparto lo hace el DNS de Compose
  (rotación de direcciones). Con `Connection: close` cada imagen elige réplica
  de nuevo; con conexiones persistentes cada hilo quedaría fijo a una réplica.
- **Lote automático.** Con `datos/entrada/` vacía, el despachador genera
  `img_0000.ppm … img_0063.ppm` (semillas $0\ldots63$, $1024\times1024$) con
  el binario C++ `generar`. La generación no entra en el tiempo medido y nunca
  sobrescribe imágenes existentes.
- **`datos/` se versiona vacía** (`.gitkeep`) para que Docker no la cree como
  `root` y el despachador pueda escribir en ella.

### 4.4 Medición de throughput

**Condiciones.**

- Lote de 64 imágenes PPM de $1024\times1024$ (3 MiB cada una), cadena
  `gris,gaussiano,sobel,otsu`, `CONCURRENCIA=8`.
- Cada trabajador usa `OMP_NUM_THREADS=2` y `MAX_EN_VUELO=1`, es decir, 2 hilos.
- Máquina: AMD Ryzen 5 5500U, 6 núcleos físicos y 12 hilos (2 por núcleo),
  L2 de 3 MiB y L3 de 8 MiB, 9 GiB de memoria, Ubuntu 26.04.1 LTS nativo
  (kernel 7.0.0-44), Docker 29.1.3 y Compose 5.6.0. **No es la máquina de las
  mediciones del motor** de [02-motor.md](./02-motor.md) §4 (un Ryzen 5 4600G
  sobre WSL2), así que las cifras de los dos archivos no se comparan entre sí.
- Se hicieron 5 corridas con 1 trabajador y 5 con 4, alternadas
  (1, 4, 1, 4, …). La primera medición con 1 trabajador de la sesión arrancó
  con el lote vacío, así que el lote se generó solo; esa corrida de
  comprobación (2.766 s) se descartó y la campaña se repitió desde una
  tabla vacía.
- Los datos crudos están en `mediciones/servicio.csv` y se reproducen con las
  órdenes de 4.1 cambiando `--scale trabajador=1` por `=4`.

```csv
entorno,trabajadores,concurrencia,imagenes,segundos
local,1,8,64,2.818
local,4,8,64,1.117
local,1,8,64,2.654
local,4,8,64,1.047
local,1,8,64,2.658
local,4,8,64,1.177
local,1,8,64,2.767
local,4,8,64,1.151
local,1,8,64,2.634
local,4,8,64,1.122
```

**Resultado** (mediana de las 5 corridas; throughput $X=\texttt{imagenes}/\texttt{segundos}$):

| Trabajadores | Corridas (s) | Mediana (s) | $X$ (imágenes/s) | Hilos totales |
|---:|---|---:|---:|---:|
| 1 | 2.634, 2.654, 2.658, 2.767, 2.818 | 2.658 | **24.08** | 2 |
| 4 | 1.047, 1.117, 1.122, 1.151, 1.177 | 1.122 | **57.04** | 8 |

$$S = \frac{X_4}{X_1} = \frac{2.658}{1.122} = 2.37 \qquad E = \frac{S}{4} = 0.59$$

### 4.5 A qué se atribuye la diferencia

Con 1 trabajador el servicio funciona al máximo de lo que permite su
presupuesto. Cada imagen tarda unos 43 ms dentro del motor, y con
`MAX_EN_VUELO=1` se procesa una por vez: $64 \times 43\,\text{ms} = 2.75$ s,
frente a 2.66–2.82 s medidos. El tiempo del lote es el del motor y no hay
nada más que descontar (el resto, de HTTP y E/S, es cerca del 2 %).

Con 4 trabajadores el motor deja de ser lo único que cuenta. En una corrida
adicional, con el mismo lote, el resumen del despachador (`X-Tiempo-Ms`, tiempo
medio del motor por imagen) dio estos valores:

| Trabajadores | Motor por imagen | Tiempo ideal $64\,t_m/N$ | Medido |
|---:|---:|---:|---:|
| 1 | 43.0 ms | 2.75 s | 2.79 s |
| 4 | 57.2 ms | 0.91 s | 1.14 s |

Los 43.0 y 57.2 ms de esta tabla salen de una corrida adicional cuyo registro no se guardó. Para
dejar evidencia en el repositorio se repitió después, en la misma máquina, con las mismas órdenes
de §4.1 y alternando 1 y 4 trabajadores, tres corridas por configuración (registros del despachador
en `mediciones/evidencias/local-despachador-{1,4}t-corrida{1,2,3}.log`):

| Trabajadores | Motor por imagen (3 corridas) | Mediana | Lote (3 corridas) | Mediana |
|---:|---|---:|---|---:|
| 1 | 39.3, 40.8, 43.1 ms | 40.8 ms | 2.568, 2.643, 2.798 s | 2.643 s |
| 4 | 50.4, 56.5, 56.7 ms | 56.5 ms | 0.976, 1.226, 1.265 s | 1.226 s |

Reproduce lo que importa: el motor se hace cerca de un 38 % más lento con 4 trabajadores (de
40.8 a 56.5 ms; el 33 % de arriba sale de 43.0 a 57.2) y el lote con 1 trabajador coincide con $64\,t_m$ ($64\times40.8=2.61$ s frente a
2.643 s). La mediana del lote con 4 trabajadores (1.226 s) queda por encima del rango de las cinco
corridas de §4.4 (1.047–1.177 s): la variación entre corridas y sesiones es de un 5 a un 10 %. Estas
tres repeticiones **no se añadieron** a `mediciones/servicio.csv`, para no mezclar sesiones; las
cifras del informe siguen siendo las de §4.4.

Dos efectos explican por qué se llega a $S=2.37$ y no a 4:

1. **Cada motor se vuelve un 33 % más lento** (43.0 ms → 57.2 ms) cuando corren
   4 a la vez. Con 4 trabajadores hay 8 hilos de OpenMP activos en una máquina
   de 6 núcleos físicos: como 8 > 6, al menos dos núcleos ejecutan dos hilos
   (SMT) y se reparten el mismo L1/L2; el despachador y Docker también
   necesitan CPU. Además, el
   gaussiano y el resto de la cadena son sensibles al ancho de banda de memoria
   (en la otra máquina, la cadena completa del motor llega solo a
   $S(8)=2.16$, ver [02-motor.md](./02-motor.md) §5). Este efecto solo, sin
   ningún otro costo, limitaría el speedup a
   $4 \times 43.0/57.2 \approx 3.0$.
2. **Cerca de 0.23 s (≈ 20 %) del lote no son motor**: la diferencia entre
   0.91 s y 1.14 s. A este ritmo (56 imágenes/s, unos 240 MB/s entre
   lectura, envío y escritura) el despachador, que es un único proceso de Python
   que lee, envía y escribe cada imagen, pasa a tener un peso visible. Con 1
   trabajador ese término era del 2 %. Esta fracción **no se midió por
   separado**: se obtiene por diferencia y es consistente con el despachador,
   con el arranque y la cola final del lote (las últimas peticiones no
   mantienen a los 4 trabajadores ocupados), pero no se aisló cuál pesa más.

En resumen, de los $4\times$ ideales se llega a $3.0\times$ por la
competencia de los motores por núcleos y memoria, y a los $2.37\times$
medidos al sumar el resto del lote (despachador, HTTP, arranque y cola final).
Las cifras de GKE están en §5.5.

## 5. Kubernetes (GKE)

**Estado:** los manifiestos se validaron primero en un clúster local de `kind`
y luego se desplegaron en GKE en **tres sesiones**. En la primera se midió el lote
con 1 y 3 réplicas (§5.5); en la segunda, con distintos hilos por réplica
(§5.6); en la tercera se repitió la medición sobre el commit final, con 2 y 3
réplicas (§5.5). El clúster se eliminó al terminar cada una y la verificación de
que no queda nada está en `mediciones/evidencias/eliminacion-cluster.txt`,
`eliminacion-cluster-2.txt` y `final-eliminacion-cluster.txt`. El gasto, tomado del tablero de facturación de GCP,
se registra en §5.5: USD 0.25, 0.93 y 1.11 acumulados tras cada sesión.

### 5.1 Qué hay en `deploy/nube/`

**Nada se configuró desde la consola web.** Todo lo que el despliegue necesita se crea y se elimina con
scripts versionados: el clúster, la red, el Cloud NAT y el permiso de lectura del repositorio
(`deploy/nube/cluster.sh`), el repositorio de Artifact Registry con etiquetas inmutables
(`deploy/nube/publicar.sh`) y la identidad de GitHub en Google Cloud
(`deploy/nube/identidad-ci.sh`); las cargas de trabajo son los manifiestos YAML de abajo. La evidencia
son las salidas de esos scripts, con cada orden `gcloud` impresa
(`mediciones/evidencias/cluster-crear-2.txt` y `eliminacion-cluster*.txt`). Lo único que queda fuera de los
scripts es la facturación (el tablero de donde sale el gasto, §5.5, y el presupuesto con alertas del
proyecto), que no configura el clúster.

```mermaid
flowchart LR
    subgraph NS["namespace filtros (clúster zonal, 3 nodos e2-standard-4)"]
        CM[("ConfigMap<br/>filtros-config")]
        J["Job despachador<br/>1 CPU"]
        SVC{{"Service trabajador<br/>ClusterIP :8000"}}
        D["Deployment trabajador<br/>R réplicas, 2 CPU c/u"]
        PVC[("PVC lote 10 GiB<br/>entrada/ salida/ servicio.csv")]
    end
    AR[("Artifact Registry<br/>etiqueta = SHA, inmutable")]
    AR -.->|"imágenes"| J
    AR -.->|"imágenes"| D
    CM --> J
    CM --> D
    J -->|"POST /procesar"| SVC --> D
    J <--> PVC
```

| Archivo | Recurso | Qué declara |
|---|---|---|
| `00-namespace.yaml` | `Namespace filtros` | Borrarlo elimina el PVC y, con él, el disco de GCP. |
| `01-configmap.yaml` | `ConfigMap filtros-config` | `OMP_NUM_THREADS=2`, `MAX_EN_VUELO=1`, `FILTROS`, `CONCURRENCIA=8`, `ENTORNO=gke`, `URL_TRABAJADOR`, `ESPERA_LISTO_S=120`, tamaño del lote. |
| `02-trabajador-deployment.yaml` | `Deployment trabajador` | 3 réplicas, sondas `/healthz` (liveness) y `/readyz` (readiness), `requests` y `limits`, un pod por nodo obligatorio (`topologySpreadConstraints` con `DoNotSchedule`), usuario 10001, sistema de archivos de solo lectura, sin capacidades. **No monta volúmenes.** |
| `03-trabajador-service.yaml` | `Service trabajador` | `ClusterIP` :8000. Sin balanceador externo. |
| `04-lote-pvc.yaml` | `PersistentVolumeClaim lote` | 10 GiB `ReadWriteOnce`, clase por defecto (`standard-rwo` en GKE). Solo lo monta el Job. |
| `05-despachador-job.yaml` | `Job despachador` | Procesa el lote y termina. `backoffLimit: 0` y `activeDeadlineSeconds: 900`. |
| `publicar.sh` · `aplicar.sh` · `medir.sh` · `cluster.sh` | Scripts | Publicar imágenes, aplicar manifiestos, medir con $R$ réplicas de $h$ hilos (`HILOS`) y crear o eliminar el clúster. |

Las imágenes llevan como etiqueta el SHA del commit. `publicar.sh` crea el
repositorio de Artifact Registry con `--immutable-tags`, exige el árbol limpio
y `aplicar.sh` y `medir.sh` rechazan `latest`. `REGISTRO` y `ETIQUETA` se
sustituyen con `envsubst` solo en el campo `image`.

### 5.2 Dimensionamiento

Cada réplica ejecuta un motor de $h=2$ hilos a la vez ($m=1$), y en GCP un
vCPU es un hilo de hardware (dos vCPU son un núcleo físico con SMT).

| Recurso | `requests` | `limits` | Por qué |
|---|---|---|---|
| Trabajador, CPU | 2 | 2.5 | Los 2 hilos del motor; el 25 % extra es para la capa Python (HTTP, copia del cuerpo, sondas), que no debe quedar estrangulada mientras el motor usa sus 2 hilos. |
| Trabajador, memoria | 256 MiB | 256 MiB | Pico medido: **84 MiB** con el lote completo y 8 clientes simultáneos. |
| Despachador, CPU | 1 | 1 | Es un solo proceso de Python. |
| Despachador, memoria | 256 MiB | 1 GiB | Ver el recuadro de abajo. |
| Trabajador y despachador, disco efímero | 64 MiB | 256 MiB | Ninguno escribe en el disco del contenedor (raíz de solo lectura; el lote va al PVC), solo caen los registros. El límite evita que un bucle de errores llene el disco del nodo (SonarQube `kubernetes:S6897` y `S6870`, §7.4). |

> **Un error que la prueba local evitó.** El despachador se puso primero con
> 256 MiB de límite y el Job murió con `OOMKilled`. Su memoria anónima es de unos
> 37 MiB, pero el límite del cgroup **también cuenta la caché de página** de los
> archivos que lee y escribe, y el lote son unos 270 MiB (201 MiB de entrada y
> 67 MiB de salida). Con 1 GiB hay un margen de unas 3 veces. En GKE ese fallo
> habría invalidado una corrida con el clúster ya encendido.

Los nodos son `e2-standard-4` (4 vCPU; unos 3.9 asignables y alrededor de 3.5 libres
tras los pods del sistema). Una réplica (2 CPU) más el despachador (1 CPU) caben en un nodo; dos
réplicas no. Así cada réplica tiene su nodo y el reparto entre 3 réplicas no
mide una sobresuscripción. Por eso el `Deployment` usa `maxSurge: 0`: no hay
hueco para una réplica extra durante una actualización.

### 5.3 Qué se probó sin gastar crédito

En un clúster `kind` de un nodo, con imágenes construidas por los mismos
Dockerfiles:

- los 6 manifiestos se aplican y las 3 réplicas quedan listas con el usuario
  10001, el sistema de archivos de solo lectura y sin capacidades;
- el Job genera el lote de 64 imágenes en el PVC, lo procesa y termina;
- `medir.sh` escala de 3 a 1 réplica, espera a que estén listas, lanza el Job
  y anexa la fila con el número correcto de réplicas;
- `aplicar.sh` rechaza la etiqueta `latest`;
- el trabajador no monta ningún volumen.

Esa prueba **no mide rendimiento**: era un solo nodo compartido y sus cifras no
se usan. Los scripts que llaman a `gcloud` no se podían probar ahí; se probaron
por primera vez en el despliegue real, donde `cluster.sh` falló dos veces por
restricciones del proyecto y hubo que corregirlo (§5.4).

**Detrás de un `Service` el DNS devuelve una sola IP virtual**, así que
`TRABAJADORES=auto` declararía siempre 1 trabajador. En la nube el valor es
explícito: `medir.sh` lo toma del número de réplicas listas del `Deployment`.

### 5.4 Procedimiento de medición

Requisitos: `gcloud` y `kubectl` instalados, un proyecto con facturación activa,
y un presupuesto con alertas creado antes de encender nada.

```console
$ gcloud auth login && gcloud config set project filter-cloud
$ gcloud services enable container.googleapis.com artifactregistry.googleapis.com
$ gcloud artifacts repositories create filtros --repository-format=docker \
    --location=us-central1 --immutable-tags
$ gcloud auth configure-docker us-central1-docker.pkg.dev
$ bash deploy/nube/publicar.sh            # imprime REGISTRO y ETIQUETA (SHA del commit)
$ export REDES_AUTORIZADAS="<su IP pública>/32"
$ bash deploy/nube/cluster.sh crear       # el gasto empieza aquí
$ bash deploy/nube/aplicar.sh
$ bash deploy/nube/medir.sh 1 5           # 1 réplica, 5 corridas
$ bash deploy/nube/medir.sh 3 5           # 3 réplicas, 5 corridas
$ bash deploy/nube/cluster.sh eliminar    # el gasto termina aquí
```

`cluster.sh eliminar` borra primero el namespace (y con él el disco del PVC),
luego el clúster, el NAT y el router, y lista clústeres, VMs, discos, reglas de
balanceo, IPs y routers, que deben quedar vacíos. Esa salida es la evidencia del
apagado.

**Cuatro problemas del proyecto que el procedimiento ya incluye.** Aparecieron en
el despliegue real y cada uno se resolvió con una orden, no con la consola:

| Síntoma | Causa | Corrección |
|---|---|---|
| `Project has no network named "default"` | El proyecto no tenía red por defecto. | `gcloud compute networks create default --subnet-mode=auto` (una sola vez). |
| `Constraint constraints/compute.vmExternalIpAccess violated` y 0 de 3 nodos creados | La política de la organización prohíbe VMs con IP pública. | Nodos privados (`--enable-private-nodes`), Private Google Access en la subred y un Cloud NAT. `cluster.sh` los crea y los elimina. |
| `kubectl`: `i/o timeout` contra el plano de control | Con nodos privados la lista de redes autorizadas se crea vacía. | `--master-authorized-networks` con la IP desde la que se corre `kubectl` (variable `REDES_AUTORIZADAS`). |
| Pods en `ErrImagePull` con `403 Forbidden` al pedir el token | La cuenta de servicio de los nodos no podía leer el repositorio. | Rol `roles/artifactregistry.reader` sobre el repositorio `filtros`, que `cluster.sh crear` ahora concede. |

En la primera sesión las dos últimas correcciones se aplicaron a mano. En la
segunda se quitó el permiso antes de empezar y se ejecutó `cluster.sh crear` con
la versión final del script: creó el router, el NAT y el clúster con la IP
autorizada, concedió el permiso, dejó 3 nodos `Ready` y los pods bajaron las
imágenes sin errores (`mediciones/evidencias/cluster-crear-2.txt`).

### 5.5 Resultados en GKE

**Condiciones.** Clúster zonal `filtros` en `us-central1-a`, 3 nodos privados
`e2-standard-4` (4 vCPU, sin Spot), Kubernetes 1.36.4-gke.2377000. Imágenes
etiquetadas con el commit `4cc93348418a` (digest del trabajador
`sha256:4f38091d…`, del despachador `sha256:1292ef92…`). Mismo lote que en local:
64 imágenes de $1024\times1024$, cadena `gris,gaussiano,sobel,otsu`,
`CONCURRENCIA=8`, 2 hilos por réplica. Cada configuración se midió 5 veces y se
reporta la mediana. Las filas están en `mediciones/servicio.csv`
(`entorno=gke`) y los registros del despachador en
`mediciones/evidencias/gke-despachador-*.log`.

Con 3 réplicas los pods quedaron en tres nodos distintos
(`mediciones/evidencias/pods-gke.txt`), de modo que el reparto no compite por
núcleos entre réplicas.

| Entorno | Réplicas | Corridas (s) | Mediana | Imágenes/s | Speedup | Eficiencia | Motor por imagen |
|---|---:|---|---:|---:|---:|---:|---:|
| GKE | 1 | 3.087 – 3.255 | 3.157 s | 20.27 | 1.00 | 1.00 | 48.6 ms |
| GKE | 3 | 1.252 – 1.372 | 1.311 s | 48.82 | 2.41 | 0.80 | 47.5 ms |
| Local (Ryzen 5 5500U) | 1 | 2.634 – 2.818 | 2.658 s | 24.08 | 1.00 | 1.00 | 43.0 ms |
| Local (Ryzen 5 5500U) | 4 | 1.047 – 1.177 | 1.122 s | 57.04 | 2.37 | 0.59 | 57.2 ms |

Con $t_R$ la mediana del lote con $R$ réplicas,
$S(R)=t_1/t_R$ y $E(R)=S(R)/R$:

$$S_{\text{GKE}}(3)=\frac{3.157}{1.311}=2.41,\qquad E_{\text{GKE}}(3)=\frac{2.41}{3}=0.80$$

```mermaid
xychart-beta
    title "Throughput del lote (imágenes/s, mediana de 5 corridas)"
    x-axis ["local 1", "local 4", "GKE 1", "GKE 3"]
    y-axis "imágenes/s" 0 --> 60
    bar [24.08, 57.04, 20.27, 48.82]
```

Lo que dicen las cifras, y lo que no:

1. **Con una réplica, GKE es 18.8 % más lento que la máquina local** (3.157 s
   contra 2.658 s). Cada imagen tarda 48.6 ms en el motor contra 43.0 ms. Es
   consistente con que en GCP un vCPU es un hilo de hardware y los 2 hilos del
   motor comparten un núcleo físico, pero **no se aisló** esa causa: no se midió
   la misma carga con otro tipo de máquina.
2. **El tiempo del motor por imagen casi no cambia al pasar de 1 a 3 réplicas**
   (48.6 a 47.5 ms), porque cada réplica tiene su propio nodo. En local, con 4
   trabajadores en una sola máquina, subió de 43.0 a 57.2 ms.
3. **Con 1 réplica el lote coincide con $64\times$ el tiempo del motor**
   ($64\times 0.0486=3.11$ s, una diferencia de 1.5 %). Con 3 réplicas, el
   motor explicaría $64\times 0.0475/3=1.01$ s y el lote tardó 1.31 s: **unos
   0.30 s (23 %) no son motor**. Es una diferencia, no una medición: en local fue
   de 0.23 s (20 %). Son compatibles con el despachador, el reparto aleatorio
   de `kube-proxy` por conexión (una réplica puede tener cola mientras otra
   está libre) y la cola final del lote, pero no se aisló cuál pesa más.
4. **La eficiencia de 3 réplicas en GKE (0.80) es mayor que la de 4 trabajadores
   en local (0.59)**, pero los dos números no son comparables sin reservas: las
   máquinas son distintas y el número de réplicas también.

**Observación: hilos o réplicas.** Esta sesión solo varió réplicas. La
comparación con los hilos por réplica se hizo en una segunda sesión y está en
§5.6.

**Repetición con el commit final (sesión 3, 6 de diciembre de 2026).** Antes de
entregar se volvió a crear el clúster y se desplegó el commit `dd852dc` de `main`
(el que tiene el motor con la lectura por bloques) para comprobar que el servicio
rinde igual que en la primera sesión, y se añadió un punto con 2 réplicas, que
cabe en los mismos nodos (un pod por nodo). Es una repetición independiente, no
sustituye las cifras de arriba. Datos: `mediciones/servicio-final.csv`; registros
en `mediciones/evidencias/final-*.txt` y `gke-final-despachador-*.log`.

| Réplicas | Corridas (s) | Mediana | Imágenes/s | Speedup | Eficiencia | Motor por imagen |
|---:|---|---:|---:|---:|---:|---:|
| 1 (sesión 1) | 3.087 – 3.255 | 3.157 s | 20.27 | 1.00 | 1.00 | 48.6 ms |
| 2 | 1.526 – 1.794 | 1.587 s | 40.33 | 1.99 | 0.99 | 43.1 – 45.7 ms |
| 3 | 1.138 – 1.553 | 1.415 s | 45.23 | 2.23 | 0.74 | 45.5 – 46.5 ms |
| 3 (sesión 1, para comparar) | 1.252 – 1.372 | 1.311 s | 48.82 | 2.41 | 0.80 | 47.5 ms |

Con $t_1=3.157$ s de la primera sesión: $S(2)=3.157/1.587=1.99$ y
$S(3)=3.157/1.415=2.23$.

1. **De 1 a 2 réplicas el escalado es casi lineal** (1.99, eficiencia 0.99).
2. **De 2 a 3 réplicas solo mejora 12 %** (1.587 s a 1.415 s), muy lejos del 50 %
   que daría un escalado lineal. La causa **no se aisló**: son compatibles un
   límite en el despachador (8 conexiones concurrentes), el reparto por conexión
   de `kube-proxy` y la cola final del lote, pero no se midió ninguna de las tres.
3. **La mediana con 3 réplicas fue 7 % menos rápida que en la primera sesión**
   (1.415 s contra 1.311 s) y las corridas variaron más (1.138 a 1.553 s). Es una
   diferencia entre sesiones, con otra instancia del clúster, y con 5 corridas por
   punto no se puede atribuir al cambio del motor; el tiempo del motor por imagen
   (45.5 a 46.5 ms) no empeoró.
4. Los 64 resultados de cada corrida salieron correctos (64 de 64, 0 fallidas) y
   el despliegue del flujo `ci-cd` con este commit terminó con 3/3 réplicas
   listas (§6.6).
5. No se midieron más de 3 réplicas: con 4 vCPU por nodo, una cuarta compartiría
   nodo con otra y la comparación dejaría de ser limpia.

El clúster existió unos 26 minutos (creación desde las 15:27 y eliminación
terminada a las 15:53, hora local) y se verificó vacío
(`mediciones/evidencias/final-eliminacion-cluster.txt`). Su gasto aparece en la
tabla de abajo.

**Gasto del crédito.** Después de la primera sesión, según el tablero de facturación de GCP, el proyecto
`filter-cloud` (número 284132076646) acumuló un costo por uso de **USD 0.25**,
consultado el 5 de diciembre de 2026, el mismo día de la medición:

| Servicio | USD |
|---|---:|
| Compute Engine | 0.16 |
| Kubernetes Engine | 0.05 |
| Networking | 0.03 |
| **Total del tablero** | **0.25** |

Los tres renglones suman 0.24 y el total es 0.25, por redondeo de cada servicio a
centavos. El tablero de GCP actualiza sus datos con horas de retraso, así que
esta cifra es la que mostraba al consultarlo y podría ajustarse después; se
registra tal cual, sin estimar otro valor. El clúster existió unos 35 minutos
(creado hacia las 02:41 y borrado desde las 03:13 hora local, aproximado a
partir de las marcas de las salidas), con 3 nodos `e2-standard-4`, un Cloud NAT
y 3 discos de 30 GB. Un intento anterior, que falló sin crear ninguna VM, dejó
un clúster en estado `ERROR` unos 11 minutos antes de borrarse. Frente al
presupuesto de USD 50 por estudiante (el equipo dispone de 150, 50 por cada uno de sus tres integrantes), el
gasto fue de apenas **0.5 %** de un solo cupo ($0.25/50$). La cifra es del
tablero y no distingue si se aplicó algún crédito.

El tablero se volvió a consultar tras la segunda sesión (§5.6), el 6 de diciembre de 2026, y
tras la tercera, el 7 de diciembre de 2026 (acumulados en USD):

| Servicio | Tras la 1.ª sesión | Tras la 2.ª | Tras la 3.ª |
|---|---:|---:|---:|
| Compute Engine | 0.16 | 0.65 | 0.78 |
| Kubernetes Engine | 0.05 | 0.20 | 0.24 |
| Networking | 0.03 | 0.08 | 0.09 |
| Artifact Registry | — | — | 0.00 |
| **Total por servicio** | **0.25** | **0.93** | **1.11** |
| Crédito disponible (de 50) | — | 49.33 | 49.20 |

El tablero no separa por sesión y se actualiza con retraso, así que las diferencias entre columnas
(+0.68 y +0.18) pueden incluir cargos de una sesión anterior que aún no se hubieran reflejado. El
crédito consumido es **USD 0.80** (50 − 49.20) y la suma por servicio es 1.11. La diferencia no se
verificó; es compatible con descuentos o usos gratuitos que el crédito netea, pero no se comprobó.
Con cualquiera de las dos cifras, el gasto del proyecto es del orden del 1.6 al 2.2 % de un solo
cupo de 50 USD. Es coherente con unas pocas horas de clúster de 3 nodos `e2-standard-4` y con haber
eliminado el clúster tras cada sesión; como referencia aproximada, no consultada, un clúster
olvidado costaría unos 10 USD por día.

**Apagado.** La orden fue `bash deploy/nube/cluster.sh eliminar`, que ejecutó
(registro completo en `mediciones/evidencias/eliminacion-cluster.txt`, inicio
2026-12-05T08:13:18Z):

```console
kubectl delete namespace filtros --ignore-not-found --wait=true --timeout=300s
gcloud container clusters delete filtros --project filter-cloud --zone us-central1-a --quiet
gcloud compute routers nats delete filtros-nat --router filtros-router --region us-central1 --project filter-cloud --quiet
gcloud compute routers delete filtros-router --region us-central1 --project filter-cloud --quiet
```

Y la verificación posterior mostró vacíos los clústeres GKE, las VMs
(`Listed 0 items`), los discos persistentes, las reglas de balanceo, las IPs
reservadas y los routers.

### 5.6 Hilos frente a réplicas

Segunda sesión, con un clúster nuevo creado con `cluster.sh crear` y las mismas
imágenes (`4cc93348418a`). `medir.sh` ahora acepta `HILOS`: fija a la vez
`OMP_NUM_THREADS`, la CPU del trabajador (pide $h$ y limita a $1.25\,h$) y la
etiqueta `entorno` de la fila (`gke` con 2 hilos, `gke-hN` con otro valor), y
comprueba que cada réplica esté en un nodo distinto. Las filas están en
`mediciones/servicio-hilos.csv` y los registros, con el sufijo `-Nh-`, en
`mediciones/evidencias/`. Misma carga que antes (64 imágenes de
$1024\times1024$, `CONCURRENCIA=8`) y mediana de 5 corridas.

Los nodos son de 4 vCPU (unos 3.9 asignables), así que no caben 3 réplicas de 3
hilos junto al despachador; esa combinación no se mide y `medir.sh` la rechaza.
Tampoco se midió con 4 hilos, que no cabe junto al despachador.

| Réplicas × hilos | Hilos totales | Corridas (s) | Mediana | Imágenes/s | Motor por imagen |
|---|---:|---|---:|---:|---:|
| 1 × 1 | 1 | 3.690 – 4.455 | 3.736 s | 17.13 | 57.7 ms |
| 1 × 2 (control) | 2 | 2.805 – 2.990 | 2.897 s | 22.09 | 44.6 ms |
| 1 × 3 | 3 | 3.680 – 3.770 | 3.723 s | 17.19 | 57.5 ms |
| 3 × 1 | 3 | 1.634 – 2.107 | 1.768 s | 36.20 | 62.9 ms |
| 3 × 2 | 6 | 1.222 – 1.418 | 1.385 s | 46.21 | 47.8 ms |

Con $t_{R,h}$ la mediana del lote, el speedup al pasar de 1 a 3 réplicas es
$S=t_{1,h}/t_{3,h}$ y su eficiencia $E=S/3$:

$$h=1:\ \frac{3.736}{1.768}=2.11,\ E=0.70\qquad
h=2:\ \frac{2.897}{1.385}=2.09,\ E=0.70$$

```mermaid
xychart-beta
    title "Mediana del lote por configuración (s, menor es mejor)"
    x-axis ["1x1", "1x2", "1x3", "3x1", "3x2"]
    y-axis "segundos" 0 --> 4
    bar [3.736, 2.897, 3.723, 1.768, 1.385]
```

Lo que dicen las cifras:

1. **A igual cantidad de hilos, las réplicas ganan.** Con 3 hilos en total, 3
   réplicas de 1 hilo tardan 1.768 s y una réplica de 3 hilos, 3.723 s:
   **2.1 veces más rápido con réplicas**.
2. **Dentro de una réplica, el segundo hilo ayuda y el tercero no.** Pasar de 1 a
   2 hilos mejora el lote $3.736/2.897=1.29\times$ (eficiencia 0.64) y baja el
   motor de 57.7 a 44.6 ms por imagen. Con 3 hilos el lote vuelve a 3.723 s y el
   motor a 57.5 ms, igual que con 1. Los registros confirman `hilos del motor: 3`,
   así que no es un error de configuración. **No se averiguó por qué** el tercer
   hilo no aporta; una hipótesis es que los 4 vCPU son 2 núcleos físicos con SMT,
   pero no se probó.
3. **La eficiencia de las réplicas es la misma con 1 y con 2 hilos** (0.70). Un
   0.30 de pérdida por réplica es compatible con el despachador, el reparto
   aleatorio de `kube-proxy` por conexión y la cola final del lote, sin que se
   haya medido cuál pesa más.
4. **El tiempo del motor por imagen sube con 1 hilo y 3 réplicas** (57.7 a
   62.9 ms) y no con 2 hilos (44.6 a 47.8 ms). No se investigó la causa.

**Variación entre sesiones.** El control de 1 réplica con 2 hilos dio 3.157 s en
la primera sesión y 2.897 s en la segunda (8 % menos), y 3 réplicas con 2 hilos
dieron 1.311 s y 1.385 s (5 % más). Las comparaciones de esta sección son de una
sola sesión y por eso son las que se pueden comparar entre sí; las cifras de
§5.5 y §5.6 no se mezclan. Dentro de una configuración también hay dispersión:
$3\times2$ va de 1.222 a 1.418 s (≈ 15 %).

**Observación.** En estas mediciones conviene **agregar réplicas** mientras haya
nodos libres: a igual cantidad de hilos fueron 2.1 veces más rápidas. Dentro de
una réplica, **2 hilos fueron el punto útil** (el segundo hilo bajó la latencia
por imagen de 57.7 a 44.6 ms) y un tercero no aportó nada, así que conviene
reservar más hilos solo si lo que importa es la latencia de una imagen, y no
pasar de 2 en estos nodos. Con 5 corridas, nodos de 4 vCPU y sin probar 4 hilos
o más, es un resultado de esta máquina y no una regla general.

## 6. Despliegue automatizado con GitHub Actions

**Estado.** El flujo `.github/workflows/ci-cd.yml` y el script `deploy/nube/identidad-ci.sh`
están escritos. Lo que se comprobó **en local**: la compilación con
`-Wall -Wextra -Werror`, las 47 comprobaciones de `make test`, las pruebas del
trabajador y del despachador (el contrato HTTP contra el servidor y el motor
reales), la sintaxis de los scripts, que el manifiesto no deje variables sin
sustituir y que el YAML del flujo se lea. Después se ejecutó en GitHub, con el clúster apagado y
encendido: la autenticación, la publicación, el acceso al clúster y el `rollout`
quedaron verificados (§6.6).

### 6.1 Etapas del flujo

```mermaid
flowchart LR
    PR["pull request"] --> P["probar<br/>compilar + pruebas"]
    PUSH["push a main<br/>o ejecución manual"] --> P
    P -->|"solo PR"| C["construir-imagenes<br/>sin publicar"]
    P -->|"push / manual"| PUB["publicar<br/>Artifact Registry<br/>etiqueta = github.sha"]
    PUB --> D["desplegar<br/>kubectl + rollout status"]
    D --> E{"¿existe el<br/>clúster?"}
    E -->|"sí"| OK["aplicar manifiestos,<br/>verificar imagen y réplicas"]
    E -->|"no"| W["aviso y resumen:<br/>NO SE DESPLEGÓ"]
```

| Etapa (job) | Cuándo corre | Qué hace |
|---|---|---|
| `probar` | Todos los eventos | Compila el motor con `-std=c++17 -O2 -Wall -Wextra -Werror -fopenmp`; ejecuta `make test` (motor/tests/pruebas.sh); las pruebas de concurrencia y del despachador; el contrato HTTP contra el servidor y el binario reales; revisa los scripts y el manifiesto. Sin credenciales de GCP. |
| `construir-imagenes` | Solo `pull_request` | Construye las dos imágenes sin publicarlas, para detectar un Dockerfile roto antes de fusionar. |
| `publicar` | `push` a `main` y manual | Se autentica en Google Cloud, y construye y sube `trabajador` y `despachador` con la etiqueta `${{ github.sha }}`. |
| `desplegar` | `push` a `main` y manual | Comprueba que exista el clúster, obtiene credenciales, ejecuta `deploy/nube/aplicar.sh` (`kubectl apply` con la imagen del SHA y `kubectl rollout status`) y verifica la imagen y las réplicas. |

**Cómo se atienden los puntos A y B de la rúbrica**

| Punto | Dónde está |
|---|---|
| **A.** Compilación con `-Wall -Wextra` | Paso «Compilar el motor»: el flujo falla ante cualquier aviso (`-Werror`). Los Dockerfiles compilan igual. |
| **A.** Pruebas de corrección con igualdad byte a byte | Paso «Pruebas de corrección del motor»: `make test` compara cada filtro contra su salida calculada aparte y la versión paralela (1, 2, 4 y 8 hilos) contra la secuencial con `comparar`, que decide byte a byte sin tolerancia. El paso falla si no aparecen al menos 40 comprobaciones correctas, para que «0 fallos» no signifique «0 pruebas». |
| **A.** Imágenes con `${{ github.sha }}` | Paso «Construir y publicar»: etiqueta `${{ github.sha }}`, nunca `latest`. El repositorio tiene etiquetas inmutables, y si el flujo se reejecuta sobre el mismo commit reutiliza la imagen existente en lugar de intentar reescribirla. |
| **B.** Autenticación | `google-github-actions/auth` con Workload Identity Federation (§6.3), en `publicar` y en `desplegar`. |
| **B.** Aplicación de manifiestos | `deploy/nube/aplicar.sh`, con `REGISTRO` y `ETIQUETA=${{ github.sha }}`; rechaza `latest`. |
| **B.** `kubectl rollout status` | Dentro de `aplicar.sh` (límite de 300 s) y de nuevo en «Verificar lo desplegado», que además comprueba que la imagen del `Deployment` es la del commit y que están listas todas las réplicas. Si algo falla, el flujo falla. |

Las acciones de terceros están fijadas por el SHA de su commit y no por una
etiqueta que pueda moverse (`# v4.2.2` junto al SHA solo documenta la versión).

### 6.2 Qué hace el flujo con el clúster apagado

El clúster cuesta crédito mientras exista, así que normalmente está apagado.
Desplegar sobre un clúster inexistente no es un error del código, y el flujo lo
distingue:

| Situación | `publicar` | `desplegar` |
|---|---|---|
| `push` a `main`, clúster encendido | Publica | Aplica, espera el `rollout` y verifica |
| `push` a `main`, clúster apagado | Publica | **No despliega**: aviso `Clúster apagado`, resumen «NO SE DESPLEGÓ» y termina sin error |
| Ejecución manual (por defecto) | Publica | Exige el clúster: **falla** si no existe |
| Falta de permisos | — | Falla (no se confunde «sin permiso» con «no existe») |

Las imágenes se publican siempre: cuestan muy poco (el tablero marca USD 0.00
en Artifact Registry) y quedan listas para el
próximo despliegue. Un `push` con el clúster apagado termina en verde, pero el
resumen de la ejecución dice explícitamente que no se desplegó; **solo una
ejecución con el clúster encendido es evidencia de despliegue** (§6.6).

### 6.3 Autenticación y configuración de GitHub

**Método elegido: Workload Identity Federation (WIF), sin llaves.** GitHub emite en
cada ejecución un token OIDC de vida corta, que Google cambia por credenciales
temporales de la cuenta de servicio `github-despliegue`. La alternativa era guardar
una llave JSON de esa cuenta en un secreto de GitHub. Se descartó porque:

- una llave es una credencial permanente: si se filtra (un registro, una
  bifurcación, un secreto mal configurado), sirve hasta que alguien la revoque;
- con WIF no hay nada que guardar ni rotar, y el acceso está atado en Google a este
  repositorio y a la rama `main`: un token de otro repositorio, de una bifurcación o
  de otra rama se rechaza antes de poder usar la cuenta;
- el enunciado exige no guardar secretos en el repositorio, y con WIF ni siquiera
  hace falta un secreto de GitHub.

`deploy/nube/identidad-ci.sh crear` crea la identidad (idempotente; se
elimina con `eliminar`) y no genera ninguna llave:

| Recurso | Permiso | Alcance |
|---|---|---|
| Cuenta de servicio `github-despliegue` | `roles/artifactregistry.writer` | solo el repositorio `filtros` |
| | `roles/container.developer` | proyecto: desplegar y conectar por el punto DNS |
| Pool `github` y proveedor `github-oidc` | condición `assertion.repository == 'diego-11/infra-2026-2-proyecto-filtros' && assertion.ref == 'refs/heads/main'` | ese repositorio y esa rama |
| Enlace `roles/iam.workloadIdentityUser` | solo el repositorio indicado | |

**Qué configurar en GitHub.** Son **variables** (Settings → Secrets and
variables → Actions → *Variables*), no secretos, porque ninguna es una
credencial. El script las imprime al terminar:

| Variable | Valor | Obligatoria |
|---|---|---|
| `GCP_PROJECT_ID` | ID del proyecto de GCP | Sí |
| `WIF_PROVIDER` | `projects/<número>/locations/global/workloadIdentityPools/github/providers/github-oidc` | Sí |
| `WIF_SERVICE_ACCOUNT` | `github-despliegue@<proyecto>.iam.gserviceaccount.com` | Sí |
| `GCP_REGION`, `AR_REPOSITORIO`, `GKE_CLUSTER`, `GKE_ZONA` | por defecto `us-central1`, `filtros`, `filtros`, `us-central1-a` | No |

**Secretos de GitHub: ninguno.** Si falta una variable obligatoria, el job
`publicar` falla con un mensaje que dice cuál.

**Qué queda estrictamente fuera del repositorio.** Llaves JSON de cuentas de
servicio, archivos de configuración de `gcloud`, credenciales por defecto de
aplicación, `.env`, tokens de SonarQube y cualquier valor sensible escrito a mano.
El `.gitignore` bloquea los nombres habituales (`gha-creds-*.json`, `*-key.json`,
`*service-account*.json`, `application_default_credentials.json`, `.env*`,
`sonar-token*`), y se comprobó que ningún archivo versionado contiene claves
privadas ni tokens. Lo que sí aparece en el repositorio (el ID del proyecto, el
nombre del repositorio de imágenes, el nombre de la cuenta de servicio) no es un
secreto: sin pasar por la condición de WIF, no permite obtener credenciales.

### 6.4 Acceso al clúster desde un ejecutor de GitHub

El clúster tiene nodos privados (la política de la organización prohíbe IP
públicas) y su lista de redes autorizadas solo incluye la IP de quien lo crea. Un
ejecutor de GitHub tiene otra IP en cada ejecución, así que no llegaría por el
punto de acceso IP. El flujo usa el **punto de acceso DNS** del plano de control
(`use_dns_based_endpoint: true` en `get-gke-credentials`), que se autoriza con el
permiso IAM `container.clusters.connect` y no depende de la IP de origen.
`cluster.sh crear` lo habilita con `--enable-dns-access` y muestra
`dnsEndpointConfig` al terminar. `kubectl` local sigue usando el punto IP.

**Era la parte de mayor riesgo y quedó verificada.** La documentación de Google
dice que el punto DNS se gobierna con IAM, pero no deja explícito cómo se comporta
junto con las redes autorizadas ni qué controla `allowExternalTraffic` (en el
clúster de las secciones anteriores, creado sin el indicador, valía `false`). Con
`--enable-dns-access` el clúster nuevo quedó con `allowExternalTraffic: true` y un
ejecutor de GitHub, con IP distinta a la autorizada, conectó y desplegó (corrida
`47551688422`). El plan de reserva (agregar temporalmente la IP del ejecutor a las
redes autorizadas, con `container.clusterAdmin`) no hizo falta y no está
implementado.

### 6.5 Procedimiento para probarlo sin quemar crédito

Orden pensado para que lo gratuito se compruebe primero y el clúster esté
encendido el menor tiempo posible:

| # | Paso | Costo |
|---|---|---|
| 1 | `bash deploy/nube/identidad-ci.sh crear` y definir en GitHub las 3 variables de §6.3 | Ninguno |
| 2 | Abrir el pull request: corren `probar` y `construir-imagenes` | Ninguno (sin GCP) |
| 3 | Fusionar en `main` **con el clúster apagado**: corren `probar` y `publicar`, y `desplegar` avisa «NO SE DESPLEGÓ». Verifica la autenticación y la publicación con `${{ github.sha }}` | Ninguno |
| 4 | `export REDES_AUTORIZADAS=<su IP>/32; bash deploy/nube/cluster.sh crear` y confirmar `allowExternalTraffic: true` | Empieza el gasto |
| 5 | En GitHub: Actions → ci-cd → *Run workflow* en `main` (exige el clúster) | Unos minutos de clúster |
| 6 | Guardar la evidencia (§6.6) | — |
| 7 | `bash deploy/nube/cluster.sh eliminar` y `cluster.sh estado` | Termina el gasto |

Si el paso 5 falla, **se elimina el clúster primero** y luego se investiga; no se
itera con el clúster encendido. Referencia de costo medida en este proyecto: una
sesión de unos 35 minutos con este clúster costó USD 0.25 según el tablero (§5.5).

### 6.6 Evidencia de la corrida

El flujo deja la evidencia de dos formas:

- **Resumen de la ejecución** (pestaña *Summary* de la corrida): commit, imágenes
  con su digest y la etiqueta `${{ github.sha }}`, y las últimas líneas del
  `rollout`.
- **Artefactos:** `evidencia-pruebas` (compilación y pruebas, 30 días) y
  `evidencia-despliegue` (salida de `aplicar.sh` y verificación, 90 días).

Como los artefactos caducan, la evidencia que cuenta se copia a este documento:
URL de la corrida, identificador, SHA y la salida del `rollout`.

| Dato | Valor |
|---|---|
| Corrida de `push` con el clúster apagado (publicación) | Corrida `47547942806` sobre `main`, commit `1abe2f3fd302001ef4f4956cfa34d8f540048c9b` (2026-12-05). `probar`, `publicar` y `desplegar` en verde. Autenticación por WIF correcta, sin llaves. `desplegar` avisó «Clúster apagado» y resumió «NO SE DESPLEGÓ». Gasto: cero (no hay clúster). |
| Digests publicados en esa corrida | `trabajador:1abe2f3…` `sha256:76b53dea889ec963d432034ba6f665b76e93c1f9109559640dcd8af9e2fedc20`; `despachador:1abe2f3…` `sha256:5608bf7a1b315d4c3ba255ee032cd0d76b328aa11bcea04dbf8e8e2e10c1bad8` |
| Corrida con el clúster encendido (despliegue y `rollout status`) | Corrida `47551688422` (manual sobre `main`, `exigir_cluster=true`), commit `1abe2f3`. Conexión por el endpoint DNS (`allowExternalTraffic: true`) con redes autorizadas activas, desde un ejecutor con IP distinta a la autorizada. `deployment "trabajador" successfully rolled out`, `réplicas: 3/3 listas`, un pod por nodo, imagen verificada igual a `trabajador:1abe2f3…`, Job `despachador` aceptado en seco. El PVC queda `Pending` hasta que corra el Job (`WaitForFirstConsumer`). |
| SHA de las imágenes desplegadas | `1abe2f3fd302001ef4f4956cfa34d8f540048c9b` (`trabajador`, 3 réplicas) |
| Corrida final con el clúster encendido (sesión 3, 2026-12-06) | Corrida `47701347083` (manual sobre `main`, `exigir_cluster=true`), commit `dd852dc2c0bd2b8c1e3cdd1df4ac1971f127f585`. `probar` con 47 comprobaciones correctas y `desplegar` con `deployment "trabajador" successfully rolled out` y `réplicas: 3/3 listas`; imagen `trabajador:dd852dc…` con el PVC `lote` en `Bound` y los pods en nodos distintos. Después, 5 corridas con 3 réplicas y 5 con 2 (§5.5) |
| Gasto del proyecto, del tablero de facturación | USD 0.93 acumulados tras la segunda sesión y USD 1.11 tras la corrida final (§5.5) |

### 6.7 Lo que se verificó y lo que queda sin verificar

Verificado en GitHub (§6.6): autenticación con WIF, permisos de `container.developer`
(crear `Namespace`, PVC y `Deployment`), acceso por el punto DNS desde un ejecutor
externo con las redes autorizadas activas, `--enable-dns-access` dentro de
`cluster.sh` (`allowExternalTraffic: true`) y el rollout 3/3.

Sin verificar:

- El campo `image_summary.digest` del resumen de `publicar`: el digest sí consta en
  el log de `docker push`, pero no se comprobó la tabla del resumen.
- El Job `despachador` no se ejecuta en el flujo (solo se valida en seco); sus
  mediciones se hicieron con `medir.sh`.
- El plan alternativo (autorizar temporalmente la IP del ejecutor) no hizo falta y
  no está implementado.


## 7. Calidad de código con SonarQube

### 7.1 Cómo está integrado

Hay dos piezas versionadas y las dos usan las herramientas oficiales de SonarSource, sin la
aplicación del Marketplace de GitHub ni configuración manual fuera del repositorio:

| Pieza | Archivo | Qué hace |
|---|---|---|
| Configuración del proyecto | `sonar-project.properties` | Qué se analiza (`sonar.sources`, `sonar.tests`, exclusiones). **No contiene token ni contraseña.** |
| Servidor y escáner en contenedor | `calidad/docker-compose.yml`, `calidad/analizar.sh` | Levanta la imagen oficial `sonarqube:community` en `127.0.0.1:9000`, ejecuta `sonarsource/sonar-scanner-cli`, exporta la evidencia a `calidad/evidencia/` y apaga todo. |
| Contenedor y escáner dentro de GitHub Actions | `.github/workflows/calidad.yml` | El ejecutor levanta la misma imagen oficial de SonarQube en un contenedor, ejecuta el escáner oficial con `calidad/analizar.sh`, escribe las medidas y los hallazgos en el resumen de la ejecución y sube los JSON como artefacto `evidencia-sonar`. Sin secretos ni cuentas externas. |

Las dos ejecuciones son *válidas* según el enunciado: en ambas el escáner oficial lee el
`sonar-project.properties` del repositorio y el servidor es la imagen oficial de SonarQube en un
contenedor, en local o dentro del flujo. Para repetir el análisis local:

```console
$ bash calidad/analizar.sh                    # levanta, analiza, exporta y apaga
$ ETIQUETA=despues bash calidad/analizar.sh   # nombre de los archivos de evidencia
$ MANTENER=1 bash calidad/analizar.sh         # deja el servidor en http://127.0.0.1:9000
$ bash calidad/analizar.sh apagar             # lo apaga y borra
```

Las dos imágenes están fijadas por digest, en `calidad/docker-compose.yml` y en `calidad/analizar.sh`
(que usa también `calidad.yml`): `sonarqube@sha256:94ee8e78…6be6` y
`sonar-scanner-cli@sha256:8bb84373…3c84`. El análisis de antes y después (§7.3) se hizo con esas mismas
imágenes.

**Qué se analiza y qué no.** El escáner reportó 7 archivos de Python, 6 manifiestos de
Kubernetes y los Dockerfiles. **No analiza el motor en C++**: el servidor lo avisa con
`8 unanalyzed C++ files were detected ... C++ cannot be analyzed with your current SonarQube
edition` (el análisis de C/C++ es de la edición Developer en adelante). El motor se
sigue controlando con `-Wall -Wextra -Werror` y con la comparación byte a byte (§6.1), pero **sin
análisis de Sonar**. Tampoco analizó los scripts de `deploy/nube/*.sh`.

### 7.2 Secretos y credenciales

| Dato | Dónde vive | En el repositorio |
|---|---|---|
| Contraseña y token del servidor (local y CI) | Se generan al azar en cada ejecución; el token queda en `calidad/sonar-token.local` (ignorado por git) y se borra al apagar el contenedor, que en CI muere con el ejecutor | No |
| Secretos o variables de GitHub para Sonar | **Ninguno**: el servidor vive dentro de la ejecución y no hay cuenta externa que autenticar | No |

`calidad/analizar.sh` contiene la cadena `admin:admin`: es la credencial de fábrica de un contenedor
desechable que escucha solo en `127.0.0.1`, y lo primero que hace el script es cambiarla por una
contraseña aleatoria. Se revisó el árbol de archivos nuevos y versionados buscando tokens
(`sqa_`, `squ_`, `sqp_`), contraseñas y llaves, y no hay ninguno; `.gitignore` ya excluye
`sonar-token*`. SonarQube copia a cada hallazgo el correo del autor del commit; el script lo
elimina al exportar, para que la evidencia versionada no lleve datos personales.

### 7.3 Evidencia del análisis

Dos análisis con el mismo servidor y la misma configuración: antes y después de corregir
(`calidad/evidencia/antes-*.json` y `despues-*.json`: hallazgos, medidas y estado de la
puerta de calidad).

| Medida | Antes | Después |
|---|---|---|
| Hallazgos abiertos | 6 | 1 |
| Vulnerabilidades | 4 | 1 |
| *Code smells* | 2 | 0 |
| Calificación de seguridad | C | B |
| Errores (*bugs*) | 0 | 0 |
| Líneas de código analizadas | 840 | 846 |
| Duplicación | 0.0 % | 0.0 % |
| Puerta de calidad | OK | OK |

Los hallazgos del primer análisis:

| Regla | Archivo | Línea | Mensaje |
|---|---|---|---|
| `kubernetes:S6865` | `deploy/nube/02-trabajador-deployment.yaml` | 53 | Bind this resource's automounted service account to RBAC or disable automounting |
| `kubernetes:S6897` | `deploy/nube/02-trabajador-deployment.yaml` | 54 | Specify a storage request for this container |
| `kubernetes:S6865` | `deploy/nube/05-despachador-job.yaml` | 33 | Bind this resource's automounted service account to RBAC or disable automounting |
| `kubernetes:S6870` | `deploy/nube/05-despachador-job.yaml` | 34 | Specify a storage limit for this container |
| `kubernetes:S6897` | `deploy/nube/05-despachador-job.yaml` | 34 | Specify a storage request for this container |
| `python:S5332` | `trabajador/servidor.py` | 215 | Using HTTP protocol is insecure. Use HTTPS instead |

### 7.4 Hallazgos corregidos (antes y después)

**Hallazgo 1 — `kubernetes:S6865`: el pod montaba el token de la API de Kubernetes sin usarlo.**
Ni el trabajador ni el despachador hablan con la API del clúster (solo se hablan entre sí por
HTTP), pero Kubernetes monta por defecto un token de la cuenta de servicio en cada pod. Si
un proceso del pod se viera comprometido, tendría credenciales del clúster. Se aplica en los
dos manifiestos.

Antes (`02-trabajador-deployment.yaml`):

```yaml
    spec:
      terminationGracePeriodSeconds: 5
      securityContext:
        runAsNonRoot: true
```

Después:

```yaml
    spec:
      terminationGracePeriodSeconds: 5
      # El trabajador no habla con la API de Kubernetes: sin token montado, un
      # proceso comprometido dentro del pod no recibe credenciales del clúster
      # (SonarQube kubernetes:S6865).
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
```

El mismo cambio, con su comentario, va en `05-despachador-job.yaml` después de
`restartPolicy: Never`.

**Hallazgo 2 — `kubernetes:S6897` y `kubernetes:S6870`: sin solicitud ni límite de disco efímero.**
Los contenedores declaraban CPU y memoria, pero no disco efímero. Un contenedor que escribe
sin límite (por ejemplo, un bucle de errores en el registro) puede llenar el disco del nodo y
provocar desalojos de otros pods. Ninguno de los dos escribe en ese disco en la operación
normal (raíz de solo lectura; el lote va al PVC), así que se pide poco y se limita.

Antes (`02-trabajador-deployment.yaml`):

```yaml
          resources:
            requests:
              cpu: "2"
              memory: 256Mi
            limits:
              cpu: 2500m
              memory: 256Mi
```

Después:

```yaml
          resources:
            requests:
              cpu: "2"
              memory: 256Mi
              # Disco efímero: el trabajador no escribe nada (raíz de solo lectura,
              # sin volúmenes); solo cuentan sus registros. El límite evita que un
              # bucle de errores llene el disco del nodo (kubernetes:S6897).
              ephemeral-storage: 64Mi
            limits:
              cpu: 2500m
              memory: 256Mi
              ephemeral-storage: 256Mi
```

El Job del despachador recibe `ephemeral-storage: 64Mi` de solicitud y `256Mi` de límite, con
su CPU y memoria sin cambios.

**Hallazgo que se deja abierto — `python:S5332` (`trabajador/servidor.py:215`).** El servidor
del trabajador habla HTTP sin TLS. Se acepta porque el trabajador solo se publica como
`ClusterIP` (sin IP externa, §5.1) y lo consume el despachador dentro del clúster; el cifrado
entre pods correspondería a una malla de servicio o a un Ingress con TLS, que queda fuera del
alcance del proyecto. No se oculta con `NOSONAR`: sigue visible en el informe.

### 7.5 Que nada se rompió

El código de Python y de C++ **no cambió**; solo los manifiestos. Aun así, se verificó:

- Compilación del motor con `-Wall -Wextra -Werror`: 0 avisos. `make -C motor test`: 46
  comprobaciones correctas en ese momento (47 desde que se añadió la prueba de la cabecera que
  miente, [02-motor.md](./02-motor.md) §3.1) y «todas las pruebas pasaron» (la comparación byte a byte de la
  salida paralela contra la secuencial incluida). Pruebas de concurrencia y del despachador: `TODO OK`.
- Los manifiestos corregidos se aplicaron en un clúster local `kind` (sin tocar Google Cloud):
  el trabajador quedó `Ready` con `/readyz` respondiendo `listo: motor ok hilos=2`; dentro
  del pod **no existe** `/var/run/secrets/kubernetes.io/serviceaccount`; los recursos quedaron
  con `ephemeral-storage` de 64Mi/256Mi; y el Job del despachador procesó 8/8 imágenes (lote
  reducido a 256x256 para la prueba) y escribió su fila en el PVC.
- En ese momento no se desplegaron en GKE, porque el clúster estaba apagado. Se
  desplegaron después, en la tercera sesión (commit `dd852dc`, rollout 3/3, §6.6).

### 7.6 Coste y límites

El servidor local usa unos 2 GB de memoria mientras corre y el análisis dura unos 14 s; no toca
Google Cloud. Las dos imágenes ocupan unos 3.9 GB en disco (`docker rmi` las quita).

**Corrida en GitHub.** El flujo `calidad.yml` se ejecutó en GitHub tras fusionar el punto 9 a `main`
(corrida `47557697725`, commit `1494ed107cfe2e6ac009922a3827f2f179e86d26`, ejecutor `ubuntu-24.04`):

| Paso | Resultado según el registro de la corrida |
|---|---|
| `vm.max_map_count=262144` | Aplicado |
| Descarga y arranque de `sonarqube:community` (digest fijado) | SonarQube listo a los ~40 s del `up` (`Communicating with SonarQube Community Build 26.12.0`) |
| Escáner `sonar-scanner-cli` (digest fijado) con `sonar-project.properties` | `ANALYSIS SUCCESSFUL`; 7/7 archivos de Python, 6/6 manifiestos de Kubernetes y 2 Dockerfiles analizados; 7.2 s |
| Exportación de la evidencia y apagado del contenedor | Archivos `ci-*.json` escritos; contenedor y red eliminados |
| Artefacto `evidencia-sonar` | Subido: 5 archivos (4 JSON y el registro), 6715 bytes, 30 días de retención |

El registro de la corrida **no** incluye el contenido del resumen del trabajo ni el de los JSON, así
que las cifras de §7.3 salen de la ejecución local; la de GitHub confirma que el mismo procedimiento
corre de punta a punta en el ejecutor, sin secretos y sin Google Cloud. El análisis duró en total
poco más de 1 minuto y medio, desde el `up` hasta la exportación. Aviso del escáner: `Retrieving only
language associated files` para el análisis de texto y secretos (inofensivo; no cambia el resultado).

**Resumen contrastado después.** En una corrida posterior sobre `main` (commit `f1b21d4`), el resumen
del flujo mostró las mismas cifras que el análisis local de después: puerta `OK`, 1 vulnerabilidad,
0 *bugs*, 0 *code smells*, 846 líneas, 0.0 % de duplicación y el único hallazgo `python:S5332`.
Los JSON del artefacto no se compararon uno a uno.
Además, `cognitive_complexity` total del proyecto es 127 y no se atendió.
