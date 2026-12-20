# FAQ

## Why only PS1 Japanese Redump two-track BIN/CUE dumps?

VCDIFF delta patching requires byte-for-byte matching source tracks. Only unmodified Japanese Redump dumps match the expected checksums and produce valid output images.

## Are CHD, single-track BIN, ISO, or US dumps supported?

No.
- If you have a CHD image, extract it back to BIN/CUE with `chdman extractcd` and verify the SHA-256 hashes.
- North American (`SLUS-`) and other regional releases differ in binary layout and assets and cannot be patched.

## How do I check SHA-256 hashes?

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 ".\Track1.bin"
Get-FileHash -Algorithm SHA256 ".\Track2.bin"
```

Linux / macOS:

```bash
shasum -a 256 "Track1.bin" "Track2.bin"
```

## Why must all three output files be copied together?

`Track 1.bin` holds game data, `Track 2.bin` holds CD audio, and `.cue` indexes both tracks. Missing or renaming any file prevents loading or breaks audio playback.

## How do I verify a patch download?

Download only from [Releases](https://github.com/Noctsyndrome/dash-revival-l10n/releases) and compare the archive hash against `SHA256SUMS.txt`.

## Windows SmartScreen warns about an unrecognized app — is this normal?

Yes. The Windows patcher executable is unsigned, so SmartScreen may block it on first run. First verify the downloaded zip against `SHA256SUMS.txt` on Releases, then click **More info** -> **Run anyway**. You can also inspect and compile the pure-Rust source in `source/` yourself.

## Can I convert the patched output to CHD for emulators or handhelds?

Yes. Patching itself must start from the unmodified Redump two-track BIN/CUE dump, but once the patched `.cue` and two `.bin` files are generated and verified, you can optionally convert the output `.cue` to `.chd` with `chdman createcd`.

## How should I report a bug or translation issue?

Open an issue using the templates in [Issues](https://github.com/Noctsyndrome/dash-revival-l10n/issues/new/choose). Include the game (`DASH 1` / `DASH 2`), patch version, emulator or handheld model, scene location, and a screenshot if possible.
