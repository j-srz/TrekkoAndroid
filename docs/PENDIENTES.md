# Pendientes

Lista viva de trabajo. Marca cada punto al cerrarlo y agrega el PR o la fecha.

## Prioridad inmediata

- [ ] Revisar y aprobar la documentación integrada.
- [ ] Integrar en el README la sección de base local y corregir su índice.
- [ ] Commit final de la base local.
- [ ] Crear el tag `v0.1.0-local`.
- [ ] Configurar el remoto y hacer push solo si el usuario entrega la URL.
- [ ] Confirmar que el CI pasa en `master`, `main` y `feature/**`.

## Seguridad y configuración

- [ ] Agregar `app/google-services.json` al `.gitignore` antes de conectar Firebase.
- [ ] Verificar que no se versionen `local.properties`, keystores ni secretos.
- [ ] Configurar `google-services.json` como secreto del CI cuando se aplique el plugin.
- [ ] Revisar reglas de Firestore y Storage antes de abrir el repo.
- [ ] Mantener los logs sin correos, contraseñas, hashes ni tokens.

## Integrante 1 — Suarez Licea Jesus (24150047) — Base e integración

- [x] Proyecto base, Gradle, Hilt y Navigation 3.
- [x] Autenticación local, sesión y logout.
- [x] Gate de sesión, splash y barra inferior.
- [x] Modelos, contratos, datos demo y fakes.
- [x] Login, registro y cuenta reales en modo local.
- [x] QA de los 16 casos y APK.
- [ ] Revisar y mezclar los PRs de los demás integrantes.
- [ ] Actualizar `RepositoryModule` cuando existan catálogo e itinerarios reales.
- [ ] Agregar pruebas de los ViewModels de login, registro y cuenta.
- [ ] Evaluar pruebas de navegación con Compose.
- [ ] Mantener actualizado el workflow de CI.
- [ ] Documentar el tag y la versión de entrega.

## Integrante 2 — Jiménez Saldivar Edgar Miguel (23151211) — Catálogo, ficha y mapa

- [ ] Implementar `CatalogRepository` real (Firestore y/o Room).
- [ ] Directorio con estados cargando, vacío, error y sin internet.
- [ ] Filtros por municipio, categoría, costo máximo y texto.
- [ ] Conservar filtros al volver del detalle.
- [ ] Ficha de POI con fotos, horario, costo, `unidadCosto`, calificación y autor.
- [ ] Guardar y quitar favoritos en `users.savedIds[]`.
- [ ] Botones de llamada y WhatsApp con intents.
- [ ] Integrar `MapRoute` en la UI y respetar `MAP_ENABLED`.
- [ ] Pruebas de filtros y del detalle.

## Integrante 3 — Luna Hernández Jonathan Elías (21151088) — Itinerarios y offline

- [ ] Implementar el algoritmo real de itinerarios.
- [ ] Respetar presupuesto, duración, intereses y municipio.
- [ ] Guardar itinerarios y mostrarlos en “Mis itinerarios”.
- [ ] Abrir un itinerario por `itineraryId`.
- [ ] Room para consulta sin conexión.
- [ ] Sincronización y resolución de conflictos.
- [ ] Estados cargando, vacío, error y sin red.
- [ ] Pruebas del generador y de persistencia.

## Integrante 4 — Garcia Castorena Jose Guadalupe (24150042) — Firebase y datos

- [ ] Crear o confirmar el proyecto Firebase del equipo.
- [ ] Compartir `google-services.json` por canal privado.
- [ ] Activar Authentication (correo y contraseña), Firestore y Storage.
- [ ] Aplicar el plugin `google-services` en `app/build.gradle.kts`.
- [ ] Configurar reglas, índices y reglas de Storage.
- [ ] Crear el seed con 5 municipios, categorías, al menos 30 POIs y una ruta Trekko Originals.
- [ ] Definir la cuenta demo de Firebase y su forma de entrega.
- [ ] Verificar que un acceso indebido sea rechazado.
- [ ] Documentar credenciales, despliegue y rollback en `firebase/README.md`.
- [ ] Probar la app con `USE_FAKE_DATA=false`.

## Integrante 5 — Almonaci Miranda Harold Isai (24150239) — Diseño, Inicio, Cuenta y QA

- [ ] Reemplazar `BaselineTheme` por el tema final.
- [ ] Eliminar o integrar `ui/theme/` (tema de plantilla sin uso).
- [ ] Diseñar Inicio real.
- [ ] Diseñar Cuenta real y edición de cuenta.
- [ ] Implementar `ProfileEditRoute` y su pantalla.
- [ ] Componentes compartidos (tarjetas, estados vacíos, errores, skeletons).
- [ ] Accesibilidad: contraste, tamaños táctiles y descripciones.
- [ ] Capturas y guion visual para la demo.
- [ ] Ampliar la matriz de QA con las features nuevas.

## Deuda técnica

- [ ] Eliminar los placeholders al reemplazarlos por pantallas reales.
- [ ] Revisar `android.disallowKotlinSourceSets=false` cuando KSP lo permita.
- [ ] Actualizar Firebase BOM solo junto con Kotlin y repetir QA.
- [ ] Revisar el aviso de `FirebaseInitProvider` en modo local.
- [ ] Agregar pruebas instrumentadas de navegación y sesión.
- [ ] Agregar badge de CI al README cuando exista remoto.
- [ ] Revisar el icono y nombre final de la app.
- [ ] Documentar la versión mínima de Android Studio y JDK.

## Fase 2 (fuera del sprint)

- [ ] Pagos y activación Premium.
- [ ] Grupos, votaciones y Viaje Activo.
- [ ] Reseñas, reputación, insignias y canjes.
- [ ] Portal completo de Anfitrión y analítica institucional.
- [ ] Mapas descargables para uso sin internet.
- [ ] Publicación en Google Play.
- [ ] Endurecimiento de seguridad para producción.

## Criterios para cerrar una tarea

- [ ] Compila con `.\gradlew.bat :app:assembleDebug`.
- [ ] Pasan las pruebas unitarias.
- [ ] Se probó en emulador o teléfono.
- [ ] Maneja cargando, vacío, error y sin internet.
- [ ] No deja secretos ni datos personales en código o logs.
- [ ] El PR fue revisado y mezclado.
- [ ] La documentación o el contrato se actualizó si cambió algo compartido.
