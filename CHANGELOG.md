# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-36` (Current Release)
- **Polished `FPS Only` Overlay & Neon Border:** Fixed vertical centering and added balanced horizontal centering for the `FPS Only` preset, plus a crisp outer neon border and dark navy glass pill matching the AJBlox theme.
- **Single Clean In-Game Shortcut (`L1 + R1 + △`):** Removed redundant `L1+R1+Up/Down/Right/Options` shortcuts from both the runtime loop and the main launcher guide card. Everything (HUD ON/OFF, style, size, position, Frame Gen, return to menu, exit) is now cleanly inside the Quick HUD Menu.
- **Updated Header Badge:** Incremented green changes counter badge to `+36 cambios` / `+36 changes`.

## `v04.00-AJ-REVISION-35`
- **Direct `/data/pkg/` Update Downloads:** In-app updates now download straight to `/data/pkg/AJHY00001-AJBlox-<tag>.pkg` so they appear immediately in **GoldHEN → Debug Settings → Package Installer** (no `/data/hydroid/update.pkg` copy).
- **Updated Header Badge:** Incremented green changes counter badge to `+35 cambios` / `+35 changes`.

## `v04.00-AJ-REVISION-34`
- **Instant Quick HUD Menu Wakeup (`L1 + R1 + △`):** Input polling lowered to `4 ms` with an idle render-loop wakeup nudge so menu navigation and changes redraw immediately even when Roblox Home is idle, plus `[qmenu] frame latency=...` diagnostics for slow frames.
- **New `Volver al menu AJBlox (X)` Option:** Quick HUD Menu now has 7 rows — both **Return to AJBlox Menu** (clean self-relaunch to launcher) and **Exit AJBlox** (clean exit to PS4 XMB).
- **Green Changes Counter Badge:** Added a green rounded-outline badge (`+34 cambios` / `+34 changes`) right beside `Base: Hydroid (nayefss16)` in the main launcher header.
