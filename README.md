# VIC64E — Virtual Developer Preview v1.0

An experimental graphics extension for the Commodore 64, designed for the VIC-II Kawari Large architecture. This **source preview** contains the recovered VICE 3.10 source, VIC64E renderer source snapshots, an SDK and the interactive Ember Vault demo. It is an independent project; it is not an official VICE or Kawari release.

| Feature | Specification |
| --- | --- |
| Resolution | 320 × 200 pixels |
| Palette | 64 entries selected from 4,096 RGB444 colors |
| Tile graphics | 8 local colors per tile |
| Sprite slots | 64 |
| Projectile slots | 128 |
| Particle slots | 256 |
| Video standards | PAL, NTSC R8, NTSC R56A |

Object slots are capacity, not unlimited per-line visibility. A dense test of 32 sprites, 16 projectiles and 16 particles on one line passed.

## Download

Download the named **VIC64E_v1.0_Source_Preview.zip** release asset. This is a source-first preview for developers, not a precompiled Windows emulator. See [Build instructions](BUILD.md), [Quick Start](QUICK_START.md), and [SDK reference](VIC64E_ABI.md). The precompiled portable release is pending final source and dependency review.

## Validation

The accepted private runtime matched complete RTL in nine bounded scenarios (2,304,000 logical pixels, zero mismatches). Interactive PAL and both NTSC profiles were tested, including relocated Windows sessions on the development computer. These historical results do not qualify a fresh build. Physical board validation and clean-machine testing are pending. No firmware or FPGA bitstream is included.

## Licensing

VICE is GPL-2.0-or-later; its notices and license are preserved. See [Licensing notes](LICENSES.md). Original VIC64E standalone components retain their existing rights and notices; no blanket license is asserted for all project assets. This source preview excludes Commodore ROMs, bundled Windows dependency binaries, and the original frozen VICE executable. No endorsement by VICE or Kawari is implied.
