# VIC64E — Virtual Developer Preview

An experimental FPGA graphics extension for the Commodore 64, developed for the VIC-II Kawari Large architecture. This project includes a modified VICE x64sc emulator, a developer SDK and the interactive **Ember Vault** showcase.

## Graphics capabilities

| Feature | Specification |
| --- | --- |
| Resolution | 320 × 200 pixels |
| Global palette | 64 entries selected from 4,096 RGB444 colors |
| Tile graphics | 8 local colors per tile |
| Sprite slots | 64 |
| Projectile slots | 128 |
| Particle slots | 256 |
| Background | Hardware scrolling with wraparound |
| Video standards | PAL, NTSC 6567R8 and NTSC 6567R56A |

Object slots represent capacity, not a guarantee of unlimited objects per scanline. A dense test with 32 sprites, 16 projectiles and 16 particles on one line has passed.

## Download and get started

The public binary release is being prepared. Once released, download the named Windows x64 Developer Kit ZIP from **Releases**, rather than GitHub's automatically generated source archive. See [Quick Start](QUICK_START.md) for the launchers and controls and [SDK reference](VIC64E_ABI.md) for programming details.

## Validation and project status

Nine bounded full-RTL comparison scenarios produced 2,304,000 logical pixels with zero mismatches against the modified emulator. Interactive performance tests passed for PAL and both NTSC profiles. Portable PAL operation has also been tested on a relocated Windows installation. Physical validation on Kawari Large, full CDC/PLL qualification, and clean-machine portability testing are not complete. Experimental FPGA bitstreams are not supplied as flash-ready firmware.

## Licensing and attribution

VICE is an existing emulator project; see [VICE](https://vice-emu.sourceforge.io/). The modified VICE distribution must retain its applicable GPL notices and corresponding source. Separate licenses apply to third-party runtime libraries, ROMs and other components. Public binary distribution remains pending final source and licensing review. This is an independent development project, not an official release or endorsement by VICE or Kawari.
