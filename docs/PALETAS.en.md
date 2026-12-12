# MGR Lava Updater palettes

**[Português](PALETAS.md)** · [Manual](../MANUAL.en.md) · [Back to README](../README.en.md)

The **4RGB** firmware for the Lava RGB Ver 1.2 holds **4 palettes**. On controller 1, **Select+Up** moves to the next one: 1 → 2 → 3 → 4 → 1.

Figures measured from the `.pal` files themselves (average of the 52 usable colors): **brightness** from 0 to 255 and **saturation** in %.

| Palette | Brightness | Saturation | What it looks like |
|---|---|---|---|
| ![](img/FCEUX.png) **FCEUX** | 134 | 68 % | The FCEUX emulator's default palette. Balanced; a good reference to compare the others against. |
| ![](img/YUV.png) **YUV** | 134 | 66 % | Colors computed like a TV YUV decoder. Close to FCEUX, with softer reds and greens. |
| ![](img/CXA.png) **CXA** | 126 | 71 % | Mimics the Sony CXA2025AS decoder in Sony TVs. Strong blues and reds, darker grays. |
| ![](img/NTSC.png) **NTSC** | 117 | 70 % | The darkest. Deep tones, like an NTSC console over composite on a CRT. |
| ![](img/PAL.png) **PAL** | 136 | 67 % | Colors of PAL (European) consoles. Bright, with blue leaning to purple. |
| ![](img/PC10.png) **PC10** | 139 | 76 % | The RGB palette of the PlayChoice-10 2C03 PPU (arcade). The brightest and most saturated, with pure red; some games look quite harsh. |
| ![](img/4RGB_pos1.png) **Digital Prime (FirebrandX)** | 125 | 62 % | FirebrandX's palette made to resemble the real console. The least saturated, natural look. It came in slot 2 of the original 4RGB; identified by color comparison (rounded to 6 bits per channel). |

Origin: FCEUX, YUV, CXA, NTSC, PAL and PC10 were extracted from the manufacturer's official V1.12 firmware; Digital Prime from the 4RGB firmware.

## Ready-made firmware (`firmware/` folder)

| File | Palette 1 | 2 | 3 | 4 | For |
|---|---|---|---|---|---|
| `MGR_Padrao_FCEUX_YUV_CXA_NTSC.jed` | FCEUX | YUV | CXA | NTSC | What we run on our kit: from balanced to dark. |
| `Original_4RGB_FCEUX_DigitalPrime_PAL_PC10.jed` | FCEUX | Digital Prime | PAL | PC10 | The 4RGB as shipped by the manufacturer, unchanged. |
| `Classico_NTSC_FCEUX_CXA_PC10.jed` | NTSC | FCEUX | CXA | PC10 | Starts on the CRT look. |
| `Vivas_PC10_DigitalPrime_FCEUX_YUV.jed` | PC10 | Digital Prime | FCEUX | YUV | Starts on the most vivid and alternates with natural ones. |
| `Europa_PAL_NTSC_FCEUX_CXA.jed` | PAL | NTSC | FCEUX | CXA | For those who grew up with a PAL console. |

## Palettes you can import

The **Import .pal palette** button accepts the NES `.pal` format used by emulators. The program checks the **exact size** of the file:

| File size | What it is | What goes to the kit |
|---|---|---|
| **192 bytes** | 64 colors, 3 bytes each (red, green, blue, 0 to 255), in NES index order: `$00` to `$3F`. This is the common `.pal`. | All 64 colors. |
| **1536 bytes** | 8 blocks of 64 colors: the first is the normal palette and the other 7 are the **color emphasis** combinations (the `$2001` register bits some games use to darken or tint the screen). | Only the first block (the 64 colors without emphasis). |

**Refused** (the program warns and does not import): any other size. That includes palettes of other consoles, the Photoshop `.act` palette (768 or 772 bytes), the GIMP `.gpl` (text) and the Windows `.pal` (RIFF format).

Where to get palettes: emulators and packs that save the NES `.pal` (for example FCEUX, Mesen, Nestopia and the FirebrandX palette packs). If the emulator offers both options, both work.

Things to watch:

- The program only checks the size, not the colors. A 192-byte file that is not an NES palette gets in and shows meaningless colors: check it on the scene on the right before writing.
- The name shown in the list is the file name (`Smooth.pal` becomes **Smooth**). A file with the same name as a palette that ships with the program (`FCEUX.pal`, for example) **replaces** the shipped one: use another name.
- Imported palettes are kept in `Documents\MGR Lava Updater\paletas`. To remove one from the list, delete the file from that folder and open the program again.
- The kit stores each color with the 8 bits of each channel, as they are in the file: the program rounds nothing. How many of those bits the Lava uses on its video output was not measured.
- The kit's table holds only 64 colors, so the 7 emphasis combinations of a 1536-byte file are not written. How the Lava firmware shows emphasis in games that use it was not measured.

## 4RGB firmware features

- 4 palettes switched from controller 1 with **Select+Up** (tested on our kit on 2026-12-09).
- Only 4 slots: the memory has room for 8, but the firmware only cycles through the first 4 (measured).
- Base: the Lava RGB manufacturer's 4RGB firmware, built on 2024-02-20. MGR Lava Updater only swaps the color tables and recomputes the checksums; the logic is the original.
- **Not confirmed:** whether the chosen palette survives a power cycle, and whether there is controller reset (Select+A). On our Twin Famicom no reset pulse was seen.

---

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project
