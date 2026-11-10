# KeyLab mkII (2019: 49, 61, 88)

2x16 character LCD ("32-character LCD"), center encoder, DAW presets, RGB pads. **No 25 mkII exists** (Bitwig defines exactly 49/61/88; Arturia product pages list 49/61/88). Back to [[Home]]; emulator consequences in [[Emulator-notes]].

Sources: **MAN** = [KeyLab mkII manual 1.0.0](https://downloads.arturia.com/products/keylab-49-mkII/manual/keylab-mk2_Manual_1_0_0_EN.pdf). **BW** = Bitwig's own extension `keylab/mk2` (ArturiaKeylabMkII.java, ButtonId.java, DAWMode.java, RGBLightState.java; bitwig/bitwig-extensions). **AL** = Ableton Live's shipped `KeyLab_mkII` and `KeyLab_Essential` scripts (public mirrors gluon/AbletonLive10.1 and 12; `sysex.py` identical in both). **ZY** = Zynthian driver for the KeyLab 61 mk2 (`zynthian_ctrldev_arturia_keylab_61_mk2.py`, independent sender). **FL** = rjuang/flstudio-arturia-keylab-mk2. **DX** = Aisjam Renoise Duplex package. **LSUSB** = real `lsusb -v` dump (linuxhw/LsUSB, Arch 5.10.13). **SUP** = Arturia support "KeyLab MkII Tips & Tricks" (article 4405748362002) and "General Questions" (4405741178770). **REASON** = ciathyza/reason-keylabmkii-codec. **KJ** = tobert/kaijutsu device profile of a real mkII 88 on ALSA (an LLM-assisted draft, but the identity reply is stated as machine-captured). **RENOISE** = forum.renoise.com thread 57343. Facts without a source tag have a single source (firmware 1.3.1) and were not tested on hardware.

## USB and ports

| Fact | Value | Status |
|---|---|---|
| Models | 49, 61, 88 | **verified**. *Corrected:* the old wiki's "KeyLab mkII 25" row |
| Vendor / manufacturer | `0x1C75`, "Arturia" | **verified** (LSUSB) |
| mkII 61 PID | `0x028B` | **verified** (LSUSB `1c75:028b Arturia KeyLab mkII 61`, bcdDevice 2.00) |
| mkII 88 PID | `0x02CB` | **verified** (KJ live ALSA; datcal/midi-box `devices.yaml`) |
| mkII 49 PID | `0x024B` | **verified** (linux-hardware.org `usb:1c75-024b`). *Corrected:* the earlier "probably / do not hard-code" note |
| Product string | `KeyLab mkII 61` (no "Arturia" prefix); `KeyLab mkII 88`; `KeyLab mkII 49` | **verified** (LSUSB; KJ; BW Windows name) |
| Class / endpoints | class compliant: AudioControl interface 0 (no endpoints) + MIDIStreaming interface 1 with two bulk endpoints (OUT 0x02, IN 0x81) | **verified** (LSUSB; MAN sec 1) |
| Ports | two cables: cable 0 = jack string "MIDI", cable 1 = "DAW" (two IN, two OUT) | **verified** (LSUSB) |
| Sizes | one firmware (1.3.1) for 49/61/88; the size selects PID, product string, key count, identity member byte | single source |
| Display | **2 x 16 characters** | **verified** (MAN; BW `setMaxChars(16)`; AL `DISPLAY_LINE_WIDTH = 16`). *Corrected:* the old "Alphanumeric 26x2" is wrong |
| Wrong third-party ids | mcpkit (rhkiswani) lists 0x028B as "KeyLab Essential 49" and 0x028A as "MiniLab mkII" | **contradicted** by LSUSB |

| OS | MIDI port | DAW port | Status |
|---|---|---|---|
| Linux/ALSA, modern kernel | `KeyLab mkII 88 MIDI` | `KeyLab mkII 88 DAW` (client `KeyLab mkII 88`); the 61 is expected as `KeyLab mkII 61 MIDI` / `... DAW` | **verified** on the 88 (KJ live capture), extrapolated to the 61 via the jack strings in LSUSB |
| Linux/ALSA, older naming | `KeyLab mkII 61 MIDI 1` | `KeyLab mkII 61 MIDI 2` | single (BW autodetect list) |
| Linux (Zynthian) | | `KeyLab mkII 61 IN 2` | single (ZY) |
| macOS | `KeyLab mkII 61 MIDI` | `KeyLab mkII 61 DAW` | **verified** (BW; SUP "Keylab MkII DAW") |
| Windows | `KeyLab mkII 61` | `MIDIIN2 (KeyLab mkII 61)` / `MIDIOUT2 (KeyLab mkII 61)` | **verified** (BW; REASON; SUP) |
| Android | `KeyLab mkII 61` with ports "MIDI" (cable 0) / "DAW" (cable 1) | | single (jack strings; Android itself untested) |

## Identity

Request `F0 7E 7F 06 01 F7`. Reply captured from a real mkII 88 (ALSA, answered by the MIDI port): `F0 7E 7F 06 02 00 20 6B 02 00 05 68 54 01 03 01 F7` (family `02 00`, member `05 68`, version `54 01 03 01`). single (KJ: one unit, one firmware). Per size (reply `F0 7E <dev> 06 02 00 20 6B 02 00 05 <m> 54 01 03 01 F7`, any device id byte accepted, also on the DAW cable; single source): 49 = `62`, 61 = `64`, 88 = `68` (**verified** for the 88: two sources; 49/61 single source). Version bytes `54 01 03 01` = build 1492 then 1.3.1 (firmware version specific: do not match on them). Tell sizes apart by USB PID or product string anyway.

## Modes and host takeover

Three mode buttons under the center knob: Analog Lab, DAW, User (MAN 2.6). DAW has 8 presets (hold DAW about 1 s, turn the center knob; MAN 4.2.1): 1 Standard MCU, 2 Standard HUI, 3 Ableton Live, 4 Logic Pro X, 5 Pro Tools, 6 Cubase, 7 Studio One, 8 Reaper. SUP says to pick the DAW map in MIDI Control Center; Live/Logic/Cubase/Pro Tools/Reaper/Studio One then use port 2.

Only "Standard MCU" and "Standard HUI" (probably also the DAW-named ones) speak Mackie/HUI. The "Ableton Live" preset (selected as `0x02` by Bitwig) sends plain notes/CCs/pitch bend on the DAW port and accepts the SysEx below. MAN 4.4 says transport "always sends MCU/HUI" while BW, ZY and AL show plain notes in the Live preset: not contradictory, every non-HUI protocol id (MCU 00, Live 02, Logic 03, Cubase 05, Studio One 06, Reaper 08, MMC 0A) sends the same transport notes 0x5B..0x5F, 0x56, which are the MCU transport note numbers; only the HUI ids (41, 44) use HUI CCs (single source).

All SysEx to the **DAW port**; header H = `F0 00 20 6B 7F 42` (broadcast id 7F, 42 = extended keyboard protocol):

| Purpose | Bytes after H | Status |
|---|---|---|
| Select DAW preset type | `02 00 40 52 <id>`, Live = `02` | **verified** (BW init; ZY `_enter_daw_mode`) |
| DAW mode ids | MCU 00, HUI 41, Live 02, Logic 03, ProTools 44, Cubase 05, StudioOne 06, Reaper 08, MMC 0A | **verified** (BW `DAWMode.java`; single source: the unit also knows 07 and 09, unnamed; bit 6 on 41 and 44 unexplained) |
| Enter DAW mode (recall memory 2) | `05 02` | three host scripts send it (BW "Set to DAW mode"; ZY; AL `RECALL_MEMORY_COMMAND = 5`, `DAW_MEMORY_PRESET_INDEX = 2`), but **contradicted** by a single source stating that command 05 (1 argument byte) is ignored; no SysEx was found that changes mode; command 06 x only loads stored memory x-3 into a working buffer and re-applies the current slot. So **a mode change needs the front-panel button** (single source, high confidence). The scripts' sequence may work because `02 00 40 52 <id>` does the real work and `05 02` is harmless (inference, not tested; a hardware test would settle it) |
| Hardware "Live mode" (Ableton alternative) | `02 00 40 11 7F` (off `00`) | single (AL `hardware_settings.py`) |
| Vegas (idle light show) off | `02 00 40 50 00` | single (AL; sent when live mode is enabled) |
| Device notifies entering DAW mode | device sends `H 02 00 00 15 00 F7`: re-send all LEDs and text after about 150 ms. Single source: 00 only when the mode is DAW, the DAW protocol is a host-controlled one (Live / Reaper / MMC) and the sub-state is 3; sent on every mode or sub-state change | **verified** (BW `ENTER_DAW_MODE`; ZY; AL item 0x15) |
| Device notifies leaving DAW mode | device sends `H 02 00 00 15 7F F7` (every other state): stop treating the controls as yours | **verified** (BW `EXIT_DAW_MODE`; ZY) |
| Device reports the selected memory | `H 05 <idx>` | single (AL) |

Sequence (Bitwig, Zynthian): `02 00 40 52 02`, then `05 02`, then LEDs and text. Pad LED state is not kept across mode switches. LED/display writes affect only the DAW memory. **Switching to Analog Lab or User by SysEx: none exists**; no incoming channel message switches modes either; use the front-panel buttons, a host cannot leave Analog Lab by MIDI. Other command bytes (single source, high): 01, 03, 31, 33, 41, 43; 02, 32, 42 value / LED; 04, 34, 44 text; 05, 06, 07, 08, 0a, 0f (only 06 and 08 act; 08 only simulates edit-menu buttons 0x40, 0x41, 0x55 and pads 0x70-0x7F); **26 = a flash operation behind a 7-byte magic header: never send**. Sub 0x7D / 0x70 items are factory test commands.

Analog Lab mode: FL's `device_arturia_keylab_mkii_midi.py` says that in Analog Lab mode the buttons arrive as status 0xB0 (CC, channel 1) and `CC 118 value 127` is sent when the user switches to Analog Lab (**verified**: FL; on the MIDI cable 0). Host text is accepted in Analog Lab mode (single source). No mkII capture of Analog Lab's own display writes exists; the Essential 61's 4-field form `04 00 60 01 <instrument> 00 02 <name> 00 03 <type> 00 04 <heart> 00` (see [[KeyLab-Essential]]) is not verified on the mkII.

## Display (2 x 16 LCD)

```
F0 00 20 6B 7F 42  04 00 60  01 <16 ASCII> 00  02 <16 ASCII> 00  F7
```

* **verified** (BW, AL `sysex.py`: command 4, parameter 96 = 0x60, items 1 and 2, NUL terminators; FL `_refresh_display`; ZY).
* Padding: Ableton pads with spaces; Bitwig `addString(s, 16)` pads or truncates; Zynthian pads line 1 with spaces and line 2 with 0x00; FL sends unpadded short text and it works. Single source: the pad character is 0x20 (the line is prefilled with spaces; the message ends at the second 0x00). Line 1 only (no `02`): line 2 becomes blank. Item 2 only (`04 00 60 02 ...`): the marker byte is taken as text, so always send both lines. Bytes 0x01/0x02 are markers inside text. **verified** (BW, AL).
* Trailer: FL appends 0x7F (`... 00 7F F7`); BW and AL end `00 F7`. The extra byte seems ignored; use `00 F7`.
* Charset: ASCII 0x20-0x7E safe. Raw character codes go to an HD44780-class 2 x 16 LCD without translation (ROM variant for codes above 0x7F: open); no custom-glyph upload via SysEx (single source).
* Rate: at least about 35 ms between updates; faster can wedge the display until power cycle (single, FL author). A single source says the unit has no rate limit, so 35 ms is a safe guess, not a requirement.
* **Clear: two blank lines** (BW `clearDisplay`). **verified**.
* Host text is shown in **DAW and Analog Lab mode**; **User mode drops it** (single source). *Corrected:* the earlier "only shown while in DAW mode" inference (BW, single).
* **Giving the display back (medium):** there is no release message, no timeout and no hold: host text is drawn straight to the LCD and stays until the unit next draws (a control change, a menu, a mode change). Untested ways: press a mode button; command `06 x` re-applies the memory (and repaints the mode page) but also rewrites a working buffer, so avoid it. Host side: re-send the text you want, or 32 spaces.
* Value overlays (`1F xx` in forum thread 5746) belong to a newer device: open for the mkII. MCU LCD sysex (`F0 00 00 66 14 12 ...`) in the MCU preset: open.

## LEDs

| Command | Bytes after H | Status |
|---|---|---|
| Mono LED | `02 00 10 <id> <intensity>`: 0x7F on, **0x04 off-glow** (Bitwig/Zynthian use 0x04 for off, FL uses 0) | **verified** (BW `sendOnOff`; ZY; FL `02 00 10`; DX) |
| RGB LED | `02 00 16 <id> <r> <g> <b>` | **verified** (BW; ZY; FL; DX; AL `LIGHT_PAD_LED_MSG_PREFIX`) |

Range: Bitwig (`RGBLightState` asserts <= 31) and Ableton use 0..31; Zynthian and FL send 0..127. **Resolved (single source):** the LED scale is 5 bit; RGB SysEx values are neither shifted nor clamped, so only bits 0-4 count, level = value & 0x1F: **32, 64 and 96 wrap to 0 (dark), 127 = 31**. Send 0..31 per channel (scale a 7-bit color down by 2). The mono SysEx is shifted (v >> 2) and safe for 0-127: value v -> `(v & 7F) >> 2` (0x7F = 31, Bitwig's "off" 0x04 = 1 = dim glow, 0 = off); mono on RGB-capable ids (select, pads): 0 = off, non-zero = white at full brightness (single source). Valid ids are 0x10-0x2A and 0x60-0x7F; others are ignored.

LED ids (**verified** by BW `ButtonId.java` + FL `arturia_leds.py`, independent):

| Id | Control | Type |
|---|---|---|
| 0x10, 0x11 | Octave -, Octave + | mono |
| 0x12-0x14 | Chord, Transpose, MIDI Ch | mono |
| 0x15-0x17 | CHORD_TRANSPOSE, CHORD_MEMORY, PAD (BW comment; FL consistent) | mono |
| 0x18, 0x19 | Category, Preset | mono |
| 0x1A, 0x1B | Preset left arrow, right arrow | mono |
| 0x1C-0x1E | Analog Lab, DAW, User | mono; the unit lights them itself per mode and the same mono LED SysEx writes them (single source) |
| 0x1F, 0x20 | Next, Previous (track bank) | mono (BW NEXT 0x1F, PREVIOUS 0x20; FL swaps the names) |
| 0x21 | Bank | mono |
| 0x22-0x29 | Select buttons 1-8 | **RGB** |
| 0x2A | Select 9 = "Multi" (Live 12 also uses id 42 as the RGB encoder-mode LED) | **RGB** |
| 0x60-0x64 | Solo, Mute, Rec (arm), Read, Write | mono |
| 0x65-0x69 | Save, In (punch in), Out (punch out), Metro, Undo | mono |
| 0x6A-0x6F | Rewind, Forward, Stop, Play/Pause, Record, Loop | mono |
| 0x70-0x7F | Pads 1-16 | **RGB** |

LED id = note + 76 for pads in all sources (pad N: LED 0x70+N-1, note 36+N-1, channel 10; Ableton arranges the grid as two 4x4 halves with the same pairing).

## What the controls send

Depends on the front-panel mode and the DAW preset. **DAW mode, "Live" preset, DAW port**, channel 1 unless noted (**verified** by BW + AL, ZY for notes). Pressed = Note On velocity >= 64.

| Control | Message |
|---|---|
| Main encoder turn | CC 60, relative signed-bit: 1..63 = CW by N, 65..127 (64+N) = CCW by N; Bitwig assumes 20 detents per rotation. Single source: one CC per scan event, N from an acceleration curve of the raw step count k = 1..10 (N = 1,2,3,4,5,6,8,9,10,11). Scan events per detent: open (hardware) |
| Main encoder click | Note 0x54 (84) |
| Category, Preset | Notes 0x65 (101), 0x64 (100): single, commented out in BW |
| Left / Right arrow | Notes 0x62 (98), 0x63 (99) (BW; AL) |
| Analog Lab / DAW / User buttons | not sent (they switch the unit's mode) |
| Next, Previous, Bank | Notes 0x31 (49), 0x30 (48), 0x21 (33); AL: bank left/right 46 / 47. Single source: Next/Prev 0x31/0x30; the Bank toggle swaps them to 0x2F/0x2E (46/47, agrees with AL); BW's Bank 0x21 is not confirmed: *conflict*, open |
| Select 1-8, Select 9 | Notes 0x18..0x1F (24..31), 0x33 (51) |
| Transport | Rewind 0x5B (91), Forward 0x5C (92), Stop 0x5D (93), Play/Pause 0x5E (94), Record 0x5F (95), Loop 0x56 (86) |
| Track | Solo 0x08, Mute 0x10, Rec arm 0x00, Read 0x38, Write 0x39 (AL: solo 8..15, mute 16..23, arm 0..7) |
| Global | Save 0x4A, In 0x57, Out 0x58, Metro 0x59, Undo 0x51 |
| 9 encoders | CC 0x10..0x18 (16..24), relative signed-bit; Ableton drives the ring by writing CC 48+i back (values 17..27) |
| 9 faders | Pitch bend, channel 1..9, absolute 14-bit |
| 16 pads | Notes 36..51 on **channel 10**, velocity, with aftertouch (MAN 2.5.2; rows from the top 48-51, 44-47, 40-43, 36-39) |
| Mod wheel, pitch bend, sustain, expression | CC 1 and pitch bend on the keyboard channel (MIDI port), sustain CC 64 (assignable), expression CC 11 (MAN) |

Button LEDs in this preset are not lit by the unit: write them with the SysEx above (single source: only the mode LEDs and the Analog Lab / User lamps are driven by the unit itself).

**Standard MCU / HUI presets:** Mackie/HUI on the DAW port (faders pitch bend 1-8 + master 9, V-pot CC 16-23 with ring CC 48-55, select/mute/solo/rec notes 0-31). REASON: "Keylab DAW mode must be set to Standard MCU"; DAW controls also come out in User mode from the separate port. RENOISE: transport arrives only as MCU/HUI in the standard presets. MCU LCD layout not verified on the mkII.

**User mode (10 presets, MCC-editable):** whatever the template says. Factory defaults as seen in Reason's codec (may be Reason's own template; single, unverified): encoders 1-9 bank 1 CC 12..20, bank 2 CC 39..47, bank 3 CC 66..74, relative (format not stated); faders 1-9 bank 1 CC 21..29, bank 2 CC 48..56, bank 3 CC 75..83, absolute; select buttons 1-9 bank 1 CC 30..38, bank 2 CC 57..65, bank 3 CC 84..92. Pads: notes 36..51 channel 10 (MAN 2.5.2; REASON). Jog, Category, Preset and arrows do not send MIDI in User mode, they only navigate the user-edit menus (MAN 2.9); transport still goes out the DAW port.

**Analog Lab mode:** fixed in the unit. MAN 3.3: nine Filter buttons (Piano, Elec Piano, Organ, Pad, Bass, Lead, Seq, Keys, Multi = the 9 Select buttons), Category, Preset, Left/Right arrows (load the next preset immediately), center knob scrolls and clicks; Part 1 / Part 2 / Live = Next / Previous / Bank (MAN 3.2). FL: buttons as CC status 0xB0 channel 1, pads Note On/Off notes 36..51 channel 10, sustain CC 64 (single). The CC numbers below are single source (all sent on **cable 0, the MIDI port**, channel 1, status B0, also to the DIN out; nothing here is hardware-tested):

| Control | Message | Status |
|---|---|---|
| Mode entry | CC 118 = 127 | **verified** (FL) |
| Category / Preset | CC 116 / CC 117 (127 press, 0 release); also select the jog target: Category = A (LED 0x18), Preset = B (LED 0x19) | single source |
| Jog turn | target A (Category): CC 112, target B (Preset): CC 114; offset binary around 0x40, per scan event TWO messages on cable 0 and the DIN out: 0x40, then 0x40 + n (n = 1..3 CW = 0x41-0x43, CCW = 0x3F-0x3D, from an acceleration curve). Scan events per physical detent: hardware only | single source |
| Jog click | target A: CC 113, target B: CC 115 (127/0) | single source |
| Left / right arrow | CC 28 (left) / CC 29 (right) (127/0); in DAW mode the same buttons send to notes 0x62 / 0x63 (Bitwig: PRESET_PREVIOUS / NEXT) | single source; naming medium |
| Two more button events | CC 26 / CC 27 (127/0), sent only when an internal flag is 0; not a Select, Part, transport, DAW-command, mode or jog button; physical buttons not identified (candidates Octave -/+ or Chord/Transpose) | single source |
| Part 1 / Part 2 / Live | CC 22 / 23 / 24 (127/0): the three Control buttons (manual 3.2 p.26); the unit's own names are Next / Prev / Bank | single source, medium-high |
| 9 Select (filter) buttons | all CC 30, value `((n-1) << 1) \| pressed`, n = 1..9 (Select 1: 1/0, Select 9: 17/16; n = 1 Piano .. 9 Multi, manual 3.3.1 p.27) | single source; medium-high |
| Encoders 1-9 | CC 74, 71, 76, 77, 93, 18, 19, 16, 17, absolute (same set as the Essential mk3 Arturia program) | single source |
| Faders 1-9 | CC 73, 75, 79, 72, 80, 81, 82, 83, 85 (same set as the Essential mk3) | single source |
| Pads | notes 36-51, channel 10 | **verified** (MAN) |
| Pedals | sustain CC 64, expression CC 11, aux CC 12-14 | single source, medium |

The Analog Lab memory has three banks per encoder and fader, selected by Part 1 / Part 2 / Live (manual 3.2, 3.4.3, 5.4, 5.6): B1 = the table above; B2 and B3 are identical, encoders CC 35-43 and faders CC 67-70, 87-90, 92. The unit also sends CC 22-24 so that Analog Lab switches its tab (single). The channel and state of B2 vs B3 on the wire are not known (needs a MIDI monitor). *Corrected:* "the trigger is unknown". Do not transfer the Essential first-generation values; they merely coincide for the arrows and click.

**Pad colors in Analog Lab mode (single source, medium):** the host RGB SysEx (`02 00 16`) is written unconditionally (no mode check). The unit repaints a pad only when it is pressed or released, when a matching MIDI note arrives, or on a memory or mode change; no periodic repaint was found, so colors stick until the pad is touched or the mode changes. After a pad touch the pad returns to off or to a dim stored color.

## Host recipe

1. Open the DAW port in and out (cable 1): ALSA `KeyLab mkII 61 DAW`, Windows `MIDIIN2/MIDIOUT2`, macOS `... DAW`.
2. Send `F0 00 20 6B 7F 42 02 00 40 52 02 F7`, then `F0 00 20 6B 7F 42 05 02 F7` (the second message has no effect; the unit must already be in DAW mode, selected with the front-panel button).
3. Read (DAW mode, Live preset): CC 60 (jog), note 0x54 (click), notes 0x62/0x63 (arrows), notes 0x18..0x1F / 0x33 (select), pitch bend ch 1-9 (faders), CC 16..24 (encoders), notes 36..51 ch 10 (pads), transport/track notes as above.
4. Text at most every 35 ms; LEDs with the ids above (pads 0x70..0x7F, select 0x22..0x2A), 0..31 per channel.
5. On `... 02 00 00 15 00 F7` re-send all LEDs and text; on `... 15 7F F7` release.
6. Do not send Arturia SysEx to other Arturia devices' ports: the header is shared (MiniLab 3, Essential, mk3), the ids differ.
7. SysEx is not gated by cable, both cables accept all commands after boot (single source); use DAW. Text is dropped in User mode.

## Open questions

How Analog Lab writes the display and which LEDs it drives; scan events per physical jog detent (hardware only); non-ASCII LCD codes (ROM variant); whether the scripts' `05 02` does anything on a real unit (a single source says no; a hardware test settles the contradiction); the physical buttons behind the Analog Lab events CC 26 / 27; the wire channel and state of the extra control banks B2 / B3; whether pad colors survive a pad press.
