# División de Trabajo – Entrega 2

> **Contexto:** Migración de LiveMenu desde Docker Compose local hacia GCP con controles de seguridad avanzados.  
> **Stack objetivo:** Cloud Run + Cloud SQL + GCS + Secret Manager + Cloud Armor + GitHub Actions

---

## Arquitectura Objetivo

```
Internet → Cloud Armor WAF → Load Balancer HTTPS → Cloud Run (Frontend / Backend)
                                                          ↓
                                               Cloud SQL PostgreSQL HA
                                               Cloud Storage GCS (versionado)
                                               Secret Manager (rotación 40 días)

CI/CD: GitHub Actions → Trivy scan gate → Artifact Registry → Cloud Build → Cloud Run
```

---

## Resumen de Asignaciones

| Persona | Área | Peso en Nota | Archivos Clave |
|---|---|---|---|
| **Persona 1** | Despliegue en Nube + Arquitectura | 30% | `cloudbuild.yaml`, `deploy/`, `docs/architecture.md`, `docs/rpo-rto.md` |
| **Persona 2** | Cifrado + Gestión de Secretos | 30% | `backend/app/core/config.py`, `backend/app/core/secrets.py`, `docs/security.md` |
| **Persona 3** | Seguridad de Contenedores + CI/CD | 15% | `backend/Dockerfile`, `frontend/Dockerfile`, `.github/workflows/ci.yml`, `docs/security-report.md` |
| **Persona 4** | WAF + Backup + Resiliencia + IaC | 25% | `infra/terraform/`, `docs/waf-config.md`, `docs/backup-strategy.md` |

---

## Persona 1 – Despliegue en Nube + Arquitectura

**Criterios evaluados:** Despliegue en Nube (20%) + Arquitectura (10%)

### Tareas

1. **Migrar PostgreSQL a Cloud SQL** (PostgreSQL 15, HA Regional con standby automático)
2. **Desplegar backend (FastAPI) en Cloud Run** usando imagen desde Artifact Registry
3. **Desplegar frontend (React/Vite) en Cloud Run** con nginx
4. **Configurar Load Balancer HTTPS** con Google-managed SSL certificate y política TLS 1.2+
5. **Actualizar diagrama de arquitectura** con todos los servicios GCP
6. **Documentar RPO/RTO** para cumplir el 99.9% de uptime del menú público

### Archivos Creados/Modificados

| Archivo | Descripción |
|---|---|
| `cloudbuild.yaml` | Pipeline Cloud Build: build → push → deploy a Cloud Run |
| `deploy/cloud-run-backend.yaml` | Manifiesto Cloud Run del backend (con health checks, SA, Cloud SQL) |
| `deploy/cloud-run-frontend.yaml` | Manifiesto Cloud Run del frontend |
| `docs/architecture.md` | Diagrama de arquitectura actualizado con todos los servicios GCP |
| `docs/rpo-rto.md` | Análisis RPO (24h) / RTO (30min) con procedimientos de recuperación |

### Comandos de Despliegue Manual

```bash
# 1. Crear Artifact Registry
gcloud artifacts repositories create livemenu \
  --repository-format=docker --location=us-central1

# 2. Construir y subir imágenes
gcloud builds submit --config cloudbuild.yaml

# 3. Desplegar servicios
gcloud run services replace deploy/cloud-run-backend.yaml --region=us-central1
gcloud run services replace deploy/cloud-run-frontend.yaml --region=us-central1
```

> Ver `docs/architecture.md` para el diagrama completo y la descripción de componentes.  
> Ver `docs/rpo-rto.md` para procedimientos de recuperación ante desastres.

---

## Persona 2 – Cifrado + Gestión de Secretos

**Criterios evaluados:** Cifrado y Protección de Datos (15%) + Gestión de Secretos y Claves (15%)

### Tareas

1. **Cifrado at-rest:** Cloud SQL y GCS usan cifrado AES-256 (Google-managed key por defecto; CMEK disponible en Terraform)
2. **Cifrado in-transit:** Todo el tráfico va por HTTPS/TLS — incluyendo el menú público
3. **Eliminar .env de producción:** Prohibidos en Cloud Run. Toda credencial va por Secret Manager
4. **Crear módulo Secret Manager** (`backend/app/core/secrets.py`) para leer secretos en runtime
5. **Modificar config.py** para cargar `DATABASE_URL`, `SECRET_KEY` y `GCP_BUCKET_NAME` desde Secret Manager cuando `ENVIRONMENT=production`
6. **Rotación automática** de secretos cada 40 días configurada en Secret Manager
7. **IAM least privilege** para la Service Account del backend

