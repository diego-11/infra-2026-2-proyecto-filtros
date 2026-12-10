# Conclusiones

Este archivo cierra el informe. Resume lo construido y lo medido, lee las cifras de
forma integrada (motor, servicio local y GKE), cuenta lo que se intentó y no
funcionó, fija los límites técnicos encontrados y propone qué se haría distinto.
Lo construido:

- los filtros nuevos en C++ y su paralelización con OpenMP, con la instrumentación y la
  optimización de localidad medida antes y después;
- la arquitectura del servicio, con su trabajador y su despachador;
- el despliegue local con Docker Compose y el despliegue en GKE, con el flujo de
  GitHub Actions que lo automatiza;
- SonarQube, con dos hallazgos corregidos.

## 1. Los filtros y su corrección

Los seis filtros del motor —escala de grises, caja, gaussiano separable, Sobel,
ecualización y Otsu— están implementados en versión secuencial y paralela. La
corrección no se apoya en comparar la versión paralela consigo misma: las
salidas esperadas de `motor/tests/datos/` se calcularon con una implementación
aparte de las mismas definiciones, y `comparar` decide byte a byte. Además, la
versión paralela se compara contra la secuencial con 1, 2, 4 y 8 hilos, y la
cadena completa con los mismos cuatro valores (registro en
`mediciones/evidencias/pruebas.txt`).

Esa forma de probar encontró el punto delicado del proyecto: dos versiones
pueden producir el mismo resultado visual y no el mismo archivo. Por eso las
reglas de borde, el redondeo y la acumulación entera del histograma están
fijadas en las convenciones del README y no cambian entre versiones.

## 2. Lo que muestran las mediciones del motor

Las cifras completas están en [02-motor.md](./02-motor.md) y en
`mediciones/motor.csv`. Los resultados que más pesaron en las decisiones fueron:

| Hallazgo | Dato |
|---|---|
| El gaussiano separable vence a la forma directa 5x5 | 558.3 ms contra 1580.4 ms (2.83×) |
| La optimización de localidad mejora el gaussiano con 8 hilos | 297.7 ms contra 115.9 ms (2.57×); $E(8)$ pasa de 0.23 a 0.46 |
| Los histogramas privados vencen al acumulador compartido | 5.0 ms contra 54.2 ms con 8 hilos (10.8×) |
| La cadena del lote escala menos que sus filtros | $S(8)=2.16$, $E(8)=0.27$ |

La conclusión técnica es que el manejo de la memoria pesa tanto como el número
de núcleos. El gaussiano es el filtro que peor escala porque necesita un
intermedio de cientos de MiB; procesarlo por bloques de filas, con un intermedio
pequeño por hilo, baja el RSS a la cuarta parte. El acumulador compartido con
`atomic` muestra otro problema: los hilos se estorban sobre los mismos
contadores, tanto que con 8 hilos (54.2 ms) es más lento que el histograma
privado con uno solo (18.9 ms). En la cadena, el gaussiano domina el tiempo y
arrastra el speedup del conjunto.

## 3. El servicio: Compose y GKE

El trabajador y el despachador se probaron con el binario real del motor:

- `trabajador/pruebas_contrato.py` comprueba el contrato HTTP (códigos
  200/400/404/405/415, `X-Tiempo-Ms`, `X-Hilos`, `/healthz` y `/readyz`).
- `trabajador/pruebas_concurrencia.py` comprueba el límite de procesos del
  motor por réplica.
- `despachador/pruebas_despachador.py` comprueba el reparto, los reintentos y
  el formato de `mediciones/servicio.csv`.

`deploy/local/docker-compose.yml` levanta el servicio completo con una sola
orden y, con `datos/entrada/` vacía, genera solo el lote de 64 imágenes de
$1024\times1024$. El resultado, con `CONCURRENCIA=8` y 2 hilos por trabajador
(mediana de 5 corridas por configuración, detalle en
[03-despliegue.md](./03-despliegue.md) §4):

| Trabajadores | Mediana | Imágenes/s | Speedup | Eficiencia |
|---:|---:|---:|---:|---:|
| 1 | 2.658 s | 24.08 | 1.00 | 1.00 |
| 4 | 1.122 s | 57.04 | 2.37 | 0.59 |

Cuatro trabajadores no dan 4× por dos causas medidas o deducidas de medidas:

1. El motor por imagen pasa de 43.0 a 57.2 ms cuando corren 4 a la vez. Son 8
   hilos de OpenMP sobre 6 núcleos físicos que comparten caché y memoria. Esto
   solo limitaría el speedup a cerca de 3.0.
