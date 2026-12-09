# OMOTE ESP32-S3 Universal Touch Remote, Rev 5

![Assembled OMOTE universal remote with the touchscreen on](images/cover.jpg)

One remote for the TV, the amplifier, the streaming box and the lights. OMOTE has a 2.8 inch capacitive touchscreen with swipeable pages next to 24 real buttons, and it speaks infrared, Wi-Fi and Bluetooth, so it needs no hub. Pick it up and it wakes; put it down and it goes back to sleep, which lets a 2000 mAh battery last for months between charges over USB-C.

Remix of [OMOTE](https://github.com/OMOTE-Community/OMOTE-Hardware) by Maximilian Kern and the OMOTE community, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in `source/upstream/` of this repository: the board order files (`gerber.zip`, `BOM.xlsx`, `BOM with D2.xlsx`, `CPL.csv`) in `source/upstream/PCB/production/`, the schematic `source/upstream/PCB/OMOTE Rev5.pdf`, the firmware in `source/upstream/companion-repos/OMOTE-Firmware/`, and the community case variants in `source/upstream/CAD/Community Parts/`. The five print files are in `print-files/`.

OMOTE is a universal remote with a 2.8 inch capacitive touchscreen and 24 buttons. It sends infrared to your TV and amplifier, works as a Bluetooth keyboard for streaming boxes and talks to smart-home devices over Wi-Fi/MQTT. An accelerometer wakes it when you pick it up, so a 2000 mAh battery lasts for months.

This guide is for **hardware revision 5** (ESP32-S3 board). Older revisions use different firmware settings.

### What you need

**From the Bill of Material:** 3.7 V 2000 mAh LiPo battery (103450, JST PH 2.0 plug), 6 x M3 x 5 mm socket head screws, a USB-A to USB-C data cable and PETG (or PLA) filament.

**Named purchases (not in the Bill of Material):**

- **The assembled revision 5 board.** You order it from a PCB assembly service with the files in the GitHub repo (see "Order the board" below). Assembly services make boards in small batches; the OMOTE community shares spare boards on its Discord.
- **The 2.8 inch capacitive touch screen, 240 x 320, 50-pin ribbon.** Adafruit product 2770, or the same panel by its part number CH280QV10-CT. Other 2.8 inch modules on a carrier board do not fit: the board needs the bare panel with the 50-pin ribbon.

**Tools:** a computer with VS Code and the PlatformIO extension, a 3D printer, a 2.5 mm hex key, flush cutters for supports. A soldering iron only if you fit the IR LED yourself.

### 1. Order the board

The board files are in `source/upstream/PCB/production/` in the GitHub repo. The steps below follow the OMOTE wiki page "How to order assembled PCBs" (JLCPCB; other assembly services work the same way).

1. Upload `gerber.zip` on the quote page. Leave the board thickness at **1.6 mm**, or the printed case will not fit. Colour and surface finish (HASL or ENIG) are your choice.
2. Turn on PCB assembly. Choose **both sides**, and tick "confirm parts placement" so you can check it before production. To save money you can have only 2 boards assembled, or only the top side and solder the 24 buttons yourself.
3. Add the parts list `BOM.xlsx` and the placement file `CPL.csv`. If a part is out of stock, search for the same part from another maker and pick it.
4. The IR LED (D2, SFH4547) is a through-hole part. Either buy it separately and solder it yourself, or use `BOM with D2.xlsx` instead of `BOM.xlsx` so the assembler fits it (this can add a few days while they ask how to mount it).
5. Check the 3D preview against the board layout, then order.

### 2. Build and flash the firmware

There is no ready-made firmware file: you build it yourself with PlatformIO. The firmware is in `source/upstream/companion-repos/OMOTE-Firmware/` in the GitHub repo (OMOTE-Firmware, pinned version), or get the latest from https://github.com/OMOTE-Community/OMOTE-Firmware.

1. Install VS Code and the PlatformIO extension, then open the `OMOTE-Firmware` folder.
2. Copy `src/secrets_override_example.h` to `src/secrets_override.h` and put your Wi-Fi name, Wi-Fi password and MQTT broker address in it. Keep this file private; do not share it or upload it anywhere.
3. **Select the environment `esp32-s3-Rev5andHigher`.** The project's default environment is for the older revisions 1 to 4 and does not work on a revision 5 board.
4. Plug the board into your computer with the USB-C data cable and click Upload. The board has a USB-serial chip that puts the ESP32 into flashing mode by itself, so you do not need to press any buttons.
5. The screen does not have to be connected for flashing. You can also flash again later through the USB-C port of the finished remote.

The example firmware controls a TV and an amplifier over infrared, a Fire TV over Bluetooth and some MQTT devices. To add your own devices and IR codes, follow the firmware wiki: https://github.com/OMOTE-Community/OMOTE-Firmware/wiki. The IR receiver on the board can learn codes from your existing remotes.

### 3. Print the parts

Files (in the print files): `Case.stl`, `Cover Plate.stl`, `Button Grid.stl`, `Color Button.stl` and `Off Button.stl`.

- Upstream printed everything in PETG at 0.25 mm layer height. PLA also works.
- Print the **case with its flat side on the bed and plenty of supports**. If supports are hard to remove on your printer, the community "Case - Bulky Bottom" version (in the GitHub repo) has fewer inner ribs.
- Print `Color Button.stl` four times (one button per file; red, green, yellow and blue in the original). Translucent filament for the buttons lets the keypad backlight shine through.
- If your printer is well calibrated, the cover plate snaps onto the case without glue.

### 4. Assemble

Look at the parts photo below before you start: it shows the case, cover plate, buttons, the six screws and the board with the battery on its back.

![OMOTE parts: case, cover plate, buttons, six screws and the board with the battery on its back](source/upstream/images/OMOTE_parts.jpg)

1. **Buttons.** Put the button grid, the four colour buttons and the off button into the cover plate from the inside. Check that every button moves freely and clicks the switch below it.
2. **Screen.** Connect the screen's 50-pin ribbon to the screen connector on the board (J2). Open the connector latch, slide the ribbon in fully and straight, and close the latch. Fold the ribbon around the board edge as in the parts photo, with the screen on the button side.
3. **Battery.** Place the battery on the back of the board and plug it into the battery connector (J3). **Check the polarity first:** red wire must go to + (compare with the board's battery connector marking or the schematic `OMOTE Rev5.pdf` in the GitHub repo). LiPo plugs are not standard; a wrong plug can destroy the board or the battery. Use a battery with its own protection board if you can.
4. **Into the case.** Lay the board, screen side up, into the case and fix it with the 6 M3 x 5 mm screws.
5. **Close.** Press the cover plate onto the case until it snaps in.

### 5. First start

1. Plug in the USB-C cable. The charge LED shows that the battery is charging.
2. Press a button or pick up the remote; the screen should turn on and show the menu. Swipe between the pages.
3. Put it down: after a short time it switches itself off to save power. Pressing any button or lifting it wakes it again.
4. Point it at your TV and test the IR buttons. Through the screen you can switch between the devices set up in the firmware.

### Troubleshooting

- **Nothing happens after you plug the battery in again.** The battery protection chip can lock after the battery is unplugged and reconnected. Connect USB-C once to wake it up.
- **Upload fails or the screen stays dark after flashing.** Check that you selected `esp32-s3-Rev5andHigher`. Try another USB cable: many cables only charge.
- **Screen white or flickering.** Reseat the 50-pin ribbon; it must be fully inserted and straight before you close the latch.
- **A button does not work.** The printed button may be rubbing on the cover plate. Remove the cover plate and sand or trim the button edge.
- **TV does not react to IR.** Check that the IR LED (D2) is fitted and soldered, and that your TV's codes are set up in the firmware.
- **Wi-Fi/MQTT device does not react.** Check the Wi-Fi name, password and broker address in `secrets_override.h`, then flash again.

### Safety

LiPo batteries can catch fire when punctured, crushed or short-circuited. Do not pinch the battery wires between the board and the case. Charge only through the board's USB-C port, and do not leave a damaged or swollen battery in the remote.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-omote-universal-touch-remote/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=omote-universal-touch-remote)
- [Bill of Material (PDF)](docs/OMOTE%20ESP32-S3%20Universal%20Touch%20Remote%2C%20Rev%205%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/OMOTE%20ESP32-S3%20Universal%20Touch%20Remote%2C%20Rev%205%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 5 print files (STL): case, cover plate, button grid, colour button and off button, unchanged from the original.
- `source/upstream/` - the original OMOTE-Hardware repository at commit `236b61ec0413c568facb152247bff8cb07729474`: revision 5 KiCad project and production files, the assembly STEP, dock and community parts, photos, README and the GPL-3.0 `LICENSE`. Animated demo GIFs, Fusion 360 archives and the deprecated revisions 3 and 4 are left out; they stay at the original commit.
- `source/upstream/companion-repos/OMOTE-Firmware/` - the OMOTE-Firmware repository at commit `b99a41a649f5baefe8e8a206f466c8dcdabdc51e` (PlatformIO project, GPL-3.0 `LICENSE`; bundled libraries keep their own licence files). CI files and demo GIFs are left out.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Maximilian Kern and the OMOTE community, OMOTE - https://github.com/OMOTE-Community/OMOTE-Hardware (commit `236b61ec0413c568facb152247bff8cb07729474`).

GNU General Public License v3.0 - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`). The firmware is GPL-3.0 as well (`source/upstream/companion-repos/OMOTE-Firmware/LICENSE`).

Changes in this repository: a new build guide (ordering the assembled revision 5 board, building and flashing the firmware, printing, assembly, first start and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Firmware, board and print files are unchanged.
