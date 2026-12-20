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

## How should I report a bug or translation issue?

Open an issue using the templates in [Issues](https://github.com/Noctsyndrome/dash-revival-l10n/issues/new/choose). Include the game (`DASH 1` / `DASH 2`), patch version, emulator or handheld model, scene location, and a screenshot if possible.
