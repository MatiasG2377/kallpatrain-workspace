<!--
Sync Impact Report:
- Version change: template -> 1.0.0 (initial ratification)
- Modified principles: N/A (initial creation from template)
- Added sections:
  - Core Principles (I-V)
  - Restricciones Tecnológicas y de Datos
  - Flujo de Desarrollo con Spec Kit
  - Governance
- Removed sections: None
- Follow-up TODOs: None
-->

# kallpaTrain Constitution

## Core Principles

### I. Arquitectura Desacoplada Multi-Repositorio

El proyecto `kallpaTrain` se organiza en tres repositorios independientes: raíz (`kallpatrain-workspace` para documentación transversal, infraestructura local y especificaciones en `specs/`), backend (`kallpatrain-api` en `backend/`) y aplicación móvil (`kallpatrain-mobile` en `app/`). La aplicación móvil MUST comunicarse exclusivamente mediante la API REST JSON del backend y MUST NOT acceder directamente a la base de datos.

### II. Capas Limpias y Code First en Backend

El backend en FastAPI MUST mantener la separación estricta de responsabilidades: `routers/` (controladores HTTP delgados), `services/` (lógica de negocio y acceso a datos), `models/` (tablas ORM en SQLAlchemy 2.0 con `DeclarativeBase`, `Mapped` y `mapped_column`) y `schemas/` (contratos Pydantic v2 separados de los modelos ORM). Todos los modelos ORM MUST registrarse en `app/db/base.py` para soportar evolución **Code First** con migraciones versionadas en Alembic.

### III. Identificadores UUID y Seguridad por Defecto

Todas las tablas principales o que almacenen datos sensibles (incluyendo `users`, perfiles y sesiones) MUST usar `UUID` (`uuid.UUID` mapeado al tipo nativo `UUID` de PostgreSQL) como clave primaria; los enteros autoincrementales solo se permiten en catálogos internos sin datos sensibles. La autenticación MUST emitirse mediante JWT propio del backend, manteniendo `hashed_password` nullable en `users` para habilitar proveedores OAuth externos (Google/Apple) a futuro. La autorización MUST validar propiedad del recurso (`resource.user_id == current_user.id`) y roles simples (`user`, `admin`), evitando RBAC granular salvo necesidad explícita.

### IV. Simplicidad y Evolución Incremental (YAGNI)

Cada módulo MUST construirse con el alcance mínimo funcional y verificable, evitando tablas, capas o abstracciones especulativas antes de necesitarlas (por ejemplo, tablas de refresh tokens o permisos granulares hasta que el producto los exija). Toda nueva capacidad funcional MUST contar primero con su especificación en `specs/` antes de pasar a diseño técnico e implementación.

### V. Calidad Verificable y Gestión Segura de Secretos

Los endpoints y reglas de negocio críticas MUST contar con pruebas automatizadas (`pytest` en `backend/` y `flutter test` en `app/`) que pasen antes de considerar una tarea terminada. Ningún repositorio MUST versionar archivos `.env` reales ni credenciales; toda variable requerida MUST declararse en `.env.example` y cargarse mediante configuración tipada (`pydantic-settings` o `--dart-define`).

## Restricciones Tecnológicas y de Datos

- **Backend (`backend/`)**: Python 3.12+, FastAPI, SQLAlchemy 2.x, `psycopg`, Alembic y PostgreSQL 16.
- **Aplicación móvil (`app/`)**: Flutter (Dart) multiplataforma sin dependencia de entrenadores humanos, orientada a conocimiento previo del usuario y conexión con IA.
- **Trazabilidad**: El repositorio raíz conserva las especificaciones, planes y tareas generados con Spec Kit bajo `.specify/` y `specs/`.

## Flujo de Desarrollo con Spec Kit

1. Toda nueva funcionalidad inicia en la raíz con `/speckit-specify` (requisitos agnósticos de implementación), seguido opcionalmente de `/speckit-clarify`.
2. El diseño técnico y el desglose se documentan con `/speckit-plan` y `/speckit-tasks` antes de escribir código de producción.
3. La implementación (ya sea guiada manualmente o asistida con `/speckit-implement`) MUST respetar las convenciones de esta constitución y validar con pruebas automatizadas.

## Governance

Esta constitución prevalece sobre cualquier decisión técnica ad-hoc en los tres repositorios de `kallpaTrain`. Cualquier cambio que añada o modifique principios MUST actualizar este documento, incrementar su versión semántica y registrar la fecha de enmienda:

- **MAJOR**: Eliminación o redefinición incompatible de principios existentes.
- **MINOR**: Incorporación de un nuevo principio o ampliación material de reglas.
- **PATCH**: Aclaraciones, redacción o ajustes menores sin impacto normativo.

**Version**: 1.0.0 | **Ratified**: 2026-11-26 | **Last Amended**: 2026-11-26
