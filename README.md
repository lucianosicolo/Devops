# Devops
[![CI](https://github.com/lucianosicolo/Devops/actions/workflows/ci.yml/badge.svg)](https://github.com/lucianosicolo/Devops/actions/workflows/ci.yml)
Trabajo práctico Devops - Universidad de Palermo - Integrantes: Facundo Canto y Luciano Sicolo
## Estrategia de versionado

El proyecto utiliza Versionado Semántico (SemVer), siguiendo el formato
`MAJOR.MINOR.PATCH`:

- `MAJOR`: cambios incompatibles con versiones anteriores.
- `MINOR`: nuevas funcionalidades compatibles.
- `PATCH`: correcciones de errores compatibles.

Elegimos SemVer porque permite identificar claramente el impacto de cada
versión. Un SHA identifica un commit, pero no comunica el tipo de cambio
realizado. El versionado basado en fechas indica cuándo se publicó una versión,
pero tampoco permite saber si contiene una corrección, una funcionalidad nueva
o un cambio incompatible.

## Arquitectura y flujo de entrega

El proyecto utiliza ramas de corta duración. Cada cambio se desarrolla en una
rama independiente y se incorpora a `main` mediante un Pull Request aprobado.

```mermaid
flowchart TD
    A[Desarrollo en una rama] --> B[Push a GitHub]
    B --> C[Pull Request]
    C --> D[CI: lint y tests]
    C --> E[CI: construcción de Docker]
    D --> F[Revisión de otro integrante]
    E --> F
    F --> G[Merge a main]
    G --> H[Tag SemVer]
    H --> I[GitHub Actions Release]
    I --> J[Imagen versionada en Docker Hub]
    J --> K[Deploy Hook]
    K --> L[Servicio live en Render]
```

El workflow de integración continua ejecuta el análisis de código con Ruff,
las pruebas automatizadas con Pytest y la construcción de la imagen Docker.
Los controles obligatorios y la revisión de otro integrante impiden integrar
cambios que no hayan sido verificados. El workflow de release valida que el tag
tenga formato SemVer, publica una imagen etiquetada por versión y SHA, y activa
el Deploy Hook de Render con la versión exacta recién publicada.

## API REST

La aplicación fue desarrollada con FastAPI y ofrece los siguientes endpoints:

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/health` | Comprueba que la API esté disponible |
| `GET` | `/status` | Informa los días sin incidentes y el récord histórico |
| `POST` | `/incidentes` | Registra un incidente |
| `GET` | `/incidentes` | Lista los incidentes registrados |
| `GET` | `/incidentes/{id}` | Obtiene un incidente por su identificador |
| `DELETE` | `/incidentes/{id}` | Elimina un incidente |
| `POST` | `/chaos/boom` | Genera una respuesta 500 controlada |
| `GET` | `/docs` | Muestra la documentación interactiva de OpenAPI |

El endpoint de caos está deshabilitado por defecto. Solo está disponible cuando
la variable `CHAOS_ENABLED` tiene el valor `true`.

## Docker

El `Dockerfile` utiliza una imagen base `python:3.12-slim`, que reduce el tamaño
de la imagen y contiene únicamente los componentes necesarios para ejecutar la
aplicación.

Se utiliza una construcción multi-stage:

1. La etapa `builder` crea el entorno virtual e instala las dependencias.
2. La etapa `runtime` copia únicamente el entorno y el código necesarios.

Las dependencias se copian antes que el código para aprovechar la caché de
Docker cuando el archivo `requirements.txt` no cambia. La instalación usa
`--no-cache-dir` y `--no-compile`, y la dependencia de Uvicorn incluye solo el
servidor necesario, sin extras opcionales. De esta manera se evitan la caché de
pip, el bytecode y paquetes que no utiliza la API. Además, la aplicación se
ejecuta con el usuario sin privilegios `appuser`, disminuyendo los riesgos de
seguridad dentro del contenedor.

El contenedor expone el puerto `8000` e incluye un `HEALTHCHECK` que consulta
el endpoint `/health`.

Para ejecutar el proyecto:

```bash
docker compose up --build
```

Después se puede acceder a la documentación en
`http://localhost:8000/docs`.

## Producción y release

La publicación se realiza a partir de tags con formato `vMAJOR.MINOR.PATCH`.
Por ejemplo:

```bash
git tag v1.2.0
git push origin v1.2.0
```

El workflow `Release` valida el tag, construye la imagen y publica dos
referencias en Docker Hub: una con la versión y otra con el SHA del commit.
Cuando la publicación termina, el job `deploy-render` invoca el Deploy Hook
de Render indicando la imagen versionada, por lo que producción ejecuta
exactamente el artefacto que se acaba de publicar.

Para habilitar el pipeline se configuran los siguientes GitHub Secrets:

- `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` en el entorno `dockerhub`.
- `RENDER_DEPLOY_HOOK_URL` en el entorno `production`.
- `DOCKERHUB_USERNAME` también como secret del repositorio para que el job de
  Render pueda construir la URL pública de la imagen.

En Render, el servicio se crea a partir de la imagen pública de Docker Hub, usa
`/health` como Health Check Path y mantiene `CHAOS_ENABLED=false` en
producción. La disponibilidad se comprueba en `/health` y la documentación en
`/docs`.

## Estrategia de ramas

Se utiliza una estrategia basada en ramas de corta duración:

- `main` contiene únicamente código revisado y estable.
- Cada funcionalidad utiliza una rama `feat/...`.
- Las correcciones utilizan una rama `fix/...`.
- Los cambios de documentación utilizan una rama `docs/...`.
- Todo cambio se integra mediante un Pull Request.
- `main` requiere una aprobación y los checks de CI exitosos.
- No se permiten pushes directos ni force-pushes a `main`.

Los commits siguen la convención Conventional Commits, por ejemplo:

```text
feat(api): agregar endpoint de estado
fix(chaos): respetar configuración de habilitación
docs(readme): ampliar informe técnico del proyecto
```

## Las Tres Formas de DevOps

### Primera Forma: flujo

El flujo desde el desarrollo hasta la publicación está automatizado. Cada Pull
Request ejecuta lint, tests y la construcción de Docker. Al crear un tag con
formato SemVer, el workflow de release construye y publica la imagen en Docker
Hub.

Docker permite utilizar el mismo entorno y las mismas dependencias durante el
desarrollo, la integración continua y la ejecución de la aplicación.

### Segunda Forma: retroalimentación

Los jobs de GitHub Actions entregan retroalimentación inmediata. Si Ruff,
Pytest o la construcción de Docker fallan, el Pull Request queda bloqueado y
no puede integrarse a `main`.

La observabilidad incorpora métricas y logs centralizados en Grafana Cloud
para detectar respuestas 5xx y aumentos de latencia.

### Tercera Forma: aprendizaje continuo

El equipo realiza experimentos controlados para comprobar que los mecanismos
de protección y observabilidad funcionen correctamente:

- Se creó un Pull Request con una prueba rota intencionalmente para demostrar
  que la integración queda bloqueada.
- El endpoint `/chaos/boom` permite provocar una respuesta HTTP 500 controlada.
- El experimento confirmó que las respuestas 500 aparecen correctamente en las
  métricas y los logs centralizados de Grafana Cloud.
  
## Desperdicios Lean reducidos

### Defectos detectados tarde

Los tests y el análisis de Ruff se ejecutan automáticamente antes del merge.
Esto permite encontrar errores antes de que lleguen a `main`.

### Esperas y tareas manuales

GitHub Actions automatiza las verificaciones y la publicación de imágenes,
evitando que una persona tenga que ejecutar y subir cada versión manualmente.

### Diferencias entre entornos

Docker define la versión de Python, las dependencias y el comando de ejecución,
reduciendo los problemas ocasionados por configuraciones distintas entre las
computadoras de los integrantes y el entorno de CI.

## Observabilidad

La aplicación genera métricas Prometheus y logs estructurados en formato JSON.
Grafana Alloy recolecta esta información y la envía a Grafana Cloud.

El dashboard permite visualizar:

- Solicitudes HTTP por minuto.
- Latencia en percentiles p50 y p95.
- Respuestas HTTP 4xx y 5xx.
- Saturación mediante la memoria residente del proceso.
- Logs centralizados de la API.

El dashboard reproducible se encuentra en
`observability/grafana-dashboard.json`. Al importarlo en Grafana se seleccionan
las fuentes de datos de Prometheus y Loki. El panel de saturación utiliza la
métrica estándar `process_resident_memory_bytes`, que permite observar el
crecimiento del consumo de memoria de la API.

Para validar el monitoreo se habilitó temporalmente el endpoint
`POST /chaos/boom`. La falla controlada produjo respuestas HTTP 500 que fueron
detectadas correctamente en las métricas y los logs. Finalizado el experimento,
el modo caos volvió a desactivarse.

![Dashboard de observabilidad](docs/evidencias/grafana-dashboard.png)

Las credenciales de Grafana Cloud, Docker Hub y Render se administran mediante
variables de entorno y GitHub Secrets, y no se incluyen en el repositorio.


## Validación de integración continua

Cada actualización del Pull Request ejecuta automáticamente los controles de calidad, las pruebas unitarias y la construcción de la imagen Docker.


## Correcciones finales - v1.2.2

### Optimización de Docker

- Construcción mediante multi-stage build.
- Imagen base Python 3.12-slim.
- Instalación de dependencias sin caché ni compilación de bytecode.
- Reducción de dependencias innecesarias.
- Ejecución mediante usuario non-root.
- Healthcheck integrado.
- Tamaño del contenido de la imagen: 50,3 MB.
- Espacio de almacenamiento local: 209 MB.

### Workflows modulares

Se implementaron tres workflows:

- ci.yml: lint, tests y validación de Docker.
- docker-build.yml: workflow reutilizable mediante workflow_call.
- release.yml: validación SemVer, publicación en Docker Hub y despliegue en Render.

El workflow docker-build.yml se reutiliza tanto en CI como en Release, evitando duplicación de código.

### Despliegue en producción

La publicación se inicia mediante un tag SemVer.
GitHub Actions construye la imagen, la publica en Docker Hub y activa el Deploy Hook de Render.

Versión validada: v1.2.2.

- API: https://dias-sin-incidentes.onrender.com
- Healthcheck: https://dias-sin-incidentes.onrender.com/health
- Swagger: https://dias-sin-incidentes.onrender.com/docs
- Docker Hub: https://hub.docker.com/r/lucianosicolo/dias-sin-incidentes

### Observabilidad

Grafana Alloy recolecta métricas y logs de la API ejecutada mediante Docker Compose y los envía a Grafana Cloud.

El dashboard contempla las cuatro Golden Signals:

- Tráfico: solicitudes HTTP por minuto.
- Latencia: percentiles p50 y p95.
- Errores: respuestas HTTP 4xx y 5xx.
- Saturación: consumo de memoria residente del proceso como indicador de utilización de recursos.

También se validaron los logs estructurados en JSON y la generación de errores HTTP 500 mediante el endpoint de caos en el entorno local.

## Mejoras finales - v1.2.3

### Automatización de la versión

APP_VERSION se obtiene automáticamente del tag SemVer
durante la construcción de la imagen Docker.
No requiere configuración manual en Render.

### Monitoreo de producción

Grafana Alloy recolecta métricas de la API local y de
la aplicación desplegada en Render mediante HTTPS.

Las cuatro Golden Signals del dashboard muestran
exclusivamente métricas de producción:

- Tráfico.
- Latencia p50 y p95.
- Errores HTTP 4xx y 5xx.
- Consumo de memoria como indicador de saturación.

Los logs centralizados corresponden al entorno local.
Alloy se ejecuta localmente y utiliza Prometheus y Loki
para enviar los datos a Grafana Cloud.
