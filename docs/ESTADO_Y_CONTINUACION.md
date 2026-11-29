# Estado y continuación

**Corte:** 2026-11-28
**Rama de la entrega:** `feature/i1-base-local`
**Modo:** local, sin Firebase activo

## Resumen

La base del Integrante 1 está terminada y verificada: proyecto Android, Gradle, Hilt, Navigation 3, autenticación local, contratos, datos demo, gate de sesión, shell, login, registro, cuenta y QA. El equipo puede continuar sobre esta base sin depender de Firebase.

## Terminado

### Proyecto y build

- Paquete `mx.trekko.app`, `minSdk 24`, `compileSdk/targetSdk 37`.
- AGP 9.4.1, Gradle 9.6, Kotlin 2.2.10, Compose BOM 2026.02.01.
- Hilt 2.60.1 con KSP 2.2.10-2.0.2.
- Navigation 3 1.2.2 con `navigation3-runtime`, `navigation3-ui` y `lifecycle-viewmodel-navigation3`.
- DataStore 1.1.7, Firebase BOM 33.7.0, Coil 2.7.0 y coroutines 1.10.2.
- `BuildConfig` con `USE_FAKE_DATA`, `MAP_ENABLED` y `HOST_PANEL_ENABLED`.
- Plugin `google-services` declarado con `apply false`; sin `google-services.json`.

### Código compartido

- `TrekkoApplication` con `@HiltAndroidApp`.
- `BaselineTheme` en `common/theme/`.
- `UiState`, `AppError`, `Validators` y `Formatters`.
- Modelos `UserProfile` (con `savedIds`), `Category`, `Municipality`, `Poi` (con `unidadCosto`, `calificacion` y autor), `Route`, `ItineraryStop` (con `dia` y `horaInicio`) e `Itinerary`.
- Contratos `AuthRepository`, `UserRepository`, `CatalogRepository` e `ItineraryRepository`.

### Datos y autenticación

- `DemoData` con 5 municipios, 5 categorías y 16 POIs, incluido un hospedaje con `categoriaId = "hospedaje"`.
- Repositorios fake de catálogo, itinerarios y usuarios.
- Autenticación local con DataStore, sesión persistente y hash SHA-256.
- Cuenta demo `demo@trekko.mx` / `trekko123`.
- Login, registro, correo duplicado, logout y restauración de sesión.
- 5 pruebas unitarias de autenticación, todas en verde.

### Hilt y Firebase

- `AppModule`, `FirebaseModule` y `RepositoryModule`.
- Selección de Auth y User por `USE_FAKE_DATA` con `Provider`.
- `FirebaseAuthRepository`, `FirebaseUserRepository` y mapeo de errores listos, pero inactivos.
- Sin inicialización real de Firebase en modo local.

### Navegación y pantallas

- Claves `NavKey` serializables en `navigation/Routes.kt`.
- `AuthNavHost` y `MainNavHost` con `NavDisplay`, `entryProvider` y decoradores de estado/ViewModel.
- Splash, gate de sesión y barra inferior con cuatro pestañas.
- Una pila de navegación independiente por pestaña.
- Login y registro reales con validaciones, errores, loading y visibilidad de contraseña.
- Cuenta real (`ProfileRoute`) con datos de sesión y cierre con confirmación.

### QA y entrega

- Build limpio: **OK**.
- Tests: **6/6** (5 de autenticación + 1 base).
- Matriz de QA: **16/16** en emulador `Medium_Phone_API_37.0`.
- Sin crashes, ANR ni datos sensibles en logcat.
- APK: `app/build/outputs/apk/debug/app-debug.apk`.
- Documentación preparada para revisión antes de integrarse al repo.

## Temporal

Todo lo siguiente funciona, pero no es la implementación final:

### Pantallas de humo

En `navigation/PlaceholderScreens.kt`:

