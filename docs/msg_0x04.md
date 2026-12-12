# Message 0x04 — body state and focus command, per frame

**Summary.** The channel the body commands focus and zoom on. A fixed 13-byte header of body state,
sent once per 60 Hz frame, optionally followed by one or more **tagged records**; the `0x1D` record
carries the focus target, the `0x1E` record drives a [power zoom](power_zoom.md).

What each record asks the lens to do, and how the lens reports back, is described in
[How auto focus works](autofocus.md).

**Direction:** B→L only.

**Class:** normal (`0x01`).

**Payload:** 13 bytes with no records; 14, 16, 17, 18, 21, 22, 27 and 30 bytes observed with
records.

`pl` is the payload: `pl[n]` is payload byte `n`, i.e. absolute frame offset `n + 6`. Ranges
`pl[a..b]` are inclusive of both ends: `pl[a]` through `pl[b]`, length `b - a + 1`.

---

## Payload structure

```
pl[0..12]   header, always present
pl[13..]    zero or more records, each: 1 tag byte + a fixed number of operand bytes
```

Records do not extend the message — they **replace** the bare 13-byte form. Over one 10-second
session with a Sony a9 II: 595 frames of 13 bytes, 5 of 14, 5 of 18, against 605 frames of
[message 0x03](msg_0x03.md). `595 + 5 + 5 = 605`, so exactly one 0x04 accompanies each 0x03.

A receiver must accept every length. One that recognises only the 13-byte form discards every focus
command the body issues.

## Header — `pl[0..12]`

