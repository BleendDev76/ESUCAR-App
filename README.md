# ESUCAR - App móvil (DSY1105)

App Android en Kotlin + Jetpack Compose para la Escuela de Suboficiales de Carabineros.
Los estudiantes consultan material de estudio, registran su progreso y se comunican con el
docente; el docente responde, chatea y publica materiales con su archivo.

**Backend: Supabase** (Postgres + Auth + Storage + RLS) consumido con Retrofit/OkHttp.
**Room** es la caché local: la app abre y muestra lo último descargado aunque no haya
conexión.

> Estado: entrega E3 cerrada (18 nov 2026). APK release firmado, backend validado por
> API y flujos probados de punta a punta. Detalle en `docs/ESTADO_E3.md`.

## Qué hace cada rol

- **Estudiante:** asignaturas → unidades → materiales, marcar como estudiado (progreso
  propio), descargar el archivo y abrirlo sin conexión, ver sus descargas y
  notificaciones, consultar al docente y **chatear directo** con el docente de sus
  asignaturas.
- **Docente:** bandeja de consultas con filtros, responder, publicar materiales con
  archivo adjunto, editar/eliminar los existentes y **chatear** con sus estudiantes.

La sesión persiste entre reinicios (tokens en DataStore). **Cerrar sesión limpia los
tokens** y vuelve al login.

## Arquitectura

Sin framework de inyección: `ESUCARApplication` construye un `AppContainer` y decide en
arranque qué implementación usa la app. Si `SUPABASE_URL` y `SUPABASE_ANON_KEY` están
configuradas, el modo es **online**; si faltan, arranca en **modo demostración** con
Room y login local.

```mermaid
flowchart LR
    UI["Compose<br/>screens + components"] --> VM["ViewModel"]
    VM --> REPO["StudyRepository<br/>(interfaz)"]
    VM --> AUTH["AuthViewModel"]
    AUTH -->|online| SAR["SupabaseAuthRepository"]
    AUTH -->|demo| UR["UserRepository<br/>(PBKDF2 local)"]
    REPO -->|online| SSR["SupabaseStudyRepository"]
    REPO -->|demo| RSR["RoomStudyRepository"]
    SSR -->|lecturas Flow| RSR
    SSR -->|escrituras| SYNC["SupabaseSyncRepository"]
    SSR -->|401| SAR
    SYNC -->|upsert| RSR
    SYNC --> API["Retrofit / OkHttp"]
    API --> SB[("Supabase<br/>Postgres + RLS · Auth · Storage")]
    SS["SessionStore<br/>(DataStore)"] -.->|token en memoria| API
```

- **Lecturas:** siempre desde Room (`Flow`), así la UI es reactiva y funciona offline.
  `SupabaseStudyRepository` no lee la red para mostrar: delega en `RoomStudyRepository`.
- **Escrituras:** van a Supabase a través de `SupabaseSyncRepository`; el servidor aplica
  RLS y después se refresca Room.
- **Sincronización:** no se usa Realtime. Mientras hay sesión, `AppNavHost` llama a
  `sincronizar()` cada **30 s** y al entrar a las pantallas principales; trae cursos,
  unidades, materiales, consultas, progreso, notificaciones y chat directo. El chat
  directo además refresca cada **8 s** mientras está abierto.
- **Token vencido:** ante un 401, `SupabaseStudyRepository` renueva con el refresh token
  y reintenta una vez; si el refresh falla, `SessionStore` borra la sesión y la app vuelve
  al login.
- **Sesión:** `SessionStore` guarda rol, nombre, `userId` y tokens en DataStore y mantiene
  una copia en memoria porque el interceptor de OkHttp no puede suspender.
- **Archivos:** bucket privado `materials`; suben como `<unidad>/<uuid>-<nombre>` y se
  descargan a `filesDir/materials/` para abrirlos con `FileProvider` + visor del sistema.
- **Sin conexión:** `ConnectivityObserver` muestra el banner y las lecturas siguen saliendo
  de Room.
