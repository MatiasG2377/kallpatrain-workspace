# Tasks & Backlog: Motor IA Semanal, Catálogo 306+ y Reproductor Guiado

**Spec**: [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/004-ai-training-engine-and-workout-player/spec.md)

## Completado (Verificado)

- [x] **Catálogo biomecánico 306 ejercicios**: fuerza pecho/espalda/hombros/brazos/piernas/core, 12 estiramientos por lesión, variaciones en casa/bandas y 22 flujos de movilidad elaborada (`CARs`, flows, distracciones, locomoción) en `backend/app/db/comprehensive_library_data.py` y `seed.py`.
- [x] **Cobertura 100% HyperFrames `.webp` (`306/306`)**: proyectos en `videos/` renderizados a `24 fps` en `backend/media/exercises/*.webp` y validados con `pytest` (`25 passed`).
- [x] **Motor IA semanal + Guardrails + Mapa Muscular**: endpoints en `backend/app/routers/plans.py`, `ai_orchestrator.py` y `muscle_progress_service.py`.
- [x] **App móvil — Shell de 4 tabs (`Hoy`, `Plan`, `Mapa`, `Perfil`)**: navegación principal en `home_screen.dart`, `plan_screen.dart` y `body_progress_screen.dart`.
- [x] **App móvil — Reproductor guiado (`WorkoutSessionScreen`)**: avance ejercicio por ejercicio, control serie por serie, timer de descanso (`-15s/+15s/Saltar`), encuadre `.webp` sobre figura biomecánica, guía técnica modal, háptica, `Semantics`, touch targets `≥ 44–48dp`, registro local de peso/reps por serie y cierre con RPE/dolor.
- [x] **App móvil — Personalización con grupos generales**: `Piernas y Glúteos`, `Brazos y Hombros`, `Pecho`, `Espalda`, `Core y Rehab`, `Full Body` en `weekly_customization_screen.dart`.
- [x] **QA automatizado móvil**: `flutter analyze` (`No issues found!`) y `flutter test` (`15 passed`, incluyendo pruebas a `320×720`).

---

## Pendiente por Implementar (Priorizado)

### P1 — Funcionalidad Core de Producto
- [ ] **Persistencia de series reales (`kg × reps`) en Backend**: crear tabla/modelo `workout_set_logs` (UUID, `session_item_id`, `set_number`, `reps_completed`, `weight_kg`, `rpe`) y endpoint para guardar y mostrar el histórico de cargas reales en el reproductor (`"Marca anterior: 20 kg × 10"`).
- [ ] **Progresión automática multi-semana (Semana 2+)**: generar la siguiente semana usando el feedback real acumulado (`athlete_rpe`, `athlete_pain_level`, `athlete_next_intensity` y series completadas) para subir/bajar `progression_level` o volumen automáticamente.
- [ ] **Explorador libre de ejercicios en Móvil**: nueva vista o buscador dentro de `Plan` / `Biblioteca` para filtrar y practicar cualquiera de los 306 ejercicios por músculo, equipo o lesión fuera del plan semanal.
- [ ] **Prueba E2E visual en emulador / dispositivo real**: correr `kallpatrain-api` + `kallpatrain-mobile` en emulador Android/iOS verificando carga real de `.webp`, flujo completo `Onboarding -> Generar Semana (Gemini) -> Reproductor -> Mapa Muscular`.

### P2 — Retención, Resiliencia y Auth
- [ ] **Modo offline de sesión y caché `.webp`**: descargar/cachear localmente los `.webp` de la semana activa y encolar el check-in post-sesión si no hay conexión en el gimnasio.
- [ ] **Recordatorios locales / Push notifications**: programar alertas según `preferred_training_slot` (`mañana`, `tarde`, `noche`) y días asignados.
- [ ] **Recuperación de contraseña y OAuth nativo (Google / Apple Sign-In)**: aprovechar `hashed_password` nullable en `users` para login social real y flujo `forgot-password`.
- [ ] **Adaptividad Tablet / Landscape avanzada**: layouts de 2 columnas en `Hoy`, `Plan` y `WorkoutSessionScreen` cuando `width >= 720dp`.

### P3 — Ecosistema e Infraestructura
- [ ] **Integración con Wearables / Salud**: sincronización bidireccional con Health Connect (Android), Apple HealthKit (iOS) y Strava/Garmin para importar sesiones de running automáticamente.
- [ ] **Storage CDN/S3 para media `.webp` y CI/CD**: servir `media/exercises/*.webp` desde object storage/CDN en producción y configurar GitHub Actions (`pytest`, `flutter analyze && flutter test`, `backoffice` build).
