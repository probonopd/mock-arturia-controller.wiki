# MiniLab 3

Small graphical OLED (128 x 32 pixels), encoder, Shift. Back to [[Home]]; emulator consequences in [[Emulator-notes]].

Sources: Facts without a source tag have a single source and apply to MiniLab 3 firmware 1.2.0. **HW** = observed with a real MiniLab 3 in DAW mode driven from a host application. **MAN** = [MiniLab 3 manual 1.0.5](https://dl.arturia.net/products/minilab-3/manual/minilab-3_Manual_1_0_5_EN.pdf). **FAQ** = Arturia "MiniLab 3 - General Questions" chart (only its encoder rows could be read). **Forum** = [Arturia SysEx protocol thread](https://forum.arturia.com/t/sysex-protocol-documentation/5746/3). Also [linux-hardware.org](https://linux-hardware.org/?device_vendor=Arturia&device_type=sound) for the USB descriptor name and a [video](https://youtu.be/Zcwdv4ZYipw?feature=shared&t=52) showing "Minilab3 MIDI".

## USB and ports

* Vendor `0x1C75`, manufacturer `Arturia`, product string `Minilab3` (lower-case "l"). **single source**
* Two product IDs, `0x020B` and `0x220B`: two hardware variants of the same product. A host must match vendor ID plus product string or port names, not one PID. single source. *Corrected:* the old wiki listed only `0x220B`.
* Four ports (name used for the IN and the OUT jack), cable order 0 `Minilab3 MIDI`, 1 `Minilab3 DIN THRU`, 2 `Minilab3 MCU/HUI`, 3 `Minilab3 ALV`; ALSA `hw:x,0,0..3`. The manual spells them "MiniLab 3 ...". **verified** (ALSA listing)
* Cables: 0 = keys, pads, controls, Prot42 SysEx and the identity reply; 1 = the DIN THRU output only; 2 = MCU/HUI channel messages (Shift + pads 4-8 transport), **all SysEx on it is ignored**; 3 = ALV, accepts Prot42. (single source)
* *Corrected:* the display does **not** need Arturia's USB driver. Display, lights and host switch are plain USB MIDI SysEx, observed working from Android with no driver, sent to cable 0 (`Minilab3 MIDI`), not to ALV. The unit accepts Prot42 on cables 0, 1 and 3. The old observation that REAPER works with only `Minilab3 MIDI` enabled follows from that.

## Modes

* Shift + Pad 3 cycles Arturia, DAW ("DAW" on the display) and up to 5 User programs; Arturia mode detects Analog Lab by itself. **verified** (MAN 4.4.2, 6.1)
* A host cannot switch the mode. It can only announce itself (`02 02 40 6A 21`, below), which makes the device show the host's text and lights. **verified** (HW)
* User programs default to the Arturia column below. single (FAQ)

## What the controls send

Knobs, faders and the encoder on channel 1; pads on channel 10.

| Control | Arturia mode | DAW mode | User (default) | Status |
|---|---|---|---|---|
| Main encoder (relative) | CC 114 | CC 28 | CC 114 | **verified** (FAQ; DAW also HW) |
| Shift + main encoder | CC 112 | CC 29 | CC 112 | single source plus FAQ; the shifted path is not hardware-checked |
| Encoder click (127 down, 0 up) | CC 115 | CC 118 | CC 115 | **verified** (FAQ; DAW also HW) |
| Shift + click | CC 113 | CC 119 | CC 113 | single source plus FAQ; not hardware-checked |
| Knobs 1-8 | CC 74, 71, 76, 77, 93, 18, 19, 16 | CC 86, 87, 89, 90, 110, 111, 116, 117 | as Arturia | **verified** (MAN 5.4.1-2; DAW HW) |
| Faders 1-4 | CC 82, 83, 85, 17 | CC 14, 15, 30, 31 | as Arturia | **verified** (MAN 5.4.3; DAW HW) |
| Pads 1-8 (bank A), 9-16 (bank B) | notes 36-43, 44-51, channel 10, velocity and poly pressure | same | same | **verified** (MAN 4.4.1, 5.4.4; HW) |
| Shift (127 down, 0 up) | CC 9 | CC 27 | CC 9 (a configured User preset decides) | single source (that the control is physically Shift: medium-high). A real unit in the DAW program was observed never to send it; the unit seems to ignore Shift while the host display is active (open) |

* *Corrected:* the old wiki chart had pads as CC 102-109 in every mode; no source has that. They send notes. (Note names in the manual differ by an octave between sections; use the numbers.)
* Shift + Pad 2 switches pad bank A/B on the device. Shift + Pads 4-8 (loop, stop, play, record, tap) are taken as transport on the MCU/HUI cable and never arrive as pad notes. Octave, Hold and Shift send nothing by default. (MAN 4.4.1, 6.1.1)
* Encoder: relative around 64. One detent is a burst of 2 to 5 messages; 64 is the rest value, 65 / 63 a slow step right / left, values further from 64 a faster turn. **verified** (HW). *Corrected:* the old wiki had "64 then 62 or 61" for a slow left turn; 62 and 61 are the faster cases.
* A long press of the encoder sets the heart in Analog Lab; no message of its own. unverified

## Prot42 SysEx (display, lights, host switch)

Every message is `F0 00 20 6B 7F 42 <cmd> <sub> <param> ... F7` (Arturia manufacturer ID `00 20 6B`, device ID `7F` broadcast). **verified** (HW). `sub` = 2 is the DAW program, 1 the Arturia program, 0 a User program.

| Message | Bytes after the header | Status |
|---|---|---|
| Host connect: show the host's text and lights | `02 02 40 6A 21` | **verified** (HW). The unit treats `6A` values as mapping-block switches (high nibble 1 MCU, 2 HUI, 0 both off, 3 echo; low nibble on/off) |
| Host disconnect | `02 02 40 6A 20` | **verified** (HW) |
| Two lines of text | `04 02 60 01 <line 1> 00 02 <line 2> 00` | **verified** (HW). 7-bit ASCII only; up to 30 characters a line were sent. Line 2 is the larger font |
| Text with a knob bar | `04 02 60 1F 03 01 <value 0-127> 00 00 01 <line 1> 00 02 <line 2> 00` | **verified** (HW) |
| Text with a fader bar | as above with `1F 04` | **verified** (HW) |
| Other page modes `04 02 60 1F <mode> <flag> ...` | modes 1 or 2 (`1F m f 00`): two lines, line 2 a marquee; 3 knob and 4 fader (above); 5 pressure bar `1F 05 f <v> <b> 00` (framed box filled from the bottom); 6 list position `1F 06 f <ih> <il> <ch> <cl> 00` (index and count as 16-bit `ih*256+il`, a count above 16 is scaled to 16 steps; progress bar, left arrow if index != 0, right arrow if index != count-1); 7 icons `1F 07 f <top> <bottom> <g> 00`. Flag f: 1 = the page stays, 2 = shown for 2 s, then the previous page returns. Icons: 0 none, 1 heart, 2 play (right triangle), 3 record (filled circle), 4 ring with a highlight, 5 check mark, 6 bell-like glyph (top slot only), 7 and above none. Text records: `01` line 1, `02` line 2, each ended by `00`, characters 0x20-0x7E; the unit takes the LAST `1F` byte, then mode, then flag. Modes 8, 9 (`1F 08/09 f <cc> ...`: mirror the value of a control; 8 draws a page only if that control moved less than 1 s ago, 9 only stores) and 10 (one icon and two small lines) and the `g` byte of mode 7 are candidates only | single source; high for modes 1-7, candidate for 8-10. *Corrected:* the old "4 = note" icon is not what the unit draws |
| Bar modes 3-5 only draw after a control moved | the unit draws a knob, fader or pressure bar only when a control on the device moved within the last 500 ms; otherwise the OLED stays on the program name. Send the bar right after the control event it reflects | single source |
| Light of one pad | `02 02 16 <id> <r> <g> <b>`, id `0x34`-`0x3B` pads 1-8, `0x44`-`0x4B` pads 9-16, 0-127 each; stays until power off | **verified** (HW) |
| Light of a Shift function | `02 02 16 <id> <r> <g> <b>`, id `0x57` loop, `0x58` stop, `0x59` play, `0x5A` record, `0x5B` tap | **verified** (HW; order as in MAN 4.4.1); only index 7-11 are accepted |
| All 8 pad lights at once | `04 02 16 <a> r1 g1 b1 ... r8 g8 b8` (7-bit values; pads 1-8 in order). `a` = `00`: immediate on the current screen; `30`: bank A; `40`: bank B (shadow only while bank A shows). Needs `sub` = 2 in the DAW program (1 in the Arturia program, 0 in a User program) | single source; one message per pad (above) stays the form verified on hardware |
| Memory request | `01 00 40 01 <slot>` | reply `F0 00 20 6B 7F 42 02 00 40 01 <p> F7` with `<p>` the active program for slot 1: 0 Arturia, 1 DAW, 2..6 User 1..5, 7 test/MCC mode. A host can thus learn the active program without watching CCs. At power-up the device also posts `02 00 40 63 00` three or four times unrequested (meaning unknown). single source; high for the format, medium for the value 7 |
| "Arturia connect" / "test" / "disconnect" | `04 01 60 ...` | Display records of the Arturia program (`sub` 1). Connect `04 01 60 01 00 02 00` (empty lines) is ignored by the device; test `04 01 60 01 31 32 33 00` shows "123"; normal use `04 01 60 01 <line 1> 00 02 <line 2> 00` shows two centered lines; disconnect `04 01 60 0A 0A 5F 51 00`: the two bytes `5F 51` anywhere in the payload make the device drop the host page, show its own page (program name) and clear the host-connected flag. The forum lists it followed by `02 02 40 6A 10`; `6A 10` in program 0 changes nothing visible. single source. *Corrected:* an earlier reading that `04 01 60` uploads an MCU/HUI mapping script is contradicted by a later reading; the two are not reconciled |

Visible width of the display (single source, from font metrics; medium-high). Small font: 6 px for most glyphs, 4 px for `i l I space ! ' ( ) , - . ; [ ] \` { }`, 5 px for `1 < = > E F L c t`. Large font: 7 px for digits and most letters, 3 px for `i l 1 I ! , . :`, 11 px for `M W m w`.

| Page / line | Font | Visible width | Characters |
|---|---|---|---|
| two-line, line 1 | small, x=8 | 120 px, clipped, no scrolling | 20 digits or capitals; 28+ narrow glyphs; typical 19-21 |
| two-line, line 2 | large, x=20 | 108 px window, marquee (2 px steps) when wider | 15 digits; 15-16 mixed; 9 of `M W`; text cut at 31 characters |
| bar modes, lines 1 and 2 | large, x=50 | 78 px (line 1 marquee, line 2 clipped) | about 11 (digits 11, `M W` 7) |
| list mode, line 1 / line 2 | small x=8 / large centered | about 120 px / 120 px between the arrows | about 20 / 17 |
| icon mode and Arturia text page, line 1 / line 2 | large / small, centered | x=0..103 | about 15 / 17 |

A line holds up to 63 characters. The old wiki's "about 19 / 15" is roughly right for the two-line page.

* Color bytes: the unit doubles red and green but not blue; 0-127 for all three works (HW).
* Identity: `F0 7E 7F 06 01 F7` on cable 0 is answered with `F0 7E 7F 06 02 00 20 6B 02 00 04 04 15 00 02 01 F7` (family `02 00`, model `04 04`). Single source, not captured.
* Never send `F0 5A 57 6E 28 3C 4E 44 F7`: it unlocks internal commands (single source).

## Giving the display back

Send the disconnect `02 02 40 6A 20` (DAW program); the unit returns to its own page. In the Arturia program use the disconnect record above (`04 01 60 0A 0A 5F 51 00`).

## Analog Lab limitations (unverified)

Analog Lab does not let the MiniLab 3 select existing playlists or sound banks; once one is clicked in the UI, the encoder browses inside it. This makes the MiniLab 3 unsuitable for running Analog Lab headless. Display SysEx messages can be observed on USB with Wireshark (port `Minilab3 ALV`).

## Open questions

Modes 8-10 and the `g` byte of mode 7 (candidate semantics only); Shift + click and Shift + turn on a real unit; whether Shift is filtered in the DAW program while the host display is active; the unsolicited `02 00 40 63 00` boot reports and slots 2-4 of the memory request; the PID `0x020B` variant was not checked separately (the SysEx behavior is expected to be equivalent, page layout checked on the other variant only).