- **Notificaciones:** cada evento crea una fila en `notifications` (bandeja in-app) y, si
  el permiso está concedido (API 33+), una notificación del sistema con el canal
  `esucar_general`.
- **Seguridad:** toda la autorización vive en RLS. El rol se lee de `profiles` después del
  login, nunca de `user_metadata`.

### Flujo de una escritura

1. El ViewModel llama al método del `StudyRepository` (por ejemplo `enviarConsulta`).
2. `SupabaseStudyRepository` lo manda a `SupabaseSyncRepository`, que hace el `POST` a
   PostgREST y, para archivos, el `PUT` a Storage.
3. Supabase valida la sesión y las políticas RLS.
4. La siguiente sincronización trae el dato remoto y hace upsert en Room; la UI se
   actualiza sola porque observa el `Flow`.

## Estructura del proyecto

```
app/src/main/java/cl/duoc/esucar/
├── MainActivity.kt            una sola Activity, tema y NavHost raíz
├── ESUCARApplication.kt       Application + AppContainer (inyección manual)
├── core/
│   ├── connectivity/          ConnectivityObserver (banner sin conexión)
│   ├── notifications/         NotificadorSistema + AndroidNotificador
│   ├── security/              PasswordHasher (PBKDF2, modo demo)
│   └── time/                  formato de fechas compartido
├── data/
│   ├── local/                 Room: entidades, DAOs, relaciones, migraciones y semilla
│   ├── prefs/                 DataStore: rol, nombre, userId y tokens
│   ├── remote/                Supabase: config, cliente OkHttp, auth, sync y errores
│   │   ├── api/               interfaces Retrofit (Auth, PostgREST, Storage)
│   │   └── dto/               modelos @Serializable de las respuestas
│   └── repository/            StudyRepository, sus implementaciones y UserRepository
├── domain/model/              modelos de la UI, roles y cálculo de progreso
└── ui/
    ├── navigation/            rutas y grafos por rol (StudentNavHost, TeacherNavHost)
    ├── screens/               una carpeta por pantalla con su ViewModel
    ├── components/            header, pills, diálogos y formularios reutilizables
    ├── theme/                 colores, tipografía y formas
    └── util/                  utilidades de color
```

La dependencia va en un solo sentido: **UI → ViewModel → Repositorio → Datos**. Ninguna
capa inferior conoce Compose, y las pantallas no hablan con Retrofit ni con DAOs.

## Requisitos

- Android Studio con soporte para AGP 9.5.2 (Gradle 9.6.0 se descarga solo con el wrapper).
- **JDK 21** (el que trae Android Studio). El código compila con `sourceCompatibility 11`
  y desugaring.
- SDK de Android con la plataforma 37.1 instalada.
- `minSdk 24`, `targetSdk 36`, `compileSdk 37.1`.
- Un proyecto Supabase con `supabase/setup_completo.sql` ejecutado
  (ver `docs/SUPABASE_SETUP.md`).

## Configuración

Copie `.env.example` como `.env` y complete la URL y la clave pública del proyecto:

```properties
SUPABASE_URL=https://<proyecto>.supabase.co
SUPABASE_ANON_KEY=<anon / publishable key>
```

Android Studio sigue usando `local.properties` solo para la ruta local del SDK:

```properties
sdk.dir=C\:\\Users\\tu-usuario\\AppData\\Local\\Android\\Sdk
```

Gradle las expone como `BuildConfig.SUPABASE_URL` y `BuildConfig.SUPABASE_ANON_KEY`.

> **Nunca** uses la `service_role` key en la app. Esa clave salta RLS y solo debe
> existir en el panel de Supabase. La `anon`/`publishable` es pública por diseño:
> lo que protege los datos son las políticas RLS.

Sin credenciales la app arranca en **modo demostración**: los datos salen de `SeedData`
y el login es local (`UserRepository` + `PasswordHasher`). Es el comportamiento del
prototipo de la Evaluación 2.

