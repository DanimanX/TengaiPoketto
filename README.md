# TengaiPoketto - Quality of Life Improvement Mod

<p align="center">
  <img src="banner.png" alt="TengaiPoketto - Psikyo 68k openFPGA Core" width="700">
</p>

Based on the [`Psikyo 68k openFPGA core by DanimanX v1.0.1`](https://github.com/DanimanX/TengaiPoketto), which is a port of the **Psikyo 68k arcade system** (1993–1996) for the **Analogue Pocket**, based on [`ppriest/Arcade-Psikyo_MiSTer`](https://github.com/ppriest/Arcade-Psikyo_MiSTer). 

## Description

This fork aims to bring to this core quality of life improvements, especially for shmups :
- clean inputs : control menu doesn't bug anymore
- autofire for Button A, with adjustable frequency via the core menu
- new core banner based on the original cool one (there seemed to be a problem with alpha on the original one)
- changed plateform's category to "Arcade Multi" since the core launches multiple games

## To do

- re-organise Assets folder with _alternatives\ folder (for a clearer vision)
- adapt inputs for Battle K-Road
- change icon and improve core description
- implement new useful DIP switches

Based on DanimanX work, the core stands purposely next to it without replacing it. In your Psikyo 68k core menu, just choose "Change Core" to test it. The vast majority of the files are reused from DanimanX's core to avoid your SD-card file inflation.

Coded with Claude.ai, I'm no dev at all ! Shout-out to DanimanX, Paul Priest, Tobias Gubener, Daniel Wallner, Jose Tejada and Sorgelig for their awesome work !

> **Status: v1.0.1 — Tengai and Strikers 1945 verified on the Analogue Pocket, with TATE mode support for vertical games.** The build meets timing at 85.909 MHz in every corner and the Verilator suite (`sim/run_tests.sh`) passes.
>
> At power-up the core checks its own memories: a readback checksum of the 68020 program ROM in SDRAM and a self-test of the work RAM SRAM. If either fails, coloured bands appear at the top of the screen (decode a screenshot with `tools/decode_pocket_bist.py`); a healthy load shows only the game.

## Target games

| Game | Setname | Board | Sound |
|---|---|---|---|
| Samurai Aces / Sengoku Ace | `samuraia`, `sngkace` | SH201B | YM2610 |
| Gunbird | `gunbird` | KA302C | YM2610 |
| Battle K-Road | `btlkroad` | KA302C | YM2610 |
| Strikers 1945 | `s1945` | SH403 / SH404 | YM2610 / YMF278B |
| Tengai / Sengoku Blade | `tengai`, `sngkblade` | SH404 | YMF278B (OPL4) |

## How it fits on the Pocket

```mermaid
flowchart LR
    ROM[".rom (SD card)"] --> PKIO["pk_io_psk<br/>loader + pads + menu"]
    PKIO -->|fast-loader port| SDC["SDRAM controller"]
    SDC <--> DRAM[("SDRAM 64 MB<br/>ROMs, gfx, samples")]
    CPU["68EC020 (TG68K)"] <--> SRAM[("SRAM 256 KB<br/>work RAM")]
    CPU <--> SDC
    CPU --> SND["Z80 + YM2610 / OPL4"] --> I2S["48 kHz I2S"]
    CPU <--> VID["tilemaps + per-line sprites"] <--> SDC
    VID --> SCL["Pocket scaler<br/>rotates vertical games"]
    PLL["PLL: 74.25 MHz x 140/11<br/>= 945 MHz VCO"] -.-> CPU
```

- **Clock:** 945/11 = 85.909 MHz, exactly the MiSTer `clk_sys`, so every upstream clock divider is unchanged.
- **Block RAM:** the 128 KB 68020 work RAM moves to the Pocket's async SRAM, freeing 128 of the 308 M10K blocks.
- **No framebuffer:** sprites are rendered per scanline and vertical games are rotated by the Pocket scaler.

See [`PORTING.md`](PORTING.md) for the full diagram, the hardware mapping (MiSTer → Analogue Pocket), the measured FPGA resource budget and the clocking plan.

## Installing

1. Build the package with `python3 tools/package_pocket.py`, then extract `release/TengaiPoketto_Pocket_v1.0.1.zip` to the root of the SD card.
2. Build the `.rom` files (below) and copy them to `Assets/psikyo/common/`.

## Building ROMs

```bash
python3 tools/build_rom.py --all upstream/Arcade-Psikyo_MiSTer/releases /path/to/mame/zips roms/
```

## License & Credits

- Original port developed by **DanimanX**.
- Original Psikyo MiSTer core by **Paul Priest** ([Arcade-Psikyo_MiSTer](https://github.com/ppriest/Arcade-Psikyo_MiSTer)), vendored under `upstream/`.
- TG68K.C by **Tobias Gubener**, T80 by **Daniel Wallner**, jt10/jt49 by **Jose Tejada**, SDRAM controller by **Sorgelig**.
- openFPGA APF framework by **Analogue**.
- Licensed under the **GNU General Public License v3.0 (GPL-3.0)**.

Game ROMs are copyrighted and not included.
