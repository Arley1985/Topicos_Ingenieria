## CanchaYa · API Backend

API para gestionar reservas de canchas deportivas. Construida con `NestJS` 11, `TypeORM` y `PostgreSQL`. Incluye autenticación JWT, control de roles (`ADMIN`, `CUSTOMER`), integración con Google Places, notificaciones y estadísticas.

### Requisitos

- `Node.js` 20+
- `npm` 10+
- `PostgreSQL` 14+

### Instalación y arranque

1. Instalar dependencias:

   ```bash
   npm install
   ```

2. Configurar variables de entorno (crear `.env` a partir de `env.example`):

   ```env
   NODE_ENV=development
   PORT=3000

   DB_HOST=localhost
   DB_PORT=5432
   DB_USERNAME=postgres
   DB_PASSWORD=postgres
   DB_NAME=cancha_ya
   DB_SSL=false

   JWT_ACCESS_SECRET=change-me-access
   JWT_ACCESS_EXPIRES_IN=15m
   JWT_REFRESH_SECRET=change-me-refresh
   JWT_REFRESH_EXPIRES_IN=7d

   GOOGLE_MAPS_API_KEY=tu-clave-de-google-maps-aqui

   # Opcional: semillas para usuario admin inicial
   ADMIN_EMAIL=admin@canchaya.com
   ADMIN_PASSWORD=admin123
   ```

3. Crear el esquema y migraciones:

   ```bash
   npm run migration:run
   ```

4. Levantar el servidor:

   ```bash
   # desarrollo
   npm run start:dev

   # producción
   npm run build && npm run start:prod
   ```

### Scripts útiles

| Script                        | Descripción                                                     |
| ---------------------------- | ---------------------------------------------------------------- |
| `npm run start`              | Inicia la app sin watch                                          |
| `npm run start:dev`          | Inicia la app con recarga automática                             |
| `npm run build`              | Compila TypeScript a JavaScript en `dist/`                       |
| `npm run lint`               | Ejecuta ESLint                                                   |
| `npm run test`               | Pruebas unitarias (Jest)                                         |
| `npm run test:e2e`           | Pruebas end-to-end                                               |
| `npm run typeorm`            | CLI de TypeORM con `typeorm.config.ts`                           |
| `npm run migration:run`      | Aplica migraciones pendientes                                    |
| `npm run migration:revert`   | Revierte la última migración                                     |
| `npm run migration:generate` | Genera una migración en `src/database/migrations`                |
| `npm run create:admin`       | Crea usuario `ADMIN` usando `.env`                               |
| `npm run verify:admin`       | Verifica existencia de usuario `ADMIN`                           |
| `npm run update:admin-password` | Actualiza la contraseña del `ADMIN`                           |
| `npm run test:password`      | Prueba utilidades de contraseña                                  |

### Arquitectura y módulos

- `v1` es el prefijo global para todas las rutas (ver `src/main.ts`).
- Pipes globales `ValidationPipe` con conversión implícita y whitelisting.
- Transformadores para valores decimales (precios y coordenadas).

Módulos principales (`src/modules/`):
- `auth`: registro, login, refresh y perfil.
- `users`: gestión de usuarios y roles.
- `venues`: escenarios deportivos, alta y consulta (incluye `placeId`).
- `courts`: canchas y horarios; cálculo de disponibilidad.
- `bookings`: reservas, estados y validaciones de solapamiento.
- `places`: integración con Google Places y geocoding.
- `notifications`: entidad y servicio para notificaciones.
- `statistics`: métricas básicas de uso.

### Endpoints de ejemplo

- `POST /v1/auth/register`
- `POST /v1/auth/login`
- `POST /v1/auth/refresh`
- `GET  /v1/auth/profile` (requiere JWT)
- `GET  /v1/venues`
- `GET  /v1/courts/:id/availability`
- `POST /v1/bookings`
- `GET  /v1/places/nearby`
- `GET  /v1/statistics`

### Base de datos y migraciones

- La migración inicial habilita `pgcrypto` y usa `gen_random_uuid()` para claves `UUID`.
- Configuración de TypeORM en `typeorm.config.ts` con soporte para entorno TS/JS.
- Generar nuevas migraciones basadas en entidades:

  ```bash
  npm run migration:generate -- nombre-de-la-migracion
  ```

### Seguridad

- Autenticación JWT (`access` y `refresh`).
- `JwtAuthGuard` para rutas protegidas y `RolesGuard` para recursos administrativos.

### Calidad y pruebas

- Estilo: ESLint + Prettier.
- Pruebas: Jest (`npm run test`, `npm run test:e2e`).

