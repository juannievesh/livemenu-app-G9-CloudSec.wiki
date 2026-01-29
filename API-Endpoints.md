# API Endpoints - LiveMenu

## Autenticación

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/auth/register` | Registro de nuevo usuario |
| POST | `/api/v1/auth/login` | Inicio de sesión |
| POST | `/api/v1/auth/refresh` | Refrescar token (opcional) |
| POST | `/api/v1/auth/logout` | Cerrar sesión (opcional) |

## Restaurantes

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/admin/restaurant` | Obtener restaurante del usuario |
| POST | `/api/v1/admin/restaurant` | Crear restaurante |
| PUT | `/api/v1/admin/restaurant` | Actualizar restaurante |
| DELETE | `/api/v1/admin/restaurant` | Eliminar restaurante |

## Categorías

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/admin/categories` | Listar categorías |
| POST | `/api/v1/admin/categories` | Crear categoría |
| PUT | `/api/v1/admin/categories/:id` | Actualizar categoría |
| DELETE | `/api/v1/admin/categories/:id` | Eliminar categoría |
| PATCH | `/api/v1/admin/categories/reorder` | Reordenar categorías |

## Platos

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/admin/dishes` | Listar platos (con filtros) |
| GET | `/api/v1/admin/dishes/:id` | Obtener plato |
| POST | `/api/v1/admin/dishes` | Crear plato |
| PUT | `/api/v1/admin/dishes/:id` | Actualizar plato |
| DELETE | `/api/v1/admin/dishes/:id` | Eliminar plato (soft) |
| PATCH | `/api/v1/admin/dishes/:id/availability` | Toggle disponibilidad |

## Imágenes

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/v1/admin/upload` | Subir imagen |
| DELETE | `/api/v1/admin/upload/:filename` | Eliminar imagen |

## Menú Público

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/menu/:slug` | Obtener menú completo (JSON) |
| GET | `/m/:slug` | Página del menú (HTML/SSR) |

## QR

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/admin/qr` | Obtener QR (PNG) |
| GET | `/api/v1/admin/qr?format=svg` | Obtener QR (SVG) |
| GET | `/api/v1/admin/qr?size=xl` | Obtener QR tamaño específico |

## Analytics (Opcional)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/v1/admin/analytics` | Dashboard de métricas |
| GET | `/api/v1/admin/analytics/export` | Exportar CSV |

