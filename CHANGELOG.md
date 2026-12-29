# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-35` (Current Release)
- **Direct `/data/pkg/` Update Downloads:** In-app updates now download straight to `/data/pkg/AJHY00001-AJBlox-<tag>.pkg` so they appear immediately in **GoldHEN → Debug Settings → Package Installer** (no `/data/hydroid/update.pkg` copy).
- **Updated Header Badge:** Incremented green changes counter badge to `+35 cambios` / `+35 changes`.

## `v04.00-AJ-REVISION-34`
- **Instant Quick HUD Menu Wakeup (`L1 + R1 + △`):** Input polling lowered to `4 ms` with an idle render-loop wakeup nudge so menu navigation and changes redraw immediately even when Roblox Home is idle, plus `[qmenu] frame latency=...` diagnostics for slow frames.
- **New `Volver al menu AJBlox (X)` Option:** Quick HUD Menu now has 7 rows — both **Return to AJBlox Menu** (clean self-relaunch to launcher) and **Exit AJBlox** (clean exit to PS4 XMB).
- **Green Changes Counter Badge:** Added a green rounded-outline badge (`+34 cambios` / `+34 changes`) right beside `Base: Hydroid (nayefss16)` in the main launcher header.

## `v04.00-AJ-REVISION-33`
- **Fixed GitHub Release PKG Auto-Download (`0x80431073`):** Raised `libSceHttp` response header limit to `32 KiB` via `sceHttpSetResponseHeaderMaxSize` (and HTTP pool to `256 KiB`) so GitHub's `5.7 KB` `302` redirect headers download cleanly.
- **Fixed `.pkg` Integrity Validation:** Validated downloaded `.pkg` files using PS4 CNT magic (`\x7fCNT`) instead of ZIP magic (`PK\x03\x04`), and stopped reusing a stale `/data/hydroid/update.pkg` when downloading a newer release.
