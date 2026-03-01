# Arquitectura - LiveMenu

## Stack Tecnológico

- **Backend:** Python 3.11+, FastAPI
- **Base de Datos:** PostgreSQL
- **Frontend:** (Definir framework - React/Vue/etc)
- **Containerización:** Docker, Docker Compose
- **Procesamiento de Imágenes:** Pillow, asyncio, ProcessPoolExecutor
- **Generación QR:** qrcode, qrcode[pil]

## Arquitectura del Sistema

### Capas

1. **API Layer** - Endpoints REST (FastAPI)
2. **Service Layer** - Lógica de negocio
3. **Repository Layer** - Acceso a datos
4. **Model Layer** - Modelos de base de datos
5. **Worker Pool** - Procesamiento asíncrono de imágenes

### Componentes Principales

- **Autenticación:** JWT-based authentication
- **Worker Pool:** Procesamiento concurrente de imágenes con asyncio
- **Object Storage:** Almacenamiento de imágenes
- **QR Generation:** Generación dinámica de códigos QR

## Autenticación

Todas las rutas bajo `/api/v1/admin/*` requieren header:
```
Authorization: Bearer <jwt_token>
```

## Worker Pool

- Número de workers configurable vía variable de entorno
- Cola en memoria (asyncio.Queue)
- Orquestación con asyncio para I/O-bound
- ProcessPoolExecutor para CPU-bound (procesamiento de imágenes)
- Graceful shutdown con SIGTERM/SIGINT

## Diagrama de Aruitectura
<img width="1033" height="1088" alt="Diagrama de Arquitectura - LiveMenu drawio" src="https://github.com/user-attachments/assets/c85724ba-0d0b-4e1c-b917-6358f2362538" />
