**Fastball 0.2.2: Diamond Dynasty offline, setup from a .nup without keys, processors without AVX2, a sharper
baserunner window, and fixes.**

> [!IMPORTANT]
> **No game files are included.** You need your own copy of MLB The Show 26 with the **1.0.20** update (the 1.0.15
> update still works), dumped from **your own** Nintendo Switch: as NSP files with your Switch's `prod.keys`, or as
> one `.nup` file. This download contains no game code, data or keys, and no tools to obtain them. The setup builds
> the game on your PC, from your files, for your own use: don't share the installed folder. This is a fan project, not
> affiliated with or endorsed by Sony Interactive Entertainment, San Diego Studio, MLB or Nintendo.

## New

- **Diamond Dynasty offline** (#44): tick **Add Diamond Dynasty offline** in the setup (or, on an installed game,
  **Diamond Dynasty, Add** in the setup window). Your own team, cards, packs, Stubs, programs, Conquest, Showdown,
  Mini Seasons, Moments and Diamond Quest run on your PC, with uniforms, team name and details, bat skins, socks,
  stadium sounds and home run calls. The first time, the setup downloads MLB The Show 26's public card list and card
  pictures from theshow.com (about half an hour). Options in the game: **F1, Diamond Dynasty**. Ranked, Battle
  Royale, Events, Co-op and Play vs Friend stay unavailable. Adding it also adds the Road to the Show packages, so
  Road to the Show equipment is then earned from packs. Thanks to rad1n5ky.
- **Set up from a `.nup` file, with no keys** (#41): a `.nup` made from your own dump with the
  [NUP tool](https://github.com/a55uka/nup) holds the game and its update in one file; the setup takes it in the base
  game row and asks for no `prod.keys`. Thanks to Xarishark.
- **Processors without AVX2 can play** (#23): on those CPUs (for example Intel Core i 1st to 3rd generation, AMD FX)
  the setup now builds a version of the game made for them instead of refusing. It runs about 10% slower than the
  normal build and has not been tested on a real CPU without AVX2 yet: please report how it goes. PCs with AVX2 get
  the same build as before.
- **Sharper baserunner window** (#45): the diamond at the top right while batting can be drawn at 2x or 4x its size
  (**F1, Graphics, Baserunner window**) instead of looking blocky. Thanks to rad1n5ky.
- **RecompLauncher** (#40): the game's entry asks for `prod.keys` and the optional `title.keys` as RecompLauncher 0.95
  expects. Thanks to Xarishark.

## Fixes

- **The setup no longer stops in the Road to the Show equipment step** on PCs where Windows refuses to replace some
  `.XML` files (#24): it now copies the file over instead.
- **Crash reports on AMD graphics cards** now say which part of the frame the card was drawing when it stopped
  ("device lost"), which helps find the cause (#32).

## For developers

The game also builds from source on **Linux** (work in progress: it boots, `docs/linux.md`) and on **macOS with Apple
Silicon** (through MoltenVK, `docs/macos.md`; thanks to bengidev, #39). The download below is the Windows setup only.

## Updating

**From 0.2.0 or 0.2.1:** start `Fastball.exe` while holding **Shift** and press **Update**.

**From 0.1.1 to 0.1.5:** start `MLBTS-Setup.exe` (hold Shift if it starts the game) and press **Download and
update**. The new version is unpacked into a `MLBTS-Setup-0.2.2` folder next to your old setup and rebuilds the game
in a few minutes. Your game folder, saves, settings and shortcuts stay where they are. From then on start
**`Fastball.exe`** in that new folder. You can delete the old setup folder.

**From 0.1.0:** download `Fastball-0.2.2-windows.zip`, unpack it, start **`Fastball.exe`** and press **Update**.

## Download

| File | For |
|---|---|
| `Fastball-0.2.2-windows.zip` | Windows 10 or 11, 64-bit: **download this one** |
| `MLBTS-Setup-0.2.2-windows.zip` | The same, for the updater of setups 0.1.1 to 0.1.5 (no need to download it yourself) |

## New install

1. Unpack the zip where you want the game to live (it needs about 40 GB there) and start **`Fastball.exe`**. Windows
   may warn that the app is unrecognised (it is not signed): choose **More info**, then **Run anyway**.
2. The setup looks for your keys and game files by itself: Ryujinx's and yuzu's folders, their game folders,
   Downloads, Desktop. Check what it found, pick what is missing, choose the Road to the Show and Diamond Dynasty
   options you want, and press **Install**.
3. It extracts the game's data (about 38 GB), translates the game's code and compiles it for your PC. That takes about
   10 minutes (a few more with the equipment option, about half an hour more with Diamond Dynasty); you can cancel
   and continue later.
4. Press **Play**. From then on, `Fastball.exe` starts the game.

## What you need

- Windows 10 or 11, 64-bit; a CPU with SSE4.2 (Intel Core i 1st generation / AMD FX or newer). AVX2 (Intel 4th
  generation / AMD Ryzen or newer) is recommended: without it the game runs slower
- A graphics card with Vulkan 1.3 and a current driver; DLSS needs an NVIDIA RTX card
- 16 GB of RAM; about 40 GB of free disk space, plus 2 GB next to the setup while it builds

## Known issues

- **Busy scenes can still drop below 60 fps on slower processors**, batting views and the fan camera especially.
- **The first matches stutter** while the game prepares its shaders; they are kept, so it gets smoother as you play.
- The setup takes NSP or `.nup` files only (no XCI or NSZ yet), and only game versions 1.0.20 and 1.0.15.

## Reporting a problem

Open an issue and attach `MLBTS\logs\mlb.log` (it is replaced each time the game starts, so copy it right after the
problem). For a setup problem, attach the newest `logs\setup-*.log` from the setup folder.