| Field | Meaning | Confidence |
| --- | --- | --- |
| `pl[0..5]` | Prefix `00 00 19 pl[3] 00 00`. `pl[0..2]` and `pl[4..5]` are identical on every frame of every body and device observed, at every length | Constant **CERTAIN**; meaning **UNKNOWN** |
| `pl[3]` | **Focus control mode**: `0x83` = focus driven by the body (AF), `0x81` = manual focus by wire, the lens follows its own ring ([autofocus §3.5](autofocus.md#35-manual-focus-by-wire)). An A6000 sends `0x83` for a whole session in AF and `0x81` for a whole session in MF. In AF it also sends `0x81` in the very first 0x04 after init, once. On a SELP1650, `0x83` also hands the control ring to zoom ([power zoom](power_zoom.md#3-the-lens-zooms-itself-rocker-and-ring)) | Values **CERTAIN on the wire** (A6000, a9 II); the ring hand-over **PROBABLE** |
| `pl[6]` | Constant within a session. Observed: `0x3B` (A6000, every session), `0x28`, `0x21`, `0x18` | **UNKNOWN** |
| `pl[7]` | `0x1F` to devices reporting an E-mount lens ID, `0x00` to devices reporting a legacy ID | Discriminates device class **PROBABLE**; quantity **UNKNOWN** |
| `pl[8..9]` | Zero in every frame observed | **UNKNOWN** |
| `pl[10]` | State code. From the A6000: `0x31`, and **`0x71` during an AF search**, from the 0x04 that starts the Scan (`2F` + `1F`) to the end of the search: the 0x04 that carries Stop `1C` is already `0x31` again, and after a final Move it returns to `0x31` in the frame after the lens's `1D 00` reply. Also `0x01` (A6000 to a Viltrox adapter). From an a9 II: `0x09` while idle, `0x00`, `0x01`, `0x08`, `0x40`, `0x41` otherwise | A state code **PROBABLE**; A6000 `0x31`/`0x71` **CERTAIN on the wire**; bit 6 = AF search running **POSSIBLE** |
| `pl[11..12]` | Zero in every frame observed | **UNKNOWN** |

## Records — `pl[13]` onward

| Tag | Total size | Operands |
| --- | --- | --- |
| `0x1C` | 1 B | none |
| `0x1D` | 5 B | focus target, u16 LE; then a second u16 LE, zero in every frame observed |
| `0x1E` | 5 B | **power zoom**: direction u16 LE (`FFFF` tele, `0000` wide), then speed u16 LE (`0000` = stop). [Below](#power-zoom--the-0x1e-record) |
| `0x1F` | 14 B | 13 operand bytes, meaning **UNKNOWN** |
| `0x2F` | 3 B | a row-index pair, the same operand shape [message 0x03](msg_0x03.md) carries at `pl[20..22]` |

The sizes are fixed per tag and account for every observed payload length exactly:

| Payload | Header | Records |
| --- | --- | --- |
| 13 | 13 | — |
| 14 | 13 | `0x1C` |
| 16 | 13 | `0x2F` |
| 17 | 13 | `0x2F` + `0x1C` |
| 18 | 13 | `0x1D`, or `0x1E` |
| 21 | 13 | `0x2F` + `0x1D` |
| 22 | 13 | `0x1E` + `0x2F` + `0x1C` |
| 27 | 13 | `0x1F` |
| 30 | 13 | `0x2F` + `0x1F` |

The 16-, 21-, 22- and 27-byte forms and the 18-byte `0x1E` form are from a Sony A6000 with a
SELP1650.

The records are messages in the ordinary message-ID space. The lens answers a finished `0x1C`,
`0x1D`, `0x1F` or `0x3C` with a message of the same ID placed after
[message 0x06](msg_0x06.md#messages-that-follow-0x06-in-the-same-frame) in its frame. CERTAIN on the
A7 IV firmware. On the wire a SELP1650 answers `1C 01`, `1D 00`, and `1E 00` for every `0x1E`
record; it never sent `1F 00` after 15 Scans ([autofocus §4.2](autofocus.md#42-replies-in-the-0x06-frame)).

## Power zoom — the `0x1E` record

```
1E  tt tt  ss ss
```

- `tttt`, u16 LE: **`FFFF` = zoom toward tele, `0000` = toward wide.** No other value seen.
- `ssss`, u16 LE: **speed**. **`0000` = stop.** The A6000 sent `0x02BC` and `0x05B9`, inside the
  speed bounds the SELP1650 declares in [message 0x07](msg_0x07.md) `pl[19..22]` (`0x02BC`…`0x17AC`).
- Sent **every frame** while the body zooms, then **one** `1E 00 00 00 00` to stop. Without the
  stop record the lens keeps zooming to its end stop.
- The lens answers each record, stop included, with `1E 00` after 0x06 in the next frame.

**CERTAIN on the wire**: Sony A6000 + SELP1650, *Zoom Setting* = *Optical zoom only*, zooming from
the body's menu. Rates, timing, and what the lens reports while zooming:
[power zoom](power_zoom.md).

## The focus target — the `0x1D` record

A u16 little-endian absolute position, on the scale [message 0x06](msg_0x06.md) reports focus in —
not the [aperture value](aperture_value.md) scale that the neighbouring fields of
[message 0x03](msg_0x03.md) use, though the two ranges overlap.

Observed from a Sony a9 II driving a device that advertises a travel of 4144…5632: targets spread
across that travel — 4314, 4381, 4593, 4646, 4844, 4942, 5185, 5439 and the travel limit 5632 among
them — plus one value far outside it:

| Value | Reading | Confidence |
| --- | --- | --- |
| 4144…5632 | An absolute focus position inside the advertised travel | **PROBABLE** |
| **`0x7FFF` = 32767** | No-target sentinel | **PROBABLE** |

The second u16 of the record, immediately after the target, has been zero in every frame observed,
so its role — a second target, a limit, a rate — is **UNKNOWN**.

## Observed frames

Header and trailer included, payload between the bars.

```
Sony A6000 to Sony SELP1650 / SEL55210, every frame of the session
F0 16 00 01 xx 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00                                                    | .. .. 55

Sony A6000 to Sony SELP1650, in MF: pl[3] = 0x81
F0 16 00 01 xx 04 | 00 00 19 81 00 00 3B 1F 00 00 31 00 00                                                    | .. .. 55

Sony A6000 to Sony SELP1650, zoom toward tele at speed 0x02BC
F0 1B 00 01 00 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E FF FF BC 02                                     | 21 04 55

Sony A6000 to Sony SELP1650, zoom stop
F0 1B 00 01 07 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E 00 00 00 00                                     | 6C 01 55

Sony A6000 to Sony SELP1650, zoom, and stop the AF Scan the zoom interrupted
F0 1F 00 01 40 04 | 00 00 19 83 00 00 3B 1F 00 00 31 00 00 1E FF FF BC 02 2F 00 00 1C                         | B0 04 55

Sony A6000 to a Viltrox EF adapter, every frame of the session
F0 16 00 01 xx 04 | 00 00 19 83 00 00 3B 00 00 00 01 00 00                                                    | .. .. 55

Sony a9 II, idle
F0 16 00 01 xx 04 | 00 00 19 83 00 00 28 00 00 00 09 00 00                                                    | .. .. 55

Sony a9 II, 0x1C record
F0 17 00 01 xx 04 | 00 00 19 83 00 00 28 00 00 00 41 00 00 1C                                                 | .. .. 55

Sony a9 II, 0x1D record carrying target 0x12EC = 4844
F0 1B 00 01 82 04 | 00 00 19 83 00 00 28 00 00 00 40 00 00 1D EC 12 00 00                                     | C1 02 55

Sony a9 II, 0x1D record carrying the 0x7FFF sentinel
F0 1B 00 01 A1 04 | 00 00 19 83 00 00 28 00 00 00 41 00 00 1D FF 7F 00 00                                     | 61 03 55

To a Yongnuo YN35mm f/1.8S, 0x2F + 0x1C
F0 1A 00 01 E8 04 | 00 00 19 83 00 00 18 00 00 00 09 00 00 2F 00 00 1C                                        | 0F 02 55

To a Yongnuo YN35mm f/1.8S, 0x2F + 0x1F
F0 27 00 01 CB 04 | 00 00 19 83 00 00 21 00 00 00 48 00 00 2F 09 0A 1F 02 02 83 88 3D 49 ED 47 3F 46 03 00 00 | AE 05 55
F0 27 00 01 DF 04 | 00 00 19 83 00 00 18 00 00 00 48 00 00 2F 07 08 1F 06 02 83 98 7D 45 F5 43 10 52 03 00 00 | E6 05 55
```

## Open questions

- The meaning of the fixed bytes `pl[0..2]` = `00 00 19` and `pl[4..5]` = `00 00`.
- `pl[6]`, `pl[7]`, `pl[10]` — values differ by body and by device class, but the quantities are
  unestablished.
- The 13 operand bytes of the `0x1F` record.
- The second u16 of the `0x1D` record, zero in every frame observed.
- Whether the `0x1E` direction operand also takes absolute zoom targets.
- Whether tag values beyond `0x1C`, `0x1D`, `0x1E`, `0x1F` and `0x2F` exist. Three records in one
  frame have been seen (`1E` + `2F` + `1C`).
