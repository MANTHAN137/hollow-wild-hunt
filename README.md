# Hollow — Wild Hunt 1.3

Play in your browser: **https://manthan137.github.io/hollow-wild-hunt/**

A 50-night moonlit stealth game built with WebAssembly + WebGL2 (raylib 5.5). You play a fox sneaking into expanding pastures while dodging torch beams, scent-tracking guard dogs, armed farmers, alarm crows, and elevated watchtowers.

## Controls

| Input | Action |
| --- | --- |
| `Enter` | Start, retry, or continue |
| `WASD` / Arrows | Move |
| `Space` | Pounce |
| `E` / Left Click | Bite (including rear stealth bites on hounds) |
| `Tab` | Switch between follow and overhead camera |
| `P` / `Esc` | Pause or resume |
| `R` | Restart the current night |
| `H` | Save and return to the title menu |
| `M` | Toggle audio |
| `F` | Toggle fullscreen |

## Notes

- **Progress & saves:** Saved locally in your browser's `localStorage` for this site origin.
- **First load:** Downloads ~53 MB of uncompressed lossless 3D meshes and WAV audio (smaller over the wire with compression).
- **Recommended browser:** Google Chrome or another WebGL2-capable desktop browser. Click or press a key after loading to enable audio.

## Third-Party Licenses

- [raylib 5.5](RAYLIB-LICENSE.txt) (zlib/libpng)
- [Liberation Fonts](FONT-LICENSE.txt) (SIL OFL 1.1)
