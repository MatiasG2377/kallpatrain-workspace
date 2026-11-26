# Quickstart Validation: User Onboarding & Hybrid Athlete Profile

## Validación automatizada (`pytest`)

Desde `backend/`:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Debe pasar toda la suite existente (`test_health.py`) más `test_auth.py`, `test_users.py` y `test_onboarding.py` validando:
- Inicialización automática y actualización progresiva de `/users/me/profile` y `/users/me/onboarding`.
- Catálogos `/catalogs/equipment` y `/catalogs/injuries` poblados idempotente y automáticamente.
- Reemplazo de equipamiento en `/users/me/equipment` y rechazo de IDs inexistentes.
- CRUD completo de `/users/me/limitations` (escala 0–10, resolución lógica, aislamiento entre usuarios).
- Creación, listado y eliminación de `/users/me/metrics` con aislamiento entre usuarios.

## Validación contra PostgreSQL local

1. Aplicar migración Alembic: `.\.venv\Scripts\alembic.exe upgrade head`
2. Levantar servidor: `.\.venv\Scripts\uvicorn.exe app.main:app --reload`
3. Probar en `http://localhost:8000/docs` el flujo de registro → login → catálogos → onboarding completo.
