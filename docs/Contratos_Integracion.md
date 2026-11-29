# Contratos de integración

Contratos vigentes de la base local. Cualquier feature que consuma datos debe usar estos modelos e interfaces; si necesita un campo nuevo, se agrega sin renombrar ni borrar los existentes.

## Modelos

Paquete: `mx.trekko.app.data.model`

### UserProfile

| Campo | Tipo | Valor por defecto | Notas |
|---|---|---|---|
| `uid` | `String` | `""` | ID del usuario en Auth |
| `nombre` | `String` | `""` | Nombre visible |
| `correo` | `String` | `""` | Correo normalizado |
| `modo` | `String` | `"explorador"` | Modo de uso |
| `savedIds` | `List<String>` | `emptyList()` | IDs favoritos con prefijo `poi-` o `route-` |
| `fechaCreacion` | `Long` | `0L` | Epoch en milisegundos |
| `fechaActualizacion` | `Long` | `0L` | Epoch en milisegundos |

### Category

| Campo | Tipo | Valor por defecto |
|---|---|---|
| `id` | `String` | `""` |
| `nombre` | `String` | `""` |
| `icono` | `String` | `""` |
| `orden` | `Int` | `0` |
| `activo` | `Boolean` | `true` |

### Municipality

| Campo | Tipo | Valor por defecto |
|---|---|---|
| `id` | `String` | `""` |
| `nombre` | `String` | `""` |
| `latitud` | `Double` | `0.0` |
| `longitud` | `Double` | `0.0` |
| `estado` | `String` | `""` |
| `activo` | `Boolean` | `true` |
| `orden` | `Int` | `0` |

### Poi

| Campo | Tipo | Valor por defecto | Notas |
|---|---|---|---|
| `id` | `String` | `""` | ID estable |
| `nombre` | `String` | `""` | |
| `categoriaId` | `String` | `""` | Referencia a `categories` |
| `municipioId` | `String` | `""` | Referencia a `municipalities` |
| `descripcion` | `String` | `""` | |
| `direccion` | `String` | `""` | |
| `latitud` | `Double` | `0.0` | |
| `longitud` | `Double` | `0.0` | |
| `horario` | `String` | `""` | Texto libre |
| `costo` | `Double` | `0.0` | Pesos mexicanos |
| `unidadCosto` | `String` | `"promedio"` | `promedio`, `/ persona`, `/ noche`, `/ grupo`, `Gratis` |
| `duracionEstimadaMin` | `Int` | `0` | Minutos; hospedaje = 0 |
| `telefono` | `String` | `""` | |
| `whatsapp` | `String` | `""` | |
| `fotos` | `List<String>` | `emptyList()` | URLs o rutas |
| `calificacion` | `Double` | `0.0` | 0–5; 0 = sin calificación |
| `autorNombre` | `String` | `""` | Vacío si no aplica |
| `autorHandle` | `String` | `""` | `@usuario` o vacío |
| `publicado` | `Boolean` | `true` | Visibilidad en catálogo |
| `destacado` | `Boolean` | `false` | Alimenta Inicio |
| `creadoEn` | `Long` | `0L` | |
| `actualizadoEn` | `Long` | `0L` | |

> Los hospedajes son `Poi` con `categoriaId = "hospedaje"`; no tienen colección propia.

### ItineraryStop

| Campo | Tipo | Valor por defecto | Notas |
|---|---|---|---|
| `poiId` | `String` | `""` | POI de la parada |
| `dia` | `Int` | `1` | Día del recorrido |
| `orden` | `Int` | `0` | Orden dentro del día |
| `horaInicio` | `String` | `"09:00"` | Formato `HH:mm` |
| `duracionMin` | `Int` | `0` | Duración de la parada |
| `costo` | `Double` | `0.0` | Costo de la parada |
| `poiNombre` | `String` | `""` | Snapshot del nombre |
| `poiDescripcion` | `String` | `""` | Snapshot de la descripción |
| `poiFoto` | `String` | `""` | Snapshot de la foto |
| `latitud` | `Double` | `0.0` | Snapshot de la ubicación |
| `longitud` | `Double` | `0.0` | Snapshot de la ubicación |
| `nota` | `String` | `""` | Nota opcional |

### Route

| Campo | Tipo | Valor por defecto | Notas |
|---|---|---|---|
| `id` | `String` | `""` | ID estable `route-<slug>` |
| `titulo` | `String` | `""` | |
| `descripcion` | `String` | `""` | |
| `categoriaId` | `String` | `""` | |
| `municipioId` | `String` | `""` | |
| `dias` | `Int` | `1` | |
| `duracionMin` | `Int` | `0` | |
| `duracionMaxMin` | `Int?` | `null` | Rango estimado |
| `costoTotal` | `Double` | `0.0` | |
| `calificacion` | `Double` | `0.0` | 0–5 |
| `autorNombre` | `String` | `""` | |
| `autorHandle` | `String` | `""` | |
| `portadaUrl` | `String` | `""` | |
| `paradas` | `List<ItineraryStop>` | `emptyList()` | Misma estructura que itinerarios |
| `tipo` | `String` | `"trekko_original"` | `trekko_original`, `comunitaria` |
| `publicado` | `Boolean` | `true` | |
| `creadoEn` | `Long` | `0L` | |
| `actualizadoEn` | `Long` | `0L` | |