2. Unos 0.23 s del lote (≈ 20 %) no son motor. Se obtienen por diferencia y es
   consistente con el despachador (un único proceso de Python que mueve unos
   240 MB/s), el arranque y la cola final del lote, pero no se aislaron.

Con 1 trabajador el tiempo del lote coincide con $64\times$ el tiempo del
motor (error cercano al 2 %), así que el reparto por HTTP y el despachador no
son el cuello de botella en ese caso. Esa conclusión no vale para 4.

### 3.1 El mismo servicio en GKE

Los mismos manifiestos se desplegaron en un clúster de GKE (3 nodos
`e2-standard-4`, un pod de trabajador por nodo) y se midió el mismo lote con 1 y
con 3 réplicas detrás de un `Service` `ClusterIP`. Mediana de 5 corridas, detalle
en [03-despliegue.md](./03-despliegue.md) §5.5:

| Entorno | Réplicas | Mediana | Imágenes/s | Speedup | Eficiencia | Motor por imagen |
|---|---:|---:|---:|---:|---:|---:|
| Local | 1 | 2.658 s | 24.08 | 1.00 | 1.00 | 43.0 ms |
| Local | 4 | 1.122 s | 57.04 | 2.37 | 0.59 | 57.2 ms |
| GKE | 1 | 3.157 s | 20.27 | 1.00 | 1.00 | 48.6 ms |
| GKE | 3 | 1.311 s | 48.82 | 2.41 | 0.80 | 47.5 ms |

El servicio pasó de Compose a Kubernetes **sin reescribir la aplicación**: lo
único que cambió fue cómo se declara el despliegue y cómo el despachador conoce
el número de réplicas (explícito, porque detrás de un `ClusterIP` el DNS devuelve
una sola IP). Lo que cambió en el rendimiento:

- **El motor no se degrada al agregar réplicas en nodos distintos** (48.6 a
  47.5 ms por imagen), mientras que con 4 trabajadores en una sola máquina
  subió de 43.0 a 57.2 ms. Por eso la eficiencia de 3 réplicas en GKE (0.80) es
  mayor que la de 4 trabajadores en local (0.59), aunque las dos máquinas y los
  números de réplicas son distintos y la comparación tiene esa reserva.
- **Con 1 réplica GKE es 18.8 % más lento que la máquina local.** Es consistente
  con que un vCPU de GCP es un hilo de hardware, pero esa causa no se aisló.
- **Con 3 réplicas unos 0.30 s (23 %) del lote no son motor**, por diferencia.
  Compatible con el despachador, el reparto aleatorio de `kube-proxy` y la cola
  final del lote, sin que se haya medido cuál pesa más.

Una tercera sesión, ya con el commit final, añadió un punto con 2 réplicas
([03-despliegue.md](./03-despliegue.md) §5.5): de 1 a 2 réplicas el escalado fue
casi lineal (1.99), pero de 2 a 3 el lote solo mejoró 12 %. La causa no se aisló.

### 3.2 Hilos frente a réplicas

Una segunda sesión en GKE varió los hilos por réplica (`OMP_NUM_THREADS` de 1 a
3), con el mismo lote y la mediana de 5 corridas ([03-despliegue.md](./03-despliegue.md)
§5.6). Cada réplica en su propio nodo de 4 vCPU:

| Réplicas × hilos | Hilos totales | Mediana | Imágenes/s | Motor por imagen |
|---|---:|---:|---:|---:|
| 1 × 1 | 1 | 3.736 s | 17.13 | 57.7 ms |
| 1 × 2 | 2 | 2.897 s | 22.09 | 44.6 ms |
| 1 × 3 | 3 | 3.723 s | 17.19 | 57.5 ms |
| 3 × 1 | 3 | 1.768 s | 36.20 | 62.9 ms |
| 3 × 2 | 6 | 1.385 s | 46.21 | 47.8 ms |

- **A igual cantidad de hilos, las réplicas ganan:** con 3 hilos en total, 3
  réplicas de 1 hilo son 2.1 veces más rápidas que una réplica de 3 hilos.
- **Dentro de una réplica, el segundo hilo ayuda y el tercero no:** 1 a 2 hilos
  mejora el lote 1.29 veces; con 3 hilos vuelve al tiempo de 1. No se averiguó
  la causa (los 4 vCPU son 2 núcleos físicos, pero esa hipótesis no se probó).
