---

description: "Task list for User Onboarding & Hybrid Athlete Profile"
---

# Tasks: User Onboarding & Hybrid Athlete Profile

**Input**: Design documents from `/specs/002-user-onboarding-profile/`
**Prerequisites**: `plan.md`, `spec.md`, `data-model.md`, `contracts/onboarding-profile-api.md`

## Phase 1: Setup & Data Models

- [ ] T001 [P] Create `UserProfile` model and hybrid enums in `backend/app/models/user_profile.py`
- [ ] T002 [P] Create `AthleteMetric` model and metric enums in `backend/app/models/athlete_metric.py`
- [ ] T003 [P] Create `Equipment` and `UserEquipment` models in `backend/app/models/equipment.py`
- [ ] T004 [P] Create `InjuryTag` and `UserLimitation` models in `backend/app/models/limitation.py`
- [ ] T005 Update `User` relationships in `backend/app/models/user.py`, export models in `backend/app/models/__init__.py`, and register all in `backend/app/db/base.py`
- [ ] T006 Implement idempotent catalog seeder in `backend/app/db/seed.py` and hook into `backend/app/main.py` lifespan
- [ ] T007 Generate and apply Alembic migration for new user onboarding/profile tables in `backend/alembic/versions/`

## Phase 2: User Story 1 - Hybrid Profile & Progressive Onboarding (Priority: P1)

- [ ] T008 [P] [US1] Create profile and onboarding summary schemas in `backend/app/schemas/profile.py`
- [ ] T009 [US1] Implement `get_or_create_profile`, `update_profile`, and `get_onboarding_summary` in `backend/app/services/profile_service.py`
- [ ] T010 [US1] Implement `GET /users/me/profile`, `PATCH /users/me/profile`, and `GET /users/me/onboarding` in `backend/app/routers/onboarding.py`

## Phase 3: User Story 2 - Equipment & Limitations (Priority: P1)

- [ ] T011 [P] [US2] Create catalog schemas in `backend/app/schemas/catalog.py` and limitation/equipment schemas in `backend/app/schemas/limitation.py`
- [ ] T012 [P] [US2] Implement catalog queries in `backend/app/services/catalog_service.py`
- [ ] T013 [US2] Implement equipment sync and limitation CRUD in `backend/app/services/limitation_service.py`
- [ ] T014 [US2] Implement `GET /catalogs/equipment`, `GET /catalogs/injuries` in `backend/app/routers/catalogs.py` and equipment/limitation endpoints in `backend/app/routers/onboarding.py`

## Phase 4: User Story 3 - Athlete Performance Metrics (Priority: P2)

- [ ] T015 [P] [US3] Create metric schemas in `backend/app/schemas/metric.py`
- [ ] T016 [US3] Implement metric service in `backend/app/services/metric_service.py`
- [ ] T017 [US3] Implement `GET /users/me/metrics`, `POST /users/me/metrics`, `DELETE /users/me/metrics/{metric_id}` in `backend/app/routers/onboarding.py`

## Phase 5: Integration, Tests & Verification

- [ ] T018 Mount `catalogs.router` and `onboarding.router` in `backend/app/main.py` and export schemas/services/routers in `__init__.py`
- [ ] T019 [P] Create shared test fixtures in `backend/tests/conftest.py`
- [ ] T020 [P] Write auth and user tests in `backend/tests/test_auth.py` and `backend/tests/test_users.py`
- [ ] T021 [P] Write onboarding/profile/catalog/metrics/limitations tests in `backend/tests/test_onboarding.py`
- [ ] T022 Run full `pytest -v` suite and live HTTP smoke verification against PostgreSQL
