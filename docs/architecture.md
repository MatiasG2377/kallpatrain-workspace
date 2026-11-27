# Arquitectura de kallpaTrain

## Visión General

`kallpaTrain` sigue una arquitectura cliente-servidor desacoplada con repositorios/módulos independientes:

```text
┌─────────────────────────┐       HTTPS / REST JSON       ┌─────────────────────────┐
│    App Móvil (Flutter)  │ ────────────────────────────► │    Backend (FastAPI)    │
│    repo: app/           │ ◄──────────────────────────── │    repo: backend/       │
└─────────────────────────┘                               └───────────▲─────────────┘
                                                                      │
┌─────────────────────────┐       HTTPS / REST JSON                   │ SQLAlchemy /
│  Backoffice (React TS)  │ ──────────────────────────────────────────┘   psycopg
│  repo: backoffice/      │                                           │
└─────────────────────────┘                                           ▼
                                                          ┌─────────────────────────┐
                                                          │     PostgreSQL 17       │
                                                          └─────────────────────────┘
```

## Responsabilidades por Repositorio

1. **`kallpaTrain` (raíz):**
   - Documentación transversal (`docs/`).
   - Archivo `.code-workspace` para el entorno multi-repo.
   - Orquestación local (`docker-compose.yml` para PostgreSQL).

2. **`backend/` (FastAPI):**
   - Exposición de endpoints REST y documentación OpenAPI automática.
   - Validación de esquemas con Pydantic y configuración mediante `pydantic-settings`.
   - Acceso a PostgreSQL con SQLAlchemy 2.x y migraciones con Alembic.

3. **`app/` (Flutter):**
   - Arquitectura oficial Flutter (MVVM + capa de datos + `go_router` + `provider`):
     - `lib/config/`: configuración de compilación (`api_config.dart`) e inyección con `MultiProvider` (`dependencies.dart`).
     - `lib/data/`: servicios HTTP/almacenamiento (`services/`) y repositorios fuente de verdad (`repositories/`).
     - `lib/domain/`: modelos de dominio compartidos (`models/`).
     - `lib/routing/`: rutas tipadas y guardas declarativas con `GoRouter` (`routes.dart`, `router.dart`).
     - `lib/ui/`: `core/` (tema Magma & Fuego y widgets base) + vistas y `ViewModel`s organizados por feature (`auth/`, `onboarding/`, `home/`).
     - `lib/utils/`: utilidades base `Result<T>` (`Ok`/`Error`) y `Command0`/`Command1`.
   - Consumo de la API mediante variable de entorno en tiempo de compilación (`API_BASE_URL`).

4. **`backoffice/` (React + TypeScript + Vite):**
   - Panel administrativo protegido por rol `admin` con tema Magma & Fuego:
     - `src/types/`: contratos TypeScript (`ITypes`) alineados a los esquemas FastAPI.
     - `src/services/`: clientes HTTP tipados por dominio (`auth`, `overview`, `exercises`, `races`, `aiAgents`, `users`, `catalogs`).
     - `src/hooks/`: contexto de autenticación (`AuthProvider`) y hooks `@tanstack/react-query`.
     - `src/components/`: layout `AppShell`, modales y badges reutilizables.
     - `src/views/`: vistas administrativas (`DashboardView`, `ExercisesView`, `RacesView`, `AiAgentsView`, `UsersView`, `CatalogsView`).

## Convenciones Iniciales

- **Salud del servicio:** el backend expone `GET /health` verificando conectividad con PostgreSQL.
- **Variables de entorno:** nunca subir archivos `.env` reales; mantener sincronizados los `.env.example`.
- **Ramas:** rama principal `main` en los tres repositorios.
