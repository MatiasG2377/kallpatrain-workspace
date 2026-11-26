# Data Model: User Onboarding & Hybrid Athlete Profile

**Feature**: `002-user-onboarding-profile` | **Date**: 2026-11-26

## 1. `UserProfile` (`user_profiles`) — 1:1 con `User`

| Campo | Tipo | Restricciones |
| :--- | :--- | :--- |
| `id` | `Mapped[uuid.UUID]` | `primary_key=True`, `default=uuid.uuid4` |
| `user_id` | `Mapped[uuid.UUID]` | `ForeignKey("users.id", ondelete="CASCADE")`, `unique=True`, `index=True` |
| `birth_date` | `Mapped[date \| None]` | `Date`, `nullable=True` |
| `biological_sex` | `Mapped[BiologicalSex \| None]` | `Enum`, `nullable=True` |
| `height_cm` | `Mapped[Decimal \| None]` | `Numeric(5, 2)`, `nullable=True` (`50..260`) |
| `weight_kg` | `Mapped[Decimal \| None]` | `Numeric(5, 2)`, `nullable=True` (`20..350`) |
| `primary_goal` | `Mapped[TrainingGoal \| None]` | `Enum`, `nullable=True` |
| `target_race_distance` | `Mapped[RaceDistance \| None]` | `Enum`, `nullable=True` |
| `target_race_date` | `Mapped[date \| None]` | `Date`, `nullable=True` |
| `strength_experience` | `Mapped[ExperienceLevel \| None]` | `Enum`, `nullable=True` |
| `running_experience` | `Mapped[ExperienceLevel \| None]` | `Enum`, `nullable=True` |
| `strength_days_per_week` | `Mapped[int \| None]` | `Integer`, `nullable=True` (`0..7`) |
| `running_days_per_week` | `Mapped[int \| None]` | `Integer`, `nullable=True` (`0..7`) |
| `session_duration_minutes` | `Mapped[int \| None]` | `Integer`, `nullable=True` (`10..240`) |
| `training_location` | `Mapped[TrainingLocation \| None]` | `Enum`, `nullable=True` |
| `city_altitude_meters` | `Mapped[int \| None]` | `Integer`, `nullable=True` (`-500..6000`) |
| `preferred_units` | `Mapped[UnitSystem]` | `Enum`, `default=UnitSystem.METRIC` |
| `notes_for_ai` | `Mapped[str \| None]` | `Text`, `nullable=True` |
| `onboarding_step` | `Mapped[int]` | `Integer`, `default=0` (`>= 0`) |
| `onboarding_completed` | `Mapped[bool]` | `Boolean`, `default=False` |
| `created_at` / `updated_at` | `Mapped[datetime]` | `DateTime(timezone=True)`, `server_default=func.now()` |

## 2. `AthleteMetric` (`athlete_metrics`) — 1:N con `User`

| Campo | Tipo | Restricciones |
| :--- | :--- | :--- |
| `id` | `Mapped[uuid.UUID]` | `primary_key=True`, `default=uuid.uuid4` |
| `user_id` | `Mapped[uuid.UUID]` | `ForeignKey("users.id", ondelete="CASCADE")`, `index=True` |
| `metric_type` | `Mapped[MetricType]` | `Enum` (`resting_hr`, `max_hr`, `best_5k_seconds`, `best_10k_seconds`, `weekly_run_km`, `squat_1rm_kg`, `deadlift_1rm_kg`, `bench_1rm_kg`, `vo2_max`) |
| `value` | `Mapped[Decimal]` | `Numeric(10, 2)`, `> 0` |
| `unit` | `Mapped[str]` | `String(20)` |
| `source` | `Mapped[MetricSource]` | `Enum` (`onboarding`, `manual`, `session`, `wearable`), `default=MetricSource.ONBOARDING` |
| `notes` | `Mapped[str \| None]` | `String(255)`, `nullable=True` |
| `recorded_at` | `Mapped[datetime]` | `DateTime(timezone=True)`, `server_default=func.now()` |

## 3. `Equipment` (`equipment`) + `UserEquipment` (`user_equipment`)

- **`Equipment`**: `id: int` (PK), `slug: str` (`String(64)`, `unique=True`, `index=True`), `name: str` (`String(100)`), `category: EquipmentCategory` (`strength`, `cardio`, `rehab`, `wearable`), `is_active: bool` (`default=True`).
- **`UserEquipment`**: `id: uuid.UUID` (PK), `user_id: uuid.UUID` (FK → `users.id`, `CASCADE`), `equipment_id: int` (FK → `equipment.id`, `CASCADE`), `created_at: datetime`; restricción única `uq_user_equipment(user_id, equipment_id)`.

## 4. `InjuryTag` (`injury_tags`) + `UserLimitation` (`user_limitations`)

- **`InjuryTag`**: `id: int` (PK), `slug: str` (`String(64)`, `unique=True`, `index=True`), `name: str` (`String(100)`), `body_region: str` (`String(60)`), `is_active: bool` (`default=True`).
- **`UserLimitation`**: `id: uuid.UUID` (PK), `user_id: uuid.UUID` (FK → `users.id`, `CASCADE`, `index=True`), `injury_tag_id: int` (FK → `injury_tags.id`, `CASCADE`), `severity: LimitationSeverity` (`mild`, `moderate`, `severe`), `current_pain_level: int` (`0..10`), `triggers_notes: str | None` (`Text`), `is_active: bool` (`default=True`), `reported_at: datetime`, `resolved_at: datetime | None`.
