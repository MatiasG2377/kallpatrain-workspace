---

description: "Task list for User Accounts & Authentication implementation"
---

# Tasks: User Accounts & Authentication

**Input**: Design documents from `/specs/001-user-auth/`
**Prerequisites**: [plan.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/plan.md), [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/spec.md), [research.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/research.md), [data-model.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/data-model.md), [users-auth-api.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/contracts/users-auth-api.md)

**Tests**: Included per project constitution Principle V (`pytest` verification for auth and user endpoints).

**Organization**: Tasks are grouped by user story (`US1`–`US4`) so each increment can be built and verified step by step.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Dependencies and environment configuration required by authentication

- [ ] T001 Add `PyJWT`, `pwdlib[argon2]`, and `email-validator` dependencies to `backend/requirements.txt` and `backend/pyproject.toml`
- [ ] T002 [P] Document `JWT_SECRET_KEY`, `JWT_ALGORITHM`, and `ACCESS_TOKEN_EXPIRE_MINUTES` in `backend/.env.example`
- [ ] T003 [P] Add `jwt_secret_key`, `jwt_algorithm` (default `"HS256"`), and `access_token_expire_minutes` settings to `backend/app/core/config.py`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core `User` ORM model, password hashing, JWT utilities, and shared test fixtures

**⚠️ CRITICAL**: No user story endpoints can run until this phase is complete

- [ ] T004 Create `UserRole` enum (`USER = "user"`, `ADMIN = "admin"`) and `User` ORM model in `backend/app/models/user.py` with `id: Mapped[uuid.UUID]` (`primary_key=True`, `default=uuid.uuid4`), `email: Mapped[str]` (`String(255)`, `unique=True`, `index=True`, `nullable=False`), `hashed_password: Mapped[str | None]` (`String(255)`, `nullable=True`), `full_name: Mapped[str | None]` (`String(120)`, `nullable=True`), `role: Mapped[UserRole]` (`Enum(UserRole, name="user_role")`, `default=UserRole.USER`, `nullable=False`), `is_active: Mapped[bool]` (`default=True`, `nullable=False`), `created_at` (`DateTime(timezone=True)`, `server_default=func.now()`), and `updated_at` (`DateTime(timezone=True)`, `server_default=func.now()`, `onupdate=func.now()`)
- [ ] T005 Export `User` and `UserRole` in `backend/app/models/__init__.py` and register `User` in `backend/app/db/base.py`
- [ ] T006 [P] Implement Argon2 password hashing (`PasswordHash.recommended()`, `DUMMY_HASH`, `hash_password`, `verify_password`) and JWT helpers (`create_access_token`, `decode_access_token`) in `backend/app/core/security.py`
- [ ] T007 [P] Configure isolated database and `TestClient` fixtures in `backend/tests/conftest.py`

**Checkpoint**: Foundation ready — `User` model, security helpers, and test harness are in place

---

## Phase 3: User Story 1 - Account Registration (Priority: P1) 🎯 MVP

**Goal**: Allow new users to register with normalized email, hashed password, and optional full name without exposing credentials

**Independent Test**: `POST /auth/register` creates an active `user` with UUID, rejects duplicate/mixed-case emails with `409`, and rejects invalid payloads with `422`

- [ ] T008 [P] [US1] Create `UserCreate` (`email: EmailStr`, `password: str` min length 8 / max length 128, `full_name: str | None` max length 120) and `UserPublic` (`ConfigDict(from_attributes=True)`, omitting `hashed_password`) schemas in `backend/app/schemas/user.py`
- [ ] T009 [P] [US1] Write registration tests (valid creation, case-insensitive duplicate rejection, short password rejection, no `hashed_password` in response) in `backend/tests/test_auth.py`
- [ ] T010 [US1] Implement email normalization (`.strip().lower()`), duplicate check, and `register_user` in `backend/app/services/auth_service.py`
- [ ] T011 [US1] Implement `POST /auth/register` returning `201 Created` (`UserPublic`) in `backend/app/routers/auth.py` and mount `auth.router` in `backend/app/main.py`

**Checkpoint**: User Story 1 works and passes registration tests independently

---

## Phase 4: User Story 2 - Session Sign-In (Priority: P1)

**Goal**: Authenticate active users via email/password and issue a signed JWT access token

**Independent Test**: `POST /auth/login` returns `200` Bearer JWT for active valid credentials, `401` for wrong password or null `hashed_password`, and `403` for inactive users

