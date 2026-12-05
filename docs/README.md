# Informe

Proyecto final de Infraestructuras Paralelas y Distribuidas (Universidad del Valle):
un motor de filtros de imagen en C++ con OpenMP, un trabajador que lo expone por
HTTP y un despachador que reparte un lote entre varios trabajadores, desplegado con
Docker Compose y en Kubernetes (GKE). El informe son estos cuatro archivos; todos los
diagramas están en Mermaid y las fórmulas en LaTeX, y las evidencias (registros,
tablas CSV, salidas de las pruebas) están en el propio repositorio:
[`mediciones/`](../mediciones/) y [`calidad/evidencia/`](../calidad/evidencia/).

- [Arquitectura del servicio](./01-arquitectura.md): componentes, contrato HTTP, reparto del lote.
- [El motor: filtros, paralelización y mediciones](./02-motor.md): filtros, OpenMP, $T(p)$, $S(p)$, $E(p)$, localidad.
- [Despliegue](./03-despliegue.md): imágenes, Compose, Kubernetes, GitHub Actions, SonarQube, gasto.
- [Conclusiones](./04-conclusiones.md): lectura integrada de las cifras, lo que no funcionó, límites y mejoras.

El identificador del equipo, el repositorio y los correos están en el
[`README.md` de la raíz](../README.md).

## Criterio de la rúbrica y archivo donde se atiende

| Criterio | Archivo | Estado |
|---|---|---|
| 1. Corrección de los filtros | [02-motor.md](./02-motor.md) §1 y §3 | A y B hechos; C (pruebas en GitHub Actions): ejecutadas en GitHub, verdes ([03-despliegue.md](./03-despliegue.md) §6.6) |
| 2. Paralelización con OpenMP | [02-motor.md](./02-motor.md) §2, §7 y §9 | Hecho |
| 3. Instrumentación y análisis | [02-motor.md](./02-motor.md) §4, §5, §6, §8 y §9 | Hecho |
| 4. Separación de componentes y despliegue local | [01-arquitectura.md](./01-arquitectura.md) y [03-despliegue.md](./03-despliegue.md) §1–§4 | Hecho: Compose con una orden y 24.08 / 57.04 imágenes/s con 1 / 4 trabajadores |
| 5. Despliegue en la nube con Kubernetes | [03-despliegue.md](./03-despliegue.md) §5 | Hecho: manifiestos con `requests`, `limits` y sondas desplegados en GKE; 20.27 / 48.82 imágenes/s con 1 / 3 réplicas; clúster eliminado y verificado; comparación de 1 a 3 hilos por réplica (§5.6). Falta solo el gasto de la segunda sesión: `[PENDIENTE: gasto del tablero de facturación]` |
| 6. Automatización y calidad de código | [03-despliegue.md](./03-despliegue.md) §6 y §7 | GitHub Actions verificado con el clúster apagado y encendido (§6.6). SonarQube: análisis con evidencia, flujo ejecutado en GitHub (§7.6) y 2 hallazgos corregidos con antes y después (§7.4); C++ no lo analiza la edición Community |
| 7. Informe y conclusiones | [04-conclusiones.md](./04-conclusiones.md) | Hecho; queda el dato `[PENDIENTE]` del gasto y los correos del equipo en el [`README.md`](../README.md) |

## Dónde está cada elemento exigido

| Elemento | Dónde |
|---|---|
| Los tres componentes y su interacción; diagramas Mermaid | [01](./01-arquitectura.md) §2 y §3 |
| Contrato HTTP del trabajador (rutas, cabeceras, cuerpo, códigos) | [01](./01-arquitectura.md) §6 |
| Reparto del lote: concurrencia, reintentos, límites | [01](./01-arquitectura.md) §5 y §7 |
| Por qué la imagen viaja en crudo; por qué solo el despachador monta el almacenamiento | [01](./01-arquitectura.md) §6.3 y §4 |
| Máquina de las mediciones del motor | [02](./02-motor.md) §4 |
| Cada filtro y su estrategia OpenMP | [02](./02-motor.md) §1 y §2 |
| Gaussiano separable contra directo $5\times5$ | [02](./02-motor.md) §6 |
| Histograma compartido contra privado | [02](./02-motor.md) §7 |
| Tablas de $T(p)$, $S(p)$, $E(p)$ y gráfica de *speedup* | [02](./02-motor.md) §5 |
| Perfilador (`/usr/bin/time -v`) | [02](./02-motor.md) §8.2 |
| Optimización de localidad, antes y después | [02](./02-motor.md) §8 |
| Salida paralela idéntica byte a byte | [02](./02-motor.md) §3 y `mediciones/evidencias/pruebas.txt` |
| `Dockerfile` (multietapa, usuario sin privilegios) | [03](./03-despliegue.md) §1 |
| `docker-compose.yml` comentado | [03](./03-despliegue.md) §4.3 |
| `requests` y `limits` de Kubernetes, justificados | [03](./03-despliegue.md) §2 y §5.2 |
| GitHub Actions: autenticación, `rollout`, etiqueta inmutable | [03](./03-despliegue.md) §6.3 y §6.6 |
| SonarQube versionado y dos hallazgos corregidos | [03](./03-despliegue.md) §7 |
| *Throughput* de los cuatro escenarios | [03](./03-despliegue.md) §4.4 y §5.5 |
| Hilos o réplicas | [03](./03-despliegue.md) §5.6 y [04](./04-conclusiones.md) §3.2 |
| Tecnologías usadas y decisiones que se apartan del enunciado, justificadas | [01](./01-arquitectura.md) §8 |
| Gasto de GCP y evidencia de que el clúster se eliminó | [03](./03-despliegue.md) §5.5 y `mediciones/evidencias/eliminacion-cluster*.txt` |
| Lectura crítica, lo que no funcionó, límites y mejoras | [04](./04-conclusiones.md) §4 a §7 |
