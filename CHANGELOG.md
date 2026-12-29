# Histórico Completo / Full Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base original: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`, commit `c021dd8`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

> A partir de `v04.00-AJ-REVISION-41`, los Releases anteriores se conservan en GitHub como histórico mientras la versión más nueva se marca como `Latest`.

---

## `v04.00-AJ-REVISION-42` (Latest)
- **Audio FMOD blindado (`sceAudioOut` auto-reopen):** si el puerto de audio de la PS4 llega a devolver un error en sesiones largas, se cierra y se vuelve a abrir automáticamente para evitar que el juego quede mudo.
- **Toggle `Modo oscuro` (`ON`/`OFF`) en el menú principal:** envía la pista `AConfiguration_getUiModeNight` (`UI_MODE_NIGHT_YES` / `NO`) a Android/Roblox al arrancar y se guarda en `hydroid_settings.ini`.
- **Rama experimental `exp/vulkan-native` separada** (sin tocar la versión estable `OpenGL ES`).
- **Histórico completo (`AJ.1` → `AJ.42`)** añadido a este `CHANGELOG.md`.
- **Badge actualizado:** `+42 cambios`.

## `v04.00-AJ-REVISION-41` (Conservado en Releases)
- **Menú Rápido rediseñado (`L1 + R1 + △`):** estilo *glass* azul marino con brillo cian exterior, separadores, tarjetas por fila, píldoras alineadas a la derecha y barra lateral de acento en la fila activa.
- **`Generar fotogramas x2` (en español y simplificado):** eliminado modo `Auto`; alterna limpiamente entre `Off` y `2x ON` (solo a `30 FPS`).
- **Contador de fotogramas generados (`GEN: +X`)** en el overlay cuando `2x ON` está activo (`FPS: 30   GEN: +30` / `TOTAL: 60  FG 2X  720P`).
- **Fix `???/???` en lista de PKGs:** reemplazadas flechas/viñetas Unicode por `Arriba/Abajo` y `-`.

## `v04.00-AJ-REVISION-40`
- Espacio libre real en `/data` mediante `SYS_statfs` (`396`) en lugar del *stub* `statvfs()`.
- Tamaño real de caché de shaders (`KB`/`MB` + cantidad de archivos).
- Lista desplazable de PKGs antiguos antes de borrar.
- Compilación limpia con **0 warnings**.

## `v04.00-AJ-REVISION-39`
- *Limpiar PKGs antiguos* ampliado a **`AJHY00001-*.pkg`** y **`HYDR00001-*.pkg`** (sin tocar otros juegos ni apps).
- Aviso universal **`¿Cerrar para instalar ahora?`** tras descargar actualizaciones en `/data/pkg/`.
- Lectura en vivo de espacio libre en `/data` y caché de shaders al posicionarte en *Herramientas y Cuenta*.

## `v04.00-AJ-REVISION-38`
- Overlay FPS inteligente: oculta `FG: OFF` cuando Frame Gen está apagado; muestra `FG ON` / `PACE` solo cuando están activos.
- Fix de tinte rojizo en opacidad `Baja` del HUD.
- Menú Rápido: selector en vivo **`FPS: < 30 / 60 fps >`**, oculta `FRAME GEN` a `60 FPS`, etiquetas en MAYÚSCULAS y valores en minúsculas.
- Ayuda instantánea al posicionarte (hover) en menú principal y *Herramientas y Cuenta*.
- Escáner dinámico de PKGs antiguos con confirmación antes de borrar.

## `v04.00-AJ-REVISION-37`
- Regla inteligente de Frame Gen: solo activable con Límite de FPS en `30` (bloqueado en `OFF` a `60`).
- Nueva opción **`Frame Pacing`** debajo de Límite de FPS.
- Fuente **`ZFN2` Latin-1** completa para español (`ñ Ñ á é í ó ú ü ¿ ¡`).
- Persistencia de ajustes del HUD (`ON/OFF`, estilo, tamaño, posición y **opacidad Baja/Media/Alta**).
- Limpieza de PKGs antiguos y botón separado **Reiniciar caché de shaders**.
- Modal **Controles y Sensibilidad** (ratón `0.6x–1.8x`, stick derecho `0.7x–1.6x`) + fix del doble cursor.

## `v04.00-AJ-REVISION-36`
- Overlay **`Solo FPS`** rediseñado y centrado con borde neón sutil.
- Simplificación a **un solo atajo limpio en juego (`L1 + R1 + △`)**.

