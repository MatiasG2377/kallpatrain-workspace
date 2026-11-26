# Guía de Despliegue — kallpaTrain

Esta guía describe los pasos recomendados para desplegar **PostgreSQL**, el **Backend (FastAPI)** y la **App móvil (Flutter)**.

---

## 1. Base de Datos (PostgreSQL)

### Opción A: PostgreSQL Gestionado (Recomendado para producción)

Puedes usar proveedores como Neon, Supabase, Railway, Render o AWS RDS.

1. Crea una base de datos PostgreSQL 16+.
2. Obtén la cadena de conexión en formato compatible con SQLAlchemy + `psycopg` v3:
   ```text
   postgresql+psycopg://<usuario>:<password>@<host>:<puerto>/<nombre_bd>?sslmode=require
   ```
3. Configura esa cadena en la variable `DATABASE_URL` del backend.

### Opción B: Contenedor Docker en VPS

En un servidor con Docker y Docker Compose:

```bash
cp .env.example .env
# Edita .env con contraseñas seguras antes de iniciar
docker compose up -d postgres
```

> Asegúrate de no exponer el puerto `5432` públicamente en el firewall del servidor si la API corre en la misma red privada.

---

## 2. Backend (FastAPI)

El repositorio `backend/` incluye un `Dockerfile` listo para producción.

### Despliegue con Docker (Render, Railway, Fly.io, Cloud Run o VPS)

1. Construye la imagen desde `backend/`:
   ```bash
   docker build -t kallpatrain-backend .
   ```
2. Ejecuta el contenedor inyectando las variables de entorno:
   ```bash
   docker run -d \
     --name kallpatrain-api \
     -p 8000:8000 \
     -e ENVIRONMENT=production \
     -e DEBUG=false \
     -e DATABASE_URL="postgresql+psycopg://user:pass@host:5432/kallpatrain?sslmode=require" \
     -e CORS_ORIGINS='["https://tu-dominio.com"]' \
     kallpatrain-backend
   ```
3. Ejecuta las migraciones de base de datos (una vez configurado Alembic):
   ```bash
   alembic upgrade head
   ```
4. Verifica el estado del servicio:
   ```bash
   curl https://tu-api.com/health
   ```

### Checklist Pre-Producción del Backend

- [ ] `DEBUG=false` en producción.
- [ ] `CORS_ORIGINS` restringido a los orígenes autorizados.
- [ ] `DATABASE_URL` con SSL habilitado (`sslmode=require`) cuando la BD sea externa.
- [ ] HTTPS terminado en el proxy inverso / balanceador (Nginx, Caddy, Cloudflare o plataforma PaaS).

---

## 3. App Móvil (Flutter)

La URL de la API se inyecta en tiempo de compilación mediante `--dart-define`:

```text
API_BASE_URL=https://tu-api.com
```

### Android (APK / App Bundle para Google Play)

1. Configura la firma de release en `android/key.properties` y `android/app/build.gradle.kts` (ver documentación oficial de Flutter).
2. Genera el App Bundle (`.aab`) para Google Play:
   ```bash
   cd app
   flutter build appbundle --release --dart-define=API_BASE_URL=https://tu-api.com
   ```
   O un APK para distribución directa/pruebas:
   ```bash
   flutter build apk --release --dart-define=API_BASE_URL=https://tu-api.com
   ```
3. Artefactos generados en:
   - `build/app/outputs/bundle/release/app-release.aab`
   - `build/app/outputs/flutter-apk/app-release.apk`

### iOS (IPA para App Store / TestFlight)

> Requiere macOS con Xcode configurado y cuenta de Apple Developer.

1. Instala dependencias de CocoaPods si aplica y verifica firma en Xcode (`ios/Runner.xcworkspace`).
2. Compila el archivo IPA:
   ```bash
   cd app
   flutter build ipa --release --dart-define=API_BASE_URL=https://tu-api.com
   ```
3. Sube el `.ipa` generado en `build/ios/ipa/` mediante **Transporter** o Xcode Organizer a App Store Connect.
