# Power zoom

**Summary.** A power-zoom lens reports its zoom position every frame, and zooms in two ways:

- **By itself**, from its own zoom rocker or control ring. The body sends nothing; the lens reports
  the control in [message 0x05](msg_0x05.md) `pl[61]` and `pl[65]`.
- **On the body's command**, through the [message 0x04](msg_0x04.md) record **`0x1E`**:
  `1E tt tt ss ss`, a direction and a speed, sent every frame while zooming, ended by a record with
  speed 0.

Earlier pages called `0x1E` a focus record ([message 0x07](msg_0x07.md)). On the wire it drives zoom.

## Sources

- **On the wire, Sony A6000 + SELP1650** (firmware version not recorded). Eight sessions of 4–15 s,
  about 100 s in all, captured with a Saleae Logic at 24 MS/s through an extension tube. Every frame
  decoded with a good checksum. The sessions: power-up with SteadyShot On, SteadyShot Off, SteadyShot
  toggled in the menu, zoom rocker in AF and in MF, control ring in AF, and body-driven zoom (MENU →
  Zoom with *Zoom Setting* = *Optical zoom only*), continuous and in short nudges.
- **A non-Sony body driving the SELP1650**: an RP2040 acting as the body, with per-frame traces of
  the lens's zoom position while it sent `0x1E`. Marked **(own body)** below. It sent 0x04
  `pl[3] = 0x81` throughout, not the A6000's `0x83`.

`pl` is the payload: `pl[n]` is payload byte `n`, i.e. absolute frame offset `n + 6`. Ranges
`pl[a..b]` are inclusive of both ends. "zpos" below is the raw zoom position, 0x06 `pl[4..5]`.

---

## 1. Declaring power zoom

| Where | SELP1650 | Meaning | Confidence |
| --- | --- | --- | --- |
| [0x01](msg_0x01.md) reply, bit 29 (byte 3 bit 5) | set: byte 3 = `7d` | The lens accepts record `0x1E`. The SEL55210, a zoom without power zoom, sends `5d` in byte 3: this bit is the only difference there | Bit set **CERTAIN**; the reading **PROBABLE** (two lenses) |
| [0x07](msg_0x07.md) `pl[19..20]` | `0x17AC` = 6060 | Upper bound of the `0x1E` speed operand | **CERTAIN on the wire** that the A6000's speeds lie inside the bounds; **PROBABLE** that the bounds are the speed range |
| [0x07](msg_0x07.md) `pl[21..22]` | `0x02BC` = 700 | Lower bound; the A6000's slower speed is exactly this value | as above |
| [0x08](msg_0x08.md) `pl[18..19]` | `00 50` (50 mm, BCD) | Longest focal length; non-zero on a zoom | **CERTAIN** |

## 2. Where the zoom is: 0x06 and 0x05

