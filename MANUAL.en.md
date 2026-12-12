# MGR Lava Updater manual

**[Português](MANUAL.md)** · [Back to README](README.en.md) · [Palettes](docs/PALETAS.en.md)

This manual covers everything from scratch: turning the RP2040 into a programmer, wiring it to the Lava RGB and using the program to back up, choose the palettes and write.

The program interface can be switched to English (top bar, **Idioma / Language**); this manual uses the English names.

## 1. Before you start

### What you need

| Item | Note |
|---|---|
| Lava RGB **Ver 1.2** already installed in the console | The version is printed on the board ("Lava RGB Ver 1.2"); the FPGA is a Lattice LCMXO2-1200HC. Other versions were not tested. |
| **RP2040-Zero** | Becomes the JTAG programmer. The Raspberry Pi Pico also has an RP2040, but its firmware has not been tested yet and is not published. |
| USB-C **data** cable | A charge-only cable does not work: the PC does not see the board. |
| 5 thin wires | About 15 cm each. Wire-wrap or network-cable wire (28–30 AWG) is ideal. Different colors if possible. |
| Fine-tip soldering iron, solder and flux | The Lava JTAG pads are small. |
| Multimeter (optional) | To check the wires before powering up. |
| PC with Windows 10 or 11 | |

### Precautions

- **Solder with the console off and unplugged.** It is only turned on later, for the backup and the write.
- **The Lava VCC pad is never connected.** The Lava is powered by the console and the RP2040 by USB. Connecting VCC ties the two supplies together.
- Back up before writing anything. The program does not let you write without one.

## 2. Turn the RP2040 into a programmer

The programmer runs the **DirtyJTAG** firmware. Download `dirtyJtag-zero.uf2` from the [latest release page](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest):

| Board | File | Button for programming mode |
|---|---|---|
| RP2040-Zero | `dirtyJtag-zero.uf2` | **BOOT** |

![RP2040-Zero: BOOT button, GP0 to GP3 pins and GND](docs/img/foto_rp2040_boot.jpg)

1. With the board **unplugged from the PC**, hold the **BOOT** button.
2. While holding the button, plug the USB cable into the PC. Release the button.
3. A drive called **RPI-RP2** shows up in Windows.
4. Drag `dirtyJtag-zero.uf2` onto that drive.
5. The drive disappears by itself after a few seconds: the board restarted as a **DirtyJTAG** programmer.

**Check:** Windows Device Manager shows a **DirtyJTAG** device. This DirtyJTAG is our build that makes Windows install the driver (WinUSB) by itself, without Zadig.