### Despliegue

- Usar `npm run build` y `npm run start:prod` con `.env` apropiado.
- Establecer `DB_SSL=true` cuando la base de datos requiera SSL.

### Licencia

`UNLICENSED` (ver `package.json`).

### Próximos pasos sugeridos

- Exponer documentación con Swagger (`/docs`).
- Añadir notificaciones por correo/push al confirmar reservas.
- Integrar pagos externos si aplica al negocio.













# CanchayApp

Aplicación Flutter para la gestión y reserva de escenarios deportivos. Funciona en Android, iOS, Web y Escritorio (Windows, macOS, Linux).

## Características

- Autenticación: inicio de sesión y registro
- Mapa interactivo con Google Maps (ubicación del usuario y detalle de escenarios)
- Reservas: listado, detalle y mis reservas
- Notificaciones de actividad
- Perfil: edición, cambio de contraseña y ajustes de tema
- Modo administrador: registro y edición de escenarios, gestión de canchas y horarios, estadísticas
- Enrutamiento con `go_router` y estado con `flutter_riverpod`

## Tecnologías y dependencias

- Flutter (Dart ^3.9.2)
- Estado: `flutter_riverpod`
- Enrutamiento: `go_router`
- HTTP: `dio` con interceptores y `flutter_secure_storage`
- Serialización: `json_serializable` + `build_runner`
- Mapas y ubicación: `google_maps_flutter`, `google_maps_flutter_web`, `geolocator`
- Configuración: `flutter_dotenv`, `shared_preferences`, `intl`, `google_fonts`

## Requisitos

- Flutter SDK instalado y configurado
- Backend accesible vía REST en `API_BASE_URL`
- Clave de Google Maps (`GOOGLE_MAPS_API_KEY`)

## Configuración

1. Variables de entorno (`.env` en la raíz, ya incluido como asset):
   ```env
   API_BASE_URL=http://localhost:3000/v1
   GOOGLE_MAPS_API_KEY=TU_CLAVE_DE_GOOGLE_MAPS
   ```
2. Web: el archivo `web/index.html` carga el script de Google Maps. Reemplaza la clave por la tuya.
3. No compartas tu clave pública. Usa variables de entorno y evita commitearlas.

## Uso

- Instalar dependencias:
  ```bash
  flutter pub get
  ```
- Ejecutar en dispositivo/plataforma:
  ```bash
  flutter run
  ```
  Ejemplos:
  - Web: `flutter run -d chrome`
  - Windows: `flutter run -d windows`
  - Android (emulador): `flutter run -d emulator-5554`

- Generar código de modelos (json_serializable):
  ```bash
  dart run build_runner build --delete-conflicting-outputs
  ```

## Estructura principal

- `lib/src/core/`
  - `config/app_config.dart`: lectura de `.env` (API y Google Maps)
  - `network/dio_client.dart`: cliente HTTP y tokens en SecureStorage
  - `router/app_router.dart`: rutas y protección según autenticación/rol
  - `theme/`: colores y temas
  - `utils/`: utilidades (formatters)
- `lib/src/features/`
  - `auth/`: login, registro y modelo de usuario
  - `bookings/`: pantallas y detalle de reservas
  - `venues/`: gestión de escenarios y canchas (admin)
  - `map/`: pantalla del mapa y detalle de lugares
  - `notifications/`: repositorio, modelo y pantalla
  - `profile/`: perfil, ajustes, ayuda y términos
  - `statistics/`: estadísticas (admin)
- `assets/`: imágenes e íconos
- `test/`: pruebas de widgets

## Rutas clave

- Autenticación: `/auth/login`, `/auth/register`
- Home/Mapa: `/home`
- Reservas: `/bookings`, `/bookings/:id`
- Notificaciones: `/notifications`
- Perfil: `/profile` (+ subrutas: `edit`, `change-password`, `theme`, `help`, `terms`)
- Administrador: `/admin/venues` y subrutas para registro/edición de canchas y horarios

## Notas de seguridad

- Los tokens se guardan en `FlutterSecureStorage` y se adjuntan en cada solicitud.
- En respuesta `401`, se limpian tokens para forzar nueva autenticación.
- Mantén tus claves fuera del control de versiones.

## Construcción

- Android: `flutter build apk`
- iOS (macOS): `flutter build ios`
- Web: `flutter build web`
- Windows: `flutter build windows`

## Pruebas

- Ejecutar pruebas:
  ```bash
  flutter test
  ```

## Licencia

Proyecto privado. Uso interno.
