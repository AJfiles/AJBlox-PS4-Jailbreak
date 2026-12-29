# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-33` (Current Release)
- **Fixed GitHub Release PKG Auto-Download (`0x80431073`):** Raised `libSceHttp` response header limit to `32 KiB` via `sceHttpSetResponseHeaderMaxSize` (and HTTP pool to `256 KiB`) so GitHub's `5.7 KB` `302` redirect headers download cleanly.
- **Fixed `.pkg` Integrity Validation:** Validated downloaded `.pkg` files using PS4 CNT magic (`\x7fCNT`) instead of ZIP magic (`PK\x03\x04`), and stopped reusing a stale `/data/hydroid/update.pkg` when downloading a newer release.

## `v04.00-AJ-REVISION-32`
- **Instant Quick HUD Menu (`L1 + R1 + △`):** Dedicated GPU buffers and cached geometry remove per-frame buffer reallocation and clobbering, eliminating the ~1.5 s input/apply delay. Settings saves are deferred until the menu closes, and input polling runs at `8 ms`.
- **Clean Exit Fix (`CE-34778-0` / `CE-34878-0`):** Exiting from the Quick HUD Menu (`Salir de AJBlox`) or `L1 + R1 + Options` while Roblox is active now exits cleanly via OrbisOS `sceSystemServiceLoadExec("exit")` after flushing cookies/logs/settings instead of tearing down audio/GL destructors under live threads.

## `v04.00-AJ-REVISION-31`
- **Interactive In-Game Quick HUD Menu (`L1 + R1 + △`):** Real floating neon menu directly over the game to toggle FPS HUD (`ON/OFF`), Style (`FPS Only` / `FPS+Res` / `Full`), Size (`Small` / `Normal` / `Large`), Position (6 corners/centers), live Frame Gen 2x (`Off` / `Auto` / `2x`), and clean exit — without passing menu inputs to the game behind it.
- **Disabled background diagnostic telemetry** for cleaner performance and less disk I/O during gameplay.
- **Protected Mesa shader cache:** *Clear Cache* now cleans only temporary files and preserves compiled shaders so subsequent game launches stay smooth.
- **Smoother initial audio buffering** during heavy scene loads (`48 kHz` stereo output).
- **Numeric revision comparison** in the built-in GitHub update checker (`REVISION-99` → `REVISION-100` safe).
- **Removed `Send Log to Dev`** option (10-row layout) and embedded build attribution signature.
