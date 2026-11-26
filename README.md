# kallpaTrain

Workspace principal del proyecto **kallpaTrain**, organizado con un repositorio raíz para documentación e infraestructura compartida y dos repositorios independientes para el backend y la aplicación móvil.

## Estructura del Workspace

```text
kallpaTrain/                  # Repo raíz: documentación, Docker Compose y workspace
├── kallpaTrain.code-workspace
├── docker-compose.yml        # PostgreSQL local para desarrollo
├── docs/
│   ├── architecture.md       # Arquitectura general del sistema
│   └── deployment.md         # Guía detallada de despliegue
├── backend/                  # Repo independiente: API en FastAPI + PostgreSQL
└── app/                      # Repo independiente: App móvil en Flutter
```

> **Nota sobre los repositorios:** `backend/` y `app/` están excluidos en el `.gitignore` del repositorio raíz para que cada carpeta funcione como un repositorio Git totalmente independiente (`origin` distinto para cada uno).

## Stack Tecnológico

- **App móvil:** Flutter (Dart)
- **Backend / API:** FastAPI (Python 3.12+) + SQLAlchemy + Alembic
- **Base de datos:** PostgreSQL 16

## Requisitos Previos

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (para PostgreSQL local)
- [Python 3.12+](https://www.python.org/) (y opcionalmente `uv`)
- [Flutter SDK](https://docs.flutter.dev/get-started/install)

## Arranque Rápido en Local

### 1. Abrir el Workspace

Abre el archivo `kallpaTrain.code-workspace` en tu editor para trabajar con los 3 repositorios en paralelo.

### 2. Levantar PostgreSQL

En la raíz del workspace:

```bash
cp .env.example .env
docker compose up -d
```

Verifica que PostgreSQL esté saludable:

```bash
docker compose ps
```

### 3. Iniciar el Backend (FastAPI)

Sigue la guía detallada en [`backend/README.md`](backend/README.md):

```bash
cd backend
cp .env.example .env
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

La API quedará disponible en `http://localhost:8000` (documentación OpenAPI en `http://localhost:8000/docs`).

### 4. Ejecutar la App (Flutter)

Sigue la guía detallada en [`app/README.md`](app/README.md):

```bash
cd app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
```

## Conectar Repositorios Remotos

Cada carpeta tiene su propio historial Git inicializado en la rama `main`:

```bash
# Repo raíz (documentación e infraestructura)
git remote add origin <URL_REPO_RAIZ>
git push -u origin main

# Repo backend
cd backend
git remote add origin <URL_REPO_BACKEND>
git push -u origin main

# Repo app
cd ../app
git remote add origin <URL_REPO_APP>
git push -u origin main
```

## Documentación y Despliegue

- [Arquitectura del proyecto](docs/architecture.md)
- [Guía de despliegue (PostgreSQL, FastAPI y Flutter)](docs/deployment.md)
- [Documentación del Backend](backend/README.md)
- [Documentación de la App Flutter](app/README.md)
