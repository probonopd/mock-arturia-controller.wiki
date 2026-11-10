# KeyLab Essential mk3 (2023: 49, 61, 88)

Small monochrome graphical display (128x64, ST7565-family), 4 unlabeled buttons under it, one encoder. Four USB MIDI ports. Back to [[Home]]; emulator consequences in [[Emulator-notes]]. The full KeyLab mk3 (color TFT, 8 context buttons) uses a different command layout: [[KeyLab-mk3]]. Essential uses `04 01 ...` / `02 0F 40 ...`; the full mk3 uses `00 02 ...` / `04 02 03`. Do not mix them.

Sources: **MAN-E** = [Essential mk3 manual v1.1.6](https://dl.arturia.net/products/keylab-essential-49-mk3/manual/keylab-essential-mk3_Manual_1_1_6_EN.pdf). **ABL-E** = Ableton Live 12 script `KeyLab_Essential_mk3` (Arturia-authored; public mirror gluon/AbletonLive12_MIDIRemoteScripts). **BW-E** = Bitwig's official extension `keylab/essentialMk3` (MIT). **FL-E** = FL Studio script for the Essential mk3 (Arturia-generated `Displays.py`, `LedIds.py`, `Patch.py`, `MachineState.py`; community fork andromika/Arturia-KLE-mk3-FLstudio). **GUIDE** = PrzemekBarski/arturia-keylab-essential-mk3-programming-guide (community guide derived from the Logic and FL scripts). **RF** = kalexis1994/rackforge (`hardware/keylab-bridge/PROTOCOL.md`, `MIDI-MAP.md`, `LED-MAP.md`; firmware 1.2.1; "RF HW" = it states a value was observed on a real unit). **MCC-ED** = aefren/keylab-essential-mk3-accessible-editor `docs/PROTOCOLO.md` (MIDI Control Center capture notes, firmware 1.1.9). **LH** = linux-hardware.org `usb:1c75-028c`. **MOCK** = this project (Essential mk1 only). Facts without a source tag have a single source (firmware 1.2.1) and were not tested on hardware. Behavior is known for firmware 1.1.9 and 1.2.1 only. Property words are 15-bit values scaled by round(w*(m+1)/32768).

## USB and ports

| Model | VID:PID | Product string | Status |
|---|---|---|---|
| Essential 49 mk3 | `1c75:024c` | `KL Essential 49 mk3` | **verified** (ABL-E `product_ids [588, 652, 716]`) |
| Essential 61 mk3 | `1c75:028c` | `KL Essential 61 mk3`, class `fe-01-02`, vendor Arturia, subsystem Arturia | **verified** (LH; ABL-E) |
| Essential 88 mk3 | `1c75:02cc` | `KL Essential 88 mk3` | **verified** (ABL-E; also a driver-aggregator site) |

Pattern: 0x24C/0x28C/0x2CC; size code 0x24x = 49, 0x28x = 61, 0x2Cx = 88. usb.ids has no mk3 entries. The Essential mk3 88 exists (BW-E `KEY_VARS = {49, 61, 88}`, ABL-E PID 716, MAN-E titles 49/61/88). Descriptors (single source): interface 0 DFU runtime (class FE/01/02, which is why LH shows `fe-01-02`), interface 1 Audio Control, interface 2 MIDI Streaming, bus powered, one bulk pair (EP2 OUT, EP1 IN, 64 B) carrying 4 cables in the order 0 MIDI, 1 DINTHRU, 2 MCU/HUI, 3 ALV; no other interface (no HID, no bitmap endpoint).

Four ports (MAN-E 4.6.1; ALSA listing in RF: client 28 `KL Essential 61 mk3`, ports 28:0..28:3). **verified**:

* `KL Essential 61 mk3 MIDI` - USB MIDI: keys, wheels, pads, knobs, faders, display/LED SysEx
* `KL Essential 61 mk3 DINTHRU` - passes host output to the 5-pin DIN out
* `KL Essential 61 mk3 MCU/HUI` - Mackie Control, kept separate from notes/CCs
* `KL Essential 61 mk3 ALV` - "Transmits screen messages from Analog Lab V to KeyLab Essential" (content undocumented, no capture: open; the ALV cable accepts the same Prot42 command set as MIDI, single source)

Windows: later ports appear as `MIDIIN2 (KL Essential 61 mk3)`... (RF). Bitwig's autodetect lists `KL Essential %d mk3 MIDI` and `N- KL Essential %d mk3 MIDI` for Windows and `KeyLab Essential %d mk3 MIDI` for macOS/Linux; the latter does not match the ALSA name (open, probably a Bitwig oddity).

All DAW-mode SysEx (LED, display, connect) goes to and comes from the **MIDI** port (BW-E, ABL-E, FaderFrame, RF: **verified**). Single source: SysEx is accepted on cable 0 (MIDI) and cable 3 (ALV) and ignored on DINTHRU and MCU/HUI; the identity request is answered only on cable 0 (**verified** with ABL-E, BW-E). MCC-ED (single, hardware): only `MIDI` answers configuration; MCU/HUI, ALV and DINTHRU take the SysEx without answering. RF (single): the MCU/HUI port stayed silent while transport buttons were pressed in a DAW session; they sent plain CCs on the MIDI port.

## Programs and host connect

Prog button cycles Arturia, DAWs, User (up to 6 User programs) (MAN-E 4.7), or hold Prog and press a pad. MAN-E: DAW control works in any Prog mode through MCU/HUI. Header H = `F0 00 20 6B 7F 42`.

| Message | Bytes after H | Status |
|---|---|---|
| Select program | `21 11 40 02 00 <p>`: 00 Arturia, 01 DAW, 02-07 User 1-6 | **verified** (GUIDE; FL-E `Patch.py` eArturia = 0, eDaw = 1, eUser1..6 = 2..7; RF HW: sending 01 selects DAW and the keyboard **echoes the message exactly**; the keyboard also sends it itself when Prog is pressed; single source: item write `21 11 40 <item> 00 <v>` (also `02 11 ...`), item 2 = active program, range 0..7; item 0 = pad bank). The unit echoes every change of item 0 and item 2, from a host write or the Prog button, with `F0 00 20 6B 7F 42 21 11 40 <item> 00 <value> F7`; `01 11 40 02` returns the current program |
| Ask for the program | `01 11 40 02` (reply `21 11 40 02 00 <p>`) | **verified** (ABL-E, BW-E, RF) |
| Pad bank query / report | `01 11 40 00` / `21 11 40 00 00 <b>`; b = 01 second ("drums") bank, else first | **verified** (BW-E; item 0 = pad bank, 00 A / 01 B) |
| DAW connect / disconnect | `02 0F 40 5A 01` / `... 5A 00` | **verified** (BW-E `requestInitState`, ABL-E, FL-E `eDawConnected = 90`, GUIDE, RF HW). Enables knob/fader CCs, LED control, display; RF: effective only during an acquired DAW session. Single source (range of state ids 0x59 / 0x5A / 0x5B is 0..1): `5A 01` sets "DAW connected" and, with program 1 active, the unit is in host mode; **`02 0F 40 5A 00` is a valid write** and ends it: patch-1 display / LED writes are dropped again and the encoder falls back to MCU/HUI jog if enabled. No connection timeout. Single source; the screen after a disconnect needs hardware |
| Sibling states | same form `02 0F 40 <state> <1\|0>`: Arturia connected 0x59 (89), DAW 0x5A (90), V Collection 0x5B (91) | **verified** (FL-E `MachineState.py`; single source: state ids < 0x5E, so `02 0F 40 59 01` is valid). `ArturiaConnexion()` ships in a script but is never called; single source: `04 00 60` display writes implicitly set state 59 and `04 20 60` sets 5B, so Analog Lab can claim the display without the explicit write (inference, not observed) |
| Update a knob's stored value | `02 0F 40 <3+k> <v>`, knob k = 0..8 (idx 03..0B) | **verified** (GUIDE; BW-E `ENCODER_COMPONENT_ID = 3`; ABL-E `msg_id - 93`; FL-E `eEncoder1..9 = 3..11`) |

* Identity: request `F0 7E 7F 06 01 F7`; reply `F0 7E 7F 06 02 00 20 6B 02 00 05 <M> 6F 01 02 01 F7`, M = `72` (49), `74` (61), `78` (88) (single source; the four version bytes are constant in 1.2.1, meaning open). Family `02 00 05`: **verified** (ABL-E `identity_response_id_bytes = (0, 32, 107, 2, 0, 5)`; BW-E prefix `f07e7f060200206b02`; RF HW). The reply is Bitwig's cue to send the init: handshake = inquiry, reply, connect.
* Timing: BW-E waits 1 s for the reply, else sends the disconnect and re-inquires. RF waits 5 s of stable USB before the first message and 2 s between attempts (boot race) and polls with an inquiry every 6 s as a heartbeat, because **any Program message (even the request) repaints the four context buttons dark** (RF HW). MCC-ED (single): the device silently drops SysEx bursts; with memory writes 1 ms spacing kept 37 of 42, 2 ms or more kept all. Pace at 2 ms or more.
* In the DAW program the knobs send absolute values the device stores itself (GUIDE); ABL-E realigns them after a program change to DAW.

## What the controls send

### DAW program (MIDI port; channel 1; press = 127, release = 0)

| Control | Message | Status |
|---|---|---|
| Knobs 1-9 | CC 96-104, absolute (endless encoders, device keeps the value) | **verified** (ABL-E, BW-E `ENCODER_CC = 96`, FL-E, FaderFrame, RF HW) |
| Faders 1-9 | CC 105-113, absolute | **verified** |
| Main encoder turn | CC 116, binary offset: 64 neutral, > 64 CW, < 64 CCW. Per detent (RF HW): 65 CW / 63 CCW in one message; a fast turn sends 66 / 62. Bitwig treats > 64 as +1, < 64 as -1; FL-E treats 65-72 and 55-63 as steps. Single source: channel 1; the mode "64 + delta" is the default in both programs (other modes selectable in MCC: 0 absolute clamped, 2 two's complement 0x01 / 0x7F, 3 centered on 0x10 = 0x11 / 0x0F); **in the DAW program one CC per step** (`B0 74 <64+d>`, only if the "send CC" flag is 1, default 1), in the Arturia program two. No velocity acceleration is known, so per mechanical detent expect 1-4 steps of +-1 (hardware dependent) | **verified** for CC + format (ABL-E, BW-E); one message per step in the DAW program: RF HW. Steps per detent: RF HW (one message per slow detent) and a single source (1-4 steps) are not reconciled, open; physical direction of +1 is not established (assume clockwise = 65). In the DAW program with DAW not connected (state 0x5A = 0) and MCU/HUI enabled (setting 0x19 != 3) the turn is sent as a jog instead (MCU `B0 3C 01` up / `B0 3C 41` down, HUI `B0 0D 41` / `B0 0D 01`; medium); the default "off" sends CC 116 (MAN-E 6.2 p.45) |
| Main encoder click | CC 117 (DAW), CC 115 (Arturia): press 127, release 0, momentary, channel 1, CC only (no MCU/HUI) | single source (high) |
| Four buttons under the display (Context 1-4) | CC 44, 45, 46, 47 | **verified** |
| Bank, Part | CC 118, CC 119 | **verified** |
| Save, Quantize (Punch), Undo, Redo | CC 40, 41, 42, 43 | **verified** (BW-E enum QUANTIZE = 41) |
| Loop, Rewind, Fast fwd, Metronome | CC 24, 25, 26, 27 | **verified** |
| Stop, Play, Record, Tap | CC 20, 21, 22, 23 | **verified** |
| Pads bank A | notes 40-43 (pads 1-4), 36-39 (pads 5-8), **channel 11 in the DAW program** | **verified** (ABL-E `channels = 10`; BW-E; RF HW) |
| Pads bank B | notes 48-51 (pads 1-4), 44-47 (pads 5-8) | **verified** (RF HW + MAN-E table; the manual's "48 (C#2)" is a typo for 49) |
| Pitch bend, mod wheel | pitch bend, CC 1 | MAN-E 4.1; RF HW |
| Poly aftertouch on pads | A0/A1 poly pressure | single (BW-E, FL-E) |
| MIDI Ch, Transp -/+, Oct -/+, Arp, Chord, Scale, Hold | nothing sent; act inside the keyboard | RF HW |
| Prog | no CC; the keyboard sends the Program SysEx | RF HW |

* **Pads channel (single source):** Arturia program channel 10, DAW program channel 11 (MAN-E 4.5 p.11-12 says channel 10 for the Arturia default). Main encoder, knobs, faders and buttons are channel 1 in both programs. Hardware confirmation still wanted.
* **Bank B order:** BW-E (pad 1 = 44, left to right) and ABL-E (flat 44-51) are **contradicted**; RF and the manual agree on pads 1-4 = 48-51, pads 5-8 = 44-47.
* A single source confirms all CC numbers above. The mod wheel default CC is not listed there (community CC 1); pitch bend is native.
* Transport in the DAW program with a script protocol is plain CCs on the MIDI port (RF HW). With MCU/HUI enabled in the DAW, Arturia says the MCU/HUI port is used (MAN-E 4.6.1, 6.x). **MCU/HUI setting (id 0x19, single source):** 0 = MCU (note on), 1 = HUI (zone select `B0 0F zz`, `B0 2F 4p/0p`), 2 = HUI plus MCU note, 3 = off (**default**, MAN-E 6.2 p.45). A button sends MCU/HUI only if its type is 2 or 3 and the setting is not 3; the output port is the `KL Essential N mk3 MCU/HUI` jack (cable 2; medium). MCU note on `90 nn 7F` (press) / `90 nn 00` (release), by function: Click 0x59, Cycle (Loop) 0x56, Rewind 0x5B, Fast fwd 0x5C, Stop 0x5D, Play 0x5E, Record 0x5F, Save 0x50, Undo 0x51, Redo slot 0x52, Quantize slot (Drop) 0x57, Bank left 0x2E, Bank right 0x2F, Cursor left 0x62, Cursor right 0x63. HUI zone / port words for functions 1..14: 0F03 0E01 0E02 0E03 0E04 0E05 0807 0803 0802 0F04 0A01 0A03 0D01 0D03. Default wiring: Loop 0x56 CC 24; Rewind 0x5B CC 25; Fast fwd 0x5C CC 26; Stop 0x5D CC 20; Play 0x5E CC 21; Record 0x5F CC 22 (all CC + MCU/HUI in both programs); Metro CC 27 and Tap CC 23 CC only; DAW program: Save 0x50 CC 40, Undo 0x51 CC 42, Redo 0x52 CC 43, Quantize 0x57 CC 41; Arturia program: Save CC 52, Undo CC 54, Redo CC 55 CC only, Quantize CC 41 CC + MCU. Values high, labels (standard MCU note names) medium.

### Arturia program (Analog Lab)

The old wiki table ("as per MIDI Control Center") is cross-checked against Arturia's FL script `ANALOGLAB_ID` list (CCs forwarded untouched to Analog Lab): 1, 16, 17, 18, 19, 30, 31, 52, 54, 55, 71, 72, 73, 74, 75, 76, 77, 79, 80, 81, 82, 83, 85, 86, 87, 89, 90, 93, 114, 115. The list names no controls, so this is a value-set match, not a mapping confirmation. **verified** (the old table matches a single source for the Arturia defaults; the User template carries the same numbers, editable in MCC):

| Item | CC |
|---|---|
| Button 1 / 2 / 3 / 4 below display | 30 / 31 / 86 / 87 (table slots follow the DAW array order 44-47, so the order within the four is medium) |
| Main knob / click | 114 / 115 (channel 1, binary offset 64 + delta, **two CCs per step** on CC 114: `B0 72 40` (a neutral 64) then `B0 72 <64+d>`, so a receiver should treat 64 as "no change"; the click is momentary CC 115, 127 / 0; high) |
| Save / Quantize / Undo / Redo | 52 / **41** / 54 / 55 (*Corrected:* the earlier guess Quantize = 53 is wrong; Quantize is CC 41 in both programs) |
| Knobs 1-9 | 74, 71, 76, 77, 93, 18, 19, 16, 17 |
| Faders 1-9 | 73, 75, 79, 72, 80, 81, 82, 83, 85 |
| Loop 24, Prev 25, Next 26, Metro 27, Stop 20, Start 21, Rec 22, Tap 23 | equal the DAW program (**verified**, single source for the Arturia program too) |
| Bank / Part | **CC 89 / 90** (118/119 are sent only while program == 1 (DAW), so User programs also send 89/90, medium) |
| Pads | bank A / B notes as in the DAW program, **channel 10**; pad CC-mode numbers 102-109 |

Items in the Analog Lab list without old wiki rows: 1 (mod wheel; default CC not in the table), 89, 90 (= Bank / Part). Arturia publishes no factory CC table; MAN-E 5.4 says knobs/faders go to Analog Lab Macros and everything is editable in MCC (definition `Keylab3_Essential.json`: 45 groups, 54 elements, 493 parameters per memory; MCC-ED).

*Corrected:* the old wiki table did not say which program it describes. In the **DAW program** the main knob is CC 116 and click CC 117, buttons below the display CC 44-47, Save/Quantize/Undo/Redo CC 40-43, knobs CC 96-104, faders CC 105-113. A host wanting a fixed mapping should select the DAW program (or a User program it controls). The old wiki's first-generation "Verified" row (MiniDexed #776) is for the first-generation Essential 61, not the mk3. No "Preset / Category lit" concept is documented for this unit.

## Display (DAW program)

Header `F0 00 20 6B 7F 42 04 01 60 <screen> ... F7`. `04 01` = command 04, patch 01 (= DAW program; FL-E `ePatch eDaw = 1`); `60` = display target. The `04 00 60` form that MOCK says Analog Lab uses on the first-generation [[KeyLab-Essential]] (patch 00 = Arturia program) applies to the mk3 too (single source: patch 00 accepted, implicitly sets state 59).

Patch gating (single source; visibility on hardware untested): handled patch values are 00 (Arturia), 01 (DAW), 20 (V Collection, display only); 02-07 and all others are ignored, so User programs have no display/LED patch of their own. `04 01 60` is dropped unless `02 0F 40 5A 01` was sent. A message for a patch that is not the active program is dropped if transient or a knob/fader/pad/popup screen (0x14-0x17); persistent screens are stored per patch and appear when that program becomes active. Net: stay in the DAW program (patch 01, connect 5A) for own display and LEDs; in User programs neither works.

Screen ids (Arturia's `Displays.py`; GUIDE, RF, BW-E agree; **verified**): `10` full-screen 1 line, `11` 1 line, `12` 2 lines, `13` 2 lines scroll, `14` knob, `15` fader, `16` pad, `17` popup, `18` blink, `19` left icon, `1A` top icon, `1B` 1 line + icon, `1C` 2 lines + icon, `1D` part screen, `1E` framed text, `1F` 2 inline blink, `20` auto component, `21` force default, `60` blank, `61` white/clear, `62` bordered; header `01`, footer `03`.

Fields are `<index> <data...> 00`. 7-bit ASCII only (BW-E maps non-ASCII to a base letter or `?`). **Conflict (text limit):** GUIDE 18 per line (ellipsis after 18; <= 12 on knob/fader/pad screens); BW-E clamps 20, value popups 12; ABL-E line 1 to 11 and line 2 to 20; RF confirmed 18 on hardware. **Safe limit: 18.** From the font metrics (single source): the SysEx side does not truncate before about 63 bytes; the limit is the pixel width of the 128-pixel panel. Large font (height 15): lowercase 6.8 px on average, uppercase 7.2, max 11, digits 7-8, '1' 3, space 4; small font (height 11): average 4.7, max 8, digits 3-5, space 3. So about 18 characters of mixed text fit in the large font (the 20-character sample "Analog Lab V Plug-in" is 117 px; 20 x 'W' is 220 px) and about 26 in the small font (medium; value popups not measured, low). Text is a sequence of `01 text 00` / `02 text 00`, unknown field ids are skipped, and the SysEx message is capped at 100 bytes.

| Screen | Data after `04 01 60` | Status |
|---|---|---|
| 2 lines (12) | `12 01 <line 1> 00 02 <line 2> 00 <transient>` (line 1 heavier font) | **verified** (GUIDE, BW-E, RF HW) |
| 1 line (11), full 1 line (10) | `<id> 01 <line> 00 <transient>` | verified (GUIDE, BW-E) |
| 2 lines scroll (13) | like 2 lines, transient at end | verified |
| Knob / fader / pad widget (14 / 15 / 16) | `<id> 01 <top> 00 02 <bottom> 00 03 <value 00-7F> 00 <transient>` (BW-E clips text to 12, ends `03 <v> 00 01`) | verified (GUIDE, BW-E) |
| Popup (17) | GUIDE `17 01 l1 00 02 l2 00 01`; BW-E ends `03 <icon> 00` then F7; auto-disappears | **conflict** (icon field), open |
| Icon left (19), icon top (1A) | `<id> 01 <line 1> 00 02 <line 2> 00 03 <icon> 00 <transient>` | verified (GUIDE, BW-E; ABL-E uses 1A when an icon is set, else 12) |
| Part screen (1D) | BW-E center screen sends `1D 01 00 00 02 06 00 03 07 00 04 0D 05 00 00 05 00` | single, meaning open |
| Header (01) | `01 02 <text> 00 00` (up to 18 chars); BW-E form `01 01 <icon> 00 02 <text>` | verified |
| Footer (03) | 4 button groups, byte = `(n<<4) \| attribute`, n = 1..4; attribute 0 frame, 1 text, 2 icon; group n = `<n0> <frame> 00 [<n1> <text> 00] <n2> <icon> 00`. Frames: 00 none, 01 bar (underline), 02 small frame, 03 full frame (outline, not fill). Text max 7 chars (more and the button does not render) | **verified** (GUIDE, BW-E `ContextPart`, ABL-E `Display_Footer_Command`, RF HW) |
| Auto component (20) / force default (21) | `20 03 <cc> 00` re-enables the unit's automatic value popup for that CC; `21 03 <cc> 00` suppresses it per the scripts; ABL-E also sends `20` with `01 <name> 00 02 <value> 00 03 <cc> 00` to put host text in the auto popup | verified (BW-E, ABL-E, FL-E). **Contradicted** for `21` by a single source, where "force default" only re-enables the auto popup for a CC. Not reconciled (needs hardware) |
| Clear | `61` (and `60` blank) | verified (GUIDE, RF) |

The SysEx message is capped at 100 bytes; no bitmap upload (RF; single source). Icons (`03 <icon>`, footer attribute 2), list 0x00-0x4B (GUIDE; BW-E agrees on the named ones): 00 none, 01 Arturia logo, 02 back, 07 full octave, 08 computer, 0B drums, 11-17 key types, 1E MIDI DIN, 23/24 left/right arrow, 27 pencil, 31 strings, 33 plus, 35 user, 39-3C brackets, 3D selected, 3E bank, 3F mixer, 40 search, 41 big octave, 42 arm, 45 Bitwig, 46 FL, 47 Live, 48 Reason, 49 Cubase, 4A Logic (*Corrected:* GUIDE's "4B last"; 0x00-0x4A are drawn, 0x4B and above draw nothing). Size classes (single source): 32x32 = 01, 2B, 34; 32x16 = 03, 05, 08, 0B, 0D, 18, 1A, 1F, 21, 28, 2C, 2D, 2F, 31, 37, 45; 16x16 = 0C, 0E, 0F, 19, 1B, 1E, 20, 22, 29, 2E, 30, 32, 33, 35, 36, 46-4A; 16x8 = 04, 06, 07, 38; 8x8 = 02, 09, 0A, 1C, 1D, 23-27, 39-3D, 3F, 40, 42; 18x9 arrow pair 43, 44; 10-17 key-type table, 3E custom, 41 wide bitmap. Full name list in the GUIDE README.

Take-over sequence (BW-E, FL-E, ABL-E): inquiry; on reply connect `02 0F 40 5A 01`; optionally select program 01; transient "connected" screen (1A, logo icon, transient 01); then 2-line screen + header + footer; knob/fader popups only after `20` was enabled for that CC; on exit send the disconnect (RF turns all LEDs off first).

## LEDs

`F0 00 20 6B 7F 42 04 01 16 <id> <r> <g> <b> F7`, r/g/b 00-7F. **verified** (GUIDE, BW-E, ABL-E `LED_HEADER`, FL-E, RF HW).

Ids (GUIDE, FL-E `LedIds.py`, RF `LED-MAP.md` hardware sweep, ABL-E; **verified**, RF lit 00-23 on the right controls): 00 MIDI Ch, 01 Bank, 02 Transp-, 03 Transp+, 04 Oct-, 05 Oct+, 06 Prog, 07 Part, 08 Arp, 09 Chord, 0A Scale, 0B Hold, 0C Save, 0D Quantize/Punch, 0E Undo, 0F Redo, 10 Loop, 11 Rewind, 12 Fast fwd, 13 Metronome, 14 Stop, 15 Play, 16 Record, 17 Tap, 18-1B context buttons 1-4 (GUIDE writes "18 - 21", a decimal-looking slip), 1C-23 pads bank A (pads 1-4 = 1C-1F, pads 5-8 = 20-23), 24-2B pads bank B (36 physical LEDs 0x00-0x23, ids up to 0x2B accepted, r/g/b 7-bit).

* **Pad LEDs (single source):** 0x24-0x2B are aliases of physical pad LEDs 0x1C-0x23 with a bank-B flag; they light only while pad bank B is active, and 0x1C-0x23 only while bank A is active. This explains RF HW (24-2B dark in bank A). ABL-E's note mapping (44-47 -> 28-2B, 48-51 -> 24-27) is the pad-order detail to follow.
* Blink: no opcode; ABL-E blinks by a fourth byte (state = 2) on the same message; BW-E's template ends with 0x01. RF and GUIDE do not use it. single, open.
* Levels used by scripts: full 0x7F, dim 0x20; orange/yellow (7F,48,00).
* Context button LEDs go dark after any Program message: re-send. LED writes work only during DAW connect (RF; single source: `04 00 16` needs state 59, `04 01 16` needs 5A). Color is stored per patch and shown only while the active program equals the patch, except while the Arturia program is active: patch-1 writes still show for LED 0x0D and 0x10-0x17 (Quantize and the transport LEDs) (single source). The device does not echo LED messages.

## Giving the display back

`02 0F 40 5A 00` (disconnect) ends host mode (single source). No "give the display back" command exists beyond that: persistent patch-1 screens stay stored per patch and the unit's own screen returns by itself when the host stops drawing or the program changes; `04 01 60 21 ...` only re-enables the auto popup of a CC. What the screen shows right after a disconnect needs hardware.

## Open questions

What Analog Lab V actually sends on the ALV port (Wireshark capture needed); hardware confirmation of the display/LED gating (display/LED only in the DAW program with patch 01 and connect 5A; Arturia program with patch 00 and state 59; none in User programs), of the identity model bytes (`72`/`74`/`78`, single source) and of pad channels 10 (Arturia) / 11 (DAW); steps per mechanical detent and acceleration of the encoder (MCC "encoder acceleration" may change it); the meaning of the identity version bytes; the popup icon field conflict; blink semantics. Wiki claim kept as unverified: "Display SysEx messages can be observed on USB using Wireshark (port ALV)" is a MiniLab 3 statement, not checked for the mk3. The "4 unlabeled buttons" description is correct (MAN-E 5.3 shows icons above them that the host can change in DAW mode).
