# Quick Start — VIC64E v1.0 Source Preview

This release needs a local build. A precompiled, no-install Developer Kit is not yet available publicly.

1. Download `VIC64E_v1.0_Source_Preview.zip` from Releases and extract the entire ZIP.
2. Follow [BUILD.md](BUILD.md) to build the emulator and renderer DLLs using MSYS2 UCRT64 and your authorized VICE source data/ROMs.
3. After the build succeeds, double-click `START_DEMO_PAL.cmd`.
4. Move with numeric keypad **8 / 2 / 4 / 6**; press **0** to fire. Defeat the guardians and activate the runes.
5. Close VICE when finished. If a launcher displays an error, keep its session log.

| Launcher | Function |
| --- | --- |
| `START_DEMO_PAL.cmd` | Ember Vault PAL |
| `START_DEMO_NTSC.cmd` | Ember Vault NTSC R8 |
| `START_DEMO_NTSC_OLD.cmd` | Ember Vault NTSC R56A |
| `START_VICE_PAL.cmd` | VIC64E-capable BASIC / custom PRG |
| `START_CLASSIC_PAL.cmd` | Classic C64 mode |

Drag a PRG onto the corresponding `START_VICE_*.cmd` launcher to run it. Read [VIC64E_ABI.md](VIC64E_ABI.md) and `sdk/` before writing programs. The SDK's assembly example is illustrative, and its conservative busy-polling guidance should be followed. Hardware validation is pending.