| Field | Content | Confidence |
| --- | --- | --- |
| 0x06 `pl[4..5]` | **Raw zoom position**, u16 LE, rising toward tele. SELP1650: 4089 at the wide stop, 7428–7429 at the tele stop | **CERTAIN on the wire** (SELP1650) |
| 0x06 `pl[11..12]` | **Normalised zoom position**, u16 LE: `0` at the wide end, `16384` (`0x4000`) at the tele end, linear in `pl[4..5]` between them and clamped outside. On the SELP1650, `pl[11..12] = (pl[4..5] − 4094) × 16384 / 3327` to within a count at every rest point measured | **CERTAIN on the wire** (SELP1650); the 0–`0x4000` scale **PROBABLE** in general (the SEL55210's 464 @55 mm and 15521 @210 mm in [message 0x06](msg_0x06.md) fit it) |
| 0x05 `pl[24..25]` | Focal length, mm × 10, in steps of 0.1 mm. SELP1650: 165 at the wide stop, 485 at the tele stop | **CERTAIN** |
| 0x05 `pl[26..27]` | Focal length, mm × 10, in **whole millimetres**: every value 160, 170 … 500 appears across the zoom range, and the ends are the marked 16 and 50 mm | **CERTAIN on the wire** (SELP1650) |

Both focal lengths rise monotonically with zpos: no reversal in 637 distinct (zpos, focal) pairs. In
the middle of the range they agree to within 1 mm (321/320, 348/350, 457/460, 478/480). At the ends
`pl[26..27]` reaches the marked values and `pl[24..25]` stops short. So `pl[26..27]` reads as the
**nominal (marked) focal length** and `pl[24..25]` as a finer one that does not reach the marked
ends, as the SEL55210 (2032/2100 at 210 mm) and SEL2870 (680/700) values in
[message 0x05](msg_0x05.md#focal-length) also suggest. **PROBABLE.**

Rest points from the SELP1650 (excerpt):

| zpos `0x06 pl[4..5]` | `0x06 pl[11..12]` | `0x05 pl[24..25]` | `0x05 pl[26..27]` |
| --- | --- | --- | --- |
| 4089 | 0 | 165 | 160 |
| 4119 | 113 | 165 | 160 |
| 5956 | 9165 | 321 | 320 |
| 6207 | 10401 | 348 | 350 |
| 6988 | 14250 | 457 | 460 |
| 7197 | 15280 | 483 | 490 |
| 7274 | 15659 | 485 | 500 |
| 7421 | 16384 | 485 | 500 |
| 7429 | 16384 | 485 | 500 |

**While the zoom moves, focus moves too.** The SELP1650 keeps focus as it zooms, so 0x06
`pl[20..21]` changes and 0x06 `pl[1]` shows the direction (`02`/`04`) in most moving frames, with no
focus instruction from the body. 0x06 `pl[0]` bit 7 (at rest) **stays set** throughout. 0x05
`pl[22]` bit 6 (in motion) is set in nearly every frame in which zpos changes. Whether zoom motion
alone sets it, or only the focus motion that goes with it, is UNKNOWN. **CERTAIN on the wire**
(SELP1650).

## 3. The lens zooms itself: rocker and ring

**The body sends nothing.** With the zoom rocker or the control ring, the A6000 sends no `0x1E` and
no other record, in AF and in MF; its 0x03 and 0x04 are the same as when the lens is idle. The lens
zooms and reports. **CERTAIN on the wire.**

| Field | Content | Confidence |
| --- | --- | --- |
| 0x05 `pl[65]` | **Zoom rocker**: `00` idle, `0C` (+12) pressed toward tele, `F4` (−12) toward wide. Only ±12 seen | **CERTAIN on the wire** (SELP1650) |
| 0x05 `pl[61]` | **Zoom ring speed**, signed: positive toward tele (up to +59 seen), negative toward wide (down to −75), `00` at rest. The zoom rate follows it (table below) | **CERTAIN on the wire** (SELP1650) |

- **Rocker timing.** zpos starts to change **2 frames** after `pl[65]` becomes non-zero, and stops
  in the frame `pl[65]` returns to `00`. The zoom also stops at the end stops while the rocker is
  still held.
- **Ring assignment follows 0x04 `pl[3]`.** In AF (`pl[3] = 0x83`) the SELP1650's control ring
  zooms and is reported in `pl[61]`. In MF (`pl[3] = 0x81`) the same ring focuses
  ([manual focus by wire](autofocus.md#35-manual-focus-by-wire)). Between the AF and MF rocker
  sessions the A6000's standing frames differ only in 0x04 `pl[3]`, so that byte is the likely
  switch. **PROBABLE**: one lens and one body.
- **The body's flag.** The A7 IV sets a flag when `pl[61]` or `pl[65]` is non-zero and 0x08
  `pl[18..19]` (longest focal length) is non-zero ([message 0x05](msg_0x05.md)). That is: a zoom
  lens is zooming under its own control. **PROBABLE.**

Zoom rate against `pl[61]`, SELP1650 control ring in AF (mean zpos change in the same frame):

| `pl[61]` | −80…−71 | −70…−61 | −60…−51 | −50…−21 | −20…−11 | −10…9 | 10…19 | 20…29 | 30…49 | 50…59 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| zpos / frame | −70 | −61 | −21 | −11 to −12 | −6 | 0 | 8 | 17 | 22 | 33 |

Same-frame pairs, so the lag between ring and zoom blurs the middle of the range; the trend is clear.

## 4. The body drives the zoom: record `0x1E`

### 4.1 The record

```
1E  tt tt  ss ss        5 bytes, in a message 0x04 after the 13-byte header
```

| Bytes | Content | Confidence |
| --- | --- | --- |
| `rec[1..2]` | u16 LE. **`FFFF` = toward tele, `0000` = toward wide.** No other value seen | **CERTAIN on the wire**; whether other values are absolute zoom targets **UNKNOWN** |
| `rec[3..4]` | u16 LE **speed**. **`0000` = stop.** Seen from the A6000: `0x02BC` (700) and `0x05B9` (1465). Both lie within the lens's [0x07](msg_0x07.md) bounds, and 700 is the lower bound itself | **CERTAIN on the wire** |

The A7 IV computes this operand from the 0x07 bounds ([message 0x07](msg_0x07.md)), which fits a
speed scaled between the lens's slowest and fastest zoom.

### 4.2 How the A6000 sends it

- **Every frame while zooming**, the same record repeated. 0x04 is then 18 bytes.
- **One stop record**, `1E 00 00 00 00`, when the user lets go. There is no other stop.
- **Without a stop record the lens keeps zooming.** In one session the body stopped sending `0x1E`
  without a stop record, and the lens carried on at the same rate to its end stop: toward tele from
  7254 to 7427, and toward wide from 4355 to 4089.
- **0x04 `pl[3]` stayed `0x83`** throughout (the camera was in AF).
- **If the zoom interrupts an AF Scan**, the body also stops the Scan: one 0x04 carries
  `1E …` + `2F 00 00` + `1C` (22 bytes), and the lens answers `1C 01` as well as `1E 00`
  ([autofocus](autofocus.md#32-stop--record-0x1c)). This happened 6 times in the nudge session, each
  a few frames into the zoom.

### 4.3 How the lens answers

- **`1E 00` after 0x06 in the next frame**, once per `0x1E` record, the stop record included. 0x06
  is then 41 bytes, or 43 with `1C 01 1E 00`. **CERTAIN on the wire** (215 records and 215 replies
  in one session).
- 0x06 `pl[25]` stays `00`.
- **Rate.** At a constant speed operand the zoom rate rises with zpos:

| Speed operand | zpos / frame (A6000) | zpos / frame (own body) |
| --- | --- | --- |
| `0x02BC` = 700 | 14 near zpos 4300, 17 near 5000, 20–22 from about 5600 up | about 23 near zpos 6300–6500 |
| `0x05B9` = 1465 | 36 near zpos 5000, 41–47 near 5300–5600 | — |
| `0x17AC` = 6060 | — | 127–196, rising with zpos; full speed after about 4 frames |

- **Stopping.** After the stop record the lens halts within **2–3 frames** at 700–1465: zpos moves
  13 then 4 counts at 700, 45, 25 and 1 at 1465. **(Own body)** at 6060 it coasts about 5 frames
  (203, 180, 109, 43, 8 counts).
- **A lower speed takes effect late.** **(Own body)** Lowering the speed operand while zooming at
  6060 left the lens at full speed for 3 or more frames, then took about 3 more to slow. A stop
  record takes effect in the next frame. **PROBABLE** (one lens).

### 4.4 With 0x04 `pl[3] = 0x81`

**(Own body)** The SELP1650 obeys `0x1E` the same way while the body sends `0x81` (manual focus by
wire) and never `0x83`: speeds 700 to 6060, both directions, and the stop record. So the record does
not depend on the AF/MF state. **CERTAIN** for the SELP1650.

## 5. Frame examples

From the A6000 + SELP1650 sessions. Checksums are recomputed from the decoded payload, which had
passed its own checksum.

```
0x04, zoom toward tele at speed 0x02BC
F0 1B 00 01 00 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E FF FF BC 02             | 21 04 55

0x04, zoom toward wide at speed 0x05B9 (0x04 pl[10] = 0x71: an AF step is running)
F0 1B 00 01 06 04 | 00 00 19 83 00 00 3B 1F 00 00 71 00 00 1E 00 00 B9 05             | 69 02 55

0x04, stop
F0 1B 00 01 07 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E 00 00 00 00             | 6C 01 55

0x04, zoom on, and stop the AF Scan in progress
F0 1F 00 01 40 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E FF FF BC 02 2F 00 00 1C | B0 04 55

0x06 with the reply 1E 00
F0 32 00 01 02 06 | 82 00 CF 41 9F 10 10 CE 3E 90 43 0F 03 22 00 19 36 36 D9 00 CF 41 00 00 27 00 F5 01 00 00 00 00 00 00 00 00 00 00 00 1E 00 | 48 08 55

0x06 with the replies 1C 01 and 1E 00
F0 34 00 01 41 06 | 82 04 9E 41 36 11 10 B5 3E 85 43 F7 05 21 00 19 37 37 EB 00 0B 41 00 00 27 00 FA 01 00 00 00 00 F0 EF EF F0 EF F0 F6 1C 01 1E 00 | BE 0E 55
```

## Open questions

- Whether `rec[1..2]` takes values other than `FFFF` and `0000`, as an absolute zoom target.
- The unit of the speed operand, and why the zoom rate at one operand rises toward tele.
- Whether other power-zoom lenses tie their ring to 0x04 `pl[3]` the same way.
- Whether 0x05 `pl[22]` bit 6 is set by zoom motion itself.
- **(Own body)** The SELP1650's rocker did nothing while the body sent 0x04 `pl[6] = 0x28`,
  `pl[10] = 0x08`/`0x40`/`0x41`/`0x09` and a 6-frame cycle in 0x03 `pl[10..12]` (`06 n 00`). With the
  A6000's values (`0x3B`, `0x31`/`0x71`, `02 n n`) it zoomed. Which of these fields matters is
  UNKNOWN.