- **Escalar réplicas rinde igual con 1 y 2 hilos:** speedup 2.11 y 2.09 con 3
  réplicas (eficiencia 0.70 en ambos casos).

**Conclusión.** Conviene agregar réplicas mientras haya nodos libres, y reservar
más hilos por réplica solo si importa la latencia de una imagen, sin pasar de 2
en estos nodos. Es un resultado de esta máquina, con 5 corridas y sin probar 4
hilos o más (no caben junto al despachador); no se generaliza.

**Decisión de diseño que se confirmó:** fijar `OMP_NUM_THREADS=2` y
`MAX_EN_VUELO=1` por réplica. Con 4 réplicas, el servicio usa 8 de los 12
hilos de la máquina y no hay sobresuscripción; sin ese límite, cada réplica
habría tomado los 12 hilos. Esa comparación (con y sin límite) no se midió.

Otra decisión que simplifica el despliegue es dejar el cómputo en C++ y que el
trabajador solo transporte bytes por `stdin`/`stdout`: no monta volúmenes, no
escribe archivos temporales y no guarda estado, y solo el despachador ve
`datos/` y `mediciones/`. Escalar trabajadores no multiplica los accesos al
disco.

## 4. Lectura integrada: dónde se va el tiempo

Las tres capas miden cosas distintas y por eso conviene leerlas juntas. Las
fracciones que siguen salen de las cifras ya presentadas y se marcan como
**derivadas** cuando no se midieron por separado.

| Capa | Qué limita | Evidencia |
|---|---|---|
| Un filtro dentro del motor | La memoria, además del número de núcleos físicos | $E(8)$ del gaussiano: 0.23; con bloques de filas, 0.46 ([02-motor.md](./02-motor.md) §5 y §8) |
| Un trabajador con 1 imagen a la vez | CPU del motor | El lote coincide con $64\,t_m$: $64\times43.0\,\text{ms}=2.75$ s frente a 2.66–2.82 s medidos |
| Varios trabajadores en una máquina | Competencia por núcleos y caché entre motores, más el despachador | El motor por imagen sube de 43.0 a 57.2 ms; $S=2.37$ en vez de 4 |
| Varias réplicas en nodos distintos | El despachador, el reparto por conexión y la cola final | El motor por imagen casi no cambia (48.6 a 47.5 ms), pero 0.30 s del lote (23 %) no son motor |

**CPU frente a memoria.** Dentro del motor, `gris`, `caja` y `sobel` recorren la
imagen una vez y rinden $E(8)$ entre 0.45 y 0.53; con 8 hilos sobre 6 núcleos
físicos y una memoria compartida no se espera mucho más, aunque el ancho de
banda no se midió. El gaussiano separable rinde bastante menos porque necesita
384 MiB de intermedio ($E(8)=0.23$); al procesarlo por bloques, con un intermedio
pequeño por hilo, el speedup pasa de 1.88 a 3.67. La competencia por núcleos y
memoria reaparece, con otra forma, cuando cuatro motores comparten una máquina.

**Entrada/salida y red.** Cada imagen de $1024\times1024$ viaja como unos 3 MiB de
entrada (PPM) y vuelve como 1 MiB (PGM). Con el throughput medido, el
despachador mueve $57.04\times4\approx228$ MiB/s en local con 4 trabajadores
y $48.82\times4\approx195$ MiB/s en GKE con 3 réplicas, todo por **un solo proceso
de Python** que lee del volumen, envía, recibe y escribe. Con 1 trabajador esa
parte pesa cerca del 2 % del lote; con 4 pasa a unos 0.23 s (≈ 20 %), y con 3
réplicas en GKE a unos 0.30 s (23 %). Estas fracciones son **derivadas por
diferencia**: son compatibles con el despachador, con `kube-proxy` y con la cola
final del lote, pero no se midió cuál pesa más (sección 7, mejoras 5 y 6).

**Qué escala y qué no.** Para el servicio, la fracción que escala con el número
de réplicas $R$ sale de despejar $f$ en
$S(R)=\dfrac{1}{(1-f)+f/R}$:

$$f_{\text{local}}=\frac{1-1/2.37}{1-1/4}=0.77,\qquad
f_{\text{GKE}}=\frac{1-1/2.41}{1-1/3}=0.88$$

La parte que no escala es un 23 % en local y un 12 % en GKE. No es una fracción
secuencial pura: mezcla la competencia entre motores (en local) y el
despachador. Que en GKE sea menor es coherente con que cada réplica tiene su
nodo, pero las máquinas y el número de réplicas son distintos, así que es una
tendencia y no una comparación exacta.

