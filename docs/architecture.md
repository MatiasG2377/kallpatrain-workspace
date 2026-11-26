# Arquitectura de kallpaTrain

## Visión General

`kallpaTrain` sigue una arquitectura cliente-servidor desacoplada con tres repositorios independientes:

```text
┌─────────────────────────┐       HTTPS / REST JSON       ┌─────────────────────────┐
│    App Móvil (Flutter)  │ ────────────────────────────► │    Backend (FastAPI)    │
│    repo: app/           │ ◄──────────────────────────── │    repo: backend/       │
└─────────────────────────┘                               └───────────┬─────────────┘
                                                                      │
                                                                 SQLAlchemy /
                                                                  psycopg
                                                                      │
                                                                      ▼
                                                          ┌─────────────────────────┐
                                                          │     PostgreSQL 16       │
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
   - Interfaz móvil multiplataforma (Android / iOS).
   - Consumo de la API mediante variable de entorno en tiempo de compilación (`API_BASE_URL`).

## Convenciones Iniciales

- **Salud del servicio:** el backend expone `GET /health` verificando conectividad con PostgreSQL.
- **Variables de entorno:** nunca subir archivos `.env` reales; mantener sincronizados los `.env.example`.
- **Ramas:** rama principal `main` en los tres repositorios.
