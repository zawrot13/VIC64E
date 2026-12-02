# VIC64E Developer Kit — Quick Start

## Requirements

- Windows 10 or 11, 64-bit, with Windows PowerShell.
- The complete Developer Kit ZIP and any ROM files required by the release instructions.
- A writable folder with a simple ASCII path, such as `C:\VIC64E`.

No FPGA, Python, MSYS2 or Efinity installation is needed to launch the portable emulator. The current portable build is a private test; public download availability and ROM setup remain subject to release review.

## Play Ember Vault

1. Extract the entire Developer Kit archive into your chosen folder. Do not run it directly inside the ZIP or move the executable on its own.
2. Open the extracted folder and optionally run `VERIFY_PACKAGE.cmd` to verify its integrity.
3. Double-click `START_DEMO_PAL.cmd` to start the showcase. For NTSC use `START_DEMO_NTSC.cmd`, or `START_DEMO_NTSC_OLD.cmd` for the older NTSC model.
4. Use the numeric keypad: 8 = up, 2 = down, 4 = left, 6 = right, 0 = fire. Enable Num Lock if needed.
5. Close the VICE window when finished.

## Run your own C64 programs

Double-click `START_VICE_PAL.cmd` to start at BASIC with VIC64E support available. Drag a `.prg` file onto the same launcher to autostart your program. NTSC equivalents are also included. Your program must explicitly unlock and enable VIC64E to use the extended graphics mode. For ordinary C64 operation without the extension, use `START_CLASSIC_PAL.cmd`.

## Start developing

Read `sdk/ABI.md` for the register protocol, VRAM layout and descriptor formats. The SDK includes `vic64e.inc` and `example.s` as illustrative assembly material. The Ember Vault builder and renderer sources are supplied under `source/` in the current test package. Building programs or sources may require additional development tools. Poll the VRAM busy flag and check sticky errors; do not assume back-to-back writes are safe.

## Troubleshooting

If the emulator does not start, confirm that you extracted the complete archive to a writable ASCII-only path and followed any ROM setup instructions supplied with the release. Do not download random DLLs. VICE may print diagnostic messages such as `reconstructed commandline options` and `VSP Bug: safe channels are` when closing; these messages alone do not indicate a crash.

For a reproducible issue, note the video standard, Windows version, exact steps and error text. The current test package stores logs in `sessions/` and includes `PACKAGE_TEST_RESULTS.cmd` to collect them. Review logs for personal paths or other private information before sharing.

## Important

This is a virtual preview, not a physical hardware qualification. No flash-ready FPGA firmware is provided.
