# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-40` (Current Release)
- **Fixed `/data` Free Space Readout:** Switched from the stubbed `statvfs()` to native FreeBSD `SYS_statfs` (`396`) so real free GB in `/data` are displayed in *Tools & Account*.
- **Accurate Shader Cache Readout:** Now displays both file count and exact size (`KB` when `< 1 MB`, `MB` otherwise) for `/data/hydroid/mesa` + `/data/hydroid/cache/mesa_cache`.
- **Scrollable PKG Cleanup Preview List:** *Clean Old PKGs* (and the post-update prompt) now opens a scrollable list showing every exact `AJHY00001-*.pkg` / `HYDR00001-*.pkg` filename to be removed (`↑/↓` scroll, `X` delete all, `O` cancel).
- **Zero-Warning Build:** Removed unused `log_unique_tex_fmt` helper and explicitly initialized all `g_hydroid_cfg` fields.
- **Updated Header Badge:** Incremented green changes counter badge to `+40 cambios` / `+40 changes`.

## `v04.00-AJ-REVISION-39`
- **Complete AJBlox/Hydroid PKG Cleanup:** Expanded *Clean Old PKGs* to detect **both** `AJHY00001-*.pkg` (including older `ps4-hydroid-*` builds) and `HYDR00001-*.pkg` while keeping the current/downloaded version and strictly never touching any other game or app.
- **Universal Safe Close-to-Install Prompt:** After downloading an update straight to `/data/pkg/`, AJBlox now offers a clean **"Close to Install Now?"** exit back to the PS4 XMB (works reliably across all jailbroken PS4 firmwares without risking mid-update corruption).
- **Live `/data` Free Space & Shader Cache Size:** Hovering *Clean Old PKGs*, *Reset Shader Cache*, or *Clear Temporary Cache* in *Tools & Account* now displays free space in `/data` (`GB`) and current Mesa shader cache size (`MB`).
