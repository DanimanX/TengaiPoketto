# TengaiPoketto - Quality of Life Improvements Mod

<p align="center">
  <img src="banner.png" alt="TengaiPoketto - Psikyo 68k openFPGA Core" width="700">
</p>

Based on the [`Psikyo 68k openFPGA core by DanimanX v1.0.1`](https://github.com/DanimanX/TengaiPoketto), port of the **Psikyo 68k arcade system** (1993–1996) for the **Analogue Pocket**, based on [`ppriest/Arcade-Psikyo_MiSTer`](https://github.com/ppriest/Arcade-Psikyo_MiSTer). 

## Description

This fork aims to bring to this core quality of life improvements, especially when playing shmups on the Analogue Pocket.

**Controls :**
- clean inputs : control menu does not bug anymore (8 inputs max as defined in [`Analogue Keycode List`](https://www.analogue.co/developer/docs/openfpga/core-definition-files/input-json)
- autofire for Button A, with adjustable frequency via the core menu (Off / 15Hz / 20Hz / 30Hz)
- changed default controls names and input number for Gunbird, Samurai Aces, Strikers 1945 and Tengai (B = autofire / A = bomb / R trigger = shot)
- changed default controls name for Battle K-Road (X = Light Punch / B = Medium Punch / A = Heavy Punch / Y = Light Kick / L = Medium Kick / R = Heavy Kick)

**Folders :**
- changed plateform's category to "Arcade Multi" since the core launches multiple games
- re-organised Assets folder with _alternatives\ folder for extra .json (for a clearer vision)

**Appearance :**
- changed icon (original) and improved core description
- changed core image to conform it with [`APF standards`](https://www.analogue.co/developer/docs/openfpga/packaging-a-core#graphical-asset-formats) (thanks to [`agg23 Image Processor`](https://github.com/agg23/Analogue-Pocket-Image-Process))

**Display :**
- added a TATE Pixel Aspect menu entry for vertical games in TATE Off mode: 4:3 (original), 6:5 (larger), 8:7 (larger+) for a larger aspect ratio in rotated games
- pause game when entering menu

## To do

- implement new useful DIP switches

## Installing

Based on DanimanX work, the core stands purposely next to it without replacing it. In your Psikyo 68k core menu, just choose "Change Core" to test it. The vast majority of the files are reused from DanimanX's core to avoid your SD-card file inflation.

1. Build the package with `python3 tools/package_pocket.py`, then extract `release/TengaiPoketto_QOLIM_Pocket_v1.0.1.zip` to the root of the SD card.
2. Build the `.rom` files (below) and copy them to `Assets/psikyo/common/`.

## Building ROMs

```bash
python3 tools/build_rom.py --all upstream/Arcade-Psikyo_MiSTer/releases /path/to/mame/zips roms/
```

## License & Credits

Coded with Claude.ai Sonnet 5.5. Shout-out to DanimanX, Paul Priest, Tobias Gubener, Daniel Wallner, Jose Tejada and Sorgelig for their awesome work !

- Original port developed by **DanimanX**.
- Original Psikyo MiSTer core by **Paul Priest** ([Arcade-Psikyo_MiSTer](https://github.com/ppriest/Arcade-Psikyo_MiSTer)), vendored under `upstream/`.
- TG68K.C by **Tobias Gubener**, T80 by **Daniel Wallner**, jt10/jt49 by **Jose Tejada**, SDRAM controller by **Sorgelig**.
- openFPGA APF framework by **Analogue**.
- Licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

Game ROMs are copyrighted and not included.
