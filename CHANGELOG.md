# Changelog — AJBlox `<PS4>` (`AJHY00001`)

Base: [Hydroid PS4 (`nayefss16/roblox-on-jailbreak-ps4`)](https://github.com/nayefss16/roblox-on-jailbreak-ps4)

## `v04.00-AJ-REVISION-41` (Current Release)
- **Redesigned Quick HUD Menu (`L1 + R1 + △`):** Upgraded to a modern glassmorphic layout with outer cyan glow, header/footer dividers, individual row cards, right-aligned value pills, and a colored left accent bar on the active row.
- **Spanish `Generar fotogramas x2` (Simplified to `Off` / `2x ON`):** Removed the redundant `Auto` mode — since Frame Gen is only unlocked at `30 FPS`, it now cleanly toggles between `Off` and `2x ON` in both the main menu and Quick HUD Menu.
- **Generated FPS Counter (`GEN: +X`):** When `Generar fotogramas x2` is active at `30 FPS`, the overlay now displays base **`FPS: 30`**, generated **`GEN: +30`**, and **`TOTAL: 60  FG 2X  720P`** (`PACE` if enabled).
- **Fixed `???/???` in PKG Cleanup Modal:** Replaced unsupported Unicode arrow/bullet glyphs with clean `Arriba/Abajo` (`Up/Down`) and `-` ASCII characters.
- **Updated Header Badge:** Incremented green changes counter badge to `+41 cambios` / `+41 changes`.

## `v04.00-AJ-REVISION-40`
- **Fixed `/data` Free Space Readout:** Switched from the stubbed `statvfs()` to native FreeBSD `SYS_statfs` (`396`) so real free GB in `/data` are displayed in *Tools & Account*.
- **Accurate Shader Cache Readout:** Now displays both file count and exact size (`KB` when `< 1 MB`, `MB` otherwise) for `/data/hydroid/mesa` + `/data/hydroid/cache/mesa_cache`.
- **Scrollable PKG Cleanup Preview List:** *Clean Old PKGs* (and the post-update prompt) now opens a scrollable list showing every exact `AJHY00001-*.pkg` / `HYDR00001-*.pkg` filename to be removed.
- **Zero-Warning Build:** Removed unused `log_unique_tex_fmt` helper and explicitly initialized all `g_hydroid_cfg` fields.
