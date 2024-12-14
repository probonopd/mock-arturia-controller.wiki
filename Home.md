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
| KeyLab 88 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| KeyLab Essential 25 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 49 |  |  |  |  |  | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 61 | `0x1c75` | `0x028a` | `Arturia` | `Arturia KeyLab Essential 61` (tbc) | `Arturia KeyLab Essential 61` (tbc) | [Manual](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) | |
| KeyLab Essential 49 MK3  |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Later? (graphical display) |
| KeyLab Essential 61 MK3  |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Later? (graphical display) |
| KeyLab Essential 88 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| KeyLab mkII 25 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| KeyLab mkII 49 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| KeyLab mkII 61 | `0x1c75` | `0x028b` | `Arturia` | `KeyLab mkII 61` | `KeyLab mkII 61 MIDI` | [Manual](https://www.arturia.com/support/manuals) | Partial |
| KeyLab mkII 88 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| KeyStep |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Out of scope (no display) |
| KeyStep 37 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Out of scope (no display) |
| KeyStep Pro |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |
| MicroLab |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Out of scope (no display) |
| MiniLab |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Out of scope (no display) |
| MiniLab mkII |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | Out of scope (no display) |
| MiniLab 3 |  |  |  |  |  | [Manual](https://www.arturia.com/support/manuals) | |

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
| KeyLab Essential 61 | CC 28 value 1 (tbc) | CC 29 value 1 (tbc) | CC 116 value 64 (tbc) | CC 117 value 64 (tbc) | Not pressed down: CC 29 value 1 (tbc), pressed down: ? | Not pressed down: CC 28 value 1 (tbc), pressed down: ? | CC 117 value 1 (tbc) |  |
| KeyLab Essential 88 |  |  |  |  |  |  |  |  |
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

### While "Category" is lit up (while navigating through the menu)

| Short Name |  <- button | -> button | Category | Preset | Encoder counter-clockwise | Encoder clockwise | Encoder click | Comments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KeyLab 25 |  |  |  |  |  |  |  |  |
| KeyLab 49 |  |  |  |  |  |  |  |  |
| KeyLab 61 |  |  |  |  |  |  |  |  |
| KeyLab 88 |  |  |  |  |  |  |  |  |
| KeyLab Essential 25 |  |  |  |  |  |  |  |  |
| KeyLab Essential 49 |  |  |  |  |  |  |  |  |
| KeyLab Essential 61 |  |  |  |  |  |  |  |  |
| KeyLab Essential 88 |  |  |  |  |  |  |  |  |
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