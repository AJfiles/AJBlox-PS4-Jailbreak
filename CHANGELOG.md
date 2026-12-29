# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-37` (Current Release)
- **Smart Frame Gen Lock (`30 FPS` rule):** Frame Gen 2x (`Auto` / `2x`) can now only be enabled when FPS Limit is set to `30 FPS`. Switching to `60 FPS` automatically locks Frame Gen to `OFF` in both the launcher and Quick HUD Menu.
- **Smart `Frame Pacing` Option:** New toggle right below FPS Limit that smoothly paces frames to your selected cap (`30` or `60 FPS`).
- **Full Spanish Font Support (`ZFN2` Latin-1):** Regenerated `ui_font.zfont` with full Spanish glyphs (`ñ Ñ á é í ó ú ü ¿ ¡`) and UTF-8 decoding in both the launcher and in-game HUD.
- **Persisted FPS HUD Settings + Opacity Control:** HUD ON/OFF, Style, Size, Position, and new **HUD Opacity** (`Low` / `Medium` / `High` in Quick HUD Menu) are now saved in `hydroid_settings.ini`. Also nudged `FPS Only` text down ~3 px for tighter vertical centering.
- **Smart Old AJBlox PKG Cleanup:** New **Clean Old AJBlox PKGs** tool in *Tools & Account* (above *Update Roblox APK*) plus optional post-update prompt (`Yes` / `No`). Strictly removes only `AJHY00001-AJBlox-*.pkg` files — never touches other games or apps.
- **Separate Shader Cache Reset:** New **Reset Shader Cache** button in *Tools & Account* (between *Update Roblox APK* and *Clear Temporary Cache*). *Clear Temporary Cache* keeps shaders protected.
- **Controls & Sensitivity Modal + Double Cursor Fix:** Press `X` on *Controls* to configure mode, Mouse Sensitivity (`0.6x–1.8x`), and Right Stick Sensitivity (`0.7x–1.6x`). Disabled redundant host software cursor overlay in-game to avoid double cursors.
- **Zero-Warning Cleanup:** Removed unused `shim_glTex*` debug shims and unused variables in `app_main.cpp`.

## `v04.00-AJ-REVISION-36`
- **Polished `FPS Only` Overlay & Neon Border:** Fixed vertical centering and added balanced horizontal centering for the `FPS Only` preset, plus a crisp outer neon border and dark navy glass pill matching the AJBlox theme.
- **Single Clean In-Game Shortcut (`L1 + R1 + △`):** Removed redundant `L1+R1+Up/Down/Right/Options` shortcuts from both the runtime loop and the main launcher guide card. Everything (HUD ON/OFF, style, size, position, Frame Gen, return to menu, exit) is now cleanly inside the Quick HUD Menu.
- **Updated Header Badge:** Incremented green changes counter badge to `+36 cambios` / `+36 changes`.
