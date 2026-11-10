# KeyLab (first generation, 2014: KeyLab 25, 49, 61, 88)

2x16 character LCD, two clickable encoders. Back to [[Home]]. Not to be confused with [[KeyLab-Essential]], [[KeyLab-mkII]] or [[KeyLab-mk3]].

Sources: **MAN** = [KeyLab manual 2014-07-01](https://downloads.arturia.com/products/keylab/manual/Keylab_Manual_EN_20140701.pdf) (has no CC table). **ABL** = Ableton Live's shipped `KeyLab` and `_Arturia` MIDI Remote Scripts (public mirror: github.com/gluon/AbletonLive10.1_MIDIRemoteScripts). **BWG** = Bitwig's open source mk1 extension (github.com/bitwig/bitwig-extensions, `controllers/arturia/keylab/mk1`). **FOR** = Arturia legacy forum thread "keyLab 61 engineering" (legacy-forum.arturia.com/index.php?topic=90496.0, hardware tests on firmware 1.33). **SXC** = [sysex-controls](https://github.com/soyersoyer/sysex-controls). Facts without a source tag have a single source and were not tested on hardware.

## USB and ports

* Vendor `0x1C75`, class compliant, no driver (MAN); manufacturer string `Arturia`. **single source**
* PIDs: 25 = `0x0205`, 49 = `0x0245`, 61 = `0x0285` (**verified**: device descriptors; ABL's list position agrees). **88 = `0x02CD`**: single source. *Corrected:* the 88 was "unknown" and the pattern guess `0x02C5` is wrong. The 88's serial string "Arturia-KeyLab-88-14011301-V001" (25/49/61: "USB MIDI") is single source; it is identical for all units, so do not use it to tell units apart.
* Product string and ALSA client name `KeyLab 25` / `49` / `61` / `88`, no "Arturia" prefix. **verified** (ABL, SXC)
* **One** USB MIDI cable each way (one IN jack, one OUT jack, bulk EP 0x02 OUT / 0x81 IN, 64 bytes), same on all sizes, so no separate port for a DAW. **verified** (ABL, BWG). The rear DIN in/out are the same port (MAN). The OS port name is its single-port decoration of the product string (ALSA `KeyLab 61 MIDI 1`): inference.

## Controls and modes

2 clickable encoders (Param = "Category", Value = "Preset"), Volume encoder, 10 encoders, 9 faders, 10 switches (Snapshots), Sound, Multi, Bank 1/2, Edit, 6 transport buttons; 16 pads on 49/61/88, none on the 25 (MAN). There is **no DAW mode and no arrow buttons** on this generation, and the unit has no mode flag and no Analog Lab detection at all (single source): the display message is accepted in any state, so Analog Lab needs only the same reads and writes any host uses.

## What the controls send

* Transport: MMC `F0 7F 7F 06 <01 stop, 02 play, 04 ffwd, 05 rew, 06 rec> F7`. **verified** (MAN, BWG: Play, Stop, Rec, Rew, FF = ids 58-5C). *Corrected:* Loop (id 5D) is not MMC loop `0B` as BWG assumes; the factory default is a CC toggle on CC 55 (single source).
* Volume encoder CC 7, expression pedal CC 11, sustain CC 64, aux pedal CC 12, breath CC 2, mod wheel CC 1, pads on channel 10. **verified** (MAN)
* Factory preset 0 has absolute encoders, presets 1-10 relative (MAN). The 88 with firmware 1.1.0.4 restores the last memory after power-up and no longer has memory 0, so the knob mode of a given unit depends on its last memory.
* **Param encoder = CC 112, Value encoder = CC 114, both relative in the factory defaults** (single source). Relative coding is binary offset around 0x40: 0x40 +/- n, n = 1 per detent unless the user setting "Knob Accl" raises it (not sign-magnitude). One message per quadrature detent; the step comes from an acceleration table (per "Knob Accl" value 0-10; default 2: step 3 when turned fast, 2 medium, 1 slow), so 0x41 / 0x3F for step 1; the same holds for the ten encoders in relative mode. Which physical direction is + is not proven (low). Click CCs 113 (Param) and 115 (Value) and Sound / Multi CC 118 / 119 are the factory defaults (**verified**: BWG writes them).
* Encoder CCs, factory defaults of the 49 with firmware 1.33 (the 61 is the same): control ids 1..10 hold CC 74, 71, 76, 77, 18, 19, 16, 17, 93, 91; by physical position 1..10 that is CC 74, 71, 76, 77, 93, 18, 19, 16, 17, 91 (BWG's order). *Corrected:* the "disagreement" between ABL and BWG about which encoder has CC 93 is only that ABL lists by id and BWG by position. The 25's CC block is identical to the 49's; the 88's was not compared.
* Factory defaults, memory 0, MIDI channel 1 unless noted (**verified**; BWG and ABL agree on the faders and the switches): faders 1-9 CC 73, 75, 79, 72, 80, 81, 82, 83, 85 (bank 2: 67, 68, 69, 70, 87, 88, 89, 90, 92); encoders 1-10 bank 2 CC 35, 36, 37, 38, 40, 41, 42, 43, 39, 44; switches 1-10 mode duration, CC 22-31 (press/release value semantics unknown, low); Bank 2 / Bank 1 CC 46 / 47 (Bank 2 on channel 2); Sound / Multi CC 118 / 119; Octave -/+ internal only; pads 1-16 notes 36-51, channel 10. Global defaults: FaderMod 1, KnobMode 1, OctTrans 0, ChroTrns 0, LowerCh 1, UpperCh 0, SplitMod 1, SplitPnt 54, MMCDevID 127; curves Velocity 1, Aftertch 1, PadVeloc 0, KnobAccl 2.
* Control ids (for the SysEx below; FOR table, matching ABL and BWG): Param 0x31, Param click 0x32, Value 0x33, Value click 0x34, Volume 0x30, Sound 0x1E, Multi 0x1F, Bank 1/2 0x1D/0x1C, switches 1-10 0x12-0x1B, play / stop / rec / rew / ffwd / loop 0x58-0x5D, encoders bank 1 0x01-0x0A, faders bank 1 0x0B-0x0E and 0x4B-0x4F, pads 0x70-0x7F.

## SysEx (host to KeyLab)

Header `F0 00 20 6B <dev> 42` with `<dev>` = `7F` (broadcast) or the unit's stored Device ID (**verified**: ABL, BWG, SXC, FOR). Full form `<cmd> <mem> <property> <id> <value..>`; `<mem>` must be 0..10, else the message is ignored. Commands: 01 read, 02 write, 03 read name/text, 04 write text, 05 recall, 06 store. single source.

| Message | Bytes after the header | Status |
|---|---|---|
| Write a control property to working memory | `02 00 <property> <control id> <value>` | **verified** (ABL, BWG, FOR, SXC) |
| Read it back (answered with the `02` form) | `01 00 <property> <control id>` | **verified** (FOR) |
| Display, both lines | `04 00 60 01 <text> 00 02 <text> 00` | **verified** (ABL, BWG, FOR); one line per message works too. A forum guide ending in `00 7F` is a typo |
| Recall / store keyboard preset | `05 <n>` / `06 <n>`, n = 0..10 (the 88 with firmware 1.1.0.4 has no 0) | **verified** (FOR, SXC, ABL); the unit sends no answer |
| Knobs relative / absolute (global) | `02 00 40 02 7F` / `02 00 40 02 01` | **verified** (BWG, FOR); property 0x40 is the global item write (up to two `<id> <value>` pairs per message). Global ids: 1 FaderMod, 2 KnobMode, 3 OctTrans and 4 ChroTrns (signed, 0x40 centered), 5 LowerCh, 6 UpperCh, 7 SplitMod, 8 SplitPnt, 9 MMCDevID, 10 DeviceID, 11-13 present but unnamed; ids 2, 3, 4, 9 are corroborated by value and range, the rest by order only. `02 00 41 <id> <v>` ids 1-8 = Velocity, Aftertch, PadVeloc, KnobAccl, KeyATmin, KeyATMax, PadATmin, PadATMax (manual 3.5 order, medium-high). The setting changes the working memory only |
| Button light | `02 00 10 <control id> <value>` | **verified** (FOR for switches 1 and 2); it is the only LED command |

Properties of a control: 01 mode (0 off, 1 CC, 2 relative CC, 3 RPN, 4 NRPN, 5 CC short/long press / duration, 6 keyboard preset, 7 MMC, 8 CC toggle/gate, 9 note toggle/gate, 0x0A pad note, 0x0B program change), 02 channel, 03 CC/note number, 04 min, 05 max, 06 option. A recall of a never stored memory gives the factory defaults, which the unit rebuilds when its flash page lacks the valid marker.

## Display (2 x 16)

* The unit copies the text up to the 00 terminator (at most 17 characters) into a line pre-filled with spaces, so a short line is padded by the unit; keep to 16 characters, the 17th would spill into the next line. The line byte is `(byte - 1) & 1`: odd = line 1, even = line 2. Plain ROM font codes, ASCII 0x20-0x7E; no custom-glyph command. **No mode gate**: if the memory byte differs from the current memory the unit first recalls that memory, so send 00.
* Host text stays until the unit redraws its own UI (edit/menu or a control change); BWG re-sends after each incoming control message. ABL whitelists letters, digits, space, `%`, `:` and `?`, BWG also sends `<>-()+.`; both are narrower than the unit accepts.
* A display message sent while playing can turn the next note-on into velocity 127 (FOR, 2019): send text only when it changes.

## Lights

The unit accepts exactly 0x12-0x1B (switches 1-10, including 9 and 10), 0x1E Sound, 0x1F Multi, 0x58-0x5D (Play, Stop, Rec, Rew, FF, Loop) and 0x70-0x7F (16 pads); Bank 1/2 (1C, 1D), Edit and Octave have no LED id. They use **bit 0 of the value**: `01` and `7F` are on, `00` and an even value such as `10` are off. The pads take any non-zero value as on (single color, no RGB). *Corrected:* the open question "01 vs 7F" is answered, and "no evidence of pad LEDs" is wrong. *Contradicted:* a forum note says switches 9 and 10 and the transport do not react (FOR); the unit accepts those ids, possibly the panel logic overwrites the LED state in some modes (open, needs hardware). BWG's form `02 00 00 <0x62-0x6B> <v>` is not an LED command. The pads can also be lit by Note On on channel 10 (release notes 1.33), independent of SysEx.

## Identity

Request `F0 7E 7F 06 01 F7` (25/49/61 compare the device byte with 7F; the 88 replies with device byte 00). Reply `F0 7E <dev> 06 02 00 20 6B 02 00 <member 2> <version 4> F7` with `<dev>` the stored Device ID (88: 00), family `02 00` and member **25 = `05 00`, 49 = `05 02`, 61 = `05 04`, 88 = `05 48`** (25/49/61 single source; the 88 **verified**: single source plus a forum reply as a second source for `05 48`). Version bytes: 25 firmware 1.19 `00 01 01 09`, 49 and 61 firmware 1.33 `00 01 03 03`, 88 firmware 1.0.17 `11 00 00 01`, 88 firmware 1.1.0.4 `04 00 01 01` (single source). *Corrected:* the forum reply `F0 7E 00 06 02 00 20 6B 02 00 05 48 06 00 02 01 F7` was filed as a "KeyLab 61"; member `05 48` is the 88's, so it is a KeyLab 88 with older firmware. Tell the sizes apart by USB PID or product string anyway.

## Host takeover and giving the display back

There is no takeover message: the "host mode" is writing each control into working memory (ABL waits 1 s, then sends the messages 1 ms apart in groups of 40), which the factory defaults make unnecessary for the main encoders. There is no release message either: host text stays until the unit redraws its own UI; to hand back, stop writing and let a control change redraw, or recall the current memory with `05 <n>`.

## Open questions

Press and release values of the ten switches (low); the direction of + for the relative encoders (low); the unnamed global ids 11-13 and the id 0x0D conflict (FOR: split point; the order-based naming puts SplitPnt at id 8; BWG: "knob fix"); why LEDs 9, 10 and the transport reportedly do not react (hardware); which memory carries the Analog Lab layout (nothing marks one); the 25 and 88 defaults were not diffed against the 49 beyond the 25's CC block.
