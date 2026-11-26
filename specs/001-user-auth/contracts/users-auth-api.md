# API Contracts: User Accounts & Authentication

**Base prefix**: `/api/v1` (o `/auth` y `/users` según montaje en `app/main.py`; recomendado prefijar routers con `/auth` y `/users` o agrupar bajo `/api/v1` consistentemente). En este contrato se muestra la ruta relativa del recurso:

---

## 1. Auth Endpoints (`/auth`)

### `POST /auth/register`
Registra un nuevo usuario estándar (`role = "user"`).

- **Auth**: Pública
- **Request Body (`application/json`)**:
  ```json
  {
    "email": "ana@example.com",
    "password": "Password123!",
    "full_name": "Ana Torres"
  }
  ```
- **Responses**:
  - `201 Created`: `UserPublic` (`id`, `email`, `full_name`, `role`, `is_active`, `created_at`, `updated_at`) — **sin `hashed_password`**.
  - `409 Conflict`: El correo ya está registrado.
  - `422 Unprocessable Entity`: Validación de esquema fallida.

### `POST /auth/login`
Autentica credenciales locales y emite un JWT de acceso.

- **Auth**: Pública
- **Request Body (`application/json`)**:
  ```json
  {
    "email": "ana@example.com",
    "password": "Password123!"
  }
  ```
- **Responses**:
  - `200 OK`:
    ```json
    {
      "access_token": "<jwt>",
      "token_type": "bearer"
    }
    ```
  - `401 Unauthorized`: Credenciales inválidas o cuenta sin contraseña local.
  - `403 Forbidden`: Cuenta inactiva (`is_active == false`).

---

## 2. User Endpoints (`/users`)

### `GET /users/me`
Devuelve los datos públicos del usuario autenticado.

- **Auth**: Bearer JWT (`CurrentUser` activo)
- **Responses**:
  - `200 OK`: `UserPublic`
  - `401 Unauthorized`: Token ausente, inválido o expirado.
  - `403 Forbidden`: Usuario inactivo.

### `PATCH /users/me`
Actualiza campos básicos permitidos del propio usuario (`full_name`).

- **Auth**: Bearer JWT (`CurrentUser` activo)
- **Request Body (`application/json`)**:
  ```json
  {
    "full_name": "Ana Torres Gómez"
  }
  ```
- **Responses**:
  - `200 OK`: `UserPublic`
  - `401 Unauthorized` / `403 Forbidden`

### `GET /users`
Lista usuarios registrados con paginación simple.

- **Auth**: Bearer JWT (`AdminUser`: `role == "admin"` y `is_active == true`)
- **Query Params**: `offset: int = 0` (`>= 0`), `limit: int = 20` (`1..100`)
- **Responses**:
  - `200 OK`: `list[UserPublic]`
  - `401 Unauthorized`
  - `403 Forbidden`: Usuario sin rol `admin`.

### `PATCH /users/{user_id}/status`
Activa o desactiva la cuenta de un usuario.

- **Auth**: Bearer JWT (`AdminUser`)
- **Path Params**: `user_id: UUID`
- **Request Body (`application/json`)**:
  ```json
  {
    "is_active": false
  }
  ```
- **Responses**:
  - `200 OK`: `UserPublic`
  - `400 Bad Request`: Un administrador intenta desactivarse a sí mismo.
  - `403 Forbidden`: Usuario sin rol `admin`.
  - `404 Not Found`: Usuario no encontrado.
