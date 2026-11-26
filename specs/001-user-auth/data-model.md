# Data Model: User Accounts & Authentication

**Feature**: `001-user-auth` | **Date**: 2026-11-26

## Entities

### `User` (tabla `users`)

Representa la cuenta de identidad y acceso de una persona en `kallpaTrain`.

| Campo | Tipo Python / SQLAlchemy | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | `Mapped[uuid.UUID]` | `primary_key=True`, `default=uuid.uuid4` | Identificador único global no secuencial. |
| `email` | `Mapped[str]` | `String(255)`, `unique=True`, `index=True`, `nullable=False` | Correo electrónico normalizado en minúsculas. |
| `hashed_password` | `Mapped[str \| None]` | `String(255)`, `nullable=True` | Hash Argon2id; `NULL` permitido para futuras cuentas OAuth. |
| `full_name` | `Mapped[str \| None]` | `String(120)`, `nullable=True` | Nombre visible opcional. |
| `role` | `Mapped[UserRole]` | `Enum(UserRole, name="user_role")`, `default=UserRole.USER`, `nullable=False` | Rol de acceso (`user` o `admin`). |
| `is_active` | `Mapped[bool]` | `default=True`, `nullable=False` | Bandera de estado de cuenta (baja lógica/suspensión). |
| `created_at` | `Mapped[datetime]` | `DateTime(timezone=True)`, `server_default=func.now()`, `nullable=False` | Marca temporal de creación en UTC. |
| `updated_at` | `Mapped[datetime]` | `DateTime(timezone=True)`, `server_default=func.now()`, `onupdate=func.now()`, `nullable=False` | Marca temporal de última actualización. |

### Enum `UserRole`

- `USER = "user"` — Usuario estándar de la aplicación móvil.
- `ADMIN = "admin"` — Administrador operativo con acceso a gestión básica de cuentas.

## Validation Rules (Domain / Schema)

- `email`: obligatorio, formato válido de correo (`EmailStr`), normalizado con `.strip().lower()`.
- `password` (entrada de registro): obligatorio en registro clásico, mínimo 8 caracteres (máximo razonable 128 para evitar abuso de hashing).
- `full_name`: opcional, recortado con `.strip()`, longitud máxima 120 caracteres.
- `role` e `is_active`: nunca aceptados en `UserCreate` ni `UserUpdate` (auto-servicio).

## State Transitions (`is_active`)

- **Registro público**: nace con `is_active = True`, `role = UserRole.USER`.
- **Desactivación administrativa**: `True -> False` mediante acción de un `ADMIN` sobre otro usuario (`target.id != admin.id`). Bloquea nuevos inicios de sesión y peticiones protegidas existentes.
- **Reactivación administrativa**: `False -> True` mediante acción de un `ADMIN`. Restaura el acceso del usuario.