### Archivos Creados/Modificados

| Archivo | Descripción |
|---|---|
| `backend/app/core/secrets.py` | Módulo nuevo: `get_secret(secret_id, project_id)` con caché LRU |
| `backend/app/core/config.py` | Modificado: `@model_validator` que carga secretos desde SM en producción |
| `backend/requirements.txt` | Agregado: `google-cloud-secret-manager==2.20.0` |
| `docs/security.md` | Documentación completa de cifrado, IAM, Secret Manager y rotación |

### Secretos en GCP Secret Manager

| Secret ID | Contenido | Rotación |
|---|---|---|
| `livemenu-db-url` | URL de conexión a Cloud SQL | Cada 40 días |
| `livemenu-secret-key` | Clave de firma JWT | Cada 40 días |
| `livemenu-gcs-bucket` | Nombre del bucket GCS | Manual |

### Crear los Secretos (una sola vez)

```bash
# Clave JWT (generar valor aleatorio)
python -c "import secrets; print(secrets.token_urlsafe(48))" | \
  gcloud secrets create livemenu-secret-key --data-file=-

# URL de base de datos
echo -n "postgresql+asyncpg://livemenu_user:PASSWORD@/livemenu_db?host=/cloudsql/PROJECT:us-central1:livemenu-db" | \
  gcloud secrets create livemenu-db-url --data-file=-

# Nombre del bucket
echo -n "livemenu-images-prod" | \
  gcloud secrets create livemenu-gcs-bucket --data-file=-
```

### IAM – Service Account del Backend (roles mínimos)

```bash
SA="livemenu-backend-sa@PROJECT_ID.iam.gserviceaccount.com"
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/secretmanager.secretAccessor"
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/storage.objectCreator"
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:$SA" --role="roles/cloudsql.client"
```

> Ver `docs/security.md` para la documentación completa de controles de seguridad.

---

## Persona 3 – Seguridad de Contenedores + CI/CD

**Criterios evaluados:** Análisis de Seguridad (15%)

### Tareas

1. **Hardening del Dockerfile backend:** `python:3.12-slim`, usuario no-root (`appuser`), sin herramientas de dev
2. **Dockerfile frontend multi-stage:** Stage de build con Node.js + stage de producción con `nginx:1.27-alpine`
3. **nginx.conf** con security headers (X-Frame-Options, CSP, HSTS, etc.)
4. **Pipeline GitHub Actions** (`.github/workflows/ci.yml`) que:
   - Construye las imágenes en paralelo (backend + frontend)
   - Escanea con **Trivy** (CVE scan + filesystem scan)
   - **Bloquea el deploy** si hay vulnerabilidades `HIGH` o `CRITICAL`
   - Sube el reporte SARIF a la pestaña Security de GitHub
   - Corre los tests del backend con PostgreSQL como servicio
   - Si todo pasa en `main`: push a Artifact Registry + trigger Cloud Build
5. **Informe de seguridad** documentando CVEs encontrados y plan de mitigación

### Archivos Creados/Modificados

| Archivo | Descripción |
|---|---|
| `backend/Dockerfile` | Hardening: `python:3.12-slim`, non-root user, dependencias mínimas |
| `frontend/Dockerfile` | Multi-stage: `node:20-alpine` (build) + `nginx:1.27-alpine` (prod) |
| `frontend/nginx.conf` | Config nginx con security headers y SPA routing |
| `.github/workflows/ci.yml` | Pipeline completo: scan → test → push → deploy |
| `docs/security-report.md` | Template del informe de vulnerabilidades (completar tras ejecutar pipeline) |

### Cómo Correr el Escaneo Localmente

```bash
# Instalar Trivy
brew install aquasecurity/trivy/trivy

# Construir imágenes
docker build -t livemenu-backend:local ./backend
docker build -t livemenu-frontend:local ./frontend

# Escanear
trivy image --severity CRITICAL,HIGH livemenu-backend:local
trivy image --severity CRITICAL,HIGH livemenu-frontend:local
```

### Secrets Necesarios en GitHub

