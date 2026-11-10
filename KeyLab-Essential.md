# KeyLab Essential (first generation, 2017: 49, 61, 88)

2x16 character LCD, one encoder, two USB MIDI ports ("MIDI" and "DAW"). Back to [[Home]]; emulator consequences in [[Emulator-notes]]. The mk3 is a different product: [[KeyLab-Essential-mk3]].

Sources: **MAN** = [User Manual KeyLab Essential](https://downloads.arturia.com/products/keylab-essential-49/manual/keylab-essential_Manual_1_0_0_EN.pdf) (no MIDI numbers, no SysEx, no port names). **ABL** = Ableton Live's shipped `KeyLab_Essential` MIDI Remote Script (public mirror github.com/gluon/AbletonLive11_MIDIRemoteScripts). **BWE** = Bitwig's extension `keylab/essential/ArturiaKeylabEssentialControllerExtension.java` (bitwig/bitwig-extensions). **MUS** = keryell/muSYCL `keylab_essential.hpp` (hobby code, tested on an Essential 49). **KUR** = kurtamohler/bitwig-keylab-essential (hobby script, Essential 49). **SNF** = MackyBMC/GrandOrgue-Keylabs-Essential-SimpleConsole `keylab_sniffer.py` (an owner's capture tool). **MGE** = mgedda comment in the [MiniDexed discussion 776](https://github.com/probonopd/MiniDexed/discussions/776#discussioncomment-11579110) (owner of an Essential 61 with a MIDI monitor, Analog Lab via Ableton). **LH** = linux-hardware.org probe pages. **MOCK** = this project (written without hardware, claims only as good as its unstated captures). **CAN** = Cantabile forum thread 5203 (poster uses a KeyLab 88, not an Essential). **DOCRS** = docs.rs `midi-control` crate. **obook** = obook/I-like-Chopin `src/midi_controller.py` (user report of port names). Facts without a source tag have a single source (firmware 1.1.10) and were not tested on hardware. The descriptor details, jack strings and the `0x22xA` and 88 PIDs are single source.

## USB and ports

* Vendor `0x1C75`, manufacturer `Arturia`. **verified** (ABL `vendor_id=7285`, LH). usb.ids has no Essential entry.
* **Two hardware generations with their own PIDs** (first and second generation, same firmware 1.1.10 for 49/61/88). Essential 49 = `0x024A`, 61 = `0x028A` (**verified**: ABL `product_ids=[586, 650]` with the model names, LH `usb:1c75-024a` and `usb:1c75-028a`, linuxhw/LsUSB probe line `1c75:028a`). The second-generation twins `0x224A` / `0x228A` and **88 = `0x02CA` / `0x22CA`**: single source. A host should accept both `0x02xA` and `0x22xA`. Do not confuse `0x02CA` with `0x02CC` (= Essential 88 **mk3**). Neighbours: `0x0289` MiniLab mkII, `0x024B` KeyLab mkII 49, `0x028B` KeyLab mkII 61, `0x0288` KeyStep, `0x028C` KL Essential 61 mk3.
* Product string `Arturia KeyLab Essential 49` / `... 61` / `... 88` (with the "Arturia" prefix). **verified** (ABL `model_name`, BWE, LH). *Corrected:* the old "(tbc)" is resolved.
* Class compliant (Linux, macOS); Windows uses Arturia's own driver (ports named `MIDIIN2`...). single (Arturia forum thread 8059; BWE Windows port names).
* Device descriptor of the first-generation unit (single source): USB 2.00, EP0 64, bcdDevice `0x0200`; the serial string differs per unit.
* **Two ports** each way: AudioControl interface 0 (no endpoint) + MIDIStreaming interface 1 with two cables, cable 0 = "MIDI" and cable 1 = "DAW" (bulk OUT EP 0x02, bulk IN EP 0x81, 64 bytes, 100 mA); jack strings "MIDI In", "MIDI Out", "DAW In", "DAW Out". Two ports are **verified** by BWE and obook (user report); the descriptor detail is single source. Main "MIDI" port: keys, pads, knobs, faders in the Analog Lab map; LCD and LED SysEx. "DAW" port: Mackie-style notes, pitch bend, wheel; button LED notes. *Corrected:* the old wiki lists one name for both.

| OS | Main port | DAW port | Status |
|---|---|---|---|
| Windows (Arturia driver) | `Arturia KeyLab Essential 61` (or 49) | in `MIDIIN2 (Arturia KeyLab Essenti`, out `MIDIOUT2 (Arturia KeyLab Essent` (cut at 31 characters) | **verified** (BWE WINDOWS branch; obook; porydaw tests use `MIDIIN2 (KeyLab Essential 61)`) |
| macOS | `Arturia KeyLab Essential NN MIDI In` / `Out` | `Arturia KeyLab Essential NN DAW In` / `Out` | single (BWE MAC branch) |
| Linux/ALSA | client `Arturia KeyLab Essential 61`, port `Arturia KeyLab Essential 61 MID` (cut at 31 characters; the full "MIDI 1" is inferred) | `Arturia KeyLab Essential 61 DAW` | "DAW" and the cut **verified** (obook); BWE matches `Arturia KeyLab Essential NNMID` (sic) and `... #2` |
| Android | not found | not found | open |

Host rule: match on the substring "KeyLab Essential", pick the DAW port by "DAW" or "MIDIIN2/MIDIOUT2"; do not rely on a "MIDI 1" suffix. MOCK (single): Analog Lab standalone sends its display SysEx only if the device name matches the exact USB name (`Arturia KeyLab Essential 61`); the truncated `... 61 MID` does not work.

## Identity

Request `F0 7E 7F 06 01 F7`. Reply `F0 7E <dev> 06 02 | 00 20 6B | 02 00 | <m1> <m2> | 3E 0A 01 01 | F7` with `<dev>` the byte of the request (echoed), family `02 00`, the four version bytes `3E 0A 01 01` (constants) and the member bytes **`05 52` (49), `05 54` (61), `05 58` (88)**. **verified** (MOCK claimed exactly these values without a cited capture; single source for the key-count dependence). *Corrected:* the member bytes were "open" and the revision bytes "unknown". Ableton and Bitwig never send an inquiry to this device; they detect it by port name or USB id. Generic Arturia layout for comparison (DOCRS, MiniLab mkII): `F0 7E 00 06 02 00 20 6B 02 00 04 02 43 07 00 01 F7`.

## Modes and maps

Maps by name: "Analog Lab", "Daw Preset", "User Preset 1" .. "User Preset 6" and a separate "Daw Live Preset". The SysEx index is the table position + 1: **Analog Lab 1, DAW 2, User 1-6 = 3-8** (high). The live preset belongs to Ableton (flag `40 11`). Map Select on the panel switches maps. In the DAW map the display, LEDs and buttons obey the host; in the Analog Lab map Analog Lab writes the display and the device runs the Analog Lab CC map. Manual behavior (MAN): Cat/Char + jog selects category/characteristic, jog click marks with `*`; Preset + jog browses; `<`/`>` step presets; Part 1/Part 2/Live select Multi parts and macros in Analog Lab and Next/Prev/Bank in the DAW map; `<` + `>` together = Panic; Oct+ and Oct- held while plugging in USB = factory reset; MIDI CH + key sets the user MIDI channel. MCC global settings: user MIDI channel, Vegas mode, DAW mode Mackie/HUI, DAW fader mode Pickup/Jump, velocity curves.

## SysEx

Header H = `F0 00 20 6B 7F 42` (device id 7F broadcast or the unit's own, 42 = extended keyboard protocol), footer `F7`. **verified** (ABL `sysex.py`, BWE, MUS, MOCK). The unit also accepts the identity request and the magic-key sequence `F0 5A 57 6E 28 3C 4E 44` as on the MiniLab 3 (never send it); Mackie SysEx `F0 00 00 66` is not accepted. Command after H: `01` request memory (single, Arturia forum 5746), `02` set/report data `02 00 <param> <item> <value...>`, `04` set string `04 00 60 ...`, `05` recall memory `05 <index>`.

| Wire form | Meaning | Status |
|---|---|---|
| `02 <m> 16 <id> r g b` | pad / LED RGB | **verified** (ABL, BWE) |
| `02 <m> 10 <id> <v>` | mono LED: brightness `(v << 1) & 0xFE`, any non-zero v is on, so **0..127 is a brightness, 0 = off** | **verified** (BWE `setMono`, MUS) |
| `02 <m> 00 <id> <v>` | value feedback to a control, **not an LED**; the unit itself reports button presses in this form (`02 00 00 <id> <7F/00>`) | single source |
| `02 <m> 40 <id> <v>` | global settings: 06 user MIDI channel 0-15, 0x11 Live flag, 0x19 / 0x1A key / pad velocity curve 0-3, 0x50 Vegas, 0x51 DAW protocol, 0x52 DAW fader mode 0/1, 0x53 one unnamed byte | single source; names medium |
| `02 <m> <1..3F> <id> <v>` | per-control configuration fields | single source |
| `02 7D 7D <id> <v>` | special group, ids 09, 0B, 0C, 0F, 50, 51, 55, 60, 70-77, values 7F/00; purpose open | single source |
| `04 <m> 20 <id> text` | names (id 3F = map name, otherwise a per-control name) | single source |
| `04 <m> 60` / `6D` | text to the display layer | single source |

(`<m>` is 00 in every host script.)

| Message | Bytes after H | Status |
|---|---|---|
| Recall DAW map (memory 2) | `05 02` | **verified** (BWE sends `F0 00 20 6B 7F 42 05 02 F7`; ABL `DAW_MEMORY_PRESET_INDEX = 2`) |
| DAW protocol Mackie / HUI | `02 00 40 51 00` Mackie, `02 00 40 51 01` HUI (values above 1 rejected) | Mackie: BWE (sent BEFORE the recall), MOCK; range (single source) high, names medium. *Corrected:* the HUI value was unknown; on the mkII HUI is 0x41 under item 0x52, which does not apply here |
| "Hardware live mode" (Ableton) | `02 00 40 11 <01 on / 00 off>` | ABL sends it before the recall; single source: the flag is stored and, when set, recalling map 2 shows and runs "Daw Live Preset", otherwise "Daw Preset"; send it before `05 02` |
| Vegas (idle light show) off / on | `02 00 40 50 <00 / 01>` | **verified** (ABL `VEGAS_MODE_ITEM_ID=80`; MUS; MAN: starts after about 5 min idle) |
| Recall Analog Lab map | `05 01`; User 1-6 `05 03`..`05 08`; `05 00` is ignored | single source; no host script sends it |
| Device reports a map change | device sends `H 05 <idx> F7` | single (ABL; DAW = idx 2) |
| Device reports "Map Select" mode | `H 02 00 00 15 <value>` | single (ABL) |

### LCD text (2 x 16)

```
F0 00 20 6B 7F 42  04 00 60  01 <line 1: up to 16 ASCII> 00  02 <line 2: up to 16 ASCII> 00  F7
```

* 2 lines, 16 characters each (**verified**: the unit's built-in texts are 16 characters wide, space padded, e.g. "Analog Lab      ", "Daw Preset      ", "Fader x      vvv", "Volume:vvvv     "; MAN 2.11; BWE `addString(s, 16)`; MUS; CAN). *Corrected:* the old wiki's 26x2 is wrong here and for the mkII.
* **verified** (BWE `doSendTextToKeylab`, MUS `display()`, obook, CAN, ABL). A single line may be sent alone (MUS: `01 text 00` or `02 text 00`). Ends `00 F7`; CAN's `00 7F F7` is a stray byte.
* ASCII 0x20-0x7E plus the ROM font tables; no custom-glyph command known. Examples: "ARP 2600", `*` selection marker, `>` cursor. Pad to 16 yourself (whether the unit pads SysEx text was not determined).
* Port: the main "MIDI" port (BWE `getMidiOutPort(0)`); obook sends to either on Linux.
* Analog Lab's own 4-field form (single, MOCK README, consistent with the 2-line form): `01 <instrument> 00 02 <name> 00 03 <type> 00 04 <heart?> 00`, e.g. `F0 00 20 6B 7F 42 04 00 60 01 41 52 50 20 32 36 30 30 00 02 2A 42 6C 6F 6F 64 79 20 53 77 69 6E 67 00 03 4E 6F 69 73 65 00 04 00 F7` ("ARP 2600", "*Bloody Swing", "Noise"). MOCK says a 4th field `04 46 20 00` shows a heart; `04` empty = no heart (unclear, "46 20" is "F " in ASCII). Analog Lab does not send the identity inquiry (MOCK, single).

### LEDs

| What | Bytes after H | Status |
|---|---|---|
| Pad RGB LED | `02 00 16 <0x70 + n, n = 0..7> <r> <g> <b>`, each 0..31 | **verified** (ABL param 22, ids 112..119; BWE `setRGB` clamps to 31). The id table has all 16 ids 0x70-0x7F; the Essential has 8 pads |
| Mono LED level | `02 00 10 <led id> <0..127>` | **verified** (0 = off; BWE `setMono`; MUS `button_light()`, tested on hardware by its author) |
| Button LEDs in the DAW map | NOT SysEx: Note On on the DAW port, channel 1, the button's note number, velocity 127 on / 0 off | **verified** (BWE `setLED`; ABL skin on the same notes: Play, Stop, Loop, Metro, Punch, Rec, Undo, Rew, FF) |
| Encoder rings (CC 48-55, values 17..27) | ABL `create_ringed_encoder(index+16, index+48)` | open (probably inherited from a sibling script; no evidence the Essential has rings) |

SysEx mono LED ids from MUS experiments on an Essential 49 (single, names guessed): 0x10 Oct-, 0x11 Oct+, 0x12 Chord, 0x13 Transpose, 0x14 MIDI Ch, 0x15 Map Select, 0x16 Cat/Char, 0x17 Preset, 0x18 Backward, 0x19 Forward, 0x1A Part 1/Next, 0x1B Part 2/Prev, 0x1C Live/Bank, 0x1D Metro, 0x1E FFwd, 0x1F Record; second set: 0x38 Chord, 0x39 Transpose, 0x3A Oct-, 0x3B Oct+, 0x3C Map Select, 0x3D MIDI Ch, 0x3E Save, 0x3F Punch, 0x56 Save, 0x57 Undo, 0x58 Punch, 0x59 Metro, 0x5A Loop, 0x5B Rewind, 0x5C FFwd, 0x5D Stop, 0x5E Play, 0x5F Record; single-color pad LEDs 0x20.. (pad n: blue 0x20+3(n-1), green +1, red +2), blue 0x70..0x77, 0x78..0x7F. The 0x56-0x5F ids equal the DAW-map button notes, which fits BWE/ABL.

Panel buttons that arrive as SysEx (SNF, main port; 0x15 also ABL): `H 02 00 00 <id> <value>` (non-zero = down), ids 0x10 Oct-, 0x11 Oct+, 0x12 Chord, 0x13 Transpose, 0x14 MIDI CH, 0x15 Map Select, 0x16 Cat/Char, 0x17 Preset, 0x18 `<-`, 0x19 `->`. DOCRS: generic Arturia "some buttons send SysEx `02 00 00 <ITEMID> <VALUE>`".

## What the controls send

**DAW map, DAW port, channel 1 unless noted** (**verified**: BWE and ABL independent, SNF third for most):

| Control | Message |
|---|---|
| Faders 1-8 | Pitch Bend on channels 1-8; master fader (9) pitch bend channel 9 (ABL, SNF); only the high 7 bits of the 14 are used (SNF, single) |
| Encoders 1-8 | CC 16-23, relative sign-magnitude: bit 6 = negative, low 6 bits = amount (0x01 = CW by 1, 0x41 = CCW by 1). Encoder 9 not mapped in the DAW map (MUS comment) |
| Main encoder (jog) turn | CC 60, same coding (ABL `relative_smooth_signed_bit`; single source: value n clockwise, 0x40+n counter-clockwise; HUI mode sends CC 13 instead). Messages per detent: not documented elsewhere (BWE and ABL treat each as one step) |
| Main encoder click | Note 84 (BWE acts on velocity >= 64) |
| Cat/Char, Preset | Note 101, Note 100 |
| Backward `<`, Forward `>` | Note 98, Note 99 |
| Part 2/Prev, Part 1/Next | Note 48, Note 49; with Bank on: Notes 46 / 47 (ABL; SNF "bank mode?") |
| Save, Undo | Note 80, Note 81 |
| Loop, Punch In, Punch Out, Metro | Note 86, 87, 88 (ABL only; BWE uses 87 only), 89. The unit sends both 87 and 88 for the one Punch button (single source) |
| Rewind, FFwd, Stop, Play/Pause, Record | Notes 91, 92, 93, 94, 95 |
| Pads | notes 36-43; ABL reads them on channel 11 in the DAW map and lights them via SysEx 0x16; BWE reads none (single); which port carries them is not recorded |
| Press / release | Note On vel 127 / Note Off or vel 0 (BWE tests `>= 64`) |
| HUI mode (`40 51 01`) | buttons send zone / port instead (`B0 0F` zone, `B0 2F` port with bit 6 = press), e.g. Play 0E/4, Stop 0E/3, Record 0E/5, Save 08/7, Undo 08/3, Loop 0F/3, Punch 0F/4, Rew 0E/1, FFwd 0E/2, Cat 0D/5, Preset 0D/6, Back 0D/1, Fwd 0D/3, Part 1 0A/2-3, Part 2 0A/0-1 (single source, medium) |

**Analog Lab map, main port** (the rows say which source stands behind each; no hardware test):

| Control | Message | Status |
|---|---|---|
| Knobs 1-9 | CC 74, 71, 76, 77, 93, 18, 19, 16, 17 (Cutoff, Res, LFO Rate, LFO Amt, Param 1-4, unnamed 9th = CC 17) | **verified** (MUS and KUR agree, both on an Essential 49; single source for the factory User map, medium-high). The Part / Live pages use the second sets CC 35-43 and 67-70, 87-90, 92 |
| Faders 1-8 | CC 73, 75, 79, 72, 80, 81, 82, 83 (Attack/Decay/Sustain/Release x2) | **verified** (MUS + KUR) |
| Fader 9 (master) | CC 85 | KUR + single source (medium-high) |
| Mod wheel, sustain | CC 1; CC 64 | single (KUR); SNF for CC 64 |
| Pads | notes 36-43, channel 10 | **verified** for 36.. on ch 10 (MAN 2.5 pad table); pad 8 = 43 by sequence; single source: notes 36-51 = two banks |
| Buttons and the encoder click (CC 115/113, 116, 117, 28, 29, 22-24) | **momentary**: 127 on press, 0 on release, one message each; no toggle state and no per-button mode in this map. Backward pressed while Forward is held (or the other way round) sends All Notes Off and All Sound Off on all 16 channels instead of the CC; its release still sends CC 0 | single source; polarity medium-high. Note: an earlier version of this emulator sent each button release on the next button's CC (Category released on 117, Preset on 28, Backward on 29, Forward on 116) and no Category press while its menu was open; its encoder click was already momentary as here |
| Pads in Map Select (SNF) | CC 0x24..0x2B (pads 4 and 5 both gave 0x28; author says retest) | single, doubtful |
| Category / Preset buttons | CC 116 / CC 117, value 127 | **verified** (MGE, high) |
| `<` / `>` buttons | CC 28 / CC 29, value 127 | **verified** (MGE, high) |
| Main encoder turn, "Preset" lit | CC 114; offset binary around 0x40: 0x41 (65) clockwise, 0x3F (63) counter-clockwise for step 1, the step grows with speed; normally one message per detent, magnitude 1 at slow speed (MGE writes "64+63"/"64+65"; same while pressed) | MGE + single source: value coding high, CC number medium (symmetry with the click side), per-detent count medium |
| Main encoder turn, "Category" lit | CC 112, same coding | as above |
| Main encoder click | CC 115 value 127 ("Preset" lit); CC 113 value 127 ("Category" lit); click while shifted CC 27 | MGE + single source: click side high; shifted click single source |
| Part 1 / Part 2 / Live | CC 22, 23, 24 (KUR) | **verified** (KUR). *Corrected:* an earlier "contradicted" claim is withdrawn; the equality of CC 22-24 with the SysEx ids 0x16-0x18 was a coincidence of numbers |
| Octave, Transpose, Chord, MIDI CH, Map Select | SysEx `02 00 00 <id> <v>` (above), not CCs | single (SNF) |

* **Resolved:** the DAW-map jog is sign-magnitude (CC 60, 0x01 CW / 0x41 CCW) and the Analog Lab map's main encoder offset binary (CC 114 / 112, 0x41 CW / 0x3F CCW): 0x41 is CCW in one and CW in the other. A host must decode per map. MGE's notation is right.
* *Corrected:* the old wiki marked the Essential 61 CC row "Verified" from one owner's measurement with an ambiguous notation. Its buttons, click and the value coding are now independently supported by a second source; the turn CC numbers are not.
* *Corrected:* no first-generation Essential 25 exists (BWE defines 49/61/88; the manual covers 49/61/88). The old claim of a "DAW mode" encoder click CC 118/119 has no source; its MCU notes 0x62/0x63/0x64/0x65/0x54 match BWE.

## Host takeover and giving the display back

1. Detect USB `1c75:024a` / `1c75:028a` / `1c75:02ca` (or the `0x22xA` twins) or a port name containing "KeyLab Essential"; open main and DAW ports.
2. Take over on the main port: `F0 00 20 6B 7F 42 02 00 40 51 00 F7`, then `F0 00 20 6B 7F 42 05 02 F7` (Bitwig); Ableton sends `02 00 40 11 01` then `05 02`. Optionally Vegas off `02 00 40 50 00`.
3. Display on the main port, padded to 16, re-sent after any control activity. Button LEDs: Note On channel 1 on the DAW port; pads: SysEx `02 00 16`.
4. Input in the DAW map: jog CC 60 and encoders CC 16-23 sign-magnitude, buttons as notes, faders pitch bend per channel (high 7 bits).

**No "release the display" message exists.** Recalling a map (`05 <n>`) rewrites the LCD with the map's name (or "Daw Live Preset"); in the Analog Lab map the next control action or Analog Lab's own text replaces host text. To leave, the user returns with Map Select, or the host recalls the map the user was in (`05 01` Analog Lab, `05 03`..`05 08` User 1-6; for the DAW map keep `40 11` as set), which also rewrites the LCD. Display and lights are reported to "only work in DAW mode" (Arturia forum 5746, device unnamed, and a CAN user report); the unit accepts `04 00 60 01 <l1> 00 02 <l2> 00` (and property 0x6D, 0x20 name) in every map with no map check (single source), but overwrites the text on control activity and on map recall, which may be what those reports saw (medium, untested on hardware). Both ports are likely accepted; only the main port is confirmed by hosts.

## Open questions

The descriptors of the second-generation unit (`0x221A`); the first-generation descriptor details, jack strings and the 88 / `0x22xA` PIDs are single source; full ALSA names; LCD charset beyond ASCII and padding of SysEx text; the Analog Lab map's main-encoder turn CC numbers (click side confirmed, turn by symmetry plus MGE) and the per-detent count; whether the main port really shows display SysEx in the Analog Lab and User maps; the DAW-map fader and encoder messages (ABL and BWE agree); whether the 9th knob/fader work in the DAW map; pad behavior after Map Select and which port carries the pads in the DAW map; the control ids behind the pad RGB / mono LED SysEx and the LED ids of buttons without a DAW note; the purpose of the `02 7D 7D <id> <v>` group (0F answers `B0 0F 70 00`) and the unnamed item 0x53.
