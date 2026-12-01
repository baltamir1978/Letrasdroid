<p align="center"><img src="docs/icono.png" width="96" alt="Icono de Letras"></p>

<h1 align="center">Letras</h1>

<p align="center"><b>Escucha la música que suena, reconoce la canción y enseña su letra sincronizada</b></p>

<p align="center"><img alt="versión: 0.1.3" src="https://img.shields.io/badge/versi%C3%B3n-0.1.3-2E7D32"> <img alt="Android: 12+" src="https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white"> <img alt="GrapheneOS: sin Google" src="https://img.shields.io/badge/GrapheneOS-sin%20Google-1A73E8"> <img alt="Kotlin: Compose" src="https://img.shields.io/badge/Kotlin-Compose-7F52FF?logo=kotlin&logoColor=white"></p>

<p align="center">
  <img src="docs/capturas/letras-escuchando.webp" width="220" alt="Escuchando">
  <img src="docs/capturas/letras-historial.webp" width="220" alt="Historial de canciones reconocidas">
</p>

Es la versión para Android de [Letras (Letrasios)](https://github.com/baltamir1978/Letrasios), la app de iOS, escrita desde cero en Kotlin + Jetpack Compose. Va como APK suelto, fuera de Google Play: reconoce con la misma petición que la app de Shazam, que no es pública.

## Descargar

El APK firmado de la última versión está en **[Releases](../../releases/latest)**: se descarga y se abre en el móvil.

## Qué hace

- **Empieza a escuchar al abrir**, sin pulsar nada; deja de escuchar al salir y vuelve al volver.
- **Reconoce con Shazam sin ShazamKit**: la huella del audio se calcula en el móvil y se manda a
  Shazam como hace su app. No se manda audio. No es una API pública: si Shazam la cambia, deja de
  reconocer.
- **Letra sincronizada de [LRCLIB](https://lrclib.net)**: la línea actual resaltada y la vista
  siguiéndola. Si sólo hay letra sin tiempos, se muestra para leerla; si es instrumental, se dice.
- **Sigue escuchando y corrige la posición** con cada reconocimiento; si cambia la canción,
  cambia la letra; si para la música, vuelve a la pantalla de escucha.
- Al arrastrar la letra, deja de seguir la canción unos segundos.
- **Historial** por días, con carátula y hora; el corazón marca favoritas, que sobreviven a
  «Borrar».
- Enlace a una búsqueda en **YouTube** de la canción.
- **Modo escritorio** (pantallas grandes, ventanas y plegables): riel de navegación y contenido centrado, sin recrearse al cambiar el tamaño de la ventana.
- Modo claro y oscuro, TalkBack, 6 idiomas (es, en, fr, de, it, pt). Sin cuentas ni analítica.

## Pila

Kotlin + Jetpack Compose, para **Android 12 o posterior**, también en **GrapheneOS** (sin los
servicios de Google).

## Compilar

```sh
Tools/instalar-entorno.sh      # JDK 17, Android SDK y Gradle en ~/Android, sin sudo
./gradlew testDebugUnitTest lintDebug assembleRelease
```

Hace falta clonar también [droid-common](https://github.com/baltamir1978/droid-common) **en la
carpeta de al lado** (`../droid-common`): el código que comparten las apps de Android, que Gradle
incluye desde ahí. En cada push, GitHub Actions pasa las pruebas y el lint
(`.github/workflows/android.yml`).

La release se firma con una clave que vive fuera del repositorio (`~/.android/claves/`); sin ella
sale sin firmar.

## Créditos

Huella de Shazam traducida de [shazamio](https://github.com/shazamio/ShazamIO) (MIT) y
[SongRec](https://github.com/marin-m/SongRec). Letras: LRCLIB. Las letras tienen derechos de autor:
uso personal.
