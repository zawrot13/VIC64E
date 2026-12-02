[README.md](https://github.com/user-attachments/files/35770071/README.md)
# VIC64E — Extended Graphics for the Commodore 64

VIC64E is an experimental graphics extension for the Commodore 64, designed to expand the classic VIC-II graphics model while keeping the 6510 CPU responsible for game logic. The project includes a modified VICE x64sc emulator, a shared RTL-based graphics renderer, a developer SDK and two playable game showcases.

## Graphics capabilities

| Feature | VIC64E |
| --- | --- |
| Extended display | 320 × 200 pixels |
| Graphics | Wrapping tile plane, eight palette slots per tile |
| Palette | 64 programmable entries selected from 4,096 RGB444 colors |
| Scrolling | Hardware horizontal and vertical scrolling |
| Sprite descriptors | Up to 64 |
| Projectile descriptors | Up to 128 |
| Particle descriptors | Up to 256 |
| Video profiles | PAL, NTSC and NTSC OLD |

Descriptor counts are pool capacities, not a guarantee of simultaneous visible objects on a single scanline.

## Game showcases

**Ember Vault** — A top-down action demo showing multidirectional scrolling, animated characters and combat.

**Neon Ascent** — A vertical scrolling action platformer with air control, wall slides, wall jumps, enemy fire, projectiles and particle effects. The game uses shaded tiles and sprites to demonstrate the extended palette.

Both demos execute as 6510 programs using the VIC64E interface; they are not PC-native simulations of C64 games.

## Getting started

The Windows x64 portable edition is designed for an extract-and-play experience. When the release is available, visit the [Releases page](https://github.com/zawrot13/VIC64E/releases) to obtain the package. Extract it to a writable ASCII-only directory such as `C:\VIC64E`.

- Run `VERIFY_PACKAGE.cmd` to verify package integrity.
- Run `START_DEMO_PAL.cmd` to play Ember Vault.
- Run `START_NEON_ASCENT_PAL.cmd` to play Neon Ascent.
- Run `START_CLASSIC_PAL.cmd` to start classic C64 mode.
- Drag a compatible PRG onto `START_VICE_PAL.cmd` to run it in extended mode.

NTSC and NTSC OLD launchers are also included. Consult `QUICK_START.md` inside the package for controls and details.

## Developer SDK

The experimental ABI 1 SDK includes the register and memory map, programming examples and game source code. See `VIC64E_ABI.md`, `sdk/README.md` and `BUILD.md` inside the corresponding packages.

## Validation and hardware roadmap

The modified emulator and the three profile-specific renderers have been rebuilt from source and tested in PAL, NTSC and NTSC OLD configurations. The initial renderer warm-up can skip updates; bounded tests do not establish universal frame-rate guarantees. Both game showcases have been playtested by the project owner.

The FPGA target is the VIC-II Kawari Large platform. Physical hardware qualification is pending. This emulator release does not provide a validated FPGA bitstream or claim exhaustive hardware/emulator equivalence. Do not flash a board using the emulator packages.

## Downloads and licensing

The planned v1.0 release assets are Windows Portable, Source, Developer SDK and SHA-256 checksums. Distribution is subject to the applicable licenses and rights for each component, including VICE, ROMs, runtime libraries and original project assets. VICE is licensed under GPL version 2 or later. See the accompanying licensing and source documentation for details. VIC64E is an independent project; no endorsement by the VICE or Kawari teams is implied.