**Hilos o réplicas.** A igual cantidad de hilos, repartirlos en réplicas fue 2.1
veces más rápido (§3.2). Dentro de una réplica el segundo hilo ayudó y el tercero
no; no se averiguó por qué. Para esta carga y estos nodos conviene escalar
réplicas y dejar 2 hilos por réplica.

## 5. Qué se intentó y no funcionó

Cada punto tiene su evidencia en el repositorio; se cuentan porque cambiaron el
diseño.

| Intento | Qué pasó | Qué se hizo | Evidencia |
|---|---|---|---|
| Histograma con un acumulador compartido (`atomic`) | No escala: con 4 hilos (61.5 ms) tarda más que con 2 (58.6 ms); $E(8)=0.18$. Todos los hilos incrementan las mismas líneas de caché | Un histograma privado por hilo, con relleno de 64 bytes contra el *false sharing*: 10.8× más rápido con 8 hilos | [02-motor.md](./02-motor.md) §7 |
| Gaussiano separable recorrido en dos pasadas completas | Es el filtro que peor escala ($E(8)=0.23$) por su intermedio de 384 MiB | Variante por bloques de filas: 2.57× más rápida con 8 hilos | [02-motor.md](./02-motor.md) §8 |
| Medir con `perf` | No está instalado en el entorno WSL2 de las mediciones | Se usó `/usr/bin/time -v` (RSS, fallos de página, tiempo de sistema) | [02-motor.md](./02-motor.md) §8.2 |
| Despachador con 256 MiB de memoria | El Job murió con `OOMKilled`: el límite del cgroup también cuenta la caché de página de los ~270 MiB del lote, y su memoria anónima es de ~37 MiB | 1 GiB de límite (margen de 3 veces); se descubrió en la prueba local y no en GKE | [03-despliegue.md](./03-despliegue.md) §5.2 |
| `TRABAJADORES=auto` detrás de un `Service` | Detrás de un `ClusterIP` el DNS devuelve una sola IP virtual, así que declaraba siempre 1 trabajador | En la nube el valor es explícito: `medir.sh` lo toma de las réplicas listas | [03-despliegue.md](./03-despliegue.md) §5.3 |
| Repartir las réplicas con `ScheduleAnyway` | Con 1 hilo por réplica (1 CPU) caben varias réplicas por nodo y el planificador puso dos juntas, lo que falsea la medición | `topologySpreadConstraints` con `DoNotSchedule`: un pod por nodo | `deploy/nube/02-trabajador-deployment.yaml` |
| Crear el clúster por primera vez | `cluster.sh` falló dos veces por restricciones del proyecto: no había red `default` y la política de la organización prohíbe IP pública en las VM | Nodos privados con Cloud NAT, Private Google Access y redes autorizadas; el script los crea y los elimina | [03-despliegue.md](./03-despliegue.md) §5.4 |
| Primera campaña local de 1 trabajador | Arrancó con el lote vacío y lo generó sola (2.766 s) | La corrida se descartó y la campaña se repitió desde una tabla vacía | [03-despliegue.md](./03-despliegue.md) §4.4 |
| Tercer hilo por réplica | No mejora: 1 hilo y 3 hilos dan lo mismo (3.736 s y 3.723 s) | Quedó documentado sin causa probada; se fijó 2 hilos | [03-despliegue.md](./03-despliegue.md) §5.6 |
| Leer la imagen reservando la memoria que declara la cabecera | Una cabecera de pocas decenas de bytes que declaraba 999999x999999 píxeles hacía que el sistema terminara el motor (código 137); con 20000x20000 llegó a ocupar 1.2 GiB antes de rechazar la imagen. El límite de 64 MiB del trabajador mira el cuerpo, no la cabecera | La lectura por bloques: la memoria crece solo con los bytes que llegan (5 MB y 0.00 s en ambos casos); prueba de regresión en `make test` | [02-motor.md](./02-motor.md) §3.1 |
| Analizar el motor en C++ con SonarQube | La edición Community no analiza C++ (lo avisa el propio servidor) | Se declara; el motor se controla con `-Wall -Wextra -Werror` y las pruebas byte a byte | [03-despliegue.md](./03-despliegue.md) §7.1 |

## 6. Límites técnicos encontrados

