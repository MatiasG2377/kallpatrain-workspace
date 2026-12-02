# Feature Specification: Onboarding Seguro, Contextualizado y Sin Fricción (v2)

**Feature Branch**: `003-onboarding-profile-v2`

**Created**: 2026-11-27

**Status**: Implemented (2026-12-01)

**Input**: Auditoría completa de brechas de datos, mejoras de experiencia por pasos y hoja de ruta priorizada manteniendo la aplicación enfocada en su funcionamiento propio sólido (sin integraciones externas ni LLM todavía, dejando la base lista para la futura tabla de ejercicios e integración IA).

---

## Prioridades y Alcance

1. **Prioridad 1 (P1 — Seguridad, Consentimiento, Agenda Real y Flujo Sin Fricción):** Screening médico preventivo (PAR-Q), consentimiento explícito de términos y datos con marca temporal, selección real de días de la semana y franja horaria, y separación del flujo en pasos cortos y respirables con guardado automático y selección directa de molestias sin botones confusos.
2. **Prioridad 2 (P2 — Contexto Profundo de Carga, Recuperación y Temporada):** Historial deportivo (años entrenando y lesiones pasadas), sueño y ocupación diaria, nutrición básica, motivación personal, tono de comunicación preferido y calendario multi-carrera (eventos A/B/C).
3. **Prioridad 3 (P3 — Contexto Fisiológico Opcional):** Seguimiento opcional de ciclo menstrual mostrado únicamente cuando aplica y el usuario decide activarlo.
4. **Fuera de alcance en esta especificación (Próximas fases):**
   - Catálogo propio de ejercicios (siguiente especificación independiente previa a la generación de rutinas).
   - Capacidades de IA generativa en onboarding (parseo de texto libre a campos estructurados, entrevista conversacional, vista previa de semana generada, detección de alertas en texto libre y reconocimiento de equipo por foto), una vez consolidados el perfil v2 y el catálogo de ejercicios.
   - Integraciones externas con wearables y plataformas (Strava, Garmin, Apple Health).

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Screening Médico Preventivo y Consentimiento Explícito (Priority: P1)

Un atleta que completa su configuración inicial necesita responder un cuestionario breve de seguridad médica (estilo PAR-Q: dolor en el pecho durante esfuerzo, mareos o pérdida de equilibrio, condición cardíaca conocida, lesión ósea o articular que requiera restricción médica o recomendación previa de un profesional) y aceptar de forma explícita los términos de uso y el tratamiento de sus datos para personalizar entrenamientos antes de habilitar la generación de planes.

**Why this priority**: Es un requisito indispensable de seguridad física y respaldo legal antes de recomendar cargas de fuerza o carrera en fases posteriores.

**Independent Test**: Se valida de forma independiente completando el cuestionario de seguridad sin banderas de riesgo (permite avanzar normalmente) y marcando al menos una señal de alerta (muestra una advertencia clara recomendando autorización médica y registra la bandera de riesgo junto con la fecha/hora de consentimiento).

**Acceptance Scenarios**:

1. **Given** un usuario en el paso de salud y seguridad, **When** responde negativamente a todas las preguntas preventivas y marca los consentimientos requeridos, **Then** el sistema registra la fecha/hora exacta de aceptación y marca su aptitud base como sin alertas médicas declaradas.
2. **Given** un usuario que marca una o más alertas de seguridad (por ejemplo, dolor en el pecho o mareos), **When** guarda ese paso, **Then** el sistema registra la bandera de precaución médica y muestra un aviso claro recomendando evaluación profesional antes de entrenar a alta intensidad, sin bloquear el acceso a su perfil.
3. **Given** un usuario que intenta finalizar la configuración inicial sin aceptar los términos y el uso de sus datos de entrenamiento, **When** intenta confirmar el último paso, **Then** el sistema impide finalizar y señala claramente qué consentimiento falta marcar.

---

### User Story 2 - Calendario Semanal Real, Franja Horaria y Flujo por Pasos Desahogado (Priority: P1)

Cualquier persona (desde principiante total hasta atleta experimentado) quiere completar su perfil en pasos cortos y bien separados (sin pantallas sobrecargadas), eligiendo los días exactos de la semana en los que puede entrenar fuerza o correr, su franja horaria habitual, y seleccionando sus molestias directamente en pantalla sin perder datos si cierra la aplicación a mitad de un paso.

**Why this priority**: Tener solo un conteo numérico semanal no permite construir un calendario real ni respetar descansos entre fuerza y carrera; además, separar pantallas y eliminar acciones redundantes reduce el abandono durante la configuración inicial.

**Independent Test**: Se valida completando la selección de días reales de la semana (lunes a domingo) y franja horaria, cerrando la pantalla a mitad de un paso tras editar un campo y comprobando al volver que el borrador parcial sigue intacto, y marcando una zona sensible directamente en un toque sin tener que presionar un botón adicional de "agregar".

**Acceptance Scenarios**:

