Welcome to the mock-arturia-controller wiki!

| Alphanumeric 26x2 character display, encoder, and 4 labeled buttons: E.g., KeyLab mkII | Graphical display, encoder, and 4 unlabeled buttons: E.g., KeyLab Essential Mk3 | Small graphical OLED display, encoder, and no buttons: E.g., MiniLab Mk3 |
| --- | --- | --- |
| ![image](https://github.com/user-attachments/assets/53c7d1a7-5131-410a-9fa1-c0390b5573e3)  | ![image](https://github.com/user-attachments/assets/f9c047d8-ff7a-425a-a7fb-c0ad0740ff8d) | ![image](https://github.com/user-attachments/assets/74e08354-c3ad-49ae-9678-5850b28040a8) |

## Devices

| Short Name | USB Vendor ID | USB Product ID | USB Manufacturer String | USB Product String (how it shows up in `lsusb`) | MIDI Interface Name (how it shows up in MiniLab MIDI settings) | Manual | Supported |
| --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab 25 | `0x1c75` |  | `Arturia` | `KeyLab 25` | `KeyLab 25` | [Manual](https://downloads.arturia.com/products/keylab/manual/Keylab_Manual_EN_20140701.pdf) | |
| KeyLab 49 | `0x1c75` |  | `Arturia` | `KeyLab 49` | `KeyLab 49` | [Manual](https://downloads.arturia.com/products/keylab/manual/Keylab_Manual_EN_20140701.pdf) | |
| KeyLab 61 | `0x1c75` | `0x0285` | `Arturia` | `KeyLab 61` | `KeyLab 61` | [Manual](https://downloads.arturia.com/products/keylab/manual/Keylab_Manual_EN_20140701.pdf) | |
| KeyLab 88 |  |  |  |  |  |   | |
| KeyLab Essential 25 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 49 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 61 | `0x1c75` | `0x028a` | `Arturia` | `Arturia KeyLab Essential 61` (tbc) | `Arturia KeyLab Essential 61` (tbc) | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 49 mk3  |  |  |  |  |  | [Manual](https://dl.arturia.net/products/keylab-essential-49-mk3/manual/keylab-essential-mk3_Manual_1_1_6_EN.pdf) | Later? (graphical display) |
| KeyLab Essential 61 mk3  |  |  |  |  |  | [Manual](https://dl.arturia.net/products/keylab-essential-49-mk3/manual/keylab-essential-mk3_Manual_1_1_6_EN.pdf) | Later? (graphical display) |
| KeyLab mkII 25 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf) | |
| KeyLab mkII 49 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf) | |
| KeyLab mkII 61 | `0x1c75` | `0x028b` | `Arturia` | `KeyLab mkII 61` | `KeyLab mkII 61 MIDI` | [Manual](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf) | Partial |
| KeyLab mkII 88 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf) | |
| KeyStep |  |  |  |  |  |   | Out of scope (no display) |
| KeyStep 37 |  |  |  |  |  |   | Out of scope (no display) |
| KeyStep Pro |  |  |  |  |  |   | |
| MicroLab |  |  |  |  |  |   | Out of scope (no display) |
| MiniLab |  |  |  |  |  |   | Out of scope (no display) |
| MiniLab mkII |  |  |  |  |  |   | Out of scope (no display) |
| Minilab 3 | `0x1c75` | `0x220b` | Arturia | Minilab3 | IO  hw:2,0,0  Minilab3 Minilab3 MIDI<br>IO  hw:2,0,1  Minilab3 Minilab3 DIN THRU<br>IO  hw:2,0,2  Minilab3 Minilab3 MCU/HUI<br>IO  hw:2,0,3  Minilab3 Minilab3 ALV | [Manual](https://dl.arturia.net/products/minilab-3/manual/minilab-3_Manual_1_0_5_EN.pdf) |  NOTE: lower-case "l" in "Minilab"! "Minilab3 MIDI" is seen [here](https://youtu.be/Zcwdv4ZYipw?feature=shared&t=52) and the USB descriptor name [here](https://linux-hardware.org/?device_vendor=Arturia&device_type=sound) |

## In "AnalogLab" mode (__not__ "DAW mode" or "MCU mode" or "User mode")

"(tbc)" = To be confirmed (by an actual owner of the device). These are guesses that seem to work but should be checked with actual hardware.

### While "Preset" is lit up (when browsing through presets)

| Short Name | <- button | -> button | Category | Preset | Encoder counter-clockwise | Encoder clockwise | Encoder click | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab 25 |  |  |  |  |  |  |  |  |
| KeyLab 49 |  |  |  |  |  |  |  |  |
| KeyLab 61 |  |  |  |  |  |  |  |  |
| KeyLab 88 |  |  |  |  |  |  |  |  |
| KeyLab Essential 25 |  |  |  |  |  |  |  |  |
| KeyLab Essential 49 |  |  |  |  |  |  |  |  |
| KeyLab Essential 61 | CC 28 value 127 | CC 29 value 127 | CC 116 value 127 | CC 117 value 127 | CC 114 value 64+63 (same when pressed down) | CC 114 value 64+65 (same when pressed down) | CC 115 value 127 | [Verified](https://github.com/probonopd/MiniDexed/discussions/776#discussioncomment-11579110) |
| KeyLab mkII 25 |  |  |  |  |  |  |  |  |
| KeyLab mkII 49 |  |  |  |  |  |  |  |  |
| KeyLab mkII 61 |  |  |  |  |  |  |  |  |
| KeyLab mkII 88 |  |  |  |  |  |  |  |  |

| Short Name | Button name | Button name | Button name | Button name | Button name | Button name | Button name | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyStep Pro |  |  |  |  |  |  |  |  |

| Short Name | Button 1 below display | Button 2 below display | Button 3 below display | Button 4 below display| Encoder counter-clockwise | Encoder clockwise | Encoder click | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab Essential 49 MK3 |  |  |  |  |  |  |  |  |
| KeyLab Essential 61 MK3 |  |  |  |  |  |  |  |  |
| MiniLab 3 |  |  |  |  | CC 144: 64 then 62 or 61  | CC 114: 64 then 65 or 66    | CC 115: down=127 up=0 |  |

### While "Category" is lit up (while navigating through the menu)

| Short Name |  <- button | -> button | Category | Preset | Encoder counter-clockwise | Encoder clockwise | Encoder click | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab 25 |  |  |  |  |  |  |  |  |
| KeyLab 49 |  |  |  |  |  |  |  |  |
| KeyLab 61 |  |  |  |  |  |  |  |  |
| KeyLab 88 |  |  |  |  |  |  |  |  |
| KeyLab Essential 25 |  |  |  |  |  |  |  |  |
| KeyLab Essential 49 |  |  |  |  |  |  |  |  |
| KeyLab Essential 61 | CC 28 value 127 | CC 29 value 127 | CC 116 value 127 | CC 117 value 127 | CC 112 value 64+63 (same when pressed down) | CC 112 value 64+65 (same when pressed down) | CC 113 value 127 | [Verified](https://github.com/probonopd/MiniDexed/discussions/776#discussioncomment-11579110) |
| KeyLab mkII 25 |  |  |  |  |  |  |  |  |
| KeyLab mkII 49 |  |  |  |  |  |  |  |  |
| KeyLab mkII 61 |  |  |  |  |  |  |  |  |
| KeyLab mkII 88 |  |  |  |  |  |  |  |  |

| Short Name | Button name | Button name | Button name | Button name | Button name | Button name | Button name | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyStep Pro |  |  |  |  |  |  |  |  |

| Short Name | Button 1 below display | Button 2 below display | Button 3 below display | Button 4 below display| Encoder counter-clockwise | Encoder clockwise | Encoder click | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab Essential 49 MK3 |  |  |  |  |  |  |  |  |
| KeyLab Essential 61 MK3 |  |  |  |  |  |  |  |  |
| MiniLab 3 |  |  |  |  |  |  |  |  |