- `HomePlaceholderScreen`
- `CatalogPlaceholderScreen`
- `PoiPlaceholderScreen`
- `GeneratePlaceholderScreen`
- `ResultPlaceholderScreen`
- `ItinerariesPlaceholderScreen`
- `MapPlaceholderScreen`
- `HostPlaceholderScreen`

Muestran información demo, navegación y textos “En construcción”. Deben reemplazarse por las pantallas de cada feature.

### Otros elementos temporales

- `common/theme/BaselineTheme.kt`: tema base, no diseño final.
- `ui/theme/`: tema de la plantilla de Android Studio; la app no lo usa.
- `auth/local/`: autenticación de demostración; se reemplaza por Firebase cuando se conecte.
- `data/fake/`: datos y repositorios para trabajar sin red.
- `ProfileEditRoute`: definida, sin pantalla.
- `MapRoute` y `HostPoiRoute`: registradas, sin punto de entrada en la UI.
- Documentación de contratos, rutas, estado y pendientes integrada en `docs/`; el README conserva el plan general del equipo.

## Pendiente de conectar

### Firebase

- Crear/proveer `google-services.json` y aplicarlo.
- Activar Authentication y Firestore.
- Cambiar `USE_FAKE_DATA` a `false`.
- Probar Auth y cuenta reales.
- Implementar catálogo e itinerarios remotos y actualizar `RepositoryModule`.
- Reglas, índices y seed.

### Features

- Catálogo real con filtros.
- Ficha de POI con contacto y fotos.
- Mapa.
- Generador real de itinerarios.
- Guardado y “Mis itinerarios”.
- Room para consulta sin conexión.
- Edición de cuenta.
- Panel de anfitrión.
- Tema y componentes finales.

## Cómo verificar el estado actual

```powershell
.\gradlew.bat clean :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

Flujo mínimo:

1. Abrir sin sesión: debe aparecer Login.
2. Entrar con la cuenta demo.
3. Navegar Inicio, Directorio, Itinerarios y Cuenta.
4. Abrir un POI y volver.
5. Generar el itinerario demo.
6. Cerrar sesión y confirmar que vuelve a Login.
7. Forzar cierre, reabrir y verificar que la sesión se restauró.
8. Revisar `adb logcat` sin crashes ni credenciales.

## Notas técnicas

- **KSP + AGP 9:** el Kotlin integrado exige `android.disallowKotlinSourceSets=false` en `gradle.properties`.
- **Firebase BOM 33.7.0:** una versión mayor trae metadata de Kotlin 2.4 incompatible con Kotlin 2.2.10. Actualizar solo junto con Kotlin.
- **`.gitignore`:** todavía no excluye `app/google-services.json`; corregirlo antes de conectar Firebase o publicar el repo.
- **Aviso de Firebase:** en modo local, `FirebaseInitProvider` registra “FirebaseApp initialization unsuccessful”. Es esperado y no provoca crash.
- **Hilt en Compose:** se usa `hilt-lifecycle-viewmodel-compose:1.3.0`; no se debe agregar `hilt-navigation-compose` porque arrastra Navigation 2.
- **Iconos:** se agregó `material-icons-core` para la barra inferior.
- **Iconos adaptativos:** están en `mipmap-anydpi-v26` por `minSdk 24`.

## Próximos pasos sugeridos

1. Revisar y aprobar la documentación integrada.
2. Commit final y tag `v0.1.0-local` (los gestiona el usuario).
3. Integrante 4: Firebase, reglas y seed.
4. Integrante 2: catálogo, filtros y ficha.
5. Integrante 3: itinerarios, guardado y Room.
6. Integrante 5: diseño final, Inicio y Cuenta editables.
7. Integrante 1: integrar PRs, mantener contratos y CI.

## Riesgos abiertos

- Acoplar features a los fakes en lugar de los contratos.
- Cambiar campos de modelos o claves de navegación sin coordinar.
- Subir `google-services.json` o credenciales al repo.
- Actualizar Firebase BOM/Kotlin sin repetir la matriz de QA.
- Mantener los placeholders en lugar de reemplazarlos antes de la demo final.