- [ ] T012 [P] [US2] Create `LoginRequest` (`email: EmailStr`, `password: str`) and `TokenResponse` (`access_token: str`, `token_type: str = "bearer"`) schemas in `backend/app/schemas/auth.py`
- [ ] T013 [P] [US2] Add sign-in tests (valid login, wrong password, missing password on OAuth-style user, inactive user `403`) in `backend/tests/test_auth.py`
- [ ] T014 [US2] Implement `authenticate_user` (with `DUMMY_HASH` timing-safe check and `is_active` enforcement) and token issuance in `backend/app/services/auth_service.py`
- [ ] T015 [US2] Implement `POST /auth/login` returning `TokenResponse` in `backend/app/routers/auth.py`

**Checkpoint**: Registration and JWT login work end-to-end

---

## Phase 5: User Story 3 - Self Account Inspection & Update (Priority: P2)

**Goal**: Allow authenticated active users to inspect and update only their own basic profile fields

**Independent Test**: `GET /users/me` and `PATCH /users/me` succeed with valid Bearer JWT, fail with `401` when unauthenticated/invalid token, and reject deactivated users

- [ ] T016 [P] [US3] Add `UserUpdate` schema (`full_name: str | None` max length 120) in `backend/app/schemas/user.py`
- [ ] T017 [US3] Implement `HTTPBearer` token extraction, `get_current_user`, `get_current_active_user`, and `CurrentUser` type alias in `backend/app/dependencies.py`
- [ ] T018 [P] [US3] Write self-account tests (`GET /users/me`, `PATCH /users/me`, `401` without token, `403` after deactivation) in `backend/tests/test_users.py`
- [ ] T019 [US3] Implement `update_own_profile` in `backend/app/services/user_service.py`, add `GET /users/me` and `PATCH /users/me` in `backend/app/routers/users.py`, and mount `users.router` in `backend/app/main.py`

**Checkpoint**: Self-service authenticated endpoints work independently

---

## Phase 6: User Story 4 - Basic Administrative Account Management (Priority: P3)

**Goal**: Allow admins to list users and activate/deactivate accounts while blocking non-admins and self-deactivation

**Independent Test**: `GET /users` and `PATCH /users/{user_id}/status` return `200` for `admin`, `403` for `user`, `400` on self-deactivation, and `404` on unknown UUID

- [ ] T020 [P] [US4] Add `UserStatusUpdate` (`is_active: bool`) schema in `backend/app/schemas/user.py` and `require_admin` / `AdminUser` dependency in `backend/app/dependencies.py`
- [ ] T021 [P] [US4] Write admin authorization and user-status tests (`GET /users` pagination, `403` for standard user, status toggle, self-deactivation `400`, unknown UUID `404`) in `backend/tests/test_users.py`
- [ ] T022 [US4] Implement `list_users` and `update_user_status` (enforcing `target_user.id != actor.id`) in `backend/app/services/user_service.py`
- [ ] T023 [US4] Implement `GET /users` and `PATCH /users/{user_id}/status` in `backend/app/routers/users.py`

**Checkpoint**: All 4 user stories are complete and independently verified

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Documentation alignment and full verification

- [ ] T024 [P] Export schemas, services, and routers cleanly in `backend/app/schemas/__init__.py`, `backend/app/services/__init__.py`, and `backend/app/routers/__init__.py`
- [ ] T025 Run full `pytest -v` test suite and execute manual validation scenarios from `specs/001-user-auth/quickstart.md`

---

## Dependencies & Execution Order

- **Phase 1 (Setup)** → **Phase 2 (Foundational)**: Blocks all user stories (`US1`–`US4`).
- **Phase 3 (`US1`)** → **Phase 4 (`US2`)**: Login depends on registered `User` records and auth service module.
- **Phase 5 (`US3`)**: Depends on `US2` JWT issuance (`CurrentUser` dependency).
- **Phase 6 (`US4`)**: Depends on `US3` `CurrentUser` foundation (`AdminUser` builds on `CurrentUser`).
- **Phase 7 (Polish)**: Depends on completion of `US1`–`US4`.

### Parallel Opportunities

- `T002` and `T003` can run in parallel after `T001`.
- `T006` and `T007` can run in parallel with `T004`/`T005`.
- Within each user story, schema definitions and test files marked `[P]` can be drafted in parallel before service/router wiring.

## Implementation Strategy

### MVP First (User Stories 1 & 2)

1. Complete Phase 1 + Phase 2 (`User` model with UUID + `security.py`).
2. Complete Phase 3 (`US1`: Register) and Phase 4 (`US2`: Login).
3. Validate registration + JWT issuance before adding `US3` (`/users/me`) and `US4` (admin).
