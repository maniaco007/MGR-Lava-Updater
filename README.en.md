# MGR Lava Updater

Update the **Lava RGB Ver 1.2** (RGB kit for Famicom/NES) to the **4-palette** firmware, switched from the controller with **Select+Up**. The program **backs up the current firmware** before any write, ships ready-made firmware and lets you pick the 4 palettes for your kit.

**[Português](README.md)** · [Full manual](MANUAL.en.md) · [Palettes and features](docs/PALETAS.en.md)

## What you need

- A Lava RGB **Ver 1.2** installed in the console (the version is printed on the board: "Lava RGB Ver 1.2"; the FPGA is a Lattice LCMXO2-1200HC).
- An **RP2040-Zero** to act as the programmer, and a USB-C data cable.
- 5 wires and a soldering iron (or clips) for the Lava's JTAG pads.
- Windows 10 or 11.

## What to download

From the [latest release page](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest):

| File | Purpose |
|---|---|
| `MGR_Lava_Updater.exe` | The program (nothing to install). Firmware and palettes are built in. |
| `dirtyJtag-zero.uf2` | Programmer firmware for the **RP2040-Zero**. |
| `SHA256.txt` | Hashes, to check the download. |

This repository also holds the loose files, if you want them:

| Folder | Contents |
|---|---|
| [`firmware/`](firmware/) | Ready-made 4-palette firmware ([list](docs/PALETAS.en.md#ready-made-firmware-firmware-folder)). |
| [`firmware/oficial_V1.12/`](firmware/oficial_V1.12/) | The manufacturer's official V1.12 firmware (2 palettes), to go back to stock if you want. |
| [`paletas/`](paletas/) | The 7 palettes, for emulators or the program. |

## Step 1: turn the RP2040 into a programmer

1. Hold the RP2040's **BOOT** button and plug the USB cable into the PC. Release it: a drive named **RPI-RP2** appears.
2. Drag `dirtyJtag-zero.uf2` onto it.
3. The drive disappears and the board becomes a **DirtyJTAG** programmer. Windows installs the driver by itself (WinUSB); no Zadig needed.

This dirtyJtag is our build with the descriptor that makes Windows install the driver automatically. If the program still cannot find the programmer, use [Zadig](https://zadig.akeo.ie/): Options → List All Devices → **DirtyJTAG (Interface 0)** → WinUSB → Install Driver.

## Step 2: wiring

The JTAG pads are next to chip U4, labeled TMS, TDI, TCK, TDO, GND and VCC.

![JTAG wiring](docs/img/ligacao_jtag.png)

| Lava | RP2040-Zero | Color on our kit |
|---|---|---|
| GND | GND | black |
| TDI | GP0 | yellow |
| TMS | GP1 | brown |
| TCK | GP2 | orange |
| TDO | GP3 | blue |
| VCC | **do not connect** | — |

![RP2040-Zero wired](docs/img/foto_rp2040_fios.jpg)
![Lava JTAG pads wired](docs/img/foto_lava_fios.jpg)

> **Do not connect VCC.** The Lava is powered by the console; the RP2040 by USB.

## The program window

- **Language:** Português or English (the first time, the Windows language).
- **Updates:** when it opens, the program checks GitHub for a new version and shows a notice at the top; **More → Check for updates…** checks right away. Details in the [manual](MANUAL.en.md#10-update-the-program).
- **Theme:** Automatic (follows Windows light or dark mode), Retro dark, Light or Famicom. The choice is saved.
- **Palettes in a scene:** the image on the right is repainted with the selected slot's palette. **Open a screenshot of your game** loads a screenshot from your emulator (PNG, BMP, GIF or JPG; upscaled screenshots work too).
- **Log:** everything that happens (reads, file check, programmer output) goes to `Documents\MGR Lava Updater\logs\`. **View log** opens the session file. Send that file if you need help.

## Step 3: back up the current firmware (required)

1. **Turn the console on** (it powers the Lava). A game can be running.
2. Open `MGR_Lava_Updater.exe`.
3. Click **Back up**. The program looks for the kit (the badge at the top shows `LCMXO2-1200HC`), reads the flash twice, read-only, and saves it to `Documents\MGR Lava Updater\backups\flash_DATE_TIME.jed` (plus a `.bin`). It also tells you which firmware was on the kit.

**Keep that backup.** It is how you return to the previous firmware. With no backup in the session, the write button stays locked.

## Step 4: choose the firmware

- **Start from a ready-made**: pick a firmware from the list and the 4 slots fill in.
- **Change slots:** change the palette of any slot (1 to 4). **Import .pal palette** adds emulator palettes. The built `.jed` goes to `Documents\MGR Lava Updater\gerados`.
- **Write a .jed file**: writes a file of yours, for example the **backup** to return to the old firmware.

## Step 5: write

1. Click **Write to kit**. The program checks the file (checksums, FPGA model, configuration) and refuses any that fails.
2. Confirm. Writing with verification takes about 1 minute. **Do not turn off the console or unplug the cable.**
3. When **Written and verified** appears, power-cycle the console.

If writing fails, the kit stays reprogrammable over JTAG: write again or write the backup.

## Using it

On controller 1, **Select+Up** switches the palette: 1 → 2 → 3 → 4 → 1. Each palette is described in [docs/PALETAS.en.md](docs/PALETAS.en.md).

## Going back to the previous firmware

**Write a .jed file (e.g. backup)** → your `flash_….jed` from the `backups` folder. To return to the official 2-palette firmware, use a file from `firmware/oficial_V1.12/` (`V1.12_FCEUX_NTSC.jed` was the one on our kit).

The backup `.jed` rewrites the whole firmware but not the small settings memory (UFM), which the firmware recreates by itself. Its full content is kept in the `.bin`.

## Questions

- **Does it work on the Lava RGB 2.0 or Ver 1.1?** Not tested. The program was made and tested on **Ver 1.2**.
- **Can I brick the kit?** Writing only happens after the backup and the file check. If something fails midway, the FPGA stays reachable over JTAG to write again.
- **What about controller reset (Select+A)?** On our Twin Famicom the 4RGB firmware produced no reset pulse. See [docs/PALETAS.en.md](docs/PALETAS.en.md#4rgb-firmware-features).

## Credits and licenses

- 4RGB base firmware and V1.12 firmware: the Lava RGB manufacturer ([lava-fc.top](https://www.lava-fc.top/en/LavaRGBKit)). MGR Lava Updater only swaps the color tables.
- Digital Prime palette: FirebrandX.
- The license texts are in the repository's [`licencas`](licencas/) folder.
- Programming: [openFPGALoader](https://github.com/trabucayre/openFPGALoader) (Apache-2.0). Programmer: [pico-dirtyJtag](https://github.com/phdussud/pico-dirtyJtag) with our WinUSB patch.

---

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project
