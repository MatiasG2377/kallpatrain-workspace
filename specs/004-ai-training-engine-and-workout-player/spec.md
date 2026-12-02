# Feature Specification: Motor IA Semanal, Catálogo Biomecánico 306+, Reproductor Guiado y Mapa Muscular

**Feature Branch**: `004-ai-training-engine-and-workout-player`

**Created**: 2026-12-02

**Status**: Active (Core v1 Implemented · Iteración continua)

**Input**: Consolidación de los objetivos de producto de `kallpaTrain`, funcionamiento integral de la app tras la generación del microciclo IA, exigencias técnicas/UX y lista de pendientes reales.

---

## 1. Visión y Objetivos de la App

`kallpaTrain` es un **entrenador híbrido autónomo (Fuerza + Running + Movilidad + Rehabilitación)** impulsado por IA, diseñado para operar **sin entrenadores humanos**:
1. **Seguridad clínica primero:** Ningún plan ni progresión ignora alertas PAR-Q, molestias activas (`injury_conditions`) o umbral de dolor reportado post-sesión.
2. **Planificación semanal viva:** La IA genera una semana estructurada (`L`–`D`) adaptada al equipo disponible (casa o gimnasio), días reales, historial deportivo y reglas personalizadas del atleta.
3. **Ejecución guiada tipo app de entrenamiento real:** Una vez definida la semana, el atleta **no lee una lista estática**; entrena con un **reproductor paso a paso** (ejercicio por ejercicio, serie por serie, descanso automático, animación biomecánica clara y cierre con sensaciones).
4. **Progreso visible y motivador:** Cada sesión completada alimenta el **Mapa Muscular** (porcentaje por zona corporal con decaimiento realista por inactividad) y la evolución de marcas.

---

## 2. User Scenarios & Testing *(mandatory)*

### User Story 1 - Generación de Microciclo IA Seguro y Personalizable (Priority: P1)

Un atleta con perfil completo genera su plan semanal (`L`–`D`) y puede ajustarlo mediante **reglas libres en texto**, **refuerzos diarios** (`Pierna/glúteo rehab`, `Core`, `Movilidad`) o **grupos musculares generales por día** (por ejemplo: `Brazos y Hombros`, `Piernas y Glúteos`, `Pecho`, `Espalda`, `Core y Rehab`, `Full Body`) combinados con running (`CACO`, `Easy Run`, `Intervalos`, `Tempo`, `Tirada Larga`).

**Independent Test**: Generar plan con lesión activa (ej. rodilla o cintilla iliotibial) y equipo limitado; verificar que excluye contraindicados, mantiene `100%` de ítems con `.webp` y añade estiramiento dirigido al final.

**Acceptance Scenarios**:
1. **Given** un atleta con molestias activas o PAR-Q positivo, **When** genera o regenera su semana, **Then** el orquestador (`Gemini` o fallback determinista) excluye ejercicios contraindicados, modera RPE y añade vuelta a la calma dirigida a su lesión.
2. **Given** un atleta que personaliza el lunes con `Brazos y Hombros` + `CACO`, **When** guarda y regenera, **Then** la sesión del lunes combina ambos grupos musculares generales con el bloque de running sin errores.

---

### User Story 2 - Reproductor Guiado Ejercicio por Ejercicio (Priority: P1)

Al iniciar el entrenamiento desde **Hoy** (`Iniciar entreno de hoy`) o desde **Mi Plan IA** (`Iniciar sesión guiada` o tocando cualquier ejercicio), el atleta avanza **ejercicio por ejercicio y serie por serie**, viendo la animación `.webp` encuadrada sobre la figura biomecánica, cues técnicos nítidos, temporizador de descanso automático y resumen final con check-in (`RPE`, `dolor 0-10`, intensidad próxima y notas).

**Independent Test**: Iniciar una sesión multi-ejercicio en pantalla estrecha (`320×720`), completar todas las series de cada ejercicio usando el CTA principal, verificar el avance automático entre ejercicios, el temporizador de descanso y el guardado del check-in sin overflows.

**Acceptance Scenarios**:
1. **Given** una sesión con `N` ejercicios, **When** el atleta completa la última serie del ejercicio actual, **Then** el reproductor dispara feedback háptico, activa el temporizador de descanso (si aplica) y avanza automáticamente al siguiente ejercicio.
2. **Given** el reproductor activo, **When** el atleta toca un segmento de la barra superior o los botones `Anterior`/`Siguiente`, **Then** puede navegar libremente entre ejercicios o abrir la hoja `"Ver técnica"` (descripción, cues, errores frecuentes y seguridad).
3. **Given** la pantalla de resumen final tras el último ejercicio, **When** registra RPE, dolor y notas y pulsa `"Guardar y completar sesión"`, **Then** el backend marca la sesión como `completed` y actualiza el **Mapa Muscular**.

