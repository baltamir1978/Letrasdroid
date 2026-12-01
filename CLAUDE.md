# Letrasdroid — contexto del repositorio

Versión para Android de **Letras** (Letrasios, iOS), escrita **desde cero en Kotlin + Jetpack
Compose**. Lo común a las apps de Android (firma, `versionCode`, secretos, distribución, ShazamKit)
está en el `CLAUDE.md` de la carpeta de proyectos; aquí va lo propio de esta.

## Estado (25-nov-2026)

**Probada en el móvil (25-nov-2026):** Bruno: «letras funciona perfecto» (reconocimiento con el micrófono y letra sincronizada incluidos). Deja de constar como «sin probar» lo de las versiones 0.1 a 0.1.3.

**0.1.3 (22-nov-2026): aspecto Material 3 Expressive, como GpsDroid.** Lo pidió Bruno («dale una vuelta al aspecto del resto de apps con este lenguaje de diseño; lo seleccionado debería estar en un verde clarito, no en el mismo gris»). El tema sale de `droid-common` (`ui/Expressive.kt`: `AppTheme` = `MaterialExpressiveTheme` + `MotionScheme.expressive()` + esquinas grandes, y `withBrandSelection`, que pone `secondaryContainer` —chips, indicador de la barra, botones segmentados— en un tono clarito del color de la app). material3 1.5.0-rc01 en todas. El esquema sólo fijaba unos pocos colores y `secondaryContainer` quedaba en el lila de Material por defecto: ahora es verde clarito. APK en `~/Documentos/Letras-0.1.3.apk`. **Sin probar en el móvil.**

**0.1.2 (13-nov-2026): mantenimiento.** `app_name` ya no se pide traducido (rompía el lint), reglas de copia de seguridad explícitas y el historial lee el idioma con `LocalLocale`. APK en `~/Documentos/Letras-0.1.2.apk`.

**Común a las cinco apps (13-nov-2026):** dependencias al día (Gradle 9.9.1, AGP 9.5.1 con Kotlin integrado —ya no se aplica `kotlin.android`—, Kotlin 2.4.21, Compose BOM 2026.09, `compileSdk` 37, `targetSdk` 36); **código compartido en `../droid-common`** (aquí: `ShazamSignature` (con su prueba byte a byte) y las piezas de modo escritorio; `core/ShazamSignature.kt` y `ui/Adaptive.kt` ya no existen aquí), que hay que tener clonado al lado (`includeBuild` en `settings.gradle.kts`); **CI** en GitHub Actions (`.github/workflows/android.yml`: pruebas, lint y APK de depuración en cada push); `lintDebug` pasa sin errores y forma parte de la comprobación (`./gradlew testDebugUnitTest lintDebug`). `NonObservableLocale` va como aviso: al cambiar el idioma Android recrea la actividad. **Nada de esto está probado en el móvil.**

**0.1.1 (6-nov-2026): modo escritorio** — en ventana ancha (modo escritorio, tableta) el contenido se centra a 720 dp con el margen como `contentPadding` (la rueda del ratón desplaza también sobre él), y la actividad no se recrea al redimensionar (`configChanges`). Piezas en `ui/Adaptive.kt`; probado en modo escritorio por Bruno (25-nov-2026: funciona en todas). La letra, centrada a 640 dp; las pantallas vacías, desplazables si la ventana es baja (`CenteredScroll`), y en el historial el clic derecho hace lo mismo que deslizar (favorita / borrar). APK en `~/Documentos/Letras-0.1.1.apk`.

**0.1: compila y pasan 9 pruebas; sin probar en el móvil** (el micrófono no se puede probar
aquí). APK en `~/Documentos/Letras-0.1.apk`. En el móvil se llama **Letras**, como en el iPhone;
paquete `es.altamirano.letras`, clave en `~/.android/claves/letras-release.*`.

**Sin ShazamKit** (Bruno da de baja su cuenta de Apple, 5-nov-2026): el plan de octubre (SDK de
ShazamKit para Android con su *developer token*) ya no vale. Se reconoce como en RadioDroid: la
huella se calcula en el móvil (`core/ShazamSignature.kt`, copiada tal cual de RadioDroid, que la
comprobó byte a byte contra shazamio) y se manda a `amp.shazam.com` como hace la app de Shazam
(`net/Net.kt`). **No es una API pública**: si Shazam la cambia, deja de reconocer.

