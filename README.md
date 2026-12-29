# Decomp originals

The original game executables the decompilation projects are compared against, one zip per game, attached to this repository's
releases. Each zip holds exactly the binary recorded in the game's `game.toml` (name, version, size, SHA-256).

`ws originals install <game>` downloads the game's zip from the release named in the toolkit and installs the binary only if its
size and hash match. If you own the game, `ws originals install <game> --from <your game folder>` works without downloading.

| Pack | Binary |
|---|---|
| `originals-tibsun` | Tiberian Sun 2.03 `Game_203.exe` |
| `originals-ra2` | Red Alert 2 1.006 `Game_1006.exe` |
| `originals-yr` | Yuri's Revenge 1.001 `gamemd_1001.exe` |
| `originals-tibsun-202` | Tiberian Sun 2.02 `Game_202.exe` |
| `originals-tibsun-200` | Tiberian Sun 2.00 `Game_200.exe` |
| `originals-ts1` | Tiberian Sun 1.17a `Game_117a.exe` |
| `originals-ts1-117` | Tiberian Sun 1.17 `Game_117.exe` |
| `originals-ts1-demo` | Tiberian Sun demo 1.15c `Game_demo.exe` |
| `originals-ts1-113` | Tiberian Sun 1.13 `Game_113.exe` (processed copy, see below) |
| `originals-ts1-108` | Tiberian Sun 1.08 `Game_108.exe` (processed copy, see below) |
| `originals-ra2-1000` | Red Alert 2 1.000 `Game_1000.exe` |
| `originals-yr-1000` | Yuri's Revenge 1.000 `gamemd_1000.exe` |
| `originals-dune2000` | Dune 2000 `DUNE2000.DAT` |

Tiberian Sun 1.13 and 1.08 are not untouched originals. The retail files were copy-protected, and these copies had the protection removed by
someone else, so their headers and imports were changed and single bytes may have been edited. No clean copies are known.