---

### User Story 3 - Catálogo Biomecánico Enriquecido y Animaciones `.webp` (Priority: P1)

El catálogo cuenta con **306 ejercicios** cubriendo fuerza de tren superior/inferior, core, running, 12 estiramientos específicos por lesión y 22 flujos de movilidad elaborada (CARs, flows de cadera/torácica, distracciones con banda y locomoción animal), todos con animación HyperFrames `720×720` `.webp` vinculada (`306/306`).

**Independent Test**: Ejecutar `python -m app.db.seed` y `pytest` verificando `DB_TOTAL == 306`, `DB_WITH_MEDIA == 306`, `MISSING_MEDIA == []`, `FAMILY_NONE == []` y `NO_SPORT_TAGS == []`.

---

### User Story 4 - Shell Principal de 4 Tabs y Mapa Muscular (Priority: P2)

La app móvil organiza la experiencia diaria en 4 tabs (`Hoy`, `Plan`, `Mapa`, `Perfil`):
- **Hoy**: Cockpit diario con tarjeta Hero de la sesión de hoy, tira de cumplimiento `L`–`D`, KPIs de semana/mapa/meta/articulaciones y acceso rápido al reproductor.
- **Plan**: Selector `L`–`D`, macro-fases, regeneración, personalización semanal y detalle de cada bloque con encuadre `.webp` limpio.
- **Mapa**: Progreso porcentual por zona corporal (`chest`, `shoulders`, `arms`, `back`, `core`, `glutes`, `legs`, `cardio`) con estímulo por sesión completada y decaimiento gradual tras `7` días sin estímulo.
- **Perfil**: Datos del atleta, acceso a edición de onboarding/molestias y cierre de sesión seguro.

---

### Edge Cases

- ¿Qué pasa si el atleta cierra el reproductor a mitad de sesión? Si ya marcó ≥1 serie, se muestra un diálogo de confirmación (`¿Salir del entrenamiento?`) para evitar pérdida accidental.
- ¿Qué pasa si falla la carga de red de un `.webp`? Se muestra un placeholder limpio con botón **"Reintentar animación"**, manteniendo visibles los cues técnicos nativos.
- ¿Qué pasa en pantallas estrechas (`320px`) o modo landscape? Todos los headers, cards, banner de descanso y altura del stage `.webp` se adaptan sin `RenderFlex overflow`.

---

## 3. Exigencias Técnicas, UX y Calidad *(mandatory)*

### Functional Requirements

- **FR-001**: El backend MUST mantener `100%` de cobertura de `media_path` (`.webp`), `family_slug` y `sport_tags` en los 306 ejercicios sembrados (`tests/test_seed.py`).
- **FR-002**: El motor de planificación (`ai_orchestrator.py`) MUST aplicar guardrails médicos y filtrar estiramientos de vuelta a la calma acordes al foco del día y lesiones activas.
- **FR-003**: El reproductor móvil (`WorkoutSessionScreen`) MUST permitir avance secuencial y salto libre entre ejercicios, control por serie, descanso ajustable (`-15s`, `+15s`, `Saltar`), registro opcional de carga/reps por serie y envío de check-in final.
- **FR-004**: Los archivos `.webp` mostrados en móvil MUST encuadrarse sobre la figura biomecánica sin depender de texto diminuto embebido para la lectura de técnica; los cues y títulos MUST renderizarse en tipografía nativa Flutter.
- **FR-005**: La personalización semanal MUST agrupar grupos musculares generales (`Piernas y Glúteos`, `Brazos y Hombros`, `Pecho`, `Espalda`, `Core y Rehab`, `Full Body`) manteniendo compatibilidad con los keys del backend.
- **FR-006**: Toda la UI móvil MUST cumplir touch targets `≥ 44–48dp`, etiquetas `Semantics`, tokens de color centralizados en `AppColors` (cero hex hardcodeados en vistas) y cero `RenderFlex overflow` desde `320px` de ancho.

### Quality Gates

- **Backend**: `pytest -q` en `backend/` (`25 passed` requerido tras cambios de catálogo o IA).
- **Móvil**: `flutter analyze` (`No issues found!`) y `flutter test` (`15 passed` mínimo) en `app/`.
- **Backoffice**: `npm run build` / typecheck limpio en `backoffice/`.

---

## 4. Lo Implementado vs. Lo Pendiente (Roadmap Vivo)

Ver el checklist detallado en [tasks.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/004-ai-training-engine-and-workout-player/tasks.md).
