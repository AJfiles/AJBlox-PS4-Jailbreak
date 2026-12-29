# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-39` (Current Release)
- **Complete AJBlox/Hydroid PKG Cleanup:** Expanded *Clean Old PKGs* to detect **both** `AJHY00001-*.pkg` (including older `ps4-hydroid-*` builds) and `HYDR00001-*.pkg` while keeping the current/downloaded version and strictly never touching any other game or app.
- **Universal Safe Close-to-Install Prompt:** After downloading an update straight to `/data/pkg/`, AJBlox now offers a clean **"Close to Install Now?"** exit back to the PS4 XMB (works reliably across all jailbroken PS4 firmwares without risking mid-update corruption).
- **Live `/data` Free Space & Shader Cache Size:** Hovering *Clean Old PKGs*, *Reset Shader Cache*, or *Clear Temporary Cache* in *Tools & Account* now displays free space in `/data` (`GB`) and current Mesa shader cache size (`MB`).
- **Updated Header Badge:** Incremented green changes counter badge to `+39 cambios` / `+39 changes`.

## `v04.00-AJ-REVISION-38`
- **Smart, Cleaner FPS Overlay:** Never shows `FG: OFF` when Frame Gen is disabled. Dynamically displays `FG ON` / `FG AUTO` when active at `30 FPS`, and `PACE` when `Frame Pacing` is enabled.
- **Fixed Low HUD Opacity Tint:** Scaled the outer border opacity with a neutral dark-cyan tone so `Low` opacity stays cleanly transparent instead of looking tinted red.
- **Upgraded Quick HUD Menu (`L1 + R1 + △`):** Added live **`FPS: < 30 / 60 fps >`** switching right inside the Quick Menu, automatically hiding `FRAME GEN` when at `60 FPS`, and styled option labels in **UPPERCASE** with lowercase values for cleaner visual hierarchy.
- **Instant Hover Descriptions:** Navigating with the D-Pad in both the main menu and *Tools & Account* now updates the right-hand info card automatically **before** pressing `X`.
- **Dynamic Old AJBlox PKG Scanner:** *Clean Old AJBlox PKGs* now scans `/data/pkg/` first, reports the exact count and MB of older files, and asks for confirmation before removing them.
