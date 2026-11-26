# Research & Technical Decisions: User Accounts & Authentication

**Feature**: `001-user-auth` | **Date**: 2026-11-26

## 1. Hashing de contraseñas: `pwdlib[argon2]`

- **Decision**: Usar `pwdlib` (`PasswordHash.recommended()`, algoritmo Argon2id) siguiendo la documentación oficial vigente de FastAPI.
- **Rationale**: `passlib` presenta problemas de mantenimiento y advertencias de compatibilidad en Python 3.12+/bcrypt reciente; FastAPI recomienda oficialmente `pwdlib[argon2]`. Además, se incluye verificación contra un hash dummy cuando el correo no existe o no tiene contraseña local para mitigar ataques de temporización (*timing attacks*).
- **Alternatives considered**: `passlib[bcrypt]` (descartado por obsolescencia en Python 3.12+), `bcrypt` directo (requiere más boilerplate que `pwdlib`).

## 2. Tokens JWT: `PyJWT`

- **Decision**: Usar `PyJWT` (`jwt.encode` / `jwt.decode` con `HS256` por defecto configurable en `Settings`).
- **Rationale**: Es la librería actualmente recomendada en los tutoriales oficiales de seguridad de FastAPI, ligera y sin dependencias C heredadas problemáticas como `python-jose`.
- **Alternatives considered**: `python-jose` (descartado por mantenimiento estancado y recomendación explícita de FastAPI hacia `PyJWT`).

## 3. Clave primaria UUID en SQLAlchemy 2.0 + PostgreSQL

- **Decision**: Definir `id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)`.
- **Rationale**: SQLAlchemy 2.0 mapea `uuid.UUID` de forma nativa a `sqlalchemy.types.Uuid()`, generando columnas `UUID` nativas en PostgreSQL (`psycopg`) y asegurando compatibilidad limpia con SQLite si se usa en pruebas unitarias aisladas.
- **Alternatives considered**: `sqlalchemy.dialects.postgresql.UUID` específico de Postgres (descartado para no acoplar pruebas locales con motores en memoria), `int` autoincremental (descartado por regla constitucional para datos sensibles).

## 4. Payload de Login (`/auth/login`)

- **Decision**: Usar cuerpo JSON (`LoginRequest`: `email`, `password`) en `POST /auth/login` con esquema `HTTPBearer` o `OAuth2PasswordBearer` para extraer el header `Authorization: Bearer <token>`.
- **Rationale**: La aplicación cliente principal es Flutter (móvil), donde enviar JSON es estándar, tipado y consistente con `/auth/register`. En Swagger UI, `HTTPBearer` permite pegar directamente el token JWT emitido por `/auth/login`.
- **Alternatives considered**: `OAuth2PasswordRequestForm` (`application/x-www-form-urlencoded` con campo `username`, menos natural para clientes móviles que autentican por `email`).

## 5. Normalización de Email y Seguridad de Registro

- **Decision**: Validar formato con `EmailStr` (`pydantic[email]` / `email-validator`) y normalizar en servicio (`email.strip().lower()`) antes de consultar o guardar.
- **Rationale**: Garantiza unicidad real independiente de mayúsculas/minúsculas tanto en PostgreSQL como en pruebas.
- **Alternatives considered**: Índice funcional `LOWER(email)` únicamente en PostgreSQL (complementario a futuro, pero normalizar en aplicación garantiza consistencia en cualquier entorno).