1. **Given** un usuario configurando su disponibilidad, **When** selecciona días concretos de la semana para fuerza y para running junto con su horario preferido (mañana, mediodía, tarde o noche) y zona horaria, **Then** el sistema guarda tanto la agenda semanal exacta como el conteo agregado resultante.
2. **Given** un usuario en el paso de cuidado articular, **When** toca una o más zonas sensibles e indica su intensidad de molestia directamente en la ficha desplegada, **Then** la limitación queda registrada de forma inmediata sin depender de un botón secundario separado para confirmarla.
3. **Given** un usuario escribiendo o ajustando campos dentro de un paso, **When** abandona o cierra la aplicación antes de presionar "Continuar", **Then** al regresar conserva los valores ingresados en su borrador sin tener que empezar ese paso desde cero.
4. **Given** un usuario principiante frente a un experimentado, **When** llega al paso de marcas físicas iniciales, **Then** el principiante solo ve métricas cotidianas opcionales (distancia semanal, pulso en reposo o tiempo aproximado), mientras que quien declara experiencia intermedia o avanzada puede desplegar marcas de fuerza máxima y ritmos específicos.

---

### User Story 3 - Contexto de Recuperación, Estilo de Vida, Nutrición y Temporada Multi-Carrera (Priority: P2)

Un usuario que busca recomendaciones realistas necesita indicar su historial deportivo (años entrenando y lesiones pasadas ya superadas), sus horas y calidad promedio de sueño, el nivel de exigencia física de su trabajo u ocupación diaria, sus preferencias básicas de nutrición, su motivación principal ("¿por qué entrenas?"), el tono con el que prefiere recibir indicaciones y hasta múltiples carreras o eventos en su temporada (prioridad A, B o C).

**Why this priority**: Dos personas con el mismo peso y meta toleran volúmenes completamente distintos si una duerme 5 horas trabajando de pie todo el día y la otra duerme 8 horas en oficina; además, las carreras secundarias permiten estructurar la temporada sin romper el objetivo principal.

**Independent Test**: Se valida registrando historial deportivo, sueño, ocupación, enfoque nutricional, motivación, tono de comunicación y dos eventos de carrera con distinta prioridad (A y B), verificando que todo persiste y se refleja en el resumen consolidado del atleta.

**Acceptance Scenarios**:

1. **Given** un usuario completando su contexto deportivo y de estilo de vida, **When** registra años de práctica, lesiones previas ya resueltas, horas de sueño promedio, nivel de actividad laboral y preferencias nutricionales básicas, **Then** el sistema almacena esos datos diferenciando lesiones pasadas de molestias activas actuales.
2. **Given** un usuario con varios objetivos deportivos en el año, **When** agrega una carrera principal (prioridad A) y una preparatoria (prioridad B), **Then** el sistema conserva el listado completo ordenado por fecha y prioridad sin sobrescribir metas previas.
3. **Given** un usuario eligiendo su motivación ("¿por qué entrenas?") y tono de guía preferido (cercano/motivacional, técnico/detallado o directo/al grano), **When** finaliza su perfil, **Then** ambas preferencias quedan disponibles para personalizar futuros mensajes y rutinas.

---

### User Story 4 - Contexto Opcional de Ciclo Menstrual (Priority: P3)

Una atleta que declaró sexo biológico femenino y desea considerarlo en la planificación de cargas puede activar de manera totalmente voluntaria y privada información básica sobre su ciclo menstrual (regularidad y duración aproximada o si utiliza seguimiento), pudiendo omitirlo o desactivarlo en cualquier momento.

**Why this priority**: Aporta personalización fisiológica valiosa para adaptar semanas de mayor carga o descarga sin imponerse a quien prefiera no compartirlo.

**Independent Test**: Se valida verificando que la sección solo aparece cuando el perfil declara sexo femenino, que es opcional completarla y que permite activar, modificar o desactivar el registro en cualquier momento.

**Acceptance Scenarios**:

1. **Given** un usuario cuyo sexo declarado no es femenino, **When** recorre los pasos de salud y perfil, **Then** el bloque de ciclo menstrual no se muestra.
2. **Given** una usuaria con sexo femenino declarado, **When** decide omitir la sección de ciclo menstrual, **Then** puede continuar y finalizar su configuración sin restricciones; si decide completarla, sus datos se guardan bajo su control exclusivo.

---

### Edge Cases