**If the program does not find the programmer:** install the driver by hand with [Zadig](https://zadig.akeo.ie/): **Options → List All Devices → DirtyJTAG (Interface 0) → WinUSB → Install Driver**.

The `.uf2` is written only once. After that, just plug the board into USB.

## 3. Assembly: wire the RP2040 to the Lava

### Where the pads are

On the Lava RGB Ver 1.2 the JTAG pads are in a row next to chip **U4**, labeled on the board: **TMS, TDI, TCK, TDO, GND, VCC**. The FPGA is the large U7 chip (Lattice) next to them.

![Lava JTAG pads before soldering; VCC is not connected](docs/img/foto_lava_pads.jpg)

After soldering:

![Lava JTAG pads with the wires](docs/img/foto_lava_fios.jpg)

### Wiring table

| Lava pad | RP2040-Zero | Color on our kit |
|---|---|---|
| GND | GND | black |
| TDI | GP0 | yellow |
| TMS | GP1 | brown |
| TCK | GP2 | orange |
| TDO | GP3 | blue |
| VCC | **do not connect** | — |

![JTAG wiring](docs/img/ligacao_jtag.png)

On the RP2040-Zero, pins 0 to 3 are on the row next to the USB-C connector, and GND is on the other side, next to 5V and 3V3:

![RP2040-Zero with the wires](docs/img/foto_rp2040_fios.jpg)

### Step by step

1. Open the console and find the Lava and the row of JTAG pads.
2. Cut the 5 wires and strip about 2 mm from each end. Tin the ends.
3. Put a little flux on the pads and solder one wire to each pad: **TMS, TDI, TCK, TDO and GND**. Leave **VCC free**.
4. Solder the other end of each wire to the RP2040, following the table.
5. Check with the multimeter (optional): continuity from each pad to the right pin, and no short between neighboring pads.
6. Route the wires where they will not get crushed when closing the console, or leave the console open during the update.

Tip: if you plan to update again in the future, solder a small connector in the middle of the wires and leave the Lava side inside the console.

## 4. Open the program

1. Download `MGR_Lava_Updater.exe` from the [latest release page](https://github.com/maniaco007/MGR-Lava-Updater/releases/latest) and keep it in a folder of yours (Documents, Desktop).
2. Open `MGR_Lava_Updater.exe`. Nothing needs to be installed.
3. The first time, Windows may show **"Windows protected your PC"**: the program has no paid digital signature. Click **More info → Run anyway**.

The program uses the `Documents\MGR Lava Updater` folder:

| Folder | Contents |
|---|---|
| `backups` | Backups of the firmware read from the kit (`flash_DATE_TIME.jed` and `.bin`). |
| `gerados` | The `.jed` files built with your palettes, before writing. |
| `paletas` | The palettes you imported. |
| `logs` | One log per session, with everything that happened. |
| `config.json` | Language, theme and the update-check option. |

## 5. The window

![Program window](docs/img/app_tela.en.png)

**Top bar:**
- **Kit badge:** "Kit not checked" until the first read; then "Kit connected · LCMXO2-1200HC" or "Kit not found".
- **New version notice:** shows up when an update is available (see section 10). Click it to see what is new.
- **Language:** Português or English. The window changes right away and your choices are kept. The first time, the program uses the Windows language.
- **Theme:** Automatic (follows Windows light or dark mode), Retro dark, Light or Famicom.
- **How to wire:** the diagram and the wiring photos.
- **More:** Check for updates, Check when the program opens, Manual, Open working folder, View this session's log, About.

**Steps:** 1 Backup, 2 Palettes, 3 Write. Each one gets a ✓ when done. On the right, the **Back up** button and the line saying which backup was made and which firmware was on the kit.

**Your kit's palettes:** the 4 slots, with each slot's palette and its 64 colors. Click a slot to see it on the scene.

**Scene:** a game screenshot repainted with the selected slot's palette, to compare before writing. **Open a screenshot of your game** changes the image (see section 7).

**Bottom bar:** **Write to kit**, the message about what is happening, the progress bar, **Open folder** and **View log**.

## 6. Back up the current firmware

1. Plug the RP2040 into the PC's USB.
2. **Turn the console on.** It powers the Lava. You can leave a game running.
3. Click **Back up**.
4. The program looks for the kit, reads the FPGA flash **twice**, read-only, and compares both reads. It takes about 30 seconds.
5. At the end, the line next to the button shows the backup name and the firmware that was on the kit (for example, `was MGR_Padrao_FCEUX_YUV_CXA_NTSC`). If the firmware is not a known one, it says "unknown firmware": **keep that backup very safe**, it is the only copy.

The backup is saved to `Documents\MGR Lava Updater\backups`:
- `flash_DATE_TIME.jed`: the whole firmware, in the format the program writes back.
- `flash_DATE_TIME.bin`: the raw flash copy, including the small settings memory (UFM).

Without a backup made in the session, the write button does not write. Make a new backup every time you open the program to write.

## 7. Choose the palettes

### Start from a ready-made

In **Start from a ready-made**, pick one of the ready-made firmwares: the 4 slots fill in. The list and the description of each are in [docs/PALETAS.en.md](docs/PALETAS.en.md#ready-made-firmware-firmware-folder).

### Build your own

Change the palette of any slot (1 to 4). Slot 1 is the one shown at power-on; **Select+Up** moves to 2, 3, 4 and back to 1. The same palette can go in more than one slot.

The 7 palettes that ship with the program, with brightness, saturation and what each is for, are in [docs/PALETAS.en.md](docs/PALETAS.en.md).

### Import a palette

**Import .pal palette** adds emulator palettes to the list. The program accepts the NES `.pal` of **192 bytes** (64 colors) or **1536 bytes** (64 colors with the emphasis combinations; only the first 64 go to the kit) and refuses any other size. The details, what is refused and what to watch are in [docs/PALETAS.en.md](docs/PALETAS.en.md#palettes-you-can-import).

### See the palettes on a game of yours

**Open a screenshot of your game** loads a screenshot from the emulator (PNG, BMP, GIF or JPG). Screenshots upscaled by the emulator also work: the program brings the image back to NES size. It finds which NES color each pixel is and repaints the image with the selected slot's palette. It works best with a screenshot without filters (no scanlines, no smoothing).

## 8. Write

1. Click **Write to kit**.
2. The program builds the `.jed` with the 4 palettes (saved in `gerados`) and **checks the file**: checksums, FPGA model and configuration. A file that fails is refused and nothing is written.
3. The confirmation shows the 4 palettes and the backup name. Confirm.
4. The progress bar shows the stages: **Looking for the kit → Erasing the flash → Writing → Verifying**. It takes about 1 minute. **Do not turn off the console or unplug the cable.**
5. When **Written and verified** appears, turn the console off and on again.

On controller 1, **Select+Up** switches the palette: 1 → 2 → 3 → 4 → 1.

If writing fails, the kit can still be reached over JTAG: write again or write the backup.

## 9. Go back to the previous firmware

- **To the firmware you had:** click **Write a .jed file (e.g. backup)** and pick your `flash_….jed` from the `backups` folder. As with every write, a backup must have been made in this session.
- **To the official 2-palette firmware:** download a file from the repository's [`firmware/oficial_V1.12`](firmware/oficial_V1.12/) folder and write it with the same button.

The backup `.jed` rewrites the whole firmware, but not the small settings memory (UFM). The firmware recreates it by itself; its original content is kept in the `.bin`.

## 10. Update the program

When it opens, the program checks GitHub for a new version. If there is one, the **⚠ New version** notice shows up at the top. To check any time: **More → Check for updates…**. To turn off the automatic check: untick **More → Check when the program opens**.

1. Click the notice to see what is new in the version.
2. **Download and update** downloads the new `.exe` and checks the **SHA-256** published in the release. A file that does not match is discarded.
3. Confirm. The program closes, replaces the file and reopens by itself. The previous `.exe` is kept next to it as `MGR_Lava_Updater.exe.anterior`; to go back to it, delete the new one and remove `.anterior` from the name.

Your backups, palettes and settings live in `Documents` and are not touched by the update. If the program is in a folder without write permission (such as `Program Files`), it warns you: download the `.exe` from the release page and keep it in a folder of yours.

## 11. Log

Every time the program opens, it creates a file in `Documents\MGR Lava Updater\logs` with the date and time. Everything goes there: the kit read, the FPGA registers, the file check, every programmer line and the errors. **View log** (bottom bar or **More**) opens the session file. If you need help, send that file.

## 12. Troubleshooting

| What you see | What to do |
|---|---|
| **Kit not found** | Check that the console is on, that the USB cable carries data, the 5 wires (especially GND) and that no wire is on the wrong pad. |
| The program does not find the programmer, or the RP2040 does not show up in Windows | Write the `.uf2` again (section 2). If it persists, install the driver with Zadig. Try another USB cable. |
| **Two reads in a row gave a different…** | Bad contact on a wire. Redo the solder joints and try again. Nothing was saved. |
| **The flash read back as all zeros** | The FPGA did not answer the read properly. Check the wires; nothing was saved. |
| **File refused** | The `.jed` failed the check (another FPGA model, corrupted file or from another device). Nothing was written. |
| **Writing failed** | Do not turn off the console. Write again; if it does not work, write the backup. Send the log if it repeats. |
| **Invalid palette** when importing | The file is neither 192 nor 1536 bytes: it is not an NES `.pal` ([details](docs/PALETAS.en.md#palettes-you-can-import)). |
| Select+Up does not switch the palette | Use **controller 1**. Check that the write ended with "Written and verified" and that the console was turned off and on afterwards. |
| "Windows protected your PC" | **More info → Run anyway** (section 4). |
| Could not check for updates | No internet, or GitHub is limiting requests. The program works normally; try later. |

Some technical messages (the file check, for example) come from the internal tools and are in Portuguese only; the log keeps them in full.

---

A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project
