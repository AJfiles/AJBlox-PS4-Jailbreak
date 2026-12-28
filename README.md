<div align="center">

<img src="assets/banner.png" alt="AJBlox PS4 Banner" width="100%" />

# 🎮 AJBlox `<PS4>` — AJ Edition

**Roblox en PlayStation 4 (GoldHEN / Jailbreak) — Optimizado, estable, con audio y en Español**

[![Latest Release](https://img.shields.io/github/v/release/AJfiles/AJBlox-PS4-Jailbreak?style=for-the-badge&color=00B4FF&label=Release)](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-PS4%20%7C%20PS4%20Pro-003791?style=for-the-badge&logo=playstation)](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)
[![Firmware](https://img.shields.io/badge/Tested%20FW-9.00%20GoldHEN-FFB703?style=for-the-badge)](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)
[![Title ID](https://img.shields.io/badge/Title%20ID-AJHY00001-00E5A0?style=for-the-badge)](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)

**Base:** [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4) &nbsp;|&nbsp; **Release-only repository (PKG)**

[🇪🇸 Español](#-español) &nbsp;•&nbsp; [🇺🇸 English](#-english) &nbsp;•&nbsp; [🇸🇦 العربية](#-العربية)

</div>

---

> [!IMPORTANT]
> **Sin binarios de Roblox / No Roblox binaries:** Este repositorio **no** incluye APK ni archivos de Roblox. El propio launcher descarga automáticamente el paquete oficial de Android `x86_64` directamente en la consola (`/data/hydroid/game/`).
>
> **Solo releases (PKG):** Esta edición se distribuye únicamente como paquete FPKG listo para instalar con GoldHEN.

---

## 🇪🇸 Español

### ✅ Problemas principales resueltos respecto a la base original
- **Estabilidad en sesiones largas (fix del congelamiento / crash a los 5–10 min):** Se corrigió el fallo crítico que provocaba caída brusca de FPS (`60 → 4 → 1 FPS`), congelamiento del botón PS y reinicio forzoso de la consola. Probado en sesiones continuas largas sin cierres.
- **Audio funcionando:** Sonido audible y sincronizado dentro de los juegos (verificado en **DOORS**, **Leyendas Ninja** y **Apeirophobia**).
- **Inicio de sesión persistente:** La cuenta ya no se cierra al salir y volver a entrar a la aplicación ni al reiniciar la consola.
- **Pantalla de carga limpia:** Eliminado el recuadro gris central con textos encimados.

### ✨ Novedades de AJ Edition (`v04.00-AJ-REVISION-30`)
- **Idioma Español completo** (menú principal, herramientas, barra de carga y notificaciones del sistema) + Inglés y Árabe.
- **Rediseño visual Azul Oscuro + Cian Neón** con logo e ícono propios (`AJBlox <PS4>`), badge dorado `AJ EDITION` y barra de carga centrada.
- **Ventanitas desplegables al pulsar `X`** en todos los ajustes (Calidad gráfica, Distancia de render, Límite de FPS, Frame Gen, Controles e Idioma).
- **Resoluciones claras por perfil gráfico:**
  - `Ultra Low 540p` (`960×540`)
  - `Low 576p` (`1024×576`)
  - `Medium 720p` (`1280×720`)
  - `High 720p` (`1280×720`)
  - `Default 720p` (sin overrides de calidad, controla el deslizador dentro de Roblox)
- **Distancia de render `Default`**, además de `Near`, `Normal` y `Far`.
- **Frame Gen 2x (`VCFG`)** opcional (`Off` / `Auto` / `2x`: ~30 RAW → ~60 FG FPS).
- **HUD de FPS mejorado** con fuente suave TrueType y presets/posiciones en vivo.
- **Actualizador integrado** apuntando directamente a los Releases de este repositorio (`AJfiles/AJBlox-PS4-Jailbreak`).
- **Title ID propio (`AJHY00001`):** coexiste sin sobreescribir instalaciones de `HYDR00001` o `CUSA99901`.
- **Sorpresa AJ:** mantén `△` (`Triángulo`) durante `2s` en el menú principal.

### 🖥️ Entorno de pruebas
- **Consola:** PlayStation 4 Pro (FW **9.00**, GoldHEN)
- **Salida de video:** `1080p` en consola (renderizado interno de la app a **`720p`** nativo / `540p–576p` en modos bajos)
- **Motor gráfico:** `OpenGL ES (Zink)` — bloqueado por estabilidad frente a Vulkan Nativo (`CE-34878-0`)
- **Rendimiento medido (DOORS, `Medium 720p`, PS4 Pro):**
  - `55.22 FPS` de media en sesión larga (`27.3 min`, **`90,600` frames** continuos)
  - `92.3%` del tiempo a **≥ 55 FPS**
  - Cierre limpio y botón PS completamente responsivo

### 🎮 Atajos del mando
| Combinación | Acción |
|---|---|
| `L1 + R1 + Arriba` | Mostrar / Ocultar HUD de FPS |
| `L1 + R1 + △` | Cambiar estilo del HUD (`Solo FPS` / `FPS + Res` / `Completo`) |
| `L1 + R1 + Abajo` | Mover posición del HUD (6 esquinas/centros) |
| `L1 + R1 + Derecha` | Cambiar Frame Gen (`Off` / `Auto` / `2x`) |
| `L1 + △` | Abrir teclado virtual de PS4 (en juego) |
| `L2 / R2` (menú) | Cambiar perfil rápido (`Fat` / `Slim` / `Pro`) |
| `△` mantener `2s` (menú) | Sorpresa AJ |
| `L1 + R1 + Options` | Salir limpiamente de la aplicación |

### 📥 Instalación
1. Descarga el `.pkg` más reciente desde la sección **[Releases](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)**.
2. Cópialo a una USB o envíalo por FTP a `/data/pkg/` en tu PS4.
3. Instálalo desde **GoldHEN → Package Installer**.
4. Abre **AJBlox `<PS4>`**: en el primer inicio (o desde *Herramientas y Cuenta → Actualizar APK Roblox*) se descargará automáticamente el cliente oficial `x86_64`.
5. Inicia sesión desde *Herramientas y Cuenta → Inicio Rápido (6 dígitos)*.

### ⚠️ Limitaciones conocidas
- El modo **Vulkan Nativo** está desactivado porque provoca `CE-34878-0` en PS4.
- El contador de FPS de GoldHEN muestra `0.00` (usa el HUD propio de AJBlox con `L1 + R1 + Arriba`).
- La fuente `ui_font.zfont` cubre caracteres ASCII estándar (el español se muestra sin tildes ni `ñ`).

---

## 🇺🇸 English

### ✅ Major Fixes Over Upstream Base
- **Long-session stability (fixed the 5–10 min freeze / crash):** Resolved the root cause behind the sudden FPS drop (`60 → 4 → 1 FPS`), frozen PS button, and forced console shutdown. Verified on long continuous sessions with clean exit.
- **Working audio:** Audible, synced game audio verified across **DOORS**, **Leyendas Ninja**, and **Apeirophobia**.
- **Persistent login:** Your Roblox session now persists across app restarts and full console reboots.
- **Clean loading screen:** Fixed the grey center box / overlapping text artifact.

### ✨ Highlights (`v04.00-AJ-REVISION-30`)
- **Spanish UI & notifications** alongside English and Arabic.
- **Dark Navy + Neon Cyan redesign** with custom `AJBlox <PS4>` icon/banner, gold `AJ EDITION` badge, and centered progress bar.
- **Modal popup pickers (`X`)** for Graphics Quality, Render Distance, FPS Limit, Frame Gen, Control Mode, and Language.
- **Clear render resolution labels:** `Ultra Low 540p`, `Low 576p`, `Medium 720p`, `High 720p`, `Default 720p`.
- **Optional VCFG 2x Frame Gen** (`Off` / `Auto` / `2x`).
- **Smooth TrueType FPS HUD** with live style & position hotkeys.
- **Dedicated Title ID (`AJHY00001`)** that coexists with `HYDR00001` and `CUSA99901`.
- **Built-in update checker** pointing directly to `AJfiles/AJBlox-PS4-Jailbreak` releases.

### 🖥️ Test Environment
- **Console:** PlayStation 4 Pro (FW **9.00**, GoldHEN)
- **Video output:** `1080p` console output (app renders at **`720p`**, or `540p/576p` on lower presets)
- **Measured DOORS (`Medium 720p`):** **`27.3 min` / `90,600` frames**, **`55.22 FPS` avg**, **`92.3%`** of windows ≥ 55 FPS, responsive PS button & clean exit.

### 🙏 Créditos / Credits
- **AJ Edition (`AJBlox <PS4>`):** AJ (`@ajk.al`)
- **Base project:** [Hydroid PS4 — nayefss16/roblox-on-jailbreak-ps4](https://github.com/nayefss16/roblox-on-jailbreak-ps4)
- **Frame Generation engine concept:** VCFG (`vcfg-labs/vcfg`)

---

<div dir="rtl" align="right">

## 🇸🇦 العربية

### ✅ أبرز الإصلاحات مقارنة بالنسخة الأساسية
- **استقرار طويل المدى (إصلاح التجمد والانهيار بعد 5–10 دقائق):** تم حل السبب الجذري لهبوط الإطارات (`60 → 4 → 1 FPS`) وتجمد زر PS وإعادة التشغيل القسري. تم الاختبار في جلسات طويلة متواصلة دون إغلاق مفاجئ.
- **الصوت يعمل:** صوت واضح ومتزامن داخل الألعاب (تم التحقق في **DOORS** و **Leyendas Ninja** و **Apeirophobia**).
- **بقاء تسجيل الدخول:** الحساب يبقى محفوظًا بعد إغلاق التطبيق وإعادة فتحه وبعد إعادة تشغيل الجهاز بالكامل.
- **إصلاح شاشة التحميل:** إزالة المربع الرمادي في المنتصف وتداخل النصوص.

### ✨ مميزات إصدار AJ (`v04.00-AJ-REVISION-30`)
- **دعم اللغة الإسبانية والإنجليزية والعربية.**
- **تصميم جديد باللون الأزرق الداكن والسيان النيون** مع شعار وأيقونة `AJBlox <PS4>` وشارة ذهبية `AJ EDITION` وشريط تحميل في المنتصف.
- **نوافذ اختيار منبثقة بالزر `X`** لجميع إعدادات القائمة.
- **وضوح دقة الرسم لكل وضع:** `Ultra Low 540p`، `Low 576p`، `Medium 720p`، `High 720p`، `Default 720p`.
- **توليد الإطارات VCFG 2x اختياري** (`Off` / `Auto` / `2x`).
- **عداد FPS بخط ناعم** مع اختصارات مباشرة أثناء اللعب (`L1+R1+أعلى/مثلث/أسفل/يمين`).
- **مُعرّف خاص (`AJHY00001`)** يعمل بجانب `HYDR00001` و `CUSA99901` دون استبدالهما.
- **فاحص تحديثات مدمج** يشير مباشرة إلى إصدارات `AJfiles/AJBlox-PS4-Jailbreak`.

### 🖥️ بيئة الاختبار
- **الجهاز:** PlayStation 4 Pro (FW **9.00**، GoldHEN)
- **دقة الإخراج:** `1080p` (دقة الرسم الداخلية **`720p`** أو `540p/576p` في الأوضاع المنخفضة)
- **الأداء المقاس (DOORS، `Medium 720p`):** **`27.3 دقيقة` / `90,600` إطار**، بمتوسط **`55.22 FPS`** و **`92.3%`** من الوقت ≥ 55 FPS، مع زر PS مستجيب وإغلاق نظيف.

### 📥 التثبيت
1. نزّل أحدث ملف `.pkg` من صفحة **[Releases](https://github.com/AJfiles/AJBlox-PS4-Jailbreak/releases/latest)**.
2. انقله إلى USB أو عبر FTP إلى `/data/pkg/`.
3. ثبّته من **GoldHEN → Package Installer**.
4. افتح **AJBlox `<PS4>`**: عند أول تشغيل سيتم تنزيل عميل Roblox الرسمي لـ Android `x86_64` تلقائيًا.

### ⚠️ ملاحظات معروفة
- بعض البطاقات الجديدة المضافة في إصدار AJ (دليل الاختصارات وبطاقة `AJ Surprise`) تُعرض بالحروف اللاتينية لأن أطلس الخط العربي المدمج (`ui_ar.ztex`) ثابت من المشروع الأساسي.
- وضع **Vulkan Native** معطّل لتفادي خطأ `CE-34878-0` على PS4.
- عداد GoldHEN يعرض `0.00` (استخدم عداد AJBlox المدمج عبر `L1 + R1 + أعلى`).

</div>

<div align="center">
<sub>Compatibilidad homebrew únicamente — no contiene binarios de Roblox ni modificaciones para trampas. / Homebrew compatibility project only — contains no Roblox binaries or cheats.</sub>
</div>
