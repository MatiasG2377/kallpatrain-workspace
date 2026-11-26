# Feature Specification: User Onboarding & Hybrid Athlete Profile

**Feature Branch**: `002-user-onboarding-profile`

**Created**: 2026-11-26

**Status**: Draft

**Input**: User description: "Definir modelos y endpoints funcionales para perfil de usuario híbrido (fuerza + running + readaptación), métricas base del atleta, equipamiento disponible, limitaciones/lesiones y flujo de onboarding paso a paso."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Hybrid Profile & Progressive Onboarding (Priority: P1)

An authenticated user wants to inspect and incrementally save their physical, hybrid-training, and environmental profile (birth date, sex, height, weight, primary goal, race target, separate strength/running experience, weekly days, session duration, location, altitude, units, AI notes, and current onboarding step) so they can resume or finish onboarding from mobile without losing progress.

**Why this priority**: The onboarding profile is the core personalization context required by both the mobile onboarding flow and future AI plan generation.

**Independent Test**: Can be fully tested by fetching the authenticated user's profile (auto-initialized or created on first update), saving partial steps (`onboarding_step`), completing onboarding (`onboarding_completed = true`), and verifying invalid numeric ranges or other users' access are rejected.

**Acceptance Scenarios**:

1. **Given** an authenticated user with no profile yet, **When** they request or update their profile, **Then** the system creates/returns their 1:1 profile with default `onboarding_step = 0` and `onboarding_completed = false`.
2. **Given** an authenticated user advancing through onboarding screens, **When** they submit partial updates (e.g., anthropometry first, then goals/schedule, then `onboarding_completed = true`), **Then** only provided fields update while previously saved fields persist.
3. **Given** invalid values (negative height/weight, `strength_days_per_week > 7`, `session_duration_minutes <= 0`, or future `birth_date`), **When** submitted, **Then** the system rejects the request with validation details.

---

### User Story 2 - Equipment & Injury Catalogs + User Selections (Priority: P1)

An authenticated user wants to view available equipment and injury/limitation catalogs and save which equipment they have and which physical limitations or pain levels (0–10) apply to them so training recommendations match real constraints.

**Why this priority**: Equipment availability and physical limitations are mandatory safety and feasibility filters before recommending exercises.

**Independent Test**: Can be fully tested by listing active catalog items, setting the user's owned equipment list, adding/updating/resolving user limitations with severity and 0–10 pain level, and verifying ownership isolation between users.

**Acceptance Scenarios**:

1. **Given** seeded equipment and injury catalogs, **When** an authenticated user fetches catalogs, **Then** only active catalog items are returned in a deterministic order.
2. **Given** an authenticated user selecting equipment items, **When** they replace their equipment list with valid equipment IDs, **Then** their owned equipment set reflects the exact selection (rejecting unknown equipment IDs).
3. **Given** an authenticated user reporting a limitation (e.g., lateral knee pain `3/10`, moderate severity, triggers note), **When** saved, **Then** it persists linked to their account and can be updated or marked resolved without deleting history.

---

### User Story 3 - Athlete Performance Metrics (Priority: P2)

An authenticated user wants to record optional baseline metrics (e.g., resting heart rate, max heart rate, 5K time, weekly running volume, 1RM strength marks) during onboarding or later training so the system can track progress and calibrate intensities.

**Why this priority**: Baseline metrics enrich AI pace/load personalization while remaining optional so beginners are not blocked during onboarding.

**Independent Test**: Can be fully tested by logging metrics for the current user, listing metrics filtered or ordered by recency, and deleting an erroneous entry belonging to that user while blocking access to other users' metrics.

**Acceptance Scenarios**:

1. **Given** an authenticated user submitting a metric (`metric_type`, positive `value`, `unit`, optional `source` and `notes`), **When** saved, **Then** it is stored with a timestamp and returned in their metric history.
2. **Given** another user's metric identifier, **When** a different user attempts to delete it, **Then** the system denies or reports not found without exposing or modifying the other user's data.

