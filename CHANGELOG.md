# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-34` (Current Release)
- **Instant Quick HUD Menu Wakeup (`L1 + R1 + △`):** Input polling lowered to `4 ms` with an idle render-loop wakeup nudge so menu navigation and changes redraw immediately even when Roblox Home is idle, plus `[qmenu] frame latency=...` diagnostics for slow frames.
- **New `Volver al menu AJBlox (X)` Option:** Quick HUD Menu now has 7 rows — both **Return to AJBlox Menu** (clean self-relaunch to launcher) and **Exit AJBlox** (clean exit to PS4 XMB).
- **Green Changes Counter Badge:** Added a green rounded-outline badge (`+34 cambios` / `+34 changes`) right beside `Base: Hydroid (nayefss16)` in the main launcher header.

## `v04.00-AJ-REVISION-33`
- **Fixed GitHub Release PKG Auto-Download (`0x80431073`):** Raised `libSceHttp` response header limit to `32 KiB` via `sceHttpSetResponseHeaderMaxSize` (and HTTP pool to `256 KiB`) so GitHub's `5.7 KB` `302` redirect headers download cleanly.
- **Fixed `.pkg` Integrity Validation:** Validated downloaded `.pkg` files using PS4 CNT magic (`\x7fCNT`) instead of ZIP magic (`PK\x03\x04`), and stopped reusing a stale `/data/hydroid/update.pkg` when downloading a newer release.

## `v04.00-AJ-REVISION-32`
- **Instant Quick HUD Menu (`L1 + R1 + △`):** Dedicated GPU buffers and cached geometry remove per-frame buffer reallocation and clobbering, eliminating the ~1.5 s input/apply delay. Settings saves are deferred until the menu closes, and input polling runs at `8 ms`.
- **Clean Exit Fix (`CE-34778-0` / `CE-34878-0`):** Exiting from the Quick HUD Menu (`Salir de AJBlox`) or `L1 + R1 + Options` while Roblox is active now exits cleanly via OrbisOS `sceSystemServiceLoadExec("exit")` after flushing cookies/logs/settings instead of tearing down audio/GL destructors under live threads.
