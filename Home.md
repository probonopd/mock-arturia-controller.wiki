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
* Encoder: 114 = 0x72 without shift being held, 112 = 0x70 with shift being held (for each encoder click two CC messages are sent immediately after each other: slow right: 0x40 = 64 followed by 0x41 = 65, fast right: 0x40 = 64 followed by 0x42 = 66; slow left: 0x40 = 64 followed by 0x3E = 62, fast left: 0x40 = 64 followed by 0x3D = 61)
* Encoder click: 115 = 0x73 without shift being held, 113 = 0x71 with shoft being held (button down: 0x7F = 127, button up: 0x00 = 0)
* Knobs: 74 = 0x4A, 71 = 0x47, 76 = 0x4C, 77 = 0x4D, 93 = 0x5D, 18 = 0x12, 19 = 0x13, 16 = 0x10
* Faders: 82 = 0x52, 83 = 0x53, 85 = 0x55, 17 = 0x11
* Shift: 9 = 0x09 (button down: 0x7F = 127, button up: 0x00 = 0)
* Pads: 0x24 = 36 = C2, 0x25 = 37, 0x26 = 38, 0x27 = 39, 0x28 = 40, 0x29 = 41, 0x2A = 42, 0x2B = 43 = G2

### MIDI implementation chart for faders, pads, and encoders

Source: Arturia "MiniLab 3 - General Questions" page.

Note that User mode by default is like Arturia mode on the MiniLab 3. If this is the case for all Arturia controllers, it may mean that we can retrieve the CCs for all Arturia controllers from the MIDI Control Center.

| Parameter           | Arturia        | DAWs           | Users          |
|---------------------|:--------------:|:--------------:|:--------------:|
| Main encoder        | 114 = 0x72     | 28 = 0x1C     | 114 = 0x72    |
| Shift + main encoder| 112 = 0x70     | 29 = 0x1D     | 112 = 0x70    |
| Click main encoder  | 115 = 0x73     | 118 = 0x76    | 115 = 0x73    |
| Shift + click       | 113 = 0x71     | 119 = 0x77    | 113 = 0x71    |
| Encoder 1           | 74 = 0x4A      | 86 = 0x56     | 74 = 0x4A     |
| Encoder 2           | 71 = 0x47      | 87 = 0x57     | 71 = 0x47     |
| Encoder 3           | 76 = 0x4C      | 89 = 0x59     | 76 = 0x4C     |
| Encoder 4           | 77 = 0x4D      | 90 = 0x5A     | 77 = 0x4D     |
| Encoder 5           | 93 = 0x5D      | 110 = 0x6E    | 93 = 0x5D     |
| Encoder 6           | 18 = 0x12      | 111 = 0x6F    | 18 = 0x12     |
| Encoder 7           | 19 = 0x13      | 116 = 0x74    | 19 = 0x13     |
| Encoder 8           | 16 = 0x10      | 117 = 0x75    | 16 = 0x10     |
| Fader 1             | 82 = 0x52      | 14 = 0x0E     | 82 = 0x52     |
| Fader 2             | 83 = 0x53      | 15 = 0x0F     | 83 = 0x53     |
| Fader 3             | 85 = 0x55      | 30 = 0x1E     | 85 = 0x55     |
| Fader 4             | 17 = 0x11      | 31 = 0x1F     | 17 = 0x11     |
| Shift               | 9 = 0x09       | 27 = 0x1B     | 9 = 0x09      |
| Pad 1               | 102 = 0x66     | 102 = 0x66    | 102 = 0x66    |
| Pad 2               | 103 = 0x67     | 103 = 0x67    | 103 = 0x67    |
| Pad 3               | 104 = 0x68     | 104 = 0x68    | 104 = 0x68    |
| Pad 4               | 105 = 0x69     | 105 = 0x69    | 105 = 0x69    |
| Pad 5               | 106 = 0x6A     | 106 = 0x6A    | 106 = 0x6A    |
| Pad 6               | 107 = 0x6B     | 107 = 0x6B    | 107 = 0x6B    |
| Pad 7               | 108 = 0x6C     | 108 = 0x6C    | 108 = 0x6C    |
| Pad 8               | 109 = 0x6D     | 109 = 0x6D    | 109 = 0x6D    |