Hecho, traducido de Letrasios:
- `data/Listener.kt` (`SongListener`): `AudioRecord` a 16 kHz mono en un búfer circular de 12 s;
  primer intento con 5 s de audio, luego cada 3 s nuevos con los últimos 10 s; tras reconocer la
  que suena, 8 s antes de volver a preguntar; cuatro fallos seguidos o pasar de la duración de
  LRCLIB quitan la canción. Shazam da el segundo de la canción en que **empieza** el trozo, y se
  sabe cuándo se grabó ese principio: posición = ese segundo + lo transcurrido. Sólo con la app a
  la vista (`onStart`/`onStop`, sin servicio), y la pantalla no se apaga mientras escucha.
- Letra de LRCLIB (`core/Lyrics.kt`, `LyricsService`): tal cual, título limpio y artista
  principal; prefiere la sincronizada y el título exacto; `[offset:]` respetado.
- Pantallas (`ui/Main.kt`): escuchando / en pausa / «no reconozco», permiso denegado (con botón a
  Ajustes), canción con carátula (Coil) y enlace a **YouTube** (búsqueda «artista título», como se
  decidió), letra sincronizada (0,3 s de adelanto, la línea a un tercio, deja de seguir 4 s al
  arrastrar, TalkBack con la línea actual seleccionada y «Pausa instrumental»), sin sincronizar,
  instrumental, sin letra y sin conexión. Historial por días (corazón, deslizar para borrar o
  marcar, «Borrar» conserva favoritas, 500 como mucho, la misma canción en 15 min no se repite),
  letra de una canción pasada como texto, y «Acerca de».
- Colores de `Theme.swift` (verde #0B6F53 / menta #4FD8A6), icono de iOS
  (`Tools/icono-desde-ios.sh`), 6 idiomas desde el catálogo de iOS (`Tools/strings-desde-ios.py`).

Widgets y accesos directos: Bruno no los quiere (1-dic-2026).

## La especificación es el original

`../Letrasios` (`github.com/baltamir1978/Letrasios`): leer su `README.md`. Qué hace:

- **Empieza a escuchar al abrir**, sin pulsar nada; deja de escuchar en segundo plano y vuelve al
  volver.
- Reconoce con Shazam y muestra la **letra sincronizada de LRCLIB**: la línea actual resaltada y la
  vista siguiéndola. Si LRCLIB sólo tiene la letra sin tiempos, se muestra para leerla; si la
  canción es instrumental, se dice.
- **Sigue escuchando y corrige la posición** con cada reconocimiento; si cambia la canción, cambia
  la letra; si para la música, vuelve a la pantalla de escucha.
- **Al arrastrar la letra, deja de seguir la canción unos segundos.**
- **Historial** por días, con carátula y hora: tocar abre la letra; el corazón marca favoritas, que
  sobreviven a «Borrar» y al tope. Máximo 500; la misma canción en menos de 15 min no se repite.
- Enlace a Apple Music (o a una búsqueda si no hay letra).
- Modo claro y oscuro, accesibilidad completa, 6 idiomas (es, en, fr, de, it, pt), sin cuentas ni
  analítica.

## Cómo se hace en Android

| En iOS | Aquí |
|---|---|
| `SHManagedSession` (gestiona el micrófono sola) | `AudioRecord` (PCM 16 bits, 16 kHz) + la huella y la petición de Shazam de RadioDroid, sin ShazamKit |
| Permiso de micrófono | `RECORD_AUDIO` en tiempo de ejecución. Sólo se escucha en primer plano, así que no hace falta servicio en primer plano: parar en `onStop` |
| `history.json` en Documentos | `historial.json` en `filesDir` |
| VoiceOver, Dynamic Type | TalkBack (`semantics`, la línea actual como seleccionada) y tamaño de letra del sistema en `sp` |
| String Catalogs | `strings.xml` por idioma |

## Decidido con Bruno (21-oct-2026)

- **El enlace a Apple Music pasa a ser a YouTube**: una búsqueda «artista título»
  (`https://www.youtube.com/results?search_query=…`), que abre la app de YouTube si está instalada
  y el navegador si no (en GrapheneOS puede no haber app de YouTube).
- **Tiene que funcionar en GrapheneOS**, sin Google Play: no usa nada de Google.

## Trampas que vienen de las apps hermanas

- **LRCLIB no encuentra las colaboraciones**: buscar también por el artista principal, y por título
  filtrando por artista (aprendido en MacRadio).
- La etiqueta LRC `[offset:]` mueve toda la letra; respetarla.
- Shazam: el `offset` es el segundo de la canción en que **empieza** el trozo enviado (medido en
  RadioDroid), no el del final.