### Itinerary

| Campo | Tipo | Valor por defecto | Notas |
|---|---|---|---|
| `id` | `String` | `""` | |
| `userId` | `String` | `""` | |
| `routeId` | `String?` | `null` | `null` si es generado |
| `titulo` | `String` | `""` | |
| `descripcion` | `String` | `""` | |
| `municipioId` | `String` | `""` | |
| `fecha` | `Long` | `0L` | Epoch en milisegundos |
| `dias` | `Int` | `1` | |
| `presupuesto` | `Double` | `0.0` | |
| `intereses` | `List<String>` | `emptyList()` | IDs de categorías o temas |
| `paradas` | `List<ItineraryStop>` | `emptyList()` | Contrato crítico |
| `costoTotal` | `Double` | `0.0` | |
| `duracionTotalMin` | `Int` | `0` | |
| `origen` | `String` | `"generado"` | `ruta`, `generado` |
| `offlinePackStatus` | `String` | `"no_descargado"` | `descargado`, `pendiente`, `no_descargado` |
| `creadoEn` | `Long` | `0L` | |
| `actualizadoEn` | `Long` | `0L` | |

**Contrato crítico:** `paradas` siempre es una lista de `ItineraryStop` con `poiId`, `dia`, `orden`, `horaInicio`, `duracionMin`, `costo` y los datos snapshot del POI. No se renombran estos campos.

### AuthSession

Paquete: `mx.trekko.app.auth`

```kotlin
data class AuthSession(
    val userId: String,
    val nombre: String,
    val correo: String
)
```

## Filtros y solicitudes

Paquete: `mx.trekko.app.data.repository`

```kotlin
data class CatalogFilters(
    val municipioId: String? = null,
    val categoriaId: String? = null,
    val maxCosto: Double? = null,
    val texto: String = ""
)

data class ItineraryRequest(
    val userId: String,
    val municipioId: String,
    val fecha: Long,
    val presupuesto: Double,
    val intereses: List<String> = emptyList()
)
```

## Interfaces de repositorio

### AuthRepository

```kotlin
interface AuthRepository {
    val session: Flow<AuthSession?>
    suspend fun signIn(email: String, password: String): Result<Unit>
    suspend fun signUp(nombre: String, email: String, password: String): Result<Unit>
    suspend fun signOut()
}
```

Implementaciones actuales:

- `LocalAuthRepository` (`auth/local/`), activa con `USE_FAKE_DATA=true`.
- `FirebaseAuthRepository` (`auth/firebase/`), lista pero inactiva.

### UserRepository

```kotlin
interface UserRepository {
    fun observeProfile(uid: String): Flow<UserProfile?>
    suspend fun ensureProfile(uid: String, nombre: String, correo: String): Result<Unit>
}
```

Implementaciones actuales: `FakeUserRepository` y `FirebaseUserRepository`.

### CatalogRepository

```kotlin
interface CatalogRepository {
    fun observePois(filters: CatalogFilters): Flow<List<Poi>>
    suspend fun getPoi(id: String): Result<Poi>
    suspend fun getCategories(): List<Category>
    suspend fun getMunicipalities(): List<Municipality>
}
```

Implementación actual: `FakeCatalogRepository`, con 5 municipios, 5 categorías y 16 POIs.

### ItineraryRepository

```kotlin
interface ItineraryRepository {
    suspend fun generate(request: ItineraryRequest): Result<Itinerary>
    suspend fun save(itinerary: Itinerary): Result<String>
    fun observeSaved(): Flow<List<Itinerary>>
    suspend fun getById(id: String): Itinerary?
}
```

Implementación actual: `FakeItineraryRepository`, que genera hasta 4 paradas y calcula totales.

## Errores compartidos

`mx.trekko.app.common.AppError` expone mensajes en español para red, credenciales, correo en uso, contraseña débil, correo inválido, nombre inválido, demasiados intentos, no encontrado, permisos y error desconocido.

`FirebaseErrors.kt` mapea excepciones de Firebase Auth y Firestore a `AppError`. “Demasiados intentos” se detecta con el código `ERROR_TOO_MANY_REQUESTS` porque esta versión de Firebase Auth no trae una excepción específica.

## Flags

| Flag | Valor actual | Efecto |
|---|---|---|
| `USE_FAKE_DATA` | `true` | Auth local y usuario fake; los repos de catálogo e itinerarios siempre son fake |
| `MAP_ENABLED` | `false` | Mapa oculto |
| `HOST_PANEL_ENABLED` | `false` | Panel de anfitrión oculto |

Ubicación: `app/build.gradle.kts`, dentro de `defaultConfig`.

## Cuenta demo local

| Campo | Valor |
|---|---|
| Correo | `demo@trekko.mx` |
| Contraseña | `trekko123` |
| Usuario | `demo-user` |

Solo existe en modo local. No es una cuenta de Firebase.