Configurar en `Settings → Secrets and variables → Actions`:

| Secret | Valor |
|---|---|
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Provider de Workload Identity Federation |
| `GCP_SERVICE_ACCOUNT` | `livemenu-cicd-sa@PROJECT_ID.iam.gserviceaccount.com` |
| `GCP_PROJECT_ID` | ID del proyecto GCP |

> Completar `docs/security-report.md` con los CVEs reales encontrados por Trivy tras la primera ejecución del pipeline.

---

## Persona 4 – WAF + Backup + Resiliencia + IaC (Opcional)

**Criterios evaluados:** WAF (15%) + Estrategia de Backup (5%) + Trabajo en equipo (5%)

### Tareas

1. **Google Cloud Armor** frente al Load Balancer:
   - Reglas OWASP Top 10: SQLi, XSS, LFI/RFI, RCE, Scanner Detection (CRS v3.3)
   - Rate Limiting perimetral: 100 req/min por IP en `/api/*` (refuerza el middleware FastAPI)
   - (Opcional) Geo-filtering: solo permitir tráfico de países objetivo
2. **Backups Cloud SQL:** automáticos diarios, retención 15 días, PITR habilitado
3. **Object Versioning GCS:** habilitado en el bucket de imágenes, lifecycle de 30 días para versiones antiguas
4. **(Opcional) Terraform IaC:** `infra/terraform/` define toda la infraestructura como código
5. **Coordinar revisión de PRs** del equipo y asegurar commits balanceados

### Archivos Creados/Modificados

| Archivo | Descripción |
|---|---|
| `infra/terraform/main.tf` | VPC, Cloud SQL HA, GCS, Cloud Run, LB, Cloud Armor, Secret Manager, IAM |
| `infra/terraform/variables.tf` | Variables: project_id, region, db_password, jwt_secret_key, etc. |
| `infra/terraform/outputs.tf` | Outputs: LB IP, Cloud SQL connection name, Artifact Registry URL |
| `infra/terraform/terraform.tfvars.example` | Plantilla de variables (copiar a `terraform.tfvars`) |
| `docs/waf-config.md` | Configuración Cloud Armor: reglas, comandos gcloud, monitoreo |
| `docs/backup-strategy.md` | Estrategia de backup, restore, versioning GCS, alertas |

### Activar Cloud Armor sin Terraform

```bash
# Crear política WAF
gcloud compute security-policies create livemenu-waf-policy \
  --description="LiveMenu WAF – OWASP Top 10 + Rate Limiting" --type=CLOUD_ARMOR

# Agregar reglas OWASP
gcloud compute security-policies rules create 1000 \
  --security-policy=livemenu-waf-policy \
  --expression="evaluatePreconfiguredExpr('sqli-v33-stable')" \
  --action=deny-403 --description="OWASP: SQLi"

gcloud compute security-policies rules create 1001 \
  --security-policy=livemenu-waf-policy \
  --expression="evaluatePreconfiguredExpr('xss-v33-stable')" \
  --action=deny-403 --description="OWASP: XSS"

# Asociar al backend del Load Balancer
gcloud compute backend-services update livemenu-backend-svc \
  --security-policy=livemenu-waf-policy --global
```

### Activar Backup y Versionado sin Terraform

```bash
# Backups Cloud SQL (si no se usa Terraform)
gcloud sql instances patch livemenu-db \
  --backup-start-time=03:00 \
  --enable-bin-log \
  --retained-backups-count=15

# Versionado GCS
gsutil versioning set on gs://livemenu-images-prod
```

> Ver `docs/waf-config.md` para configuración completa y comandos de verificación.  
> Ver `docs/backup-strategy.md` para procedimientos de restore y checklist semanal.

---

## Entregables Finales

- [ ] Diagrama de arquitectura actualizado (`docs/architecture.md`) — **Persona 1 lidera**
- [ ] Documentación de controles de seguridad (`docs/security.md`) — **Persona 2 lidera**
- [ ] Informe de seguridad con CVEs (`docs/security-report.md`) — **Persona 3 lidera**
- [ ] Documentación WAF y backup (`docs/waf-config.md`, `docs/backup-strategy.md`) — **Persona 4 lidera**
- [ ] Video demo 8 min mostrando controles en GCP — **todos participan**
- [ ] Repositorio con commits balanceados y PRs con reviews