- **Ley de Amdahl y ancho de banda de memoria.** Con 8 hilos la cadena completa
  llega a $S(8)=2.16$ ($f\approx0.61$): la etapa más costosa, el gaussiano,
  fija el techo. El barrido secuencial de Otsu pesa menos del 0.1 % y no es la
  causa; lo es el trabajo de memoria del intermedio ([02-motor.md](./02-motor.md) §5.4 y §9).
- **Hilos de hardware compartidos.** En el motor, 8 hilos sobre 6 núcleos
  físicos comparten L1/L2. En GCP, un vCPU es un hilo de hardware y los 4 vCPU
  de un `e2-standard-4` son 2 núcleos físicos con SMT; es la hipótesis más
  natural de que GKE con 1 réplica sea 18.8 % más lento y de que el tercer hilo
  no aporte, pero **no se aisló** ni se probó con otro tipo de máquina.
- **Reparto de `kube-proxy` por conexión.** Un `Service` `ClusterIP` elige la
  réplica al abrir cada conexión; por eso el despachador abre una conexión nueva
  por imagen. El reparto es aleatorio, así que una réplica puede tener cola
  mientras otra está libre. No se midió el desbalance.
- **Un despachador de Python.** Es un único proceso que mueve del orden de
  200 MiB/s (derivado, sección 4). No se midió su límite, pero ya es el término
  que más pesa cuando se agregan trabajadores.
- **Tamaño de la muestra y variación.** 5 corridas por configuración, con una
  variación entre sesiones de 5 a 8 % para la misma configuración; por eso solo
  se comparan cifras de una misma sesión.
- **Máquinas distintas.** El motor se midió en un Ryzen 5 4600G sobre WSL2, el
  servicio local en un Ryzen 5 5500U nativo y GKE en `e2-standard-4`. Se
  comparan tendencias, no cifras absolutas.
- **HTTP sin TLS** entre el despachador y el trabajador (`python:S5332`):
  aceptado por ser tráfico interno de un `ClusterIP`.

## 7. Qué se haría distinto con más tiempo

Son propuestas concretas y ninguna se midió; cada una indica qué cifra la
confirmaría.

1. **Usar el gaussiano por bloques en la cadena del lote.** Ya existe,
   produce los mismos bytes y fue 2.57× más rápido con 8 hilos; hoy la cadena usa
   el separable sin bloques. Se confirma repitiendo la medición del servicio.
2. **Vectorizar el motor.** Los núcleos de `gris`, `caja` y la pasada horizontal
   del gaussiano son bucles sobre bytes contiguos; `#pragma omp simd` o
   instrucciones AVX2 reducirían el tiempo por píxel. Dado que el límite es la
   memoria, la ganancia debe medirse: puede quedar acotada por el bus.
3. **Evitar el arranque de un proceso por imagen.** `X-Tiempo-Ms` incluye el
   arranque del binario y los *pipes*. Mantener el motor como proceso
   persistente (o una biblioteca cargada una vez) eliminaría ese costo fijo,
   conservando el cómputo en C++.
4. **Probar otro tipo de máquina** con núcleos físicos dedicados y 4 hilos o más
   por réplica, para aclarar la hipótesis del SMT y el tercer hilo.
5. **Aislar el despachador.** Medir el mismo lote con un trabajador que devuelva
   la imagen sin procesarla daría el costo del despachador y de la red sin motor;
   con un despachador por réplica o conexiones persistentes se vería cuánto pesa
   el reparto por conexión de `kube-proxy`.
6. **Balanceo con conocimiento del trabajador.** Un `Service` *headless* y un
   reparto por cola (cada hilo pide a la réplica con menos imágenes en vuelo)
   evitaría que una réplica espere mientras otra está libre.
7. **Más corridas y una sola sesión.** Más de 5 repeticiones, con todas las
   configuraciones en la misma sesión, para estrechar la dispersión de 5 a 8 %.
8. **Calidad de código del motor.** Complementar SonarQube Community, que no
   analiza C++, con un analizador estático gratuito para C++ (el motor se probó
   además con AddressSanitizer y UndefinedBehaviorSanitizer sin errores, pero esa
   ejecución no está automatizada en el flujo). Una revisión final encontró y
   corrigió un defecto de robustez de la lectura de imágenes
   ([02-motor.md](./02-motor.md) §3.1).
9. **TLS entre pods** (malla de servicio o equivalente), que cerraría el hallazgo
   abierto `python:S5332`.

## 8. Limitaciones

