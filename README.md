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
| `originals-dune2000` | Dune 2000 `DUNE2000.DAT` |
