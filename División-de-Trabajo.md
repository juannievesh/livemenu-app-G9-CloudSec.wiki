# División de Trabajo - LiveMenu

## Orden de Inicio (CRÍTICO)

### Día 1 - Persona 4 (PRIORIDAD MÁXIMA)
- Setup de proyecto, Docker, base de datos PostgreSQL
- Estructura base de FastAPI
- Sin esto, el resto del equipo está bloqueado

### Día 2-3
- **Persona 1:** Autenticación (depende de Persona 4)
- **Persona 2:** Modelos de categorías/platos (puede empezar en paralelo)
- **Persona 3:** Investigación de librerías QR y worker pool (independiente)

### Día 4+
- **Persona 2 y 4:** Necesitan autenticación funcionando (Persona 1)
- **Persona 3:** Puede continuar con worker pool independientemente

---

## Asignación de Roles

### Persona 1: Autenticación y Restaurantes

**Endpoints:**
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh` (opcional)
- `POST /api/v1/auth/logout` (opcional)
- `GET /api/v1/admin/restaurant`
- `POST /api/v1/admin/restaurant`
- `PUT /api/v1/admin/restaurant`
- `DELETE /api/v1/admin/restaurant`

**Responsabilidades:**
- Sistema de autenticación JWT
- Middleware de autenticación
- CRUD de restaurantes
- Modelos: Usuario, Restaurante
- Tests unitarios

**Tiempo estimado:** 25-30 horas

---

### Persona 2: Categorías y Platos

**Endpoints:**
- `GET /api/v1/admin/categories`
- `POST /api/v1/admin/categories`
- `PUT /api/v1/admin/categories/:id`
- `DELETE /api/v1/admin/categories/:id`
- `PATCH /api/v1/admin/categories/reorder`
- `GET /api/v1/admin/dishes`
- `GET /api/v1/admin/dishes/:id`
- `POST /api/v1/admin/dishes`
- `PUT /api/v1/admin/dishes/:id`
- `DELETE /api/v1/admin/dishes/:id`
- `PATCH /api/v1/admin/dishes/:id/availability`

**Responsabilidades:**
- CRUD de categorías y platos
- Reordenamiento de categorías
- Validaciones de negocio
- Modelos: Categoría, Plato
- Tests unitarios

**Tiempo estimado:** 30-35 horas

**Dependencias:** Autenticación funcionando (Persona 1)

---

### Persona 3: Menú Público, QR y Worker Pool (@Juanchix)

**Endpoints:**
- `GET /api/v1/menu/:slug`
- `GET /m/:slug` (SSR)
- `GET /api/v1/admin/qr`
- `POST /api/v1/admin/upload`
- `DELETE /api/v1/admin/upload/:filename`

**Responsabilidades:**
- Worker pool para procesamiento de imágenes (asyncio + ProcessPoolExecutor)
- Generación de códigos QR (múltiples formatos)
- Endpoint de menú público
- Página SSR del menú
- Integración con object storage
- Tests del worker pool

**Tiempo estimado:** 30-35 horas

**Dependencias:** Modelos de categorías/platos (Persona 2), Autenticación para endpoints admin (Persona 1)

---

### Persona 4: Frontend y DevOps

**Componentes Frontend:**
- Login/Registro
- Dashboard principal
- Gestión de restaurante (CRUD)
- Gestión de categorías (CRUD + reordenamiento)
- Gestión de platos (CRUD + disponibilidad)
- Visualización de QR
- Upload de imágenes
- Analytics dashboard (opcional)

**Responsabilidades:**
- Desarrollo completo del frontend (dashboard admin)
- Docker y docker-compose.yml
- Setup inicial del proyecto (estructura de carpetas) - **PRIMERA TAREA**
- Configuración de PostgreSQL - **PRIMERA TAREA**
- Variables de entorno y .env.example
- README.md con instrucciones
- CI/CD básico (opcional)

**Tiempo estimado:** 30-35 horas

**Dependencias:** Todos los endpoints del backend para integración

---

## Estructura del Proyecto

```
livemenu-app/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── auth/          # Persona 1
│   │   │   │   ├── admin/
│   │   │   │   │   ├── restaurant/ # Persona 1
│   │   │   │   │   ├── categories/ # Persona 2
│   │   │   │   │   ├── dishes/     # Persona 2
│   │   │   │   │   ├── upload/     # Persona 3
│   │   │   │   │   └── qr/         # Persona 3
│   │   │   │   └── menu/           # Persona 3
│   │   │   ├── models/             # Distribuido
│   │   │   ├── services/           # Distribuido
│   │   │   ├── repositories/       # Distribuido
│   │   │   └── workers/            # Persona 3
│   │   └── main.py
│   ├── tests/                      # Cada persona sus tests
│   └── migrations/                 # Cada persona sus migraciones
├── frontend/                       # Persona 4
├── docker-compose.yml              # Persona 4
└── README.md                       # Persona 4
```

---

## Git Workflow

**Ramas por feature:**
- `feature/auth-system` (Persona 1)
- `feature/categories-dishes` (Persona 2)
- `feature/public-menu-qr` (Persona 3)
- `feature/frontend-dashboard` (Persona 4)

**Commits descriptivos:**
- Formato: `[tipo] [módulo] Descripción breve`
- Ejemplos: `[feat] auth: Add JWT token generation`, `[fix] dishes: Correct availability toggle`

**Pull Requests:**
- PRs pequeños y frecuentes
- Mínimo 1 review antes de merge

---

## Criterios de Completitud

### Para cada endpoint:
- [ ] Implementado según especificación
- [ ] Tests unitarios escritos
- [ ] Validaciones implementadas
- [ ] Manejo de errores adecuado
- [ ] Documentado en OpenAPI/Swagger

### Para cada módulo:
- [ ] Código revisado por al menos otra persona
- [ ] Sin errores de linter
- [ ] Integrado con el resto del sistema

