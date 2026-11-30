# KallpaTrain Runbook & Product Decisions

## AI Coaching & Progression Rules

1. **Optional Max Session Duration (`session_duration_minutes`)**:
   - `None` = "Sin límite fijo (tú decides)". The AI sets realistic, incremental durations per session type and phase (e.g. 5 km base run ~30 min scaling toward 20 km long runs in later phases).
   - Non-null integer = user availability cap; keep regular sessions within that limit.

2. **Initial Challenge Level (`intensity_preference`)**:
   - Required user intent (`conservative` | `balanced` | `challenging`) stored on `user_profiles`.
   - Separate from `coaching_tone` (how the AI speaks). Guides starting RPE, volume, and progression level, ALWAYS bounded by PAR-Q and `pain_threshold_max` guardrails.

3. **Customizable Weekday Split (`weekday_focus_map`)**:
   - Users can leave days as `"auto"` (AI decides) or customize any day `mon..sun` (`lower_body`, `upper_body`, `full_body`, `core_rehab`, `run_easy`, `run_long`, `hybrid`).
   - Plans must stay **incremental** week-over-week across macro-phases and exercise ladders (`progression_level` 1 -> 4).

4. **Post-Workout Load Intent (`athlete_next_intensity`)**:
   - At the end of EVERY completed/skipped training session check-in, the athlete explicitly chooses how they want future sessions adjusted: `reduce` | `maintain` | `increase`, alongside `athlete_rpe` (1-10) and `athlete_pain_level` (0-10).
   - The weekly re-evaluation AI agent MUST read `athlete_next_intensity` across completed sessions together with objective pain/RPE/sleep metrics to increment, hold, or deload the next week safely.
