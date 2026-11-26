# Quickstart Validation: User Accounts & Authentication

**Feature**: `001-user-auth` | **Spec**: [spec.md](file:///c:/Users/matia/OneDrive/Desktop/kallpaTrain/specs/001-user-auth/spec.md)

## Prerrequisitos

1. Entorno virtual activo en `backend/.venv` con dependencias instaladas (`PyJWT`, `pwdlib[argon2]`, `email-validator` además de las base).
2. Archivo `backend/.env` configurado (para pruebas integradas contra PostgreSQL local) o suite `pytest` usando la fixture de base de datos de pruebas.

## Escenarios de validación

### 1. Validación automatizada (`pytest`)
Desde `backend/`:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

**Resultado esperado**:
- Pruebas de salud existentes (`tests/test_health.py`) en verde.
- Pruebas de autenticación (`tests/test_auth.py`): registro exitoso, rechazo de correo duplicado (incluyendo mayúsculas), login válido con JWT, rechazo de contraseña incorrecta y rechazo de cuenta inactiva.
- Pruebas de usuarios (`tests/test_users.py`): consulta y edición de `/users/me`, bloqueo sin token (`401`), bloqueo de `/users` para rol `user` (`403`), listado y desactivación válida para rol `admin`, y rechazo de auto-desactivación administrativa.

### 2. Validación manual en Swagger UI (`/docs`)
1. Levantar la API desde `backend/`:
   ```powershell
   .\.venv\Scripts\uvicorn.exe app.main:app --reload
   ```
2. Abrir `http://localhost:8000/docs`.
3. Ejecutar `POST /auth/register` y confirmar respuesta `201` sin `hashed_password`.
4. Ejecutar `POST /auth/login` y autorizar Swagger con el `access_token` devuelto.
5. Ejecutar `GET /users/me` y `PATCH /users/me` confirmando que reflejan el usuario autenticado.
6. Verificar que `GET /users` responde `403` con un usuario estándar y `200` con un usuario `admin`.