- **Gasto en GKE.** La primera sesión costó USD 0.25 según el tablero de
  facturación (Compute Engine 0.16, Kubernetes Engine 0.05, Networking 0.03),
  consultado el mismo día. Tras las tres sesiones el tablero
  muestra USD 1.11 acumulados (Compute Engine 0.78, Kubernetes Engine 0.24, Networking 0.09,
  Artifact Registry 0.00) y un crédito disponible de USD 49.20 de 50 (0.80 consumidos; la
  diferencia no se verificó).
  El tablero no separa por sesión y actualiza con horas de retraso, así que las cifras podrían
  ajustarse. El clúster se eliminó tras cada sesión (evidencia
  en `mediciones/evidencias/eliminacion-cluster.txt`, `eliminacion-cluster-2.txt` y
  `final-eliminacion-cluster.txt`).
- **Las mediciones de GKE y las locales salen de entornos distintos** (nodos
  `e2-standard-4` contra un Ryzen 5 5500U), y el número de réplicas también
  difiere (3 contra 4); solo se comparan las tendencias.
- **No se probó con 4 hilos o más por réplica** (no caben junto al despachador en
  nodos de 4 vCPU), y no se averiguó por qué el tercer hilo no mejora el lote.
- **Variación entre sesiones de ≈ 5–8 %** en la misma configuración (1 réplica y
  2 hilos: 3.157 s y 2.897 s), así que solo se comparan cifras de una misma sesión.
- **GitHub Actions: verificado en GitHub.** El flujo compila
  con `-Wall -Wextra -Werror`, ejecuta las pruebas de corrección (paralelo contra
  secuencial, byte a byte) y las del servicio, publica las imágenes con
  `${{ github.sha }}` y despliega con `kubectl rollout status`
  ([03-despliegue.md](./03-despliegue.md) §6). Se verificaron en GitHub la
  autenticación con Workload Identity Federation, la publicación, el acceso al
  clúster por el punto DNS y el `rollout` 3/3 (corridas `47551688422` y, con el commit
  final, `47701347083`), y con el
  clúster apagado el flujo publica pero declara que no desplegó (corrida
  `47547942806`). Del flujo no queda nada pendiente.
- **SonarQube: sin análisis de C++.** Se analizó con la imagen oficial
  `sonarqube:community` y el escáner oficial ([03-despliegue.md](./03-despliegue.md) §7): 6
  hallazgos antes, 1 después de corregir dos reglas de Kubernetes (token de la API montado sin
  uso y falta de límite de disco efímero). La edición Community **no analiza C++**, así que el
  motor queda sin análisis de Sonar y se controla solo con `-Wall -Wextra -Werror` y las
  pruebas byte a byte. Queda abierto `python:S5332` (HTTP sin TLS entre pods, aceptado por ser
  tráfico interno `ClusterIP`). El flujo `calidad.yml`, que repite el análisis con el contenedor dentro del ejecutor de GitHub, se ejecutó en GitHub (corrida `47557697725`, [03-despliegue.md](./03-despliegue.md) §7.6), sin secretos y con la evidencia como artefacto.
- **El despachador no se aisló.** No hay una medición que separe cuánto del
  tiempo con 4 trabajadores es despachador, red o cola final.
- **Solo 5 corridas por configuración**, con una dispersión de 2.634–2.818 s
  (1 trabajador) y 1.047–1.177 s (4 trabajadores).
- **La cadena del servicio usa el gaussiano separable sin bloques.**
  `gaussiano_bloques` produce los mismos bytes y escala mejor, pero no se
  adoptó en la cadena; queda como mejora (§7, punto 1).

## 9. Cierre

El motor cumple lo que pide el enunciado: filtros correctos, salida paralela
idéntica byte a byte, mediciones con metodología común y una optimización de
localidad medida antes y después. El servicio local levanta con una sola orden
de Compose y alcanza 57 imágenes/s con 4 trabajadores frente a 24 con uno. En
GKE, los mismos componentes con 3 réplicas detrás de un `Service` dan 48.8
imágenes/s frente a 20.3 con una réplica (speedup 2.41), sin reescribir la
aplicación: la separación entre cómputo, transporte y almacenamiento se
trasladó tal cual. Con la misma cantidad de hilos, repartirlos en réplicas fue
2.1 veces más rápido que concentrarlos en una (§3.2). La primera sesión de GKE
costó USD 0.25 según el tablero de facturación, y el proyecto lleva USD 1.11
acumulados tras las tres sesiones (2.2 % de un cupo de 50 USD).
