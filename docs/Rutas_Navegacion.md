# Rutas y navegación — Jetpack Navigation 3

La app usa **Navigation 3** (`androidx.navigation3`). No hay rutas en texto ni `NavController`: las pantallas se identifican con claves tipadas que implementan `NavKey` y están anotadas con `@Serializable`.

## Archivos clave

| Archivo | Responsabilidad |
|---|---|
| `navigation/Routes.kt` | Claves de navegación (`NavKey` + `@Serializable`) |
| `navigation/AuthNavHost.kt` | Flujo de login y registro |
| `navigation/MainNavHost.kt` | Shell principal, barra inferior y pilas por pestaña |
| `navigation/TrekkoAppRoot.kt` | Gate de sesión |
| `navigation/SessionViewModel.kt` | Estado de sesión |
| `navigation/PlaceholderScreens.kt` | Pantallas temporales |

## Gate de sesión

`TrekkoAppRoot` decide qué host se muestra:

| Estado | Pantalla |
|---|---|
| `SessionState.Loading` | `SplashScreen` |
| `SessionState.LoggedOut` | `AuthNavHost` |
| `SessionState.LoggedIn` | `MainNavHost(session)` |

El logout no lo maneja una pantalla: `ProfileViewModel` cierra la sesión, el flujo de `AuthRepository` emite `null` y el gate vuelve a `AuthNavHost`. Al ser una composición nueva, la pila principal desaparece y "atrás" no regresa a Cuenta.

## Claves de ruta

Todas viven en `mx.trekko.app.navigation.Routes.kt`.

| Clave | Argumento | Host | Pantalla actual | Dueño futuro | Estado |
|---|---|---|---|---|---|
| `LoginRoute` | — | `AuthNavHost` | Login real | Integrante 1 | Lista |
| `RegisterRoute` | — | `AuthNavHost` | Registro real | Integrante 1 | Lista |
| `HomeRoute` | — | `MainNavHost` | `HomePlaceholderScreen` | Integrante 5 | Temporal |
| `CatalogRoute` | — | `MainNavHost` | `CatalogPlaceholderScreen` | Integrante 2 | Temporal |
| `PoiDetailRoute(poiId)` | `poiId: String` | `MainNavHost` | `PoiPlaceholderScreen` | Integrante 2 | Temporal |
| `MapRoute` | — | `MainNavHost` | `MapPlaceholderScreen` | Integrante 2 | Temporal, sin punto de entrada |
| `GenerateRoute` | — | `MainNavHost` | `GeneratePlaceholderScreen` | Integrante 3 | Temporal |
| `ItineraryResultRoute(itineraryId)` | `itineraryId: String` | `MainNavHost` | `ResultPlaceholderScreen` | Integrante 3 | Temporal |
| `ItinerariesRoute` | — | `MainNavHost` | `ItinerariesPlaceholderScreen` | Integrante 3 | Temporal |
| `ProfileRoute` | - | `MainNavHost` | `ProfileScreen` (Cuenta) | Integrante 5 | Real |
| `ProfileEditRoute` | — | — | Sin pantalla | Integrante 5 | Pendiente |
| `HostPoiRoute(poiId)` | `poiId: String` | `MainNavHost` | `HostPlaceholderScreen` | Por asignar | Temporal, sin punto de entrada |

> La navegación anterior con rutas en texto y `NavController` ya no se usa en este proyecto. No agregues rutas en string ni importes `androidx.navigation.compose` en código nuevo.

## Cómo se monta el host

`AuthNavHost` parte de `LoginRoute` y agrega `RegisterRoute` al registrarse. Volver a login elimina la última entrada.

`MainNavHost` crea una pila por pestaña:

```kotlin
val homeBackStack = rememberNavBackStack(HomeRoute)
val catalogBackStack = rememberNavBackStack(CatalogRoute)
val itinerariesBackStack = rememberNavBackStack(ItinerariesRoute)
val profileBackStack = rememberNavBackStack(ProfileRoute)
```

Cada pila se muestra con `NavDisplay` y se resuelve con `entryProvider`:

