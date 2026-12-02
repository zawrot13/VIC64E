# Local build — Windows x64 (experimental)

This source preview is not a precompiled portable distribution. It requires a local MSYS2 UCRT64 environment and an authorized copy of the VICE 3.10 source data directory (including the C64 ROMs). Do not upload the locally generated runtime, ROMs, or build directory to GitHub.

1. Install MSYS2 from <https://www.msys2.org/> and open its **UCRT64** shell. Update it using the official instructions.
2. Install build prerequisites (additional packages may be required by your VICE configuration):

```sh
pacman -S --needed base-devel autotools python subversion mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-pkgconf mingw-w64-ucrt-x86_64-gtk3 mingw-w64-ucrt-x86_64-glew mingw-w64-ucrt-x86_64-curl mingw-w64-ucrt-x86_64-libpng mingw-w64-ucrt-x86_64-SDL3
```

3. Obtain VICE 3.10 source data from your authorized upstream copy. See <https://vice-emu.sourceforge.io/>. Extract the source archive; the folder must contain `data/C64`, `data/DRIVES`, `data/PRINTER`, `data/common`, `data/hotkeys` and `data/joymaps`.
4. Extract this kit to a writable ASCII-only path without spaces, open UCRT64 there, and run (replace the sample path):

```sh
bash BUILD_LOCAL.sh /c/VICE_SOURCE/vice-3.10
```

The script builds a fresh copy of the reconstructed VICE source, then builds the three renderer DLLs from the accepted source snapshots. It uses the local UCRT64 runtime rather than bundling MSYS2 libraries. Existing source and runtime directories are not modified. The historical build used `./configure --enable-gtk3ui --disable-pdf-docs` and `make -j4`.

5. On successful compilation, use `START_DEMO_PAL.cmd`, `START_DEMO_NTSC.cmd`, and `START_DEMO_NTSC_OLD.cmd`. The launcher logs are in `sessions/`. See [Quick Start](QUICK_START.md).

**Limitations:** the fresh Windows build and the new local-launcher configuration have not been executed in this packaging environment. Some recovered VICE inputs are not independently fingerprinted against the historical executable. A successful build alone is not proof of equivalence or license clearance. Report build failures with `local-build/BUILD.log`. If a build fails, preserve that directory for diagnosis and use a fresh extraction for the retry. Do not publish a generated binary until its complete corresponding source, applicable dependency licenses and ROM handling are resolved.
