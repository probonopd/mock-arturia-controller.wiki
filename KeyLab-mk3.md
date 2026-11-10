# KeyLab mk3 (2024: 49, 61, 88)

Color TFT display, 8 context buttons (4 above, 4 below the display), 9 encoders and 9 faders with touch sensing, 12 RGB pads. Two USB MIDI ports. Back to [[Home]]. Not to be confused with [[KeyLab-Essential-mk3]]: the full mk3 uses `00 02 ...` / `04 02 03` where the Essential mk3 uses `04 01 ...` / `02 0F 40 ...`.

Sources: **MAN-K** = [KeyLab mk3 manual v1.0.2](https://dl.arturia.net/products/keylab-49-mk3/manual/keylab-mk3_Manual_1_0_2_EN.pdf) (page numbers as printed). **ABL-K** = Ableton Live 12.1 script `KeyLab_mk3` (public mirrors chiakibeats/AbletonLive12.1_MIDIRemoteScripts, shakfu/live-midi-scripts). **BW-K** = Bitwig's official extension `keylab/mk3` (MIT). **HERDY** = dghelm/herdy `experiments/mk3` (KeyLab 61 mk3 hardware experiments, Linux/ALSA; "hardware" below means that). **RF-K** = RackForge catalog notes for the KeyLab mk3 (explicitly not measured). **AKASHIC** = balanced7/akashic-aurora Windows driver notes for a KeyLab 88 mk3 (PID 02CE, firmware 1.5.0). Facts without a source tag have a single source (firmware 1.5.1) and were not tested on hardware. Behavior is known only for 88 mk3 firmware 1.5.0 (AKASHIC) and 1.5.1.

## USB and ports

| Model | VID:PID | Product string | Status |
|---|---|---|---|
| KeyLab 49 mk3 | `1c75:024e` | `KeyLab 49 mk3` | **verified** (ABL-K) |
| KeyLab 61 mk3 | `1c75:028e` | `KeyLab 61 mk3` | **verified** (ABL-K; HERDY lsusb on a real unit, bcdDevice 12.01) |
| KeyLab 88 mk3 | `1c75:02ce` | `KeyLab 88 mk3` | **verified** (ABL-K; AKASHIC `VID_1C75&PID_02CE`, REV_1500 = firmware 1.5.0) |

Pattern: the full mk3 is the Essential mk3 id + 2. Descriptors (HERDY, real 61): interface 0 DFU (class FE/01), interface 1 Audio control, interface 2 MIDI Streaming with 2 IN + 2 OUT jacks, one bulk endpoint pair multiplexing 2 cables (0 = MIDI, 1 = DAW), no HID. A single source adds: self-powered, bulk OUT 0x02 / IN 0x81 64 B, 2 cables each also wired to a DIN jack.

Two ports: `KeyLab <n> mk3 MIDI` and `KeyLab <n> mk3 DAW`. **verified** (BW-K definition; HERDY real KeyLab 61 mk3 on ALSA: client `KeyLab 61 mk3`, seq 16:0 `... MIDI`, 16:1 `... DAW`, rawmidi hw:0,0,0 and hw:0,0,1; AKASHIC Windows names MIDI/DAW). Raw card+jack names on Linux are cut at 31 characters: `KeyLab 61 mk3 KeyLab 61 mk3 MID` (BW-K Linux format; Arturia forum t/5294). No MCU/DINTHRU/ALV ports (HERDY descriptor listing; single source: exactly 2 cables, jack strings 0 = MIDI, 1 = DAW, each also wired to a DIN jack); the 5-pin DIN follows a MIDI-Thru setting (MAN-K 5.4.1.3). single.

The DAW protocol SysEx and the DAW-program controls (pads, buttons) run on the **DAW** port; keys, wheels and sustain on the MIDI port (BW-K, HERDY hardware). **verified**. Single source: display, LED, connect and program SysEx are accepted on either cable (messages longer than 128 bytes are dropped); use the DAW cable like the scripts.

## Programs and connect

Programs Arturia / DAW / User (MAN-K 2.8). In the DAW program all three coexist and the user may switch freely; in Arturia and User mode the main encoder is busy and track selection from it does not work; transport buttons act the same in all three (MAN-K 4.1). Header H = `F0 00 20 6B 7F 42`.

* Sequence: inquiry `F0 7E 7F 06 01 F7`, wait for the reply (Bitwig tests prefix `f07e7f06020020`), then connect `F0 00 20 6B 7F 42 00 02 05 01 F7`; disconnect `... 00 02 05 00 F7`. **verified** (BW-K `MidiProcessor`, ABL-K `make_connection_message`, HERDY hardware). Single source: object 05 with patch 02 writes the connect flag (0 clears, 1 sets), only when the value differs, with no reply to a set; `01 02 05` replies with the flag. So **`00 02 05 00` is a valid disconnect**.
* Message layout (single source): `F0 00 20 6B 7F 42 <op> <patch> <obj> ...`; op 00 set, 01 get; obj 03 LED, 04 display, 05 connect flag, 06 bank, 07 program; patch 02 = DAW program, 01 = Arturia context, 03..08 = User programs 2..7 (a parameter get/set with patch p first switches to program p-1). Unknown or malformed SysEx is ignored with no reply.
* Identity family `02 00 0A` (ABL-K `identity_response_id_bytes = (0, 32, 107, 2, 0, 10)`; RF-K): **verified**. Per size (single source): reply `F0 7E 7F 06 02 00 20 6B 02 00 0A <m> v1 v2 v3 v4 F7`, m = `02` (49), `04` (61), `08` (88); v1..v4 = 7-bit groups of the firmware build number (some paths send `7F 7F 7F 7F`).
* Scripts do not select the DAW program by message; the user picks DAW at power-up or with Prog (MAN-K 4). A remote program select exists (single source, not tested on hardware): `F0 00 20 6B 7F 42 00 <patch> 07 <n> F7`, n = 0..7 (0 Arturia, 1 DAW, 2..7 User; larger n is rejected); **no reply is built for a set**, so no echo is to be expected, unlike the Essential; read back with `01 <patch> 07 F7`; bank the same way with obj 06 (agrees with BW-K's "Set DAW pad bank" `00 02 06 01`, which HERDY warns forces a bank change on hardware and recommends not sending; single).

## What the controls send

DAW program (DAW port unless stated; channel 1, press 127, release 0):

| Control | Message | Status |
|---|---|---|
| Encoders 1-9 | CC 91, 92, 94, 95, 96, 97, 102, 103, 104, **relative** binary offset (64 still, 65 CW, 63 CCW) | **verified** (BW-K, ABL-K, HERDY). The unit knows four wire encodings per encoder, chosen in MIDI Control Center (MAN-K 5.4.10.2 p.59-60): Absolute 0-127; Relative Main 64 = zero (+1 = 65, -2 = 62); Relative Alt 1 7-bit two's complement (-1 = 127, -2 = 126); Relative Alt 2 centered on 16 (+1 = 17, -2 = 14) (high). The DAW program uses the 64-centered one per the scripts (medium). Messages per detent: not determinable; there is a speed / acceleration table and a global "ENCODER ACCEL." setting FAST / MEDIUM / SLOW for all 9 encoders |
| Faders 1-9 | CC 105-113, absolute | **verified** |
| Main encoder turn / push | CC 116 binary offset / CC 117 | turn **verified**; push single (BW-K + HERDY; Ableton maps no press) |
| Encoder touch 1-9 | CC 8-15, 38; 127 touch / 0 release | **verified** (BW-K, ABL-K, HERDY) |
| Fader touch 1-4, 5-9 | BW-K + HERDY: CC 28-31 and 33-37; ABL-K lists 28-32 and 34-37 | **conflict** (fader 5 touch 32 vs 33, and the 9th), open. A weak hint (low): CC 32 is Bank Select LSB and the unit itself sends bank select (CC 0 / 32) plus program change, which makes skipping 32 (BW-K / HERDY) somewhat more plausible |
| Transport Stop / Play / Rec / Tap / Loop / Rew / FF / Metro | CC 20-27 | **verified** |
| Back | CC 40 | verified (BW-K, ABL-K, HERDY) |
| Save, Quantize, Undo, Redo | CC 41, 42, 43, 44 | verified |
| Eight context buttons around the screen | CC 45-52 (HERDY: 45-48 top row, 49-52 bottom row) | CCs verified; position: HERDY (hardware) plus a single source on the slot order agree, medium (see "Button position" below) |
| Pads (DAW bank) | notes 0-11, **channel 10**, 12 RGB pads | **verified** (BW-K `createNoteOnActionMatcher(9, n)`, ABL-K `channels = 9`, HERDY) |
| Keys, wheels, sustain | MIDI port: notes ch 1, pitch bend, CC 1, CC 64 | single (HERDY) |
| Arturia-program pad banks A-D | bank A: pads 1-4 = 44-47, 5-8 = 40-43, 9-12 = 36-39, channel 10; B-D one octave higher each | single (MAN-K 2.10); port not stated |

**Arturia-program control numbers for the full mk3 are not known.** No table of CC numbers is known for the Arturia program, so the script-derived DAW table above stays the source; a hardware capture of the DAW and Arturia ports is needed. The User-program defaults are in the manual (MAN-K 5.4.10.4, 5.4.11.3, p.60-61; **verified** by the manual): encoders 1-9 CC 74, 71, 76, 77, 93, 18, 19, 16, 17 and faders 1-9 CC 73, 75, 79, 72, 80, 81, 82, 83, 85. Fader-5 touch CC (32 vs 33) and the 9th fader touch: unknown (touch is capacitive).

## Display

Header `F0 00 20 6B 7F 42 00 02 04 <target> <fields> F7`. **verified** (ABL-K `DISPLAY_HEADER`, BW-K `SCREEN_HEADER`, HERDY; single source: op 00, `02` = patch of the DAW program, obj 04; patch 01 and 03..08 are accepted as well; popup-class targets are gated on the active program matching the patch). Maximum 128 bytes per message. Fields `<index> <data...> 00` with consecutive indices: text = ASCII + 00; value = one byte + 00; color = r g b + 00 (each 00-7F); icon = one value byte. BW-K `SysExBuilder` auto-increments the index; an absent icon only skips an index. Field types (single source): text = id, ASCII, 00; u7 = id, v, 00; u14 = id, hi7, lo7, 00; rgb = id, r, g, b, 00 (each 0..127). The type of each id is fixed by the target; a bad id stops processing, fields already applied stay applied. Valid targets 00-08, 0A-11, 14-1F, 25-2A, 2E, 2F, 31-34; invalid: 09, 12, 13, 20-24, 2B-2D, 30. No fixed text limit (about 118 bytes of fields per message). Geometry (single source): the 2-line page text is 340 px wide; font heights per size class 19, 19, 34, 64, 130 px; the popup value text area is 188 x 34 px and the name area 188 x 19 px. Glyph advance widths are not known, so characters per field are estimates (low-medium): about 11 for the 34 px value line and 18 for the 19 px name line; on the 2-line page about 10 at 64 px and 20 at 34 px. **18/20 characters stay the practical rule.** 7-bit ASCII only (HERDY: the big text 0x0E has a limited charset, shows `*`). Colors work per line (color TFT, MAN-K).

Screen targets (BW-K `ScreenTarget`; HERDY 06 "all confirmed" on hardware; ABL-K partly): 0A 1 line, 0B 1 line inverted, 0C 2 lines, 0D 2 lines inverted, 0E 2 lines big, 0F top icon 1 line, 10 top icon 2 lines, 17 popup 1 line, 18 popup 2 lines, 19 popup 3 lines, 1A popup + left icon 1 line, 1B popup + icon 2 lines, 1C popup knob, 1E popup fader, 1F popup + top icon 2 lines. **verified** for 0C-0E, 17-19, 1C, 1F.

* **Popup targets:** 1D in ABL-K (`FADER_PARAMETER = 29`) and HERDY PROTOCOL.md; 1E in BW-K and HERDY 06 (hardware). Single source: 1C, 1D and 1E are accepted with the same field layout (0 value text, 1 name text, 2 position, 3 u7, 4 rgb) and look different: **1C = round knob** (arc drawn from 225 degrees, sweep value * 270 / 127), **1D = fader with a thumb** (vertical track, 48 x 21 px thumb at the value position), **1E = vertical level bar** (filled from the bottom to the value, no thumb). Text areas: field 0 (value text) 188 x 34 px, field 1 (name) 188 x 19 px; widgets 90 x 90 (1D, 1E) and 90 x 92 (1C). So use 1D for a fader with a handle (ABL-K) or 1E for a bar (BW-K; HERDY's hardware "fader popup" is the bar), 1C for knobs. Medium for the look. Ableton's main 2-line screen is 0D (inverted), Bitwig uses 0C.
* 2-line layout (0C/0D/0E/10 and popups): field 0 text 1, 1 value ("color type": 01 direct color, 00 invert; ABL-K omits it), 2 color, 3 text 2, 4 value, 5 color, 6 icon (BW-K `screenLine2`). **verified**.
* Popups dismiss in about 1 s and redisplay the last non-popup screen; re-sending blinks the screen, so persistent views use at most two lines (HERDY). single.
* Knob/fader value popup (1C / 1E): BW-K `popup(0, ...)` sends target 0x1C+type with text line 1, text line 2, widget position value, color-type 1, color. ABL-K `make_parameter_screen`: `<id> 00 <valueString> 00 01 <name> 00 02 <value 0-127> 00 04 <rgb> 00` (index 0 value string, 1 name, 2 position, 4 color). The popups are triggered by the touch CCs in both scripts; no automatic popup is described (single source).
* Context-button display (8 soft buttons): target = button id 1-8 (9 = clear all, HERDY single). Fields: 0 button type, 1 line, 2 color type (01), 3 small icon, 4 RGB, 5 label text (BW-K `screenContextButton`; ABL-K `make_button_segment`). Button types (BW-K `ButtonDisplayType`): 0 off, 1 simple, 2 toggle off, 3 toggle on, 4 tab folded, 5 tab folded disabled, 6 tab unfolded, 7 tab unfolded disabled, 8 icon tab folded, 9 icon tab unfolded, 10 simple icon, 11 toggle icon. **verified** (BW-K + HERDY; ABL-K uses 2/3, 4/6, 10/11).
* **Button position (conflict, narrowed to medium confidence):** 4 buttons above and 4 below the display (MAN-K 1.5 p.6, 2.16.1 p.28), the lower-right one being the 8th (Random on the arpeggiator screen p.21, startup switch p.8). HERDY: display ids 1-4 = bottom row, 5-8 = top row, input CCs 45-48 top / 49-52 bottom; ABL-K and BW-K pair display id n with the n-th context CC (45+n-1). Single source: display ids 1-4 map to slots 4-7 and 5-8 to slots 0-3; the second LED group (25-28) runs in the opposite order of the first (21-24), as wired. Best reading: **LED 21-24 / CC 45-48 = top row left to right, LED 25-28 / CC 49-52 = bottom row left to right; display ids 5-8 = top row, 1-4 = bottom row** (agrees with HERDY). The CC-to-button link itself rests on HERDY's hardware experiment alone; so the pairing "display id n with CC 45+n-1" of ABL-K / BW-K is wrong for the lower-row ids.
* **Small icons (conflict):** single source: valid small icon ids 0..26, center icon ids 0..93 (above shows a default image); names are open. BW-K `SmallIcon` ids 0-21; HERDY 06 "corrected" list: 19 arrow left, 20 mixer, 21 arrow right, 22 search, 23 search on, 24 ellipsis (BW-K's 19-21 are off by a shift). Center icons (screen icon field, about 80 ids): 0 Arturia logo, 0x3C Ableton / 0x40 Bitwig / 0x42 settings / 0x43 mixer (BW-K `CenterIcons`, has duplicate ids); HERDY quick list: 03 drums, 09 piano, 2D Pigments, 3C Ableton, 46 Bitwig, 47 FL, 48 Reason, 49 Logic. **conflict** (Bitwig 0x40 vs 0x46); check on hardware.
* Control existence message `F0 00 20 6B 7F 42 00 02 <id> 00 01 ...` (BW-K `submitControl`): tells the unit a control is mapped; meaning open.

## LEDs

`F0 00 20 6B 7F 42 04 02 03 <led> <r> <g> <b> 00 F7` (BW-K `RgbButton` with trailing state byte; ABL-K `LED_HEADER = 04 02 03`). **verified**. HERDY PROTOCOL.md shows `00 02 03 ...` and says both may work; its hardware file 06 uses `04 02 03`. Single source: 15 bytes, state 0..2 accepted (meaning, e.g. blink: open), both forms work; the write goes to the layer of the patch (02 DAW, 01 Arturia, 03-08 User), so one led id can hold different colors per program (medium). Color order r, g, b, 00-7F (HERDY).

* Button ids (ABL-K, BW-K): Tap 4, Record 5, Play 6, Stop 7, Loop 8, Rewind 9, Fast fwd 10, Metro 11, Redo 12, Undo 13, Quantize 14, Save 15, Back 29 (0x1D). Context buttons 21-28 (0x15 + i; "UNCONFIRMED" per HERDY; single source: ids 0x15-0x1C are the 8 context LEDs; which id is which physical button: see "Button position"). Ids 0x00-0x14 are accepted too, so Hold 0, Chord 1, Scale 2, Arp 3 are addressable (HERDY); whether they show in the DAW program (PROTOCOL.md says not): open.
* Pad LEDs: DAW bank base 82 (0x52) + pad 0-11 = 82-93 (BW-K; ABL-K `PAD_ID_TO_SYSEX_ID {0: 82 .. 11: 93}`; HERDY). Arturia banks A-D: base 0x22 (34), +12 per bank (**verified**: BW-K comment; ids 34-81).

## Giving the display back

Disconnect `F0 00 20 6B 7F 42 00 02 05 00 F7`. No explicit "release display" message exists: popups time out by themselves and the screen shown is the UI of the active program; what the unit draws once the flag is cleared is open (medium-low). Integrator summary: connect with `00 02 05 01` and disconnect with `00 02 05 00` on the **DAW** port; the user must pick DAW (or try the untested `00 <patch> 07 01`, no echo); pace SysEx at 2 ms or more (Essential finding, probably the same); text 7-bit ASCII, 18/20 characters per line; buttons CC 45-52.

## Open questions

Hardware test of the remote program select (`00 <patch> 07 <n>`, no reply to a set) and of what the display shows after `00 02 05 00`; fader 5 and 9 touch CCs; the CC-to-button link of the context buttons (hardware capture); icon names (ranges known); CC/note tables of the Arturia program (a hardware capture is needed); messages per detent of the relative encoders; glyph advance widths (characters per field are estimates); meaning of the LED state byte; what Analog Lab sends to this unit.