- ¿Qué ocurre si un usuario selecciona un mismo día de la semana tanto para fuerza como para running? El sistema lo permite (sesiones dobles o combinadas en un día), registrando ambos compromisos sin bloquear al usuario.
- ¿Qué ocurre si un usuario responde afirmativamente a una alerta médica preventiva durante el onboarding? El sistema activa la bandera de revisión médica recomendada, muestra un aviso claro de seguridad y permite guardar el perfil como referencia informativa sin generar promesas médicas.
- ¿Qué ocurre si el usuario cambia su nivel de experiencia de "avanzado" a "principiante" en medio de la edición? Las marcas avanzadas ya guardadas en su historial se conservan en su evolución aunque la interfaz simplifique las preguntas mostradas en el paso adaptativo.
- ¿Qué ocurre si un usuario cambia su sexo declarado desde femenino a otro valor después de haber activado ciclo menstrual? El dato deja de mostrarse en el flujo activo y no se exige en validaciones.
- ¿Qué ocurre si el usuario edita un paso offline o cierra la aplicación sin presionar "Continuar"? El borrador local conserva los cambios del paso en curso y los sincroniza al retomar o confirmar el paso.

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST incluir un cuestionario de seguridad médica preventiva (estilo PAR-Q con al menos 5 preguntas binarias de cribado cardiovascular/articular) y una bandera derivada que indique si requiere autorización médica previa.
- **FR-002**: El sistema MUST registrar de forma explícita y con marca temporal (`consent_accepted_at`) la aceptación de términos y el consentimiento para usar los datos del perfil en la personalización de entrenamientos antes de dar por completado el onboarding.
- **FR-003**: El sistema MUST almacenar los días específicos de la semana (`lunes` a `domingo`) disponibles para fuerza y para running, además de la franja horaria preferida (`mañana`, `mediodía`, `tarde`, `noche`) y la zona horaria del usuario.
- **FR-004**: El sistema MUST distinguir entre **molestias activas actuales** y **lesiones pasadas resueltas**, permitiendo registrar y ajustar molestias de forma directa en línea durante el onboarding sin botones intermedios redundantes.
- **FR-005**: El sistema MUST capturar contexto de historial deportivo (años entrenando), recuperación (horas y calidad promedio de sueño), ocupación diaria (sedentaria, mixta/de pie, físicamente demandante), nutrición básica (enfoque y restricciones alimentarias), motivación principal ("¿por qué entrenas?") y tono de comunicación preferido (`motivacional`, `técnico`, `directo`).
- **FR-006**: El sistema MUST permitir registrar múltiples eventos o carreras objetivo en una temporada con nombre/distancia, fecha estimada y nivel de prioridad (`A`, `B` o `C`), manteniendo compatibilidad con la meta principal del perfil.
- **FR-007**: El sistema MUST ofrecer registro opcional de contexto de ciclo menstrual visible únicamente cuando corresponda por sexo biológico declarado y bajo control voluntario del usuario.
- **FR-008**: El flujo móvil de onboarding MUST dividirse en pasos claros y desahogados (6 pasos cortos enfocando un tema por pantalla: `1. Sobre ti`, `2. Motivación y temporada`, `3. Tu semana y estilo de vida`, `4. Espacio y equipo`, `5. Salud, seguridad y molestias`, `6. Marcas adaptativas, resumen y consentimiento`).
- **FR-009**: El flujo de onboarding MUST implementar divulgación progresiva (adaptando la complejidad de las marcas físicas solicitadas según el nivel de experiencia declarado) y persistencia automática de borrador ante cierres inesperados entre pasos.
- **FR-010**: Todos los datos sensibles de salud, alertas médicas, consentimientos, eventos y borradores MUST mantenerse estrictamente aislados por propietario de cuenta.

### Key Entities

- **Perfil Extendido del Atleta**: Extiende el perfil base con motivación, tono preferido, años de entrenamiento, agenda real por día de semana, franja horaria, zona horaria, horas y calidad de sueño, nivel de actividad laboral, preferencias nutricionales, contexto opcional de ciclo menstrual, estado del cribado médico preventivo y marcas temporales de consentimiento.
- **Respuesta de Cribado Médico (PAR-Q)**: Conjunto de indicadores booleanos de seguridad previa (dolor torácico, mareos, diagnóstico cardíaco, restricción articular médica, otro impedimento) y bandera consolidada de precaución médica.
- **Evento / Carrera de Temporada**: Entidad asociada al usuario con distancia o tipo de prueba, nombre opcional, fecha objetivo y prioridad (`A` principal, `B` secundaria, `C` preparatoria).
- **Historial de Lesiones y Molestias**: Registro continuo de zonas sensibles activas o pasadas (incluyendo fecha de inicio, intensidad `0–10`, severidad y fecha de resolución cuando aplica).

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100% de los usuarios que completan el onboarding cuentan con cribado de seguridad médica evaluado, marca temporal de consentimiento registrada y días específicos de la semana configurados.
- **SC-002**: Un usuario principiante puede completar los 6 pasos del onboarding sin ver campos técnicos avanzados en menos de 4 minutos, manteniendo la densidad visual limpia con un solo eje temático por pantalla.
- **SC-003**: Cero pérdidas de progreso ante cierre de la aplicación a mitad de un paso gracias al guardado de borrador continuo.
- **SC-004**: El 100% de las molestias registradas durante el onboarding quedan guardadas en línea sin requerir acciones duplicadas ni pasos ambiguos.

---

## Assumptions

- Los mecanismos actuales de autenticación, catálogos internos de equipamiento/lesiones y registro histórico de evolución se conservan y extienden sin romper compatibilidad con los clientes existentes.
- La integración con modelos de lenguaje (parseo de notas libres, chat guiado, detección inteligente de alertas, vista previa de semana y reconocimiento de equipo por foto) y la tabla/catálogo de ejercicios se abordarán en especificaciones posteriores una vez consolidado este perfil v2.
- La conexión automática con Apple Health, Garmin o Strava queda diferida para una fase posterior de integraciones externas.