Full ALV display protocol according to [here](https://forum.arturia.com/t/sysex-protocol-documentation/5746/3):

```
General SYSEX: [0xF0, 0x00, 0x20, 0x6B, 0x7F, 0x42, ...<data>, 0xF7]
<data> for:
Memory Request: [0x01, 0x00, 0x40, 0x01] // returns <data>: 

Arturia Test(?): [0x04, 0x01, 0x60, 0x01, 0x31, 0x32, 0x33, 0x00]
Arturia Connect: [0x04, 0x01, 0x60, 0x01, 0x00, 0x02, 0x00]
Arturia Disconnect: [0x04, 0x01, 0x60, 0x0A, 0x0A, 0x5F, 0x51, 0x00] followed by [0x02, 0x02, 0x40, 0x6A, 0x10]

DAW Connect: [0x02, 0x02, 0x40, 0x6A, 0x21]
DAW Disconnect: [0x02, 0x02, 0x40, 0x6A, 0x20]

// r g b = 0-127 
Set Shift-LED: [0x02, 0x02, 0x16, <id>, <r>, <g>, <b>] // persistent: 0x57 Loop, 0x58 Stop, 0x59 Play, 0x5A Record, 0x5B Tap
Set PAD LEDs: [0x04, 0x02, 0x16, 0x00] followed by 8x [<r>, <g>, <b>] for each pad // impermanent, mode or bank switch resets to white

Set Display+Text: [0x04, 0x02, 0x60, ...<mode>, ...<line1>, ...<line2>] where
<mode>: 
  default: [], 
  two lines: [0x1F, 0x02, 0x01, 0x00] // seems identical to default?
  encoder: [0x1F, 0x03, 0x01, <value>, 0x00, 0x00] (value 0-127)
  fader: [0x1F, 0x04, 0x01, <value>, 0x00, 0x00] (value 0-127)
  pressure: [0x1F, 0x05, 0x01, <value>, 0x00, 0x00] (value 0-127)
  leftright: [0x1F, 0x06, 0x01, <???>, <option>, 0x00] // Shows line 2, but not Line1. option 0x00 bottom bar, 0x01 no bar
  icons: [0x1F, 0x07, 0x01, <top_icon>, <bottom_icon>, 0x01, 0x00] // icons are 0: Empty, 1 Heart, 2 Play, 3 Record, 4 Note, 5 Checkmark
<line1>: [0x01, ...<up to 30 chars as bytes>, 0x00] // Zero terminated string? Display seems to show about 19 characters
<line2>: [0x02, ...<up to 30 chars as bytes>, 0x00] // Zero terminated string? Larger font so only 15 characters displayed
```

Grave limitation:

Apparently Analog Lab does NOT let the MiniLab 3:
* Select existing Playlists
* Select existing Sound Banks
* However, if you click in the UI into a Playlist or Sound Bank, then you can browse inside it using the encoder

This is really lame. Probably this could be easily fixed if Arturia would show submenus for Playlists and Sound Banks when the user presses Shift and rotates the encoder. What were they thinking? This pretty much makes the MiniLab 3 unusuitable for my purpose of operating Analog Lab headless.

Heart gets set/unset on long encoder press; encoder doesn't send a special CC for it

Display SysEx messages can be observed on USB using Wireshark (port "Minilab3 ALV").

## KeyLab Essential Mk3

USB, as per [here](https://linux-hardware.org/?id=usb:1c75-028c):

* ID: `USB 1c75:028c`
* Class: `fe-01-02`
* Vendor: `Arturia`
* Name: `KL Essential 61 mk3`
* Subsystem: `Arturia`

MIDI ports, as per the manual:

* `KL Essential 61 mk3 MIDI`
* `KL Essential 61 mk3 DINTHRU`
* `KL Essential 61 mk3 MCU/HUI`
* `KL Essential 61 mk3 ALV` "Transmits screen messages from Analog Lab V to KeyLab Essential"

Key mappings, as per MIDI Control Center:
| Item | Arturia mode |
|--|--|
| Button 1 below display | 30 |
| Button 2 below display | 31 |
| Button 3 below display | 86 |
| Button 4 below display | 87 |
| Main Knob | 114 |
| Main Knob Click | 115 |
| DAW Save | 52 |
| DAW Undo | 54 | 
| DAW Redo | 55 |
| DAW Loop | 24 |
| DAW Prev | 25 |
| DAW Next | 26 |
| DAW Metro | 27 |
| DAW Stop | 20 |
| DAW Start | 21 |
| DAW Rec | 22 |
| DAW Tap | 23 |
| Knob 1 | 74 |
| Knob 2 | 71 |
| Knob 3 | 76 |
| Knob 4 | 77 |
| Knob 5 | 93 |
| Knob 6 | 18 |
| Knob 7 | 19 |
| Knob 8 | 16 |
| Knob 9 | 17 |
| Fader 1 | 73 |
| Fader 2 | 75 |
| Fader 3 | 79 |
| Fader 4 | 72 |
| Fader 5 | 80 |
| Fader 6 | 81 |
| Fader 7 | 82 |
| Fader 8 | 83 |
| Fader 9 | 85 |