# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-29` (Current Release)
- **Restored optimal APK download buffer sizes** (`64 KiB` chunk / `256 KiB` I/O buffer) for faster PS4 `sceHttp` throughput.
- **Full Spanish localization** across update download & log upload status messages.
- **Updated diagnostic log report title** to `AJBloxPS4-Log` (cookies remain automatically scrubbed before uploading to `dpaste.com`).
- **Added Arabic (العربية)** section to the repository README.
- **Official rebrand:** `AJBlox <PS4>` (`AJHY00001`), version `04.00`, custom splash banner, menu background, neon logo icon, and proper credit to `Base: Hydroid (nayefss16)`.
- **Major stability & crash fixes:**
  - Resolved the `~5–10 min` freeze/crash (`60 → 4 → 1 FPS` + frozen PS button) across multiple games (DOORS, Leyendas Ninja, Apeirophobia).
  - Verified **`27.3 min` / `90,600` continuous frames** in DOORS (`55.22 FPS` avg, `92.3%` ≥ 55 FPS) on PS4 Pro FW 9.00 (`1080p` output, `720p` render) with responsive PS button and clean exit.
- **Audio:** Working & synced in-game audio across multiple titles.
- **Persistent login:** Account session persists cleanly across app restarts and full console reboots.
- **Loading screen artifact fixed:** Grey center box / overlapping text eliminated.
- **UI & UX upgrades:**
  - Full Spanish language (`Espanol`) for menus, tools, loading bars, and system notifications.
  - Dark Navy + Neon Cyan redesign with gold `AJ EDITION` badge and centered progress bar.
  - Popup modal pickers (`X`) on all configuration options.
  - Clear render resolution labels: `Ultra Low 540p`, `Low 576p`, `Medium 720p`, `High 720p`, `Default 720p`.
  - Smooth TrueType FPS HUD font with live hotkeys (`L1+R1+Up/Triangle/Down/Right`) and on-screen guide card.
  - Dedicated `AJ Surprise` pill card (`Hold Triangle 2s` in main menu).
  - Locked renderer to stable `OpenGL ES (Zink)` (`720p`) to avoid `CE-34878-0` from Native Vulkan.