---

### Edge Cases

- What happens when a user submits duplicate equipment IDs in a single selection request? Duplicates are deduplicated cleanly without database constraint errors.
- What happens when a user reports an active limitation for an injury tag they already have active? Either a clear conflict/upsert behavior updates or informs cleanly without corrupting state (allowing multiple historical resolved entries, or upserting per active tag / explicit limitation ID update).
- What happens when `onboarding_completed = true` is requested while `strength_days_per_week` and `running_days_per_week` are both zero or missing? Profile still allows saving flexible configurations (validation enforces `0..7` per modality, `>= 0` total).
- What happens when `altitude` is negative or extreme? Validation allows realistic habitable altitudes (`-500` to `6000` meters).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST maintain a strict 1:1 `UserProfile` per `User` with `UUID` primary key, capturing physical metrics, hybrid goals, separate strength and running experience levels, weekly schedule, duration, location, altitude, preferred units, AI notes, `onboarding_step`, and `onboarding_completed`.
- **FR-002**: System MUST expose authenticated self-service retrieval (`GET /users/me/profile`), partial update (`PATCH /users/me/profile`), and consolidated onboarding state retrieval (`GET /users/me/onboarding`).
- **FR-003**: System MUST provide seeded, read-only active catalogs for `Equipment` and `InjuryTag` accessible to authenticated users.
- **FR-004**: System MUST allow authenticated users to inspect and replace their owned `Equipment` selections (`GET /users/me/equipment`, `PUT /users/me/equipment`), validating that all equipment IDs exist and are active.
- **FR-005**: System MUST allow authenticated users to list, add, update (including pain level `0..10`, severity, triggers, and resolution status), and remove/resolve their own `UserLimitation` entries (`GET/POST /users/me/limitations`, `PATCH/DELETE /users/me/limitations/{limitation_id}`).
- **FR-006**: System MUST allow authenticated users to record, list, and delete their own `AthleteMetric` entries (`GET/POST /users/me/metrics`, `DELETE /users/me/metrics/{metric_id}`) with positive numeric values.
- **FR-007**: System MUST enforce strict resource ownership (`resource.user_id == current_user.id`) on all profile, equipment, limitation, and metric endpoints.
- **FR-008**: System MUST use `UUID` primary keys on all user-sensitive entities (`user_profiles`, `athlete_metrics`, `user_equipment`, `user_limitations`) and allow integer primary keys with unique `slug` on internal catalogs (`equipment`, `injury_tags`).

### Key Entities *(include if feature involves data)*

- **UserProfile**: 1:1 onboarding, anthropometric, hybrid goal, schedule, and environmental context attached to `User`.
- **AthleteMetric**: Time-stamped baseline or progress measurement (`resting_hr`, `max_hr`, `best_5k_seconds`, `weekly_run_km`, `squat_1rm_kg`, etc.) belonging to `User`.
- **Equipment / UserEquipment**: Internal catalog of available training equipment and the many-to-many ownership link per `User`.
- **InjuryTag / UserLimitation**: Internal catalog of anatomical/injury tags and user-reported active or resolved limitations with severity and 0–10 pain scale.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An authenticated user can complete all 4 onboarding steps across consecutive API calls and query a single consolidated onboarding summary (`GET /users/me/onboarding`) reflecting profile, equipment, limitations, and metrics.
- **SC-002**: 100% of cross-user access attempts to limitations or metrics and 100% of invalid equipment/injury references are rejected cleanly.
- **SC-003**: Catalogs (`Equipment` and `InjuryTag`) are idempotently seeded and available immediately after database migration without manual SQL entry.

## Assumptions

- Initial catalogs (`Equipment` and `InjuryTag`) are seeded idempotently at startup or via migration/seed helper so both local development and tests have realistic options out of the box.
- Exercise catalog, training plans, and AI generation endpoints are out of scope for this spec and will build on top of these user entities next.