```kotlin
NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryDecorators = listOf(
        rememberSaveableStateHolderNavEntryDecorator(),
        rememberViewModelStoreNavEntryDecorator()
    ),
    entryProvider = entryProvider {
        entry<HomeRoute> { /* ... */ }
        entry<CatalogRoute> { /* ... */ }
        entry<PoiDetailRoute> { route -> /* route.poiId */ }
        // ...
    }
)
```

Los decoradores permiten conservar estado de UI y ViewModels por entrada.

## Barra inferior

| Pestaña | Clave | Ícono |
|---|---|---|
| Inicio | `HomeRoute` | `Icons.Default.Home` |
| Directorio | `CatalogRoute` | `Icons.AutoMirrored.Filled.List` |
| Itinerarios | `ItinerariesRoute` | `Icons.Default.Star` |
| Cuenta | `ProfileRoute` | `Icons.Default.Person` |

> La pestaña visible se llama **Cuenta**; la clave `ProfileRoute` se conserva para no romper el contrato de navegación.

- La pestaña activa se guarda con `rememberSaveable` como índice.
- Cada pestaña conserva su propia pila y su estado al cambiar de tab.
- La barra se oculta cuando la ruta superior no es una de las cuatro pestañas (detalle, generador, resultado, mapa o panel).
- Los botones de Inicio cambian de pestaña; el directorio y los itinerarios agregan entradas a su propia pila.

## Navegación actual

```
AuthNavHost:
LoginRoute ──(crear cuenta)──> RegisterRoute
RegisterRoute ──(volver)──> LoginRoute

MainNavHost:
HomeRoute ──(catálogo)──> tab CatalogRoute
HomeRoute ──(itinerarios)──> tab ItinerariesRoute
HomeRoute ──(Cuenta)──> tab ProfileRoute
CatalogRoute ──(POI)──> PoiDetailRoute(poiId) ──(atrás)──> CatalogRoute
ItinerariesRoute ──(generar)──> GenerateRoute ──(demo)──> ItineraryResultRoute(id)
ItinerariesRoute ──(abrir)──> ItineraryResultRoute(id)
```

## Cómo agregar o cambiar una ruta

1. Agrega la clave en `navigation/Routes.kt`:

```kotlin
@Serializable
data class NuevoDetalleRoute(val id: String) : NavKey
```

2. Registra la entrada en el `entryProvider` del host correspondiente:

```kotlin
entry<NuevoDetalleRoute> { route ->
    NuevaPantalla(
        id = route.id,
        onBack = { backStack.removeLastOrNull() }
    )
}
```

3. Navega agregando a la pila:

```kotlin
backStack.add(NuevoDetalleRoute(id))
```

4. Para volver:

```kotlin
backStack.removeLastOrNull()
```

5. Pasa callbacks a la pantalla. No le pases la pila ni un controlador de navegación.

## Reglas

- Las rutas son claves tipadas; no uses strings sueltos.
- No importes `androidx.navigation.compose` ni `NavController`: son de Navigation 2.
- Las features no conocen el host; reciben callbacks como `onPoiClick`, `onBack` u `onGenerated`.
- El logout lo resuelve el gate de sesión, no una pantalla.
- Una ruta nueva debe tener entrada en un `entryProvider` o quedar documentada como pendiente.
- Si una pantalla necesita argumentos, van en la clave (`data class ...Route(val id: String)`) y se leen desde el lambda de `entry`.
- Para ViewModels con Hilt dentro de una entrada, usa `hiltViewModel()` de `androidx.hilt.lifecycle.viewmodel.compose`. No agregues `hilt-navigation-compose` (depende de Navigation 2).

## Pendientes de navegación

- `ProfileEditRoute` está definida, pero aún no tiene pantalla ni entrada en el grafo.
- `MapRoute` y `HostPoiRoute` están registradas y renderizan placeholders, pero todavía no hay botones que lleven a ellas.
- Al reemplazar los placeholders, conserva las claves y los argumentos para no romper el contrato con las demás features.
