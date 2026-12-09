# Procesamiento de imágenes por lotes

Motor de filtros en C++ con OpenMP, un trabajador que lo expone por HTTP y un
despachador que reparte el lote entre varios trabajadores.

## Identificación del equipo y del repositorio

| Dato | Valor |
|---|---|
| Curso | Infraestructuras Paralelas y Distribuidas, Universidad del Valle (proyecto final, 2026-2) |
| Repositorio | <https://github.com/diego-11/infra-2026-2-proyecto-filtros> |
| Informe | [`docs/README.md`](docs/README.md) (índice y mapa contra la rúbrica) |

## Integrantes

| Nombre completo | Código estudiantil | Correo institucional |
|---|---|---|
| Diego Andrés Bolaños | 2379918 | [diego.isiquita@correounivalle.edu.co] |
| Nicolás Chaparro | 2380530 | [PENDIENTE: correo institucional] |
| Josué Jacinto Zambrano | 2380741 | [josue.zambrano@correounivalle.edu.co] |

> **Antes de entregar:** escribir el correo institucional de cada integrante y
> comprobar que los nombres estén completos (con ambos apellidos), tal como
> figuran en la matrícula.

El informe está en [`docs/README.md`](docs/README.md): allí están el índice de sus
cuatro archivos y la tabla que dice en qué sección se atiende cada criterio.

## Qué trae el repositorio

```
motor/            el motor en C++ con OpenMP
  src/            lectura y escritura de PPM y PGM, y los filtros
  tests/          pruebas de corrección y el comparador byte a byte
  bench/          arnés de medición y generador de la imagen de medición
trabajador/       capa HTTP sobre el motor
despachador/      reparto del lote
mediciones/       las tablas que alimentan el informe
deploy/local/     el servicio completo con Docker Compose
deploy/nube/      los manifiestos y scripts del clúster (GKE)
.github/workflows/ el flujo de integración y despliegue continuos
calidad/          SonarQube local (contenedor), su script y la evidencia del análisis
sonar-project.properties  configuración del análisis de calidad
docs/             el informe: un índice (README.md) y cuatro archivos temáticos
```

De los filtros vienen resueltos la escala de grises y el desenfoque de caja de
3x3, cada uno en su versión secuencial y en su versión paralela. El desenfoque
gaussiano separable (con su forma directa de 5x5 y la variante por bloques),
Sobel con la magnitud del gradiente y el histograma con ecualización y umbral
de Otsu están implementados en `motor/src/filtros.cpp`, en versión secuencial
y paralela.

## Construir y correr el motor

```console
$ cd motor
$ make
g++ -std=c++17 -O2 -Wall -Wextra -fopenmp -Isrc -o motor src/main.cpp src/filtros.cpp src/imagen.cpp
g++ -std=c++17 -O2 -Wall -Wextra -fopenmp -Isrc -o comparar tests/comparar.cpp
g++ -std=c++17 -O2 -Wall -Wextra -fopenmp -Isrc -o generar bench/generar.cpp src/imagen.cpp
g++ -std=c++17 -O2 -Wall -Wextra -fopenmp -Isrc -o arnes bench/arnes.cpp src/filtros.cpp src/imagen.cpp
```

El motor recibe la cadena de filtros separados por comas, la imagen de entrada
y la de salida. Con `--secuencial` corre la versión de un hilo:

```console
$ ./motor gris tests/datos/entrada.ppm /tmp/salida.pgm
$ ./motor caja,caja tests/datos/entrada.ppm /tmp/suave.ppm --secuencial
```

La cadena del lote es `gris,gaussiano,sobel,otsu`: entra un PPM de color y
sale un PGM binario. Cada filtro necesita cierto número de canales y entrega
otro, así que el motor recorre la cadena llevando la cuenta y la rechaza antes
de aplicar nada cuando un filtro no va a recibir lo que necesita. `gris` pide
tres canales y devuelve uno; `sobel` y `otsu` piden uno; `caja` y `gaussiano`
trabajan con cualquiera de los dos.

## Las pruebas

