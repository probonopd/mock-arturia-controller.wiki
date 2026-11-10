Welcome to the mock-arturia-controller wiki!

This project emulates the display, encoder and button part of Arturia controllers on a Raspberry Pi Pico (C++ port and CircuitPython version), so that software such as Analog Lab or a synthesizer front end can be tried without the real unit. This wiki records what the real units send and how their displays, lights and host connection are driven, so the emulator can behave like the real thing. See [[Emulator-notes]] for what that means in practice.

## How this wiki is maintained

* The first version was compiled without having all the hardware, so nothing in it was taken as true until verified independently. Every statement now carries a source or a status; wrong statements are corrected as soon as better information turns up and marked *Corrected:*.
* Status markers: **verified** (source named), **single source**, **unverified** (no independent source yet), **contradicted** (sources disagree, both named). "Observed with a real unit" means someone measured it on hardware.
* Sources are public: Arturia manuals, the MIDI Remote Scripts shipped with Ableton Live (public mirrors on GitHub), Bitwig's open source extensions, DrivenByMoss and other community scripts, forums, USB device listings (linux-hardware.org, lsusb dumps), the MiniDexed discussion, and observations with real units. Facts with only one source are marked as such.
* Do not mix generations: the protocols differ per family even though the SysEx header `F0 00 20 6B 7F 42` is shared. Never send one family's SysEx to another family's port.
* Corrections are welcome, as are captures from real units (a MIDI monitor log of the buttons, the identity reply, or the display messages settle most open questions).

## Three classes of devices

