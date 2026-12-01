# Shuffle% for VHOLUME

Random runs, challenges and playlists for [VHOLUME](https://store.steampowered.com/app/4131730/).

### ⬇️ [Download version 1.0.2](https://github.com/BigRyPulls/ShufflePercent/releases/download/v1.0.2/ShufflePercent-1.0.2-standalone.zip)

Works with VHOLUME Steam build <!-- build -->26877153<!-- /build --> (<!-- date -->2026-11-25<!-- /date -->) · Windows · [changelog](CHANGELOG.md)

![The Shuffle% menu](media/menu.jpg)

## What it does

- **Shuffle%** – a random run through the levels you tick. Pick the length.
- **Challenge** – 5 levels you've played, each with a target time. Beat the total.
- **Playlist** – your own ordered lists. One-click All Author Times preset.
- **Run history** – times, splits and PBs for every run. `F8` shows splits mid-run.

## Install

1. Extract the zip somewhere normal (Desktop, Documents). **Not** in the game folder.
2. Close VHOLUME. Run `INSTALL.cmd`.
3. Wait about a minute. VHOLUME starts by itself. **SHUFFLE%** is in the main menu.

## Game updated?

1. Run `UPDATE.cmd`. Usually that's it.
2. Still broken? Check for a [newer Shuffle%](https://github.com/BigRyPulls/ShufflePercent/releases).
3. Nothing yet? You can put VHOLUME back on the matching version:

<details>
<summary>How to go back to the matching game version</summary>

1. Press `Win+R`, paste `steam://open/console`, press Enter.
2. Type the command for your Shuffle% version (table below). Wait for *Depot download complete*.
3. Copy everything from the folder it names over your VHOLUME game folder. Run `INSTALL.cmd`.

Steam may update the game again later. Older game versions may not join players on the newest one.
Steam's *Verify integrity of game files* takes you back to the latest version.

<!-- versions -->
| Shuffle% | VHOLUME Steam build | Game updated | Steam console command for that game version |
|---|---|---|---|
| 1.0.2 | 26877153 | 2026-11-25 | `download_depot 4131730 4131731 3802526547632874139` |
| 1.0.1 | 26877153 | 2026-11-25 | `download_depot 4131730 4131731 3802526547632874139` |
| 1.0.0 | 26877153 | 2026-11-25 | `download_depot 4131730 4131731 3802526547632874139` |

<!-- /versions -->

</details>

## Remove

Run `RESTORE.cmd`. Your Shuffle% saves are kept.
Steam's *Verify integrity of game files* always puts the game back to normal.

## Good to know

- It's a level loader. Each level plays exactly as normal, and your level times and PBs count as usual.
- Full Shuffle% runs have their own timer. The game's full-run times aren't touched.
- Unofficial fan mod. Not affiliated with the VHOLUME developers.