```console
$ make test      # extracto de la salida; el registro completo está en mediciones/evidencias/pruebas.txt
Salida esperada, calculada aparte:
  ok    gris sobre la imagen de prueba
  ok    caja sobre la imagen de prueba
  ok    gaussiano separable sobre la imagen de prueba
  ok    Sobel sobre la imagen de prueba
  ok    Otsu sobre la imagen de prueba
  ok    ecualización sobre la imagen de prueba
Lectura y escritura:
  ok    gris rechaza una imagen de un canal
  ok    caja sobre un canal escribe P5
Paralelo contra secuencial, imagen de 512x512 y 1, 2, 4 y 8 hilos:
  ok    gaussiano idéntico con 8 hilo(s)
  ok    sobel idéntico con 8 hilo(s)
  ok    otsu idéntico con 8 hilo(s)
  ok    ecualizar idéntico con 8 hilo(s)
Optimización de localidad y variantes de medición:
  ok    gaussiano por bloques idéntico al separable con 8 hilo(s)
  ok    gaussiano directo 5x5 idéntico al separable
  ok    Otsu con histograma compartido idéntico al privado con 8 hilo(s)
Cadena completa gris,gaussiano,sobel,otsu:
  ok    cadena idéntica con 8 hilo(s)

todas las pruebas pasaron
```

`make test` es un alias de `make pruebas`. La salida completa de la corrida
usada en el informe está en `mediciones/evidencias/pruebas.txt`.

Las salidas esperadas de `tests/datos/` se calcularon con una implementación
aparte de las mismas definiciones, así que una prueba que pasa dice que las
dos coinciden. Un filtro nuevo se prueba igual: su salida paralela tiene que
ser idéntica byte a byte a la secuencial, y `comparar` es quien lo dice.

## Medir

La imagen de medición es de 4096x4096 y no se versiona: la escribe el
generador, que produce siempre el mismo archivo.

```console
$ ./generar /tmp/medicion.ppm 4096 4096
escrito /tmp/medicion.ppm: 4096x4096, 50331648 bytes de píxeles
```

El arnés cronometra solo la llamada al filtro, con la imagen ya en memoria, y
escribe una fila por repetición. El número de hilos sale de
`OMP_NUM_THREADS`; el resumen de la mediana descarta la primera corrida.

```console
$ OMP_NUM_THREADS=1 ./arnes gris /tmp/medicion.ppm 3 --encabezado
filtro,hilos,repeticion,milisegundos
gris,1,1,2.51226
gris,1,2,2.46808
gris,1,3,2.09325
gris con 1 hilo: mediana 2.28067 ms sobre 2 corridas
```

`bench/medir.sh` recorre 1, 2, 4 y 8 hilos para los filtros que se le pasen y
deja la tabla completa en `mediciones/motor.csv`:

```console
$ bash bench/medir.sh /tmp/medicion.ppm gris caja
escrito ../mediciones/motor.csv con 40 filas
```

## Convenciones que no cambian

De ellas depende que la comparación byte a byte signifique algo.

1. **Bordes por repetición del píxel más cercano.** La vecindad que se sale de
   la imagen usa el píxel del borde: las coordenadas se recortan a
   `[0, ancho-1]` y `[0, alto-1]`. No se rellena con ceros ni se recorta la
   salida.
2. **Acumulación en `double` y redondeo al final**, al entero más cercano con
   los empates hacia arriba, saturando a `[0, 255]`. Están en `redondear()`.
3. **Las reducciones son sobre enteros.** El histograma acumula contadores
   enteros y Otsu trabaja sobre el histograma, así que el resultado no depende
   del orden en que los hilos acumulen.

## Levantar el servicio completo (Docker Compose)

Una sola orden desde la raíz. No hace falta preparar nada: con `datos/entrada/`
vacía, el despachador genera el lote de 64 imágenes de 1024x1024 y lo procesa
con la cadena `gris,gaussiano,sobel,otsu`.

```console
$ docker compose -f deploy/local/docker-compose.yml up --build \
    --scale trabajador=4 --abort-on-container-exit --exit-code-from despachador
```