## Cómo correr

```bash
./gradlew test assembleDebug     # Linux / macOS
gradlew.bat test assembleDebug   # Windows
./gradlew installDebug
```

También se puede usar **Run ▶** desde Android Studio.

Para la entrega, el APK firmado se genera con `gradlew.bat assembleRelease`; el paso a
paso y el manejo del KeyStore están en `docs/APK_FIRMADO.md`.

## Usuarios demo

Las cuentas demo se crean con las credenciales privadas del equipo. Las credenciales
actuales no se publican en este repositorio; consulta `docs/private/CREDENCIALES.txt`
solo en tu copia local autorizada.

Cualquier persona puede registrarse como **estudiante**. Para ser **docente** hay que
escribir el código de invitación: lo valida un trigger de Postgres, no el cliente.

## Tests

```bash
./gradlew test
```

- `PasswordHasherTest` (3): hash, verificación y salt distinto por usuario.
- `UserRepositoryTest` (4): registro, correo duplicado y login.
- `RoomStudyRepositoryTest` (4): progreso 7/19 = 37 %, notificaciones al enviar y responder,
  alternancia de descarga.
- `NotificadorSistemaTest` (3): notificación del sistema en los tres eventos.

Los fakes compartidos viven en `app/src/test/java/cl/duoc/esucar/testing/TestFakes.kt`.

## Decisiones que conviene saber antes de tocar código

- Las columnas de Room están **en inglés** y los modelos de dominio en español. El mapper
  del repositorio es la frontera; no renombrar columnas porque rompe bases ya instaladas.
- Room está en **versión 5** (tablas `courses`, `units`, `materials`, `messages`,
  `notifications`, `users` y `direct_messages`): migraciones `1→2` (tabla `users`), `2→3`
  (metadatos de archivo y `studentId` en mensajes), `3→4` (`pendingProgressUserId`) y `4→5`
  (`teacherId` en cursos y tabla `direct_messages`), todas en `AppDatabase`.
- Los `@Upsert` usan `INSERT ... ON CONFLICT DO UPDATE`. **No** se usa
  `OnConflictStrategy.REPLACE` en cursos/unidades porque REPLACE borra la fila y
  dispararía el `ON DELETE CASCADE`.
- El progreso **no se guarda como porcentaje**: se deriva de los materiales marcados y en
  remoto es una fila por material en `progress`. Lo mismo pasa con las descargas
  (`downloads`); en Room solo quedan las banderas `studied` y `downloaded` del dispositivo.
- Marcar un material como estudiado es **irreversible** desde la UI.
- En el chat directo el **estudiante inicia** la conversación; RLS solo deja al docente
  responder hilos que el estudiante ya abrió. Nadie puede leer conversaciones ajenas.
- Las claves de DataStore `role`, `userName`, `accessToken`, `refreshToken` y
  `supabaseUserId` no se renombran: hay sesiones guardadas.
- El hash local de contraseñas (modo demo) es PBKDF2-HMAC-SHA1 con 150 000 iteraciones.

## Documentación

- `docs/SUPABASE_SETUP.md` - crear el proyecto, ejecutar el SQL y desactivar la
  confirmación de correo.
- `docs/E3_PLAN.md` - rúbrica, arquitectura, modelo de datos, demo y checklist.
- `docs/ESTADO_E3.md` - estado real de la entrega, pruebas de punta a punta y pendientes.
- `docs/COMPARACION_PROFESOR.md` - equivalencias con el proyecto `AppProductos` del
  profesor y respuestas para la defensa.
- `docs/APK_FIRMADO.md` - KeyStore, firma release y verificación con `apksigner`.
- `supabase/setup_completo.sql` - esquema + seed listos para pegar en el SQL Editor.
- `supabase/schema.sql` - esquema, RLS, triggers y bucket.
- `supabase/seed.sql` - 3 asignaturas, 9 unidades y 19 materiales de ejemplo.
