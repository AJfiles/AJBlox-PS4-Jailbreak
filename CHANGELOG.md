# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-38` (Current Release)
- **Smart, Cleaner FPS Overlay:** Never shows `FG: OFF` when Frame Gen is disabled. Dynamically displays `FG ON` / `FG AUTO` when active at `30 FPS`, and `PACE` when `Frame Pacing` is enabled.
- **Fixed Low HUD Opacity Tint:** Scaled the outer border opacity with a neutral dark-cyan tone so `Low` opacity stays cleanly transparent instead of looking tinted red.
- **Upgraded Quick HUD Menu (`L1 + R1 + △`):** Added live **`FPS: < 30 / 60 fps >`** switching right inside the Quick Menu, automatically hiding `FRAME GEN` when at `60 FPS`, and styled option labels in **UPPERCASE** with lowercase values for cleaner visual hierarchy.
- **Instant Hover Descriptions:** Navigating with the D-Pad in both the main menu and *Tools & Account* now updates the right-hand info card automatically **before** pressing `X`.
- **Dynamic Old AJBlox PKG Scanner:** *Clean Old AJBlox PKGs* now scans `/data/pkg/` first, reports the exact count and MB of older `AJHY00001-AJBlox-*.pkg` files, and asks for confirmation before removing them.
- **Fixed stale `[qmenu] frame latency` timestamp** by resetting `g_qmenu_req_us` after each measurement.

## `v04.00-AJ-REVISION-37`
- **Smart Frame Gen Lock (`30 FPS` rule):** Frame Gen 2x (`Auto` / `2x`) can now only be enabled when FPS Limit is set to `30 FPS`. Switching to `60 FPS` automatically locks Frame Gen to `OFF` in both the launcher and Quick HUD Menu.
- **Smart `Frame Pacing` Option:** New toggle right below FPS Limit that smoothly paces frames to your selected cap (`30` or `60 FPS`).
- **Full Spanish Font Support (`ZFN2` Latin-1):** Regenerated `ui_font.zfont` with full Spanish glyphs (`ñ Ñ á é í ó ú ü ¿ ¡`) and UTF-8 decoding in both the launcher and in-game HUD.
- **Persisted FPS HUD Settings + Opacity Control:** HUD ON/OFF, Style, Size, Position, and new **HUD Opacity** (`Low` / `Medium` / `High` in Quick HUD Menu) are now saved in `hydroid_settings.ini`. Also nudged `FPS Only` text down ~3 px for tighter vertical centering.
- **Smart Old AJBlox PKG Cleanup:** New **Clean Old AJBlox PKGs** tool in *Tools & Account* (above *Update Roblox APK*) plus optional post-update prompt (`Yes` / `No`). Strictly removes only `AJHY00001-AJBlox-*.pkg` files — never touches other games or apps.
- **Separate Shader Cache Reset:** New **Reset Shader Cache** button in *Tools & Account* (between *Update Roblox APK* and *Clear Temporary Cache*). *Clear Temporary Cache* keeps shaders protected.
- **Controls & Sensitivity Modal + Double Cursor Fix:** Press `X` on *Controls* to configure mode, Mouse Sensitivity (`0.6x–1.8x`), and Right Stick Sensitivity (`0.7x–1.6x`). Disabled redundant host software cursor overlay in-game to avoid double cursors.