- `--scale trabajador=N` elige el número de trabajadores (1 y 4 en la medición).
- Las salidas quedan en `datos/salida/` y la fila de rendimiento en
  `mediciones/servicio.csv` (`entorno,trabajadores,concurrencia,imagenes,segundos`).
- Si tu usuario no es el 1000, antepón `USUARIO_UID=$(id -u) USUARIO_GID=$(id -g)`.
- Para limpiar: `docker compose -f deploy/local/docker-compose.yml down -v`.

Resultado medido (mediana de 5 corridas, 64 imágenes, 2 hilos por trabajador):
**24.08 imágenes/s con 1 trabajador y 57.04 con 4** (speedup 2.37). El análisis
está en [`docs/03-despliegue.md`](docs/03-despliegue.md) §4.

## Calidad de código (SonarQube)

[`sonar-project.properties`](sonar-project.properties) configura el análisis; `bash calidad/analizar.sh`
levanta SonarQube Community en un contenedor local (solo `127.0.0.1`), ejecuta el escáner oficial,
exporta la evidencia a [`calidad/evidencia/`](calidad/evidencia) y lo apaga. El flujo
[`calidad.yml`](.github/workflows/calidad.yml) hace lo mismo dentro del ejecutor de GitHub, sin secretos
ni cuentas externas, y deja la evidencia como artefacto.
Pasó de 6 a 1 hallazgo corrigiendo dos reglas de los manifiestos de Kubernetes; la edición
Community no analiza el motor en C++. Detalle, antes y después en
[`docs/03-despliegue.md`](docs/03-despliegue.md) §7.

## Integración y despliegue continuos (GitHub Actions)

El flujo [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml) compila el motor con
`-Wall -Wextra -Werror`, ejecuta las pruebas de corrección (la salida paralela se compara
byte a byte con la secuencial), construye las dos imágenes y, en cada `push` a `main`,
las publica en Artifact Registry con la etiqueta `${{ github.sha }}` y despliega en GKE
verificando el `rollout`. Se autentica con Workload Identity Federation: **no hay llaves ni
secretos** en el repositorio ni en GitHub, solo cuatro variables (ver
[`docs/03-despliegue.md`](docs/03-despliegue.md) §6.3).

El clúster solo se enciende para medir; con el clúster apagado el flujo publica las imágenes
y declara explícitamente que no desplegó. **Estado: verificado en GitHub** con el clúster apagado
(publica y declara que no desplegó) y con el clúster encendido (despliegue con `rollout status`
3/3); evidencia en [`docs/03-despliegue.md`](docs/03-despliegue.md) §6.6.

## Desplegar en GKE

Los manifiestos y los scripts están en `deploy/nube/` y el procedimiento
completo, con los problemas que aparecieron, en
[`docs/03-despliegue.md`](docs/03-despliegue.md) §5. El clúster solo se
enciende para medir y `bash deploy/nube/cluster.sh eliminar` lo borra y verifica.

Resultado medido (mediana de 5 corridas, el mismo lote de 64 imágenes), junto a
la medición local:

| Entorno | Réplicas | Mediana | Imágenes/s | Speedup |
|---|---:|---:|---:|---:|
| Local (Compose) | 1 | 2.658 s | 24.08 | 1.00 |
| Local (Compose) | 4 | 1.122 s | 57.04 | 2.37 |
| GKE | 1 | 3.157 s | 20.27 | 1.00 |
| GKE | 3 | 1.311 s | 48.82 | 2.41 |

Las máquinas son distintas, así que se comparan las tendencias y no las cifras
absolutas. En una segunda sesión se varió el número de hilos por réplica: con la
misma cantidad de hilos, 3 réplicas de 1 hilo (1.768 s) fueron 2.1 veces más
rápidas que una réplica de 3 hilos (3.723 s); el detalle está en
[`docs/03-despliegue.md`](docs/03-despliegue.md) §5.6. El gasto en el tablero de
facturación fue de USD 0.25 tras la primera sesión y de USD 1.11 acumulados tras tres
sesiones (crédito disponible: USD 49.20 de 50).
