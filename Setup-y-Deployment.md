# Setup y Deployment - LiveMenu

## Setup Local

### Prerrequisitos

- Docker y Docker Compose instalados
- Git

### Pasos

1. Clonar el repositorio
2. Copiar `.env.example` a `.env` y configurar variables
3. Ejecutar `docker-compose up -d`
4. Aplicar migraciones de base de datos
5. Acceder a la aplicación

## Docker

### Servicios

- **Backend:** FastAPI application
- **Database:** PostgreSQL
- **Frontend:** (Por definir)

### Variables de Entorno

Ver `.env.example` para todas las variables necesarias.
