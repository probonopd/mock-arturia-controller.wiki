Welcome to the mock-arturia-controller wiki!

| Alphanumeric 26x2 character display, encoder, and 4 labeled buttons: E.g., KeyLab mkII | Graphical display, encoder, and 4 unlabeled buttons: E.g., KeyLab Essential Mk3 | Small graphical OLED display, encoder, and shift button: E.g., MiniLab 3 |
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
| MiniLab 3 | Shift: 0x09 (button down: 0x7F, button up: 0x00)
 | n/a | n/a | n/a | CC 114: 64 then 62 (fast turn) or 61 (slow turn) | CC 114: 64 then 65 (slow turn) or 66 (fast turn) | CC 115: down=127 up=0 |  |

(__Note:__ Above some are written in hex and some are written in decimal; these are interchangeable and can be converted into each other)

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

## MiniLab 3

* Other than some earlier products, MiniLab 3 *NEEDS* Arturia USB driver for the display to work in Arturia mode, even for the standalone applications! What does that driver do?
* There are 4 MIDI ports: "Minilab3 ALV" (Analog Lab V display messages!),  "Minilab3 DIN THRU" (not relevant), "Minilab3 MCU/HUI" (Mackie for DAWs), "Minilab3 MIDI" (playing notes).
* __With the driver, MiniLab 3 Arturia Mode (browsing presets) WORKS in REAPER__ even if we disable all MIDI ports but "Minilab 3 MIDI" - suggesting that 
the Arturia plugins might be talking to the Arturia MIDI driver, which is in turn talking to the Minilab display?

In Arturia mode, the MiniLab 3 sends the following CCs (verified by observing with MIDI-OX):
* Encoder: 0x72 without shift being held, 0x70 with shift being held (for each encoder click two CC messages are sent immediately after each other: slow right: 0x40 followed by 0x41, fast right: 0x40 followed by 0x42; slow left: 0x40 followed by 0x3E, fast left: 0x40 followed by 0x3D)
* Encoder click: 0x73 without shift being held, 0x71 with shoft being held (button down: 0x7F, button up: 0x00)
* Knobs: 0x4A, 0x47, 0x4C, 0x4D, 0x5D, 0x12, 0x13, 0x10
* Faders: 0x52, 0x53, 0x55, 0x11
* Shift: 0x09 (button down: 0x7F, button up: 0x00)
* Pads: 0x24 (=C2), 0x25, 0x26, 0x27, 0x28, 0x29, 0x2A, 0x2B (=G2)

### MIDI implementation chart for faders, pads, and encoders

Source: Arturia "MiniLab 3 - General Questions" page

| Parameter           | Arturia | DAWs | Users |
|---------------------|:-------:|:----:|:-----:|
| Main encoder        | 114     | 28   | 114   |
| Shift + main encoder| 112     | 29   | 112   |
| Click main encoder  | 115     | 118  | 115   |
| Shift + click       | 113     | 119  | 113   |
| Encoder 1           | 74      | 86   | 74    |
| Encoder 2           | 71      | 87   | 71    |
| Encoder 3           | 76      | 89   | 76    |
| Encoder 4           | 77      | 90   | 77    |
| Encoder 5           | 93      | 110  | 93    |
| Encoder 6           | 18      | 111  | 18    |
| Encoder 7           | 19      | 116  | 19    |
| Encoder 8           | 16      | 117  | 16    |
| Fader 1             | 82      | 14   | 82    |
| Fader 2             | 83      | 15   | 83    |
| Fader 3             | 85      | 30   | 85    |
| Fader 4             | 17      | 31   | 17    |
| Shift               | 9       | 27   | 9     |
| Pad 1               | 102     | 102  | 102   |
| Pad 2               | 103     | 103  | 103   |
| Pad 3               | 104     | 104  | 104   |
| Pad 4               | 105     | 105  | 105   |
| Pad 5               | 106     | 106  | 106   |
| Pad 6               | 107     | 107  | 107   |
| Pad 7               | 108     | 108  | 108   |
| Pad 8               | 109     | 109  | 109   |


Grave limitation:

Apparently Analog Lab does NOT let the MiniLab 3:
* Select existing Playlists
* Select existing Sound Banks
* However, if you click in the UI into a Playlist or Sound Bank, then you can browse inside it using the encoder

This is really lame. Probably this could be easily fixed if Arturia would show submenus for Playlists and Sound Banks when the user presses Shift and rotates the encoder. What were they thinking? This pretty much makes the MiniLab 3 unusuitable for my purpose of operating Analog Lab headless.

Heart gets set/unset on long encoder press; encoder doesn't send a special CC for it

Display SysEx messages can be observed on USB using Wireshark (port "Minilab3 ALV").