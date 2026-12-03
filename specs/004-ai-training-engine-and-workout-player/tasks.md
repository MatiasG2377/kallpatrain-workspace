# Plan Maestro y Backlog: `kallpaTrain`

**Spec**: [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/004-ai-training-engine-and-workout-player/spec.md)

## Completado (Verificado)

- [x] **Catálogo biomecánico 310 ejercicios + 100% `.webp`**: fuerza completa, 12 estiramientos por lesión, variaciones en casa/bandas, 22 flujos de movilidad elaborada (`CARs`, flows, distracciones, locomoción) y 4 variantes de salto de cuerda (`jump-rope-*`).
- [x] **Piso clínico determinista + Readiness / Veto IA (Sprint 0 + Sprint 1)**: `clinical_rules.py`, `readiness_service.py`, endpoints `/users/me/checkins`, `/users/me/readiness/today`, tarjeta de decisión diaria y alternativa protectora en Flutter.
- [x] **Equipo Multi-Agente IA (7 agentes sembrados)**: `onboarding_plan_architect`, `readiness_triage`, `clinical_safety_gate`, `run_return_gate`, `strength_progression`, `weekly_reviewer`, `coach_chat`.
- [x] **Coach IA + Resumen Semanal en vivo (`coach_chat` & `weekly_reviewer`)**: `POST /users/me/coach/chat`, `GET /users/me/coach/weekly-review` con Gemini + fallback determinista y pantalla `CoachScreen` en Flutter.
- [x] **Sustitución segura de ejercicios + `/auth/refresh`**: `GET /users/me/plan/items/{id}/alternatives`, `POST /users/me/plan/items/{id}/substitute` (validados con `clinical_rules.py`), modal de intercambio en `WorkoutSessionScreen` y `POST /auth/refresh`.
- [x] **Persistencia de series reales (`workout_set_logs`)**: migración `b2c3d4e5f6a7`, almacenamiento `kg × reps` por serie en `POST /users/me/plan/sessions/{id}/feedback` y envío desde `WorkoutSessionScreen`.
- [x] **Progresión multi-semana (`Semana 2+`)**: endpoint `POST /users/me/plan/next-week` (`advance_to_next_week`) ajustando volumen y RPE según feedback previo + botón `"Semana N+1"` en `PlanScreen`.
- [x] **Manejo automático de sesión expirada (`401`)**: interceptor `onUnauthorized` en `ApiClient` conectado a `AuthRepository.logout()`.
- [x] **App móvil (`Hoy`, `Plan`, `Mapa`, `Perfil`, `WorkoutSessionScreen`)**: reproductor paso a paso, encuadre `.webp`, háptica, `Semantics`, touch targets `≥ 44–48dp`, sin overflows hasta `320px`.
- [x] **QA automatizado**: `pytest` (`45 passed`), `flutter analyze` (`No issues found!`), `flutter test` (`15 passed`), `backoffice` (`vite build` OK).

- [x] **Explorador libre de ejercicios en Móvil (`ExerciseLibraryScreen`)**: buscador y filtros por músculo, categoría, impacto y rehabilitación para consultar los 310 ejercicios y sus `.webp` desde `Mi Plan IA`.
- [x] **Histórico de cargas previas en el Reproductor**: `WorkoutSessionScreen` muestra `"Última marca: X kg × Y reps"` desde `item.setLogs`.
- [x] **Dockerfile / Producción Backend (`backend/Dockerfile`)**: incluye `alembic.ini`, `alembic/` y `media/` con ejecución automática de `alembic upgrade head`.
- [x] **CI/CD en GitHub Actions (`.github/workflows/ci.yml`)**: pipeline automático para `backoffice` (`npm run build`), `app` (`flutter analyze && flutter test`) y `backend` (`pytest -q`).

---

## Plan Maestro de Lo Que Falta (Priorizado)

### P1 — Experiencia Completa de Producto
- [ ] **Prueba E2E visual en emulador / dispositivo real**: correr `kallpatrain-api` + `kallpatrain-mobile` en emulador verificando carga real de `.webp` y flujo completo con Gemini.

### P2 — Retención, Resiliencia y Auth
- [ ] **Modo offline y caché `.webp`**: precarga local de la semana activa y cola de sincronización de check-ins sin conexión.
- [ ] **Recordatorios locales / Push notifications**: alertas según `preferred_training_slot` (`mañana`, `tarde`, `noche`).
- [ ] **Recuperación de contraseña y OAuth nativo**: flujo `forgot-password` por email y Google / Apple Sign-In.
- [ ] **Adaptividad Tablet / Landscape avanzada**: layouts de 2 columnas cuando `width >= 720dp`.

### P3 — Ecosistema
- [ ] **Integración con Wearables / Salud**: Health Connect (Android), Apple HealthKit (iOS) y Strava/Garmin.