## `v04.00-AJ-REVISION-35`
- Descarga de actualizaciones directamente en **`/data/pkg/AJHY00001-AJBlox-<tag>.pkg`** (sin `/data/hydroid/update.pkg`).

## `v04.00-AJ-REVISION-34`
- Wakeup del Menú Rápido (`4 ms` polling) para respuesta inmediata en reposo.
- Nueva opción **`Volver al menú AJBlox (X)`** y badge verde **`+N cambios`**.

## `v04.00-AJ-REVISION-33`
- Fix de descarga de GitHub Releases **`0x80431073`** (`sceHttpSetResponseHeaderMaxSize(32 KiB)` + pool `256 KiB`).
- Validación correcta de firma PS4 **`\x7fCNT`** para archivos `.pkg`.

## `v04.00-AJ-REVISION-32`
- Menú Rápido con VAOs/VBOs propios y geometría en caché (elimina lag de ~1.5 s).
- Cierre limpio vía `sceSystemServiceLoadExec("exit")` para evitar `CE-34778-0` / `CE-34878-0`.

## `v04.00-AJ-REVISION-31`
- Menú Rápido interactivo sobre el juego (`L1 + R1 + △`).
- Telemetría de diagnóstico en segundo plano desactivada.
- Protección de caché de shaders de Mesa al limpiar caché temporal.
- Buffer inicial de audio `1024` frames (`~21.3 ms`) y comparación numérica en el actualizador.

## `v04.00-AJ-REVISION-30`
- Eliminada la opción `Send Log to Dev` y añadida firma interna de build.

## `v04.00-AJ-REVISION-29` → `v04.00-AJ-REVISION-19`
- **AJ.29:** Restaurados buffers HTTP `64/256 KiB` y traducciones ES completas del actualizador.
- **AJ.28:** Localización al español del comprobador de actualizaciones y enlace a `AJfiles/AJBlox-PS4-Jailbreak`.
- **AJ.27:** Actualizador apuntando a `AJfiles/AJBlox-PS4-Jailbreak`.
- **AJ.26:** Rebrand a **`AJBlox <PS4>`** con crédito honesto a Hydroid, etiquetas exactas `540p`/`576p`/`720p`, mantener `△` 2s.
- **AJ.25–AJ.24:** Tarjeta dedicada con ícono de Triángulo PS nítido, barra de progreso y modal sorpresa.
- **AJ.23:** Artwork propio (splash, fondo, QR), guía de atajos HUD y reversión de `1080p` con zoom.
- **AJ.22:** Experimento inicial de selector `720p`/`1080p`.
- **AJ.21–AJ.20:** Ventanas emergentes con `X` para todos los ajustes y barra de carga centrada.
- **AJ.19:** Rediseño Azul Oscuro + Cian Neón, badge dorado `AJ EDITION`, distancia `Default`.

## `v03.00-AJ.18` → `v03.00-AJ.1` (Solución de los 4 bugs originales)
- **AJ.18:** Motor bloqueado en `OpenGL ES (Zink)` estable y perfil `Default`.
- **AJ.17:** Fuente TrueType suave `ui_font.zfont` en el HUD de FPS.
- **AJ.16–AJ.15 (FIX CRÍTICO — Bug #4):** Resueltas 7 fugas de sincronización `pthread` en **Mesa Zink** (`aj-zink-fence-leak.patch`), eliminando el congelamiento tras 5–10 min (verificado `27.3 min` / `90,600` frames continuos en DOORS).
- **AJ.14–AJ.5:** Sondas de memoria, hilos y `slab_null.log` para aislar la causa raíz del congelamiento.
- **AJ.11:** `static __thread bionic_tls_block_t` para evitar el crash `PAL.Linux,150 -> Kernel,2244`.
- **AJ.4:** Eliminado `RADV_PERFTEST=nircache` (evitaba `SIGSEGV` en `aco::parse_operand`).
- **AJ.3–AJ.1 (Bugs #1, #2 y #3):** Fix de truncado Netscape en `cookie.txt` + `fsync` (login persistente), audio `sceAudioOut` sincronizado, pantalla de carga limpia, `FIB3 OFF` en gfx7 (`CE-34878-0`), español y perfiles `Fat`/`Slim`/`Pro`.
