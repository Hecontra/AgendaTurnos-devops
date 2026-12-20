# AgendaTurnos - DevOps

## Descripción

AgendaTurnos es un portal web estático de información y solicitud
de horas médicas desarrollado para una red de centros de atención
ambulatoria.

El proyecto implementa un flujo de integración continua y
despliegue controlado mediante GitHub Actions, Docker y Docker
Compose, utilizando Nginx como servidor web.

La aplicación corresponde a un entorno de desarrollo simulado.

## Funcionalidades

- Visualización de especialidades médicas.
- Consulta de horarios disponibles simulados.
- Formulario demostrativo de solicitud de horas.
- Visualización del estado simulado del servicio.
- Ruta de verificación de disponibilidad.
- Automatización mediante pipeline CI/CD.

El formulario no almacena información ni genera reservas reales.

## Tecnologías utilizadas

- HTML5
- CSS3
- Nginx
- Docker
- Docker Compose
- Git
- GitHub Actions

## Requisitos previos

- Git instalado.
- Docker Desktop instalado y en ejecución.
- Docker Compose disponible.
- Puerto 8080 disponible.
- Navegador web.
- Conexión a Internet para descargar la imagen base.

## Estructura del proyecto

- src/index.html
- src/styles.css
- src/verificacion.html
- .github/workflows/ci-cd.yml
- Dockerfile
- compose.yaml
- .gitignore
- README.md

## Ejecución local

### 1. Obtener el proyecto

Clonar el repositorio mediante Git o descargar el proyecto
desde GitHub y acceder al directorio raíz.

### 2. Validar la configuración

```bash
docker compose config
```

### 3. Construir la imagen Docker

```bash
docker build -t agendaturnos:local .
```

### 4. Iniciar el servicio

```bash
docker compose up -d
```

### 5. Comprobar el estado del contenedor

```bash
docker compose ps
```

## Acceso a la aplicación

Página principal:

http://localhost:8080/

Verificación del servicio:

http://localhost:8080/verificacion.html

## Verificación mediante solicitudes HTTP

Desde PowerShell:

```powershell
curl.exe -I http://localhost:8080/
```

```powershell
curl.exe -I http://localhost:8080/verificacion.html
```

Ambas solicitudes deben devolver HTTP 200 OK.

La página de verificación debe contener el mensaje
"Servicio operativo".

## Monitoreo del servicio

Consultar los registros del contenedor:

```bash
docker logs agendaturnos-web
```

Consultar el consumo de recursos:

```bash
docker stats --no-stream agendaturnos-web
```

## Pipeline CI/CD

El workflow se encuentra ubicado en:

.github/workflows/ci-cd.yml

El pipeline se activa mediante eventos push y pull_request.

### Build

Valida la configuración de Docker Compose, construye la imagen
Docker y la almacena como artefacto.

### Test

Ejecuta un contenedor temporal y comprueba la disponibilidad,
el contenido y la integridad de los recursos web respecto
de los archivos del repositorio.

### Deploy

Realiza un despliegue controlado mediante Docker Compose.

Se ejecuta exclusivamente ante un push a la rama main,
siempre que las pruebas anteriores hayan finalizado
correctamente.

El entorno de despliegue es temporal y se elimina al finalizar
la ejecución.

## Detención del servicio

```bash
docker compose down
```

## Actualización del servicio

Cuando se realicen cambios en los archivos del portal,
reconstruir la imagen y actualizar el contenedor.

```bash
docker build -t agendaturnos:local .
docker compose up -d --no-build --force-recreate
```

## Consideraciones

- El proyecto utiliza información simulada.
- No requiere una base de datos.
- No requiere una API externa.
- No almacena información personal.
- No requiere infraestructura externa de producción.
- El servicio se encuentra configurado para acceso local.