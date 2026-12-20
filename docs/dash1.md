# Rockman Dash (`SLPS-01141`) Patch Guide

## Required Source Disc

Only the unmodified **PlayStation 1 Japanese Redump two-track BIN/CUE** dump of `SLPS-01141` is supported. CHD, merged single-track images, US/other-region dumps, and pre-patched images are not supported.

| Track | Bytes | SHA-256 |
| --- | ---: | --- |
| Track 1 | `459,940,656` | `4d66b41487f518257b835f5d1c268493c5093c362f51a116218782efa77fb4e3` |
| Track 2 | `37,396,800` | `ce5509fad13f6210656c9d29fb536b47abe5f824467177652c91b5c500470c77` |

## Before Patching

- Keep a backup of your original disc files. The patcher does not modify source files in place.
- Reserve at least **600 MB** of free disk space.
- Verify the downloaded patch archive against `SHA256SUMS.txt` on the Releases page.
- A Simplified Chinese guide (`README.md`) is also bundled inside the extracted patch archive.

## Windows Usage

`dash1-zh-patcher.exe` is a console tool (no GUI window), but drag-and-drop and double-click work without typing commands:

1. Extract the entire patch archive to a plain local directory (do not run directly from inside the zip, a symlink/junction, or a cloud placeholder folder).
2. Drag your original disc folder, `.cue` file, or Track 1 `.bin` onto `dash1-zh-patcher.exe` (or double-click the executable, drag the path into the console, and press Enter).
3. The patcher verifies both tracks and writes a new sibling folder containing `Track 1.bin`, `Track 2.bin`, and `.cue`. Existing output directories are never overwritten.
4. Command-line usage (target folder must not already exist):

   ```powershell
   .\dash1-zh-patcher.exe --input "D:\PS1\DASH1-JP" --output "D:\PS1\DASH1-ZH"
   ```

- Because the executable is unsigned, Windows SmartScreen may show a warning on first run. Verify the archive against `SHA256SUMS.txt`, then click **More info** -> **Run anyway** (or build from the included `source/` directory).

## macOS & Linux

The patch archive includes zero-dependency Rust source (`source/`). With a stable Rust toolchain and system linker installed, build and run offline from the extracted folder:

```sh
cargo test --locked --offline --manifest-path source/Cargo.toml
cargo build --release --locked --offline --manifest-path source/Cargo.toml
./source/target/release/dash1-zh-patcher --package . --input "/path/to/DASH1-JP" --output "/path/to/DASH1-ZH"
```

## Playing

- **Emulators** (DuckStation / SwanStation / RetroArch): open the generated `.cue` file.
- **Handhelds / SD cards**: copy all three generated files (`Track 1.bin`, `Track 2.bin`, and `.cue`) into the same directory.
- Back up existing memory card saves before testing.

## Preview Notes

- Playable through normal progression; minor text, term consistency, and formatting revisions are ongoing.
- Report issues with scene details and screenshots via [Issues](https://github.com/Noctsyndrome/dash-revival-l10n/issues/new/choose).
