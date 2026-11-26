# Implementation Plan: User Accounts & Authentication

**Branch**: `001-user-auth` | **Date**: 2026-11-26 | **Spec**: [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/spec.md)

**Input**: Feature specification from `/specs/001-user-auth/spec.md`

## Summary

Implementar el módulo inicial de cuentas de usuario y autenticación JWT para `kallpaTrain` en el backend FastAPI siguiendo arquitectura por capas (`routers/` → `services/` → `models/` + `schemas/`) y flujo **Code First**. Incluye registro público, inicio de sesión con emisión de JWT firmado, consulta/actualización del usuario autenticado y gestión administrativa básica (`user`/`admin` + `is_active`), usando `UUID` como clave primaria y dejando `hashed_password` nullable para futura integración OAuth (Google/Apple).

## Technical Context

**Language/Version**: Python 3.12+ (`.venv` actual en `3.12.9`)
**Primary Dependencies**: FastAPI, SQLAlchemy 2.x, Pydantic v2 (`pydantic-settings`, `email-validator`), `PyJWT`, `pwdlib[argon2]`, `psycopg[binary]`, Alembic
**Storage**: PostgreSQL 16 (instancia local del desarrollador; migraciones Code First con Alembic en paso posterior al `.env`)
**Testing**: `pytest` + `httpx` (`fastapi.testclient.TestClient`)
**Target Platform**: Linux/Windows server (API REST JSON consumida por Flutter móvil)
**Project Type**: Backend REST API dentro de workspace multi-repositorio (`kallpatrain-api` en `backend/`)
**Performance Goals**: Respuesta estándar de API REST (<200 ms excluyendo hashing Argon2 calibrado de seguridad)
**Constraints**: Sin tablas de RBAC granular ni `RefreshToken` en v1; `hashed_password` nullable; secretos únicamente vía `.env` (`pydantic-settings`)
**Scale/Scope**: 1 entidad principal (`User`), 6 endpoints (`/auth/*` y `/users/*`), suite de pruebas automatizadas de auth y permisos por rol

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **I. Arquitectura Desacoplada Multi-Repositorio**: CUMPLE — todo el código reside en `backend/`, los specs en raíz `specs/001-user-auth/`, sin acoplamiento directo de `app/` a PostgreSQL.
- **II. Capas Limpias y Code First en Backend**: CUMPLE — se separan `models/user.py`, `schemas/user.py` & `schemas/auth.py`, `services/user_service.py` & `services/auth_service.py`, `routers/auth.py` & `routers/users.py`, registrando `User` en `app/db/base.py`.
- **III. Identificadores UUID y Seguridad por Defecto**: CUMPLE — `User.id` usa `uuid.UUID`, `hashed_password` es nullable, JWT propio emitido por backend, autorización por ownership (`me`) + `UserRole` (`user` / `admin`).
- **IV. Simplicidad y Evolución Incremental (YAGNI)**: CUMPLE — sin `UserProfile`, `UserIdentity` ni `RefreshToken` en esta iteración.
- **V. Calidad Verificable y Gestión Segura de Secretos**: CUMPLE — pruebas con `pytest`, `secret_key` configurado por variables de entorno (`.env.example` actualizado, sin secretos reales en Git).

*Post-Design Re-check*: Sin violaciones tras Phase 1 (`data-model.md`, `contracts/users-auth-api.md`, `quickstart.md`).

## Project Structure

### Documentation (this feature)

```text
specs/001-user-auth/
├── plan.md              # Este documento
├── research.md          # Decisiones técnicas (Phase 0)
├── data-model.md        # Modelo de datos User y reglas (Phase 1)
├── quickstart.md        # Guía de validación end-to-end (Phase 1)
├── contracts/
│   └── users-auth-api.md  # Contrato REST de endpoints (Phase 1)
└── tasks.md             # Desglose de tareas (/speckit-tasks)
```

### Source Code (repository root)

```text
backend/
├── app/
│   ├── core/
│   │   ├── config.py           # Añadir secret_key, jwt_algorithm, access_token_expire_minutes
│   │   └── security.py         # Hashing Argon2 (pwdlib) + creación/decodificación JWT (PyJWT)
│   ├── db/
│   │   ├── session.py          # Engine, SessionLocal, Base, get_db (existente)
│   │   └── base.py             # Registrar User para Alembic
│   ├── models/
│   │   ├── __init__.py         # Exportar User, UserRole
│   │   └── user.py             # Modelo ORM User con UUID
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py             # LoginRequest, TokenResponse
│   │   └── user.py             # UserCreate, UserUpdate, UserPublic, UserStatusUpdate
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py     # Registro, autenticación y emisión de token
│   │   └── user_service.py     # Lectura, actualización propia, listado y cambio de estado
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py             # POST /auth/register, POST /auth/login
│   │   └── users.py            # GET /users/me, PATCH /users/me, GET /users, PATCH /users/{id}/status
│   ├── dependencies.py         # SessionDep, CurrentUser, AdminUser
│   └── main.py                 # Incluir routers auth y users
├── tests/
│   ├── conftest.py             # Fixtures de BD de prueba y cliente HTTP
│   ├── test_health.py          # Existente
│   ├── test_auth.py            # Pruebas de registro y login
│   └── test_users.py           # Pruebas de /users/me y administración
├── .env.example                # Añadir JWT_SECRET_KEY y parámetros JWT
└── requirements.txt            # Añadir PyJWT, pwdlib[argon2], email-validator
```

**Structure Decision**: Se adopta la estructura por capas en `backend/app/` definida en [backend/README.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/backend/README.md), separando routers (controladores HTTP), services (lógica de negocio), models (SQLAlchemy 2) y schemas (Pydantic v2).

## Complexity Tracking

*Sin violaciones a la constitución; no se requieren justificaciones.*
