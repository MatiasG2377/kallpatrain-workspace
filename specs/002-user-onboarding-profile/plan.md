# Implementation Plan: User Onboarding & Hybrid Athlete Profile

**Branch**: `002-user-onboarding-profile` | **Date**: 2026-11-26 | **Spec**: [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/002-user-onboarding-profile/spec.md)

**Input**: Feature specification from `/specs/002-user-onboarding-profile/spec.md`

## Summary

Implementar los modelos de datos y endpoints REST completos para el perfil híbrido de usuario (`UserProfile`), métricas base de rendimiento (`AthleteMetric`), catálogos de equipamiento (`Equipment` / `UserEquipment`) y limitaciones/lesiones (`InjuryTag` / `UserLimitation`), más una vista consolidada de onboarding (`GET /users/me/onboarding`) para que la app Flutter guarde el progreso paso a paso.

## Technical Context

**Language/Version**: Python 3.12+ (`.venv` `3.12.9`)
**Primary Dependencies**: FastAPI, SQLAlchemy 2.x, Pydantic v2, Alembic, psycopg[binary]
**Storage**: PostgreSQL 17.6 local (`kallpaTrain`) con migración Alembic + seed idempotente de catálogos (`Equipment`, `InjuryTag`)
**Testing**: `pytest` + `httpx` (`TestClient`) con fixtures en PostgreSQL/SQLite de pruebas
**Target Platform**: API REST JSON consumida por Flutter móvil
**Project Type**: Backend REST API (`backend/`)
**Performance Goals**: Respuestas `<150 ms` con `selectinload`/consultas indexadas por `user_id`
**Constraints**: `UUID` en tablas de usuario; `int` + `slug` único en catálogos; validación estricta de ownership (`resource.user_id == current_user.id`)
**Scale/Scope**: 6 nuevas entidades ORM, 10 nuevos endpoints (`/catalogs/*`, `/users/me/profile`, `/users/me/onboarding`, `/users/me/equipment`, `/users/me/limitations*`, `/users/me/metrics*`)

## Constitution Check

- **I. Arquitectura Desacoplada Multi-Repositorio**: CUMPLE — backend REST puro en `backend/`, specs en `specs/002-user-onboarding-profile/`.
- **II. Capas Limpias y Code First en Backend**: CUMPLE — modelos en `app/models/`, schemas en `app/schemas/`, servicios en `app/services/`, routers en `app/routers/`, registrados en `app/db/base.py` con migración Alembic.
- **III. Identificadores UUID y Seguridad por Defecto**: CUMPLE — `UserProfile`, `AthleteMetric`, `UserEquipment` y `UserLimitation` usan `uuid.UUID`; catálogos internos `Equipment` e `InjuryTag` usan `int` + `slug`. Ownership validado con `CurrentUser`.
- **IV. Simplicidad y Evolución Incremental (YAGNI)**: CUMPLE — solo entidades del bloque usuario/onboarding.
- **V. Calidad Verificable y Gestión Segura de Secretos**: CUMPLE — suite `pytest` cubriendo onboarding, catálogos, ownership y validaciones.

## Project Structure

### Documentation (this feature)

```text
specs/002-user-onboarding-profile/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── onboarding-profile-api.md
└── tasks.md
```

### Source Code (repository root)

```text
backend/
├── alembic/versions/
│   └── ..._add_user_onboarding_profile_models.py
├── app/
│   ├── db/
│   │   ├── base.py              # Registrar todos los modelos nuevos
│   │   └── seed.py              # Seed idempotente de Equipment e InjuryTag
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py              # Añadir relaciones 1:1 y 1:N desde User
│   │   ├── user_profile.py      # UserProfile + enums híbridos
│   │   ├── athlete_metric.py    # AthleteMetric + MetricType, MetricSource
│   │   ├── equipment.py         # Equipment + UserEquipment
│   │   └── limitation.py        # InjuryTag + UserLimitation
│   ├── schemas/
│   │   ├── catalog.py           # EquipmentPublic, InjuryTagPublic
│   │   ├── profile.py           # UserProfilePublic, UserProfileUpdate, OnboardingSummary
│   │   ├── metric.py            # AthleteMetricCreate, AthleteMetricPublic
│   │   └── limitation.py        # UserLimitationCreate, UserLimitationUpdate, UserLimitationPublic, EquipmentSelectionUpdate
│   ├── services/
│   │   ├── catalog_service.py
│   │   ├── profile_service.py
│   │   ├── metric_service.py
│   │   └── limitation_service.py
│   ├── routers/
│   │   ├── catalogs.py          # GET /catalogs/equipment, GET /catalogs/injuries
│   │   └── onboarding.py        # /users/me/profile, /users/me/onboarding, /users/me/equipment, /users/me/limitations*, /users/me/metrics*
│   └── main.py                  # Montar routers y ejecutar seed en lifespan/startup
└── tests/
    ├── conftest.py
    ├── test_health.py
    ├── test_auth.py
    ├── test_users.py
    └── test_onboarding.py
```

**Structure Decision**: Se mantienen routers finos separados por dominio (`catalogs.py` y `onboarding.py` bajo `/users/me/...`) y servicios independientes en `backend/app/services/`.
