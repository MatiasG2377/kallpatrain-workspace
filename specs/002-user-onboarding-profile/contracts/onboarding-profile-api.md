# API Contracts: User Onboarding & Hybrid Athlete Profile

Todos los endpoints requieren `Authorization: Bearer <access_token>` (`CurrentUser`).

---

## 1. Catálogos (`/catalogs`)

- **`GET /catalogs/equipment`**: Lista equipamiento activo ordenado por categoría y nombre (`list[EquipmentPublic]`).
- **`GET /catalogs/injuries`**: Lista etiquetas anatómicas/lesiones activas ordenadas por región corporal y nombre (`list[InjuryTagPublic]`).

## 2. Perfil y Onboarding (`/users/me/...`)

- **`GET /users/me/profile`**: Obtiene el perfil del usuario autenticado (si aún no existe, lo inicializa automáticamente). Retorna `UserProfilePublic`.
- **`PATCH /users/me/profile`**: Actualiza parcialmente campos físicos, metas híbridas, disponibilidad, altitud, `notes_for_ai`, `onboarding_step`, `onboarding_completed`. Retorna `UserProfilePublic`.
- **`GET /users/me/onboarding`**: Devuelve el estado consolidado para Flutter (`OnboardingSummary`: `profile`, `equipment`, `limitations`, `metrics`).

## 3. Equipamiento del Usuario

- **`GET /users/me/equipment`**: Lista los ítems de `Equipment` seleccionados por el usuario (`list[EquipmentPublic]`).
- **`PUT /users/me/equipment`**: Reemplaza la selección con `{"equipment_ids": [1, 2]}`. Retorna `list[EquipmentPublic]`; `400/404` si algún ID no existe o está inactivo.

## 4. Limitaciones / Lesiones del Usuario

- **`GET /users/me/limitations`**: Lista limitaciones del usuario (query opcional `active_only: bool = true`) con el detalle de `injury_tag` (`list[UserLimitationPublic]`).
- **`POST /users/me/limitations`**: Registra nueva limitación (`injury_tag_id`, `severity`, `current_pain_level` 0–10, `triggers_notes`). Retorna `201 Created`. `404` si `injury_tag_id` no existe/inactivo.
- **`PATCH /users/me/limitations/{limitation_id}`**: Actualiza severidad, dolor 0–10, notas o `is_active` (si pasa a `false`, registra `resolved_at`; si pasa a `true`, limpia `resolved_at`). `404` si no existe o pertenece a otro usuario.
- **`DELETE /users/me/limitations/{limitation_id}`**: Elimina el registro propio (`204 No Content`). `404` si no existe o pertenece a otro usuario.

## 5. Métricas del Atleta

- **`GET /users/me/metrics`**: Lista métricas del usuario ordenadas por `recorded_at DESC` (`list[AthleteMetricPublic]`).
- **`POST /users/me/metrics`**: Registra una métrica (`metric_type`, `value > 0`, `unit`, `source`, `notes`, `recorded_at` opcional). Retorna `201 Created`.
- **`DELETE /users/me/metrics/{metric_id}`**: Elimina una métrica propia (`204 No Content`). `404` si no existe o pertenece a otro usuario.