## Rutas y argumentos

La navegación usa claves `NavKey` serializables, no strings. El contrato completo está en `docs/Rutas_Navegacion.md`.

| Clave | Argumento |
|---|---|
| `LoginRoute` | — |
| `RegisterRoute` | — |
| `HomeRoute` | — |
| `CatalogRoute` | — |
| `PoiDetailRoute` | `poiId: String` |
| `MapRoute` | — |
| `GenerateRoute` | — |
| `ItineraryResultRoute` | `itineraryId: String` |
| `ItinerariesRoute` | — |
| `ProfileRoute` | - | Pestaña **Cuenta** (la clave se conserva) |
| `ProfileEditRoute` | — |
| `HostPoiRoute` | `poiId: String` |

## Cómo conectar Firebase

### 1. Preparar el archivo de configuración

1. Descarga `google-services.json` del proyecto Firebase del equipo.
2. Colócalo en `app/google-services.json`.
3. **Antes de subirlo**, agrega la exclusión al `.gitignore`:

```gitignore
app/google-services.json
```

> El `.gitignore` actual todavía no lo excluye. Si el repo es público, el archivo no debe versionarse.

### 2. Aplicar el plugin

En `app/build.gradle.kts`, cambia:

```kotlin
alias(libs.plugins.google.services) apply false
```

por:

```kotlin
alias(libs.plugins.google.services)
```

El plugin ya está declarado en `gradle/libs.versions.toml` con versión 4.4.2. No dupliques la dependencia.

### 3. Activar servicios

En Firebase Console:

1. Authentication → habilitar **Correo electrónico/contraseña**.
2. Firestore Database → crear la base.
3. Storage → habilitar si se usarán fotos.

### 4. Cambiar el modo de datos

En `app/build.gradle.kts`:

```kotlin
buildConfigField("boolean", "USE_FAKE_DATA", "false")
```

Con eso, `RepositoryModule` inyecta `FirebaseAuthRepository` y `FirebaseUserRepository` mediante `Provider`. Los módulos ya existen; no hace falta tocar Hilt para Auth.

### 5. Verificar la inyección

`FirebaseModule` provee:

```kotlin
FirebaseAuth.getInstance()  // Firebase.auth
FirebaseFirestore.getInstance()  // Firebase.firestore
```

`RepositoryModule` selecciona:

```kotlin
if (BuildConfig.USE_FAKE_DATA) local else firebase.get()
```

No cambies `Provider` por inyección directa: en modo local construiría Firebase antes de tiempo.

### 6. Crear las colecciones

| Colección | Documento | Campos |
|---|---|---|
| `users` | `uid` | `UserProfile` con `savedIds[]` |
| `categories` | `id` | `Category` |
| `municipalities` | `id` | `Municipality` |
| `pois` | `id` | `Poi` con `unidadCosto`, `calificacion`, `autorNombre`, `autorHandle`, `destacado` |
| `routes` | `id` | `Route` con `paradas[]` (incluye `dia` y `horaInicio`) |
| `itineraries` | `id` | `Itinerary` con `paradas[]` (incluye `dia` y `horaInicio`) |

Mantén el constructor sin argumentos de los modelos (todos los campos tienen valor por defecto); Firestore lo usa para deserializar.

### 7. Probar

1. Login con un usuario de Firebase.
2. Registro nuevo y creación del documento en `users`.
3. Logout y restauración de sesión al reabrir.
4. Lectura de POIs y categorías.
5. Guardado y lectura de itinerarios.

### 8. Completar catálogo e itinerarios

`RepositoryModule` todavía fuerza los fakes:

```kotlin
fun provideCatalogRepository(fake: FakeCatalogRepository): CatalogRepository = fake
fun provideItineraryRepository(fake: FakeItineraryRepository): ItineraryRepository = fake
```

Cuando el Integrante 2 y el Integrante 3 entreguen sus implementaciones, cambia esas funciones por la selección correspondiente (por flag o por tipo de build). No borres los fakes: se usan en pruebas y demo sin red.

### 9. CI

El workflow actual no necesita `google-services.json`. Si se aplica el plugin, agrega el archivo como secreto de GitHub Actions o el build de CI fallará.

## Cómo reemplazar un fake por una implementación real

1. Crea la clase en la carpeta del dueño (`data/remote/`, `data/local/` o `feature/...`).
2. Implementa la interfaz correspondiente sin cambiar firmas.
3. Anota el constructor con `@Inject` y pide solo las dependencias que necesite.
4. Agrega o ajusta el `@Provides` en `RepositoryModule`.
5. Conserva el fake para tests y modo sin conexión.
6. Prueba los estados cargando, vacío, error y sin internet antes de abrir el PR.

## Reglas de integración

- No renombres campos existentes; agrega los nuevos al final.
- No devuelvas entidades de Firebase directamente a la UI: usa los modelos.
- No navegues con strings ni con `NavController`; usa las claves de `Routes.kt` y callbacks.
- No registres correos, contraseñas, hashes ni tokens.
- No dejes `google-services.json`, `local.properties` ni keystores en el repositorio.