| Alphanumeric 2x16 character display (not 26x2, *Corrected*), encoder, and 4 labeled buttons: E.g., KeyLab mkII | Graphical display, encoder, and 4 unlabeled buttons: E.g., KeyLab Essential Mk3 | Small graphical OLED display, encoder, and shift button: E.g., MiniLab 3 |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/53c7d1a7-5131-410a-9fa1-c0390b5573e3)  | ![image](https://github.com/user-attachments/assets/f9c047d8-ff7a-425a-a7fb-c0ad0740ff8d) | ![image](https://github.com/user-attachments/assets/74e08354-c3ad-49ae-9678-5850b28040a8) |

The 2x16 class also covers the KeyLab (2014) and the KeyLab Essential (2017). The graphical class covers the KeyLab Essential mk3 (monochrome 128x64) and the KeyLab mk3 (color TFT, 8 context buttons).

## Devices

All units: USB vendor `0x1C75`, manufacturer string `Arturia`. Port names are as ALSA/macOS show them; Windows shows later ports as `MIDIIN2/MIDIOUT2 (...)`. Product ID pattern: `0x20x` = 25, `0x24x` = 49, `0x28x` = 61, `0x2Cx` = 88.

| Model | USB PID | USB product string | MIDI ports (cable order) | Manual | Page |
| --- | --- | --- | --- | --- | --- |
| KeyLab 25 | `0x0205` (single source) | `KeyLab 25` | one port only | [Manual](https://downloads.arturia.com/products/keylab/manual/Keylab_Manual_EN_20140701.pdf) | [[KeyLab]] |
| KeyLab 49 | `0x0245` (single source) | `KeyLab 49` | one port only | same | [[KeyLab]] |
| KeyLab 61 | `0x0285` (single source) | `KeyLab 61` | one port only (ALSA `KeyLab 61 MIDI 1`) | same | [[KeyLab]] |
| KeyLab 88 | `0x02CD` (single source) | `KeyLab 88` | one port only | same | [[KeyLab]] |
| KeyLab Essential 25 | does not exist | | | | |
| KeyLab Essential 49 | `0x024A` (verified); second hardware generation `0x224A` (single) | `Arturia KeyLab Essential 49` | two: 0 "MIDI", 1 "DAW" | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | [[KeyLab-Essential]] |
| KeyLab Essential 61 | `0x028A` (verified); `0x228A` (single) | `Arturia KeyLab Essential 61` | two: `... 61 MID` (cut at 31 characters) and `... 61 DAW` | same | [[KeyLab-Essential]] |
| KeyLab Essential 88 | `0x02CA` / `0x22CA` (single source; not `0x02CC`) | `Arturia KeyLab Essential 88` | like the 49 and 61 | same | [[KeyLab-Essential]] |
| KeyLab mkII 25 | does not exist | | | | |
| KeyLab mkII 49 | `0x024B` (single source) | `KeyLab mkII 49` | two: `... MIDI`, `... DAW` | [Manual](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf) | [[KeyLab-mkII]] |
| KeyLab mkII 61 | `0x028B` (verified, lsusb) | `KeyLab mkII 61` | two: `KeyLab mkII 61 MIDI`, `KeyLab mkII 61 DAW` (older ALSA `... MIDI 1` / `... MIDI 2`) | same | [[KeyLab-mkII]] |
| KeyLab mkII 88 | `0x02CB` (verified, two live devices) | `KeyLab mkII 88` | two: `... MIDI`, `... DAW` | same | [[KeyLab-mkII]] |
| KeyLab Essential 49 mk3 | `0x024C` (verified) | `KL Essential 49 mk3` | four: `... MIDI`, `... DINTHRU`, `... MCU/HUI`, `... ALV` | [Manual](https://dl.arturia.net/products/keylab-essential-49-mk3/manual/keylab-essential-mk3_Manual_1_1_6_EN.pdf) | [[KeyLab-Essential-mk3]] |
| KeyLab Essential 61 mk3 | `0x028C` (verified, linux-hardware) | `KL Essential 61 mk3` | four, as above (ALSA 28:0-28:3) | same | [[KeyLab-Essential-mk3]] |
| KeyLab Essential 88 mk3 | `0x02CC` (verified) | `KL Essential 88 mk3` | four, as above | same | [[KeyLab-Essential-mk3]] |
| KeyLab 49 mk3 | `0x024E` (verified) | `KeyLab 49 mk3` | two: `... MIDI`, `... DAW` | [Manual](https://dl.arturia.net/products/keylab-49-mk3/manual/keylab-mk3_Manual_1_0_2_EN.pdf) | [[KeyLab-mk3]] |
| KeyLab 61 mk3 | `0x028E` (verified, lsusb on a real unit) | `KeyLab 61 mk3` | two: `... MIDI`, `... DAW` | same | [[KeyLab-mk3]] |
| KeyLab 88 mk3 | `0x02CE` (verified) | `KeyLab 88 mk3` | two: `... MIDI`, `... DAW` | same | [[KeyLab-mk3]] |
| Minilab 3 | `0x020B` or `0x220B` (two hardware variants, verified) | `Minilab3` (lower-case "l") | four: `Minilab3 MIDI`, `Minilab3 DIN THRU`, `Minilab3 MCU/HUI`, `Minilab3 ALV` (ALSA `hw:x,0,0..3`) | [Manual](https://dl.arturia.net/products/minilab-3/manual/minilab-3_Manual_1_0_5_EN.pdf) | [[MiniLab-3]] |
| KeyStep, KeyStep 37, MicroLab, MiniLab, MiniLab mkII | | | | | Out of scope (no display) |
| KeyStep Pro | | | | | Not researched yet |

Other sources for the ids: Ableton's shipped scripts (`product_ids` lists paired with model names), linux-hardware.org probe pages (`usb:1c75-024a`, `-028a`, `-028c`), a `lsusb -v` dump of a mkII 61 (linuxhw/LsUSB). usb.ids has no entries for these units except `1c75:0288 KeyStep`. Neighboring ids that must not be confused: `0x0289` MiniLab mkII, `0x0288` KeyStep. A third-party library that lists `0x028B` as "KeyLab Essential 49" and `0x028A` as "MiniLab mkII" is contradicted by the lsusb dump.

## What the controls send (Analog Lab mode, summary)

"Analog Lab mode" is the mode where the unit acts as the front end of Analog Lab, not "DAW mode", "MCU mode" or "User mode". Details, with sources and statuses, are on the device pages. Values are decimal (hex and decimal are interchangeable).

| Device | `<-` | `->` | Category | Preset | Encoder turn | Encoder click | Page |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab Essential 49/61/88 | CC 28 | CC 29 | CC 116 | CC 117 | CC 114 ("Preset" lit) or CC 112 ("Category" lit), offset binary around 64 | CC 115 / CC 113, momentary 127 / 0 | [[KeyLab-Essential]] |
| KeyLab mkII 49/61/88 | CC 28 | CC 29 | CC 116 | CC 117 | CC 114 / CC 112, two messages per scan event (64, then 64 +- 1..3) | CC 115 / CC 113, 127 / 0 | [[KeyLab-mkII]] |
| KeyLab Essential mk3 (4 buttons under the display) | CC 30, 31, 86, 87 | | | | CC 114, two CCs per step | CC 115 | [[KeyLab-Essential-mk3]] |
| MiniLab 3 | Shift: CC 9 | | | | CC 114 burst around 64 | CC 115, 127 / 0 | [[MiniLab-3]] |
| KeyLab (2014) | no arrow buttons | | | | Param CC 112, Value CC 114 | CC 113 / CC 115 | [[KeyLab]] |
| KeyLab mk3 | not known | | | | not known | not known | [[KeyLab-mk3]] |

## Pages

* [[MiniLab-3]] - small OLED, Prot42 SysEx
* [[KeyLab]] - first generation (2014), 2x16 LCD, no DAW mode
* [[KeyLab-Essential]] - first generation Essential (2017), 2x16 LCD, MIDI and DAW ports
* [[KeyLab-mkII]] - 2x16 LCD, DAW presets, RGB pads
* [[KeyLab-Essential-mk3]] - monochrome graphical display, four ports
* [[KeyLab-mk3]] - color TFT, eight context buttons
* [[Emulator-notes]] - what this emulator must do to behave like a real unit
