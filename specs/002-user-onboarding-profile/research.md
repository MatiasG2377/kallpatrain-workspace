# Research & Technical Decisions: User Onboarding & Hybrid Athlete Profile

**Feature**: `002-user-onboarding-profile` | **Date**: 2026-11-26

## 1. Catálogos internos (`Equipment`, `InjuryTag`) con PK `int` + `slug` único

- **Decision**: Usar `int` autoincremental como PK y `slug: str` único (`index=True`) en `Equipment` e `InjuryTag`, mientras que todas las tablas de usuario (`UserProfile`, `AthleteMetric`, `UserEquipment`, `UserLimitation`) usan `uuid.UUID`.
- **Rationale**: Alineado con la Constitución Principio III. Los `slug` estables permiten seed idempotente tanto en migración/startup como en tests sin acoplarse a IDs numéricos fijos.

## 2. Valores de `Enum` en SQLAlchemy vs PostgreSQL

- **Decision**: Configurar los `Enum(..., name="...")` nuevos (y mantener compatibilidad limpia con `user_role`) usando `str, enum.Enum`. Para consistencia en migraciones y API, las columnas Enum en PostgreSQL se crean con nombre explícito (`biological_sex`, `training_goal`, `race_distance`, `experience_level`, `training_location`, `unit_system`, `metric_type`, `metric_source`, `equipment_category`, `limitation_severity`).
- **Rationale**: Evita colisiones de tipos en PostgreSQL y mantiene migraciones limpias con Alembic.

## 3. Seed idempotente de catálogos

- **Decision**: Definir un catálogo base en `app/db/seed.py` (`ensure_default_catalogs(db: Session)`) invocable tanto desde una migración Alembic / `lifespan` de FastAPI como desde `conftest.py` en pruebas.
- **Rationale**: Garantiza que `GET /catalogs/equipment` y `GET /catalogs/injuries` devuelvan datos reales inmediatamente en desarrollo local y en tests sin pasos manuales de SQL.

## 4. Reemplazo declarativo de equipamiento (`PUT /users/me/equipment`)

- **Decision**: `PUT /users/me/equipment` recibe `{ "equipment_ids": [1, 3, 5] }`, deduplica, valida que todos existan y estén activos, y sincroniza la tabla `user_equipment` dentro de una transacción.
- **Rationale**: En pantallas de checklist de onboarding móvil, el usuario marca/desmarca opciones y pulsa "Siguiente"; enviar la lista completa actual es más simple e idempotente que múltiples `POST`/`DELETE` individuales.

## 5. Endpoint consolidado `GET /users/me/onboarding`

- **Decision**: Exponer un endpoint agregado que devuelva `{ profile, equipment, limitations, metrics }` en una sola llamada además de los endpoints individuales por recurso.
- **Rationale**: Permite a Flutter decidir al abrir la app si envía al usuario al Home o lo retoma en `onboarding_step` cargando todo su estado previo en 1 petición.
