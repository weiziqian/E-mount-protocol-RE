# Message 0x1B — the aperture command

**Summary.** The body commands an aperture; the lens replies with an aperture. Both directions carry
an [aperture value](aperture_value.md) at `pl[0..1]`, repeated at `pl[2..3]`.

**Direction:** both.

**Class:** init (`0x02`).

**Frame length:** 19 bytes — 10 payload bytes, `pl[0..9]`.

`pl` is the payload: `pl[n]` is payload byte `n`, i.e. absolute frame offset `n + 6`. Ranges
`pl[a..b]` are inclusive of both ends: `pl[a]` through `pl[b]`, length `b - a + 1`.

---

## Request payload — body → lens

| `pl` | Size | Name | Description | Confidence |
| --- | --- | --- | --- | --- |
| `0..1` | 2 | Aperture | The commanded aperture, u16 LE, on the [aperture value](aperture_value.md) scale | **CERTAIN** |
| `2..9` | 8 | — | Purpose unknown; values not recorded | **UNKNOWN** |

## Response payload — lens → body

| `pl` | Size | Name | Description | Confidence |
| --- | --- | --- | --- | --- |
| `0..1` | 2 | Current aperture | The lens's current aperture, u16 LE, on the [aperture value](aperture_value.md) scale. Same field as [message 0x05](msg_0x05.md) `pl[0..1]` | **CERTAIN** |
| `2..3` | 2 | Aperture, repeated | Same field as 0x05 `pl[2..3]` | **CERTAIN** |
| `4` | 1 | Aperture settle countdown | Same field as 0x05 `pl[4]`. Observed values: `0x00`, `0x01` | **CERTAIN on the A7 IV firmware** |
| `5..6` | 2 | — | Same field as 0x05 `pl[5..6]`: one u16 LE, 12-bit. Observed value: `0x00 0x00` | Reading **CERTAIN on the A7 IV firmware**; quantity **UNKNOWN** |
| `7..8` | 2 | — | **Not read by the A7 IV.** Observed value: `0x0A 0x0A` | **CERTAIN on the A7 IV firmware** |
| `9` | 1 | State | Same field as 0x05 `pl[8]`; the body keeps `pl[9] & 7` and uses only **bit 0 = aperture at rest**. Observed values: `0x01`, `0x07` | **CERTAIN on the A7 IV firmware** |

### How the body reads the response — CERTAIN on the A7 IV firmware

The 0x1B reply callback writes these fields into the same lens-status record that
[message 0x05](msg_0x05.md) field `00`/`01` fills, then rebuilds the body's lens status from it. So
the reply's `pl[0..1]` **becomes the body's current aperture at once**, and the next 0x05 frame
overwrites it. A lens whose 0x1B reply and 0x05 disagree makes the body's current aperture jump
between the two values.

Bit 0 of `pl[9]` feeds the same "aperture at rest" state as 0x05 `pl[8]` bit 0; the body's
aperture-compensation step in [message 0x03](msg_0x03.md) waits on it.

## Frame examples

Response to a request carrying f/2.0 (`pl[0..1]` = `0x00 0x12` = 4608), TECHART LM-EA9:

```
F0 13 00 02 00 1B  00 12 00 12 00 00 00 0A 0A 01  69 00 55
```

Response to a request carrying f/8 (`pl[0..1]` = `0x00 0x16` = 5632), same device:

```
F0 13 00 02 00 1B  00 16 00 16 00 00 00 0A 0A 01  71 00 55
```

Request, Sony a9 II to a TECHART LM-EA9: `pl[0..1]` = `0x00 0x12` = 4608 = f/2.0, on two separate
occasions. The remaining payload bytes were not recorded.

## When it is sent

At the shutter press. On a Sony a9 II the frame appears only after the shutter is released, inside a
burst of init-class requests — `0x0A 0x0B 0x1B 0x28 0x19 0x19 0x28 0x0B 0x0A` — and not in the idle
loop. It appears in no idle or init-only observation.

The value the a9 II sent, f/2.0, is the maximum aperture that device declares in
[message 0x05](msg_0x05.md) `pl[44]`.

**It is the release sequence's Iris step.** The body's lens sequencer (`BLSequencer`) sends the
exposure aperture in its Iris step, in this message, `pl[0..1]` = `pl[2..3]` = the aperture. The
value comes from the release job; nothing outside a capture calls this path. A lens that supports
the asynchronous iris message gets [message 0x51](msg_0x51.md) here instead, and never 0x1B.
CERTAIN on the a7C II firmware. What makes a lens qualify for 0x51 is UNKNOWN beyond "a lens
capability check", but 0x51 is never sent to a third-party lens ID, so third-party lenses always get
0x1B.

Between captures, the body's aperture travels in [message 0x03](msg_0x03.md#where-the-body-takes-the-aperture-pair-from).

## Capture requests and extended AV range

A native-MF lens emulator received this message with the selected aperture during captures at f/4, f/8, f/11, f/16, f/32 and f/64 in M mode. A separate intentionally extended AV declaration (`0x0F00–0x1E00`) yielded displayed f/1–90, but values `0x0FAB` and `0x1E00` were observed in both 0x03 and 0x1B, with captures at each. The declared lower endpoint `0x0F00` was not reached. These were emulated aperture values, not measured iris positions. Some later exposures had no logged 0x1B event; bounded diagnostics cannot establish its absence on the wire.

**POSSIBLE** (one body, Sony A6000). Source: [Ukiyo Stage 6 experiments](https://github.com/VitoGrab/Ukiyo-E-mount/blob/cb250ea781464a21238518ce9b597051d73fe2b6/docs/STAGE6_MANUAL_ZOOM.md).

## Open questions

- **`pl[5..6]` of the response.** Read as a 12-bit value; what it measures is UNKNOWN, as in 0x05.
- **The full payload of a request.** Only `pl[0..1]` has been recovered.
- **Whether a native E-mount lens ever receives this message.** It has been observed only at devices
  that populate the aperture descriptor at [message 0x05](msg_0x05.md) `pl[44..59]`. A native that
  supports [message 0x51](msg_0x51.md) is commanded through 0x51 instead; whether any native lacks
  that support is UNKNOWN.
- **Whether the class byte is significant.** Only init-class frames have been observed.
