# Mould King MKH6.0 – Bluetooth Protocol

> Source: own analysis; derived from the [MKH4.0](MKH4.0.md) protocol and BrickController2 behaviour, **tested on a real MKH6.0 on 2026-12-19** (firmware V1.1.1, advertised name `YX-0227X6`, motors on ports A and B, C–F empty), **retested on 2026-12-20** (Android, same hub, motors on ports E and F, A–D empty).
> Last updated: 2027-01-02

> **Not to be confused with the [MK6.0](MK6.0.md) module.** The MKH6.0 is a hub with a **GATT connection**, an ASCII text protocol, service `0xAE3A` and the device name prefix `YX-02` / `YX-06`. The MK6.0 is controlled via **BLE advertising** (XN297L-style telegrams, 6 channels × 3 devices). The names "H6.0" and "MK6.0" refer to different products.

<img src="img/mkh6_render.png" alt="Mould King MKH6.0 hub (own 3D render, top view)" height="140"> <img src="img/mkh6_render_iso.png" alt="Mould King MKH6.0 hub (own 3D render, 3/4 view)" height="140">

*Images: own 3D renders (`img/mkh6_render.png` top view, `img/mkh6_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mkh6" target="_blank" rel="noopener">3D view</a>

Own photos of the housing and the board: see [section 9](#9-hardware).

## Overview

| Property | Value |
|---|---|
| Device | Mould King MKH6.0 hub (hardware digit `6`, shown as `H6.0`) |
| Transport | **BLE GATT connection**, same service and characteristics as the MKH4.0 |
| Direction | bidirectional: commands on `0xAE3B`, responses / notifications on `0xAE3C` |
| Scan identification | advertised device name prefix `YX-02` (H6.0, verified) / `YX-06` (second variant, unverified); service `0xAF30` also matched in a Windows scan |
| Ports | 6 (A–F) |
| Port modes | normal motor (speed, command `4`) or servo (absolute position, command `3`) |
| Message format | ASCII text `T` + length + command + payload + `W`, as on the MKH4.0 |
| Max. write size | 20 bytes (default ATT MTU 23, 20-byte chunks verified); a larger MTU may allow one write (unverified for the H6.0) |
| Battery / charging | **not reported**: no command returns the battery level, the voltage or the charging state, and no notification carries them. Checked on 2026-12-23 with a hub connected to a USB charger (V1.1.1): the advertisement contains only flags, service `0xAF30` and the name, there is no Battery Service (`0x180F`), and the answers to `C`, `E`, `6`, `B` and `A` contain no such value |

> **Confidence:** the protocol is derived from the MKH4.0. The following was **verified on a real MKH6.0** (2026-12-19, V1.1.1): name prefix `YX-02`, connect sequence and handshake, `E` answer (hardware digit `6`), `C` 6-bit mask and its polarity, `4` speed (35 characters, ports A and B, direction bit 15), `3` position (77 characters, port A) and its answer, `A` motor digits `1`–`6` and multi-bit masks, the `B` answer (108 characters). Verified on 2026-12-20: `4` speed on ports E and F, the speed answer `74`, `3` position on port E, the `A` mask `30` (E + F), the read-back of port-F positions and the position rules of port F (section 3.2.1). Items marked (unverified) or (assumption) still need hardware confirmation, in particular `9` limits for E/F, ports B–D in position mode, a larger MTU and the `YX-06` variant. The real telegrams are listed in section 8.

---

## 1. Identification and GATT

The GATT layout (services `0xAE3A` / `0xAE30`, characteristics `0xAE3B` write, `0xAE3C` notify), the notification handling, the MTU remarks and the ACK byte `0x01` are identical to [MKH4.0 section 1](MKH4.0.md#1-gatt-layout) and [section 2](MKH4.0.md#2-sequence).

The hub is recognised by the advertised **name prefix** (suffix and RSSI are irrelevant):

| Name prefix | Hub |
|---|---|
| `YX-02` (verified on hardware, 2026-12-19: `YX-0227X6`) | MKH6.0 |
| `YX-06` (unverified on hardware) | MKH6.0, second variant (same protocol) |
| `YX-01` (verified on hardware, 2026-12-31), `YX-05` (unverified on hardware) | [MKH4.0](MKH4.0.md#11-identification) |

After connecting, the hardware digit `6` in the answer to `E` confirms the model (verified: `T067E610011W`).

The tested hub was also matched by the "service `0xAF30` + non-empty name" fallback rule in a Windows scan, so `0xAF30` is advertised as on the MKH4.0. Recognising it by the name prefix first (as described for the [MKH4.0](MKH4.0.md#11-identification)) is required to tell it apart from an MKH4.0.

---

## 2. Differences to the MKH4.0

| Item | MKH4.0 | MKH6.0 |
|---|---|---|
| Name prefix | `YX-01` / `YX-05` | `YX-02` (verified) / `YX-06` |
| Ports | 4 (A–D) | 6 (A–F) |
| Motor masks | `01 02 04 08` | `01 02 04 08 10 20` |
| `4` speed payload | 20 chars, `LL=14`, total 25 | 30 chars, `LL=1E`, total 35 |
| `3` position payload | 48 chars, `LL=30`, total 53 | 72 chars, `LL=48`, total 77 |
| `C` mask | 4 bits | 6 bits (verified, bit set = no motor) |
| `A` answer motor digit | `1`–`4` | `1`–`6` (verified) |
| `B` answer | 72 chars (8 items) | 108 chars (12 items), `LL=6C` (verified) |
| Hardware digit in `E` | `4` | `6` (verified) |
| Handshake answer | `T01711W` | `T01712W` (observed) |
| `6` answer | `T1576` + 21-character blob | `T0076W`, empty payload (observed) |
| Minimum edition (unverified) | `YX-01` 6, `YX-05` 12 | `YX-02` 7, `YX-06` 14 |
| Heartbeat interval | about 1–5 s | about 5 s (polling `C` every 1 s works) |

Disconnect, ACK, timing and all other commands are the same as on the MKH4.0. Whether the handshake answer digit (`2` instead of `1`) and the empty `6` answer depend on the hub type or on the firmware is unknown.

---

## 3. Message layouts

### 3.1 `4` – set speed

```
T 1E 4 [F SSSS]A [F SSSS]B [F SSSS]C [F SSSS]D [F SSSS]E [F SSSS]F W
```

Payload: 6 × 5 characters = 30 (`0x1E`), always all six ports. Flag digit and speed as in [MKH4.0 section 4.8](MKH4.0.md#48-4--set-speed-normal-motor): sign-magnitude speed, **reverse sets bit 15**, forward and zero clear it. Verified on ports A, B (2026-12-19), E and F (2026-12-20) with flag digit `0`; the 35-character message was written as 20 + 15 bytes.

| Message | Meaning |
|---|---|
| `T1E4000000000000000000000000000000W` | all ports stop (verified) |
| `T1E404CCC0000000000000000000000000W` | A forward, `0x4CCC` = 0.6 (verified) |
| `T1E40CCCC0000000000000000000000000W` | A reverse, `0x8000` + `0x4CCC` (verified) |
| `T1E40000004CCC00000000000000000000W` | B forward 0.6 (verified) |
| `T1E40000000000000000000004CCC00000W` | E forward 0.6 (verified 2026-12-20) |
| `T1E4000000000000000000000000004CCCW` | F forward 0.6 (verified 2026-12-20) |
| `T1E407FFF0000000000000000000000000W` | A full forward (constructed) |

A speed message gets no immediate answer. `T0274XXW` (`74` + motor bitmask `XX` of one port: `01`, `02`, `04`, `08`, `10`, `20`) reports that the hub has stopped the speed output of a port because its motor is blocked (stall protection on) or no motor is connected ([MKH4.0 section 4.16](MKH4.0.md#416-unsolicited-notifications)). This matches the observations: `T027401W` was seen on 2026-12-20 after a speed message for port A, which had no motor attached, and no `74` answer appeared for many speed messages on ports E and F with motors attached. In the capture window of the 2026-12-19 test (motors on A and B) it was not seen.

**A `4` message cancels a running position move** (verified 2026-12-20 on ports E and F): a move of port E towards −60° stopped at about −47.7° when an all-zero speed message `T1E4000000000000000000000000000000W` arrived 135 ms after the `3` message. This applies to every `4` message, including the all-zero "stop" message, so a controller must not send `4` (e.g. as a periodic stop or keep-alive) while a position move is running. On port F a `4` message also resets the position reference (section 3.2.1).

### 3.2 `3` – move to position

```
T 48 3 [SSSS PPPPPPPP]A … [SSSS PPPPPPPP]F W
```

Payload: 6 × 12 characters = 72 (`0x48`). Total message length 77 characters → 4 writes with the default MTU (20 + 20 + 20 + 17), or one write with a larger MTU (unverified for the H6.0). Fields as in [MKH4.0 section 4.9](MKH4.0.md#49-3--move-to-position-servo): bit 15 of `SSSS` **set** = target ≥ 0 (opposite sense to command `4`). An idle port is `8000` + `00000000`. Verified on port A (servo, ±90°, 1650 units/degree, i.e. 90° = 148500 = `0x00024414`, speed `0x4FFF`). Port E was verified on 2026-12-20 (servo, ±90°) in position messages that also gave port F a target (servo, ±45°); see the read-back values below.

| Message | Meaning |
|---|---|
| `T483CFFF00000000800000000000800000000000800000000000800000000000800000000000W` | A → 0 (centre), B–F idle (verified) |
| `T483CFFF00024414800000000000800000000000800000000000800000000000800000000000W` | A → +148500 (+90°) (verified) |
| `T4834FFF00024414800000000000800000000000800000000000800000000000800000000000W` | A → −148500 (−90°) (verified) |
| `T483800000000000800000000000800000000000800000000000800000000000800000000000W` | all six ports idle (constructed) |

A position message gets no immediate answer; the hub reports the end of the move with `73` (format as on the [MKH4.0](MKH4.0.md#416-unsolicited-notifications)): `T027300W` (`73` + `00`) = position move finished, without port information; `T0273XXW` (`73` + motor bitmask `XX` of one port, e.g. `10` = E) = the move of that port was ended by the hub (blocked motor with stall protection on, or no motor). On 2026-12-20 (motors on E and F) the answer was `T027300W` after the `3` messages (50–460 ms in the first test, up to about 1.3 s for a dropped port-F target with a slow speed field), for port E and port F, and for executed as well as dropped targets (section 3.2.1). The port-mask form was seen twice: `T027301W` (port A) on 2026-12-19 after a move of port A, and `T027310W` (port E) once on 2026-12-20; neither could be reproduced. A dropped port-F target that is replaced by the next `3` message inside its processing window gets no `73` of its own (rule 4). `T027300W` therefore means "message processed", not "target reached", and when several ports have a target it does not show which port is done.

Reading the position afterwards gave +147531 (≈ +89.4°) after +90°, −147802 (≈ −89.6°) after −90° and −759 (≈ −0.5°) after the return to the centre. For port E (2026-12-20) it gave +147396 (≈ +89.3°), −147843 (≈ −89.6°) and −817 (≈ −0.5°). Port F was read back with `T02A30W` / `T02A20W` (motor digit `6`, verified 2026-12-20).

#### 3.2.1 Position rules of port F

Observed on 2026-12-20 (firmware V1.1.1, servo motors on E and F, speed `0x4FFF`, 1650 units/degree, position read back with `A` after every step; about 60 port-F decisions, all consistent with the rules below). Port E executes every target in both directions with the same sequences, and port F follows speed messages (`4`) in both directions, so the rules are a behaviour of the hub on port F and not a wiring or motor problem. Ports B, C and D were not tested in position mode (port A executed targets in both directions on 2026-12-19).

| # | Rule (port F) | Example (targets in degrees, sent one by one about 3 s apart) |
|---|---|---|
| 1 | A target is executed only if it is **higher than the last port-F target** by more than about 1.35° (2145 units = 1.3° ignored, 2310 units = 1.4° executed), or if it is above the current port-F position. A lower or equal target is dropped silently: the hub still answers `T027300W`, and the dropped value still becomes the new reference. | −45 dropped, −30 executed (moves 0 → −30), −20 executed, −20 nothing, +20 executed, +10 dropped, +15 executed (moves +20 → +15), 0 dropped, −5 dropped, 0 executed |
| 2 | An idle port-F field (`8000` + `00000000`) is compared as +0 but does **not** change the stored reference. | F at 0° (last target 0): F → −20 dropped; the next message has only an E target (+10) and F idle: F moves to −20 together with E; then F → −10 is executed |
| 3 | Any `4` message cancels a running move (section 3.1) and makes the **current port-F position** the new reference. | after a `4` message at +39.6°, F → +30 was dropped; after a `4` message at +14.9°, F → +25 was executed |
| 4 | A dropped port-F target needs a **processing window** before it becomes the reference. The window grows with the distance between port F and the dropped target and with a lower speed field of that target. If the next `3` message arrives inside the window, it replaces the dropped target: the dropped target never becomes the reference, gets no own `73` answer, and a lower real target in the second message is then dropped by rule 1. | F at +30°, dropped target −50° (80°), next message 270 ms later: 2 of 2 correct with speed `0x4FFF`, 0 of 2 with `0x0999`; with `0x0999` the next message needed about 1 s (gaps 0.5 / 0.8 / 1.0 / 1.3 / 1.6 s: 0/2, 1/2, 2/2, 2/2, 2/2) |

Consequence: a single message cannot move port F back to a target that is equal to or lower than the previous port-F target (unless that target lies above the current position); [section 3.2.2](#322-moving-port-f-to-a-lower-target) shows how to do it. Port E (and port A, tested with +90° → −90° → 0°) does not show this behaviour.

Rule 4 in detail (2026-12-20, 86 pairs "dropped target, then the real target 5° higher", port F started from rest, no `4` message before unless noted). The window is visible when only port F is set (all other ports idle): the hub sends the `73` answer of the dropped target roughly at the end of the window, and a replaced target gets no `73` at all. In every such pair, one `73` for the two messages meant "real target dropped" and two `73` answers meant "real target executed". Speed fields (magnitude / `0x7FFF`): `0x4FFF` = 62.5 %, `0x1999` = 20 %, `0x0999` = 7.5 %, `0x7FFF` = 100 %.

| Distance F → dropped target | Speed field of the dropped target | `73` of the dropped target after (= window) |
|---|---|---|
| 80° | `0x4FFF` | 0.20–0.41 s |
| 80° | `0x1999` | 0.37–0.51 s |
| 80° | `0x0999` | 0.87–1.18 s |
| 15° / 25° / 35° / 45° / 55° / 65° / 95° | `0x0999` | 0.37 / 0.44 / 0.50 / 0.49 / 0.83 / 0.72 / 1.27 s (one test each) |
| 80° | `0x7FFF` | 0.22 s |
| 175° | `0x7FFF` | 0.33–0.44 s |

- The window depends on the speed field of the **dropped** message only, not on the speed of the following real target, and not on the state before: the same results were seen with and without a `4` message 1 s before, and after 25 s without any message. The "about 120 ms" of the first test (speed `0x4FFF`, distances of 5–40°) is a short case of this window.
- **The `73` answer is no reliable "processed" signal when the message also gives another port a target** (e.g. port E → 0°). The hub then answers 64–320 ms after the message, apparently when the other port is done, independent of the port-F window. Example: F at +30°, dropped target −50° with speed `0x0999`, E → 0° in both messages, next message 270 ms later: two `73` answers, real target still dropped (0 of 2).
- The boundary is not sharp: in the distance sweep (speed `0x0999`, gap 270 ms) the real target was reached at 25° and 35° although the `73` of the dropped target came 170–210 ms after the real message, and missed at 15°, 45° and more. With a gap of 0.8 s at 80° (window 0.87–0.94 s) one of two pairs worked.

The exact threshold of rule 1 (between 2145 and 2310 units) and the role of the current position need more measurements. The exact formula of the rule-4 window (it looks like distance × 1/speed plus a base of about 0.2 s, with jitter) was not fitted, and whether its distance is measured from the current port-F position or from the stored reference is untested (both were the same in all tests, port F at rest). Whether the rule belongs to port F only or to the "last port" (port D on the [MKH4.0](MKH4.0.md#49-3--move-to-position-servo)) is unknown.

#### 3.2.2 Moving port F to a lower target

Verified workaround (2026-12-20):

1. Send the same position message first with the port-F target lowered by 5° (8250 units = `0x0000203A`) and the **port-F speed magnitude set to `0x7FFF`** (bit 15 as usual: `0x7FFF` for a negative pre-target, `0xFFFF` for a target ≥ 0). Keep all other ports unchanged, including their speed fields. This pre-message is dropped by rule 1 but becomes the new reference; the full speed field keeps its rule-4 window at or below about 0.45 s over the whole ±90° range.
2. Send the real target with the wanted speed **at least 500 ms after the pre-message**. Do not wait for the `73` answer instead: it may belong to another port (section 3.2.1) and come too early.

No special handling is needed after a `4` message or a long idle time; the window depends only on the distance and the speed field of the pre-message.

Example 1: port F was last sent to +20°, the new target is 0° (speed `0x4FFF`), all other ports idle (constructed):

| Step | Message | Effect |
|---|---|---|
| 1 | `T4838000000000008000000000008000000000008000000000008000000000007FFF0000203AW` | F → −5° (−8250) with speed `0x7FFF`: dropped, reference = −5° |
| – | wait at least 500 ms | |
| 2 | `T483800000000000800000000000800000000000800000000000800000000000CFFF00000000W` | F → 0° with speed `0x4FFF`: higher than −5°, executed |

Example 2 (verified, 2026-12-20): port F at +85°, new target −85° with speed `0x1999` (20 %), port E → 0° in both messages:

| Step | Message | Effect |
|---|---|---|
| 1 | `T4838000000000008000000000008000000000008000000000009999000000007FFF00024414W` | E → 0°, F → −90° (−148500) with speed `0x7FFF`: dropped, reference = −90° |
| – | wait at least 500 ms (515 ms in the test) | |
| 2 | `T4838000000000008000000000008000000000008000000000009999000000001999000223DAW` | E → 0°, F → −85° (−140250) with speed `0x1999`: executed |

Results (F started at +30° with a −50° pre-target, or at +85° with a −90° pre-target; real target 5° above the pre-target):

| Pre-message F speed | Gap pre → real | Distance | Real target reached |
|---|---|---|---|
| `0x7FFF` | 300 ms | 80° | 16 of 16 (real speed `0x0999`, `0x1999` and `0x4FFF`; also after a `4` message and after 25 s idle) |
| `0x7FFF` | 500 ms | 175° | **8 of 8** (real speed `0x4FFF` 5/5, `0x1999` 3/3) |
| `0x7FFF` | 300 ms | 175° | 6 of 8 |
| `0x7FFF` | 100 ms | 80° | 1 of 3 |
| same as the real target, `0x4FFF` | 300 ms | 175° | 1 of 2 |
| same as the real target, `0x1999` | 500 ms | 175° | 0 of 3 |
| same as the real target, `0x1999` | 265–280 ms | 80° | 5 of 8 |
| same as the real target, `0x0999` | 270 ms / 1.0 s | 80° | 0 of 6 / 2 of 2 |

Keeping the speed of the real target in the pre-message also works, but then the gap has to grow with the distance and with a lower speed (more than 1 s at 7.5 % for 80°, more than 500 ms at 20 % for 175°), which slows down every downward port-F move. A target that is higher than the previous one needs no pre-message (a margin of 1.4° is enough). In addition, no `4` message may be sent while a move is running (rule 3).

If the pre-target happens to lie above the current port-F position (port F still moving up towards an older, higher target), rule 1 lets the pre-message be executed, so port F is expected to move towards the pre-target at full speed until the real target (5° higher) replaces it, without passing the pre-target. This case was not tested (all tests started from rest).

### 3.3 `9` – set limits

`T149XX` + … as in [MKH4.0 section 4.13](MKH4.0.md#413-position-limits-and-servo-mode). `XX` is a 6-bit mask, so ports E and F use `10` and `20`, e.g. `T14910+000186A0-000186A0W` for port E (not tested on hardware).

### 3.4 `B` – read limits

`T00BW` → `T6C7B` + 108 characters + `W`: 12 items of sign + hex8 (6 ports × 2 values). Answer of the tested hub (verified):

```
T6C7B+00000000+00000000+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240W
```

Item order (item 1 = first after `7B`):

| Reading | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| consecutive pairs (items 2*i*−1, 2*i*) | 0 / 0 | +1000000 / −1000000 | +1000000 / −1000000 | +1000000 / −1000000 | +1000000 / −1000000 | +1000000 / −1000000 |
| interleaved (items *i*, *i* + 6), as assumed for the MKH4.0 | 0 / +1000000 | 0 / −1000000 | +1000000 / +1000000 | −1000000 / −1000000 | +1000000 / +1000000 | −1000000 / −1000000 |

The layout is the consecutive-pair reading: per port, in port order A–F, first the maximum (upper limit), then the minimum (lower limit), as described in [MKH4.0 section 4.13](MKH4.0.md#413-position-limits-and-servo-mode). The interleaved reading gives ports with two equal values and does not apply. Writing limits with `9` and reading them back was not tested on this hub.

---

## 4. Command table

All commands behave as described in [MKH4.0 section 4](MKH4.0.md#4-command-reference); only the sizes differ.

| Cmd | Function | MKH6.0 difference |
|---|---|---|
| `1` | handshake `T041AABBW` | answer `T01712W` (MKH4.0: `T01711W`) |
| `2` | disconnect `T002W` | none (answer `T0072W`) |
| `3` | position | 6 × 12 characters (verified on A, E, F); no immediate answer, `73` + `00` after every message on E/F, `73` + port mask when the hub stops a port (section 3.2); port F executes only rising targets (section 3.2.1) |
| `4` | speed | 6 × 5 characters (verified on A, B, E, F); no immediate answer, `74` + port mask when the hub stops a port (seen for port A without a motor, section 3.1); cancels a running position move (section 3.1) |
| `5` / `6` | write / read configuration blob | `6` answered `T0076W` (empty payload); `5` not tested |
| `8` | zero the position of the ports in `XX` | 6-bit mask |
| `9` | set limits | 6-bit mask (not tested) |
| `a` | write a position value | 6-bit mask (unverified) |
| `A` | read position | motor digit `1`–`6`; several mask bits → one answer per port (verified with `03` and `30`) |
| `b` | motor strength (all ports) | none known (unverified) |
| `B` | read limits | 12 items (verified, section 3.4) |
| `C` | motor connection status / heartbeat | 6-bit mask, bit set = no motor (verified) |
| `D` | firmware-update mode (**do not send**) | see section 6 |
| `E` | version | hardware digit `6` (verified) |
| `F` | stall protection | none; the answer is always `T017F1W` |

No MKH6.0-only command is known. Ports E and F use the same commands and fields as ports A–D; there is no separate servo mode or port-specific command for any port (servo = `3` position messages plus limits, as on the [MKH4.0](MKH4.0.md#413-position-limits-and-servo-mode)). Framing (no checksum, reassembly across writes, unknown or malformed messages ignored without an answer), the missing command timeout and the idle auto-off are as on the [MKH4.0](MKH4.0.md#2-sequence). The behaviour on connection loss was not tested on the MKH6.0; on the MKH4.0 a running position move (`3`) continues to its target ([MKH4.0 section 2](MKH4.0.md#2-sequence)).

---

## 5. Connect sequence

Identical to [MKH4.0 section 2](MKH4.0.md#2-sequence): connect, discover, (request MTU 512), enable notifications, `1` handshake, `C`, `E`, `6`, `F1`, then control. The edition from `E` is compared with the minimum (7 for `YX-02`, 14 for `YX-06`, unverified); below it a firmware update is recommended. The version display rule is the one of [MKH4.0 section 4.3](MKH4.0.md#43-e--version).

Observed sequence on the tested hub (Windows, about 2.8 s from connect to control):

```
T041AABBW → T01712W          handshake
T00EW     → T067E610011W     hardware 6, software 1, edition 11 → H6.0 / V1.1.1
T006W     → T0076W           configuration blob: empty
T01F1W    → T017F1W          stall protection on
then T483…W (position) / T1E4…W (speed), T00CW polled about every 1 s → T027C3CW
```

The edition 11 is above the presumed minimum 7 for `YX-02`.

---

## 6. Firmware update

Command `D` switches the hub to firmware-update mode. **Do not use it.** An H6.0 may not enter the update mode by `D` alone and may require holding the power button during the update (unverified).

---

## 7. Reference implementation (Python)

```python
# Mould King MKH6.0 - builders for the ASCII "T...W" protocol (6 channels).
# Same helpers as the MKH4.0 reference, parameterised with CHANNELS = 6.

CHANNELS = 6
MAX_PACKET = 20          # default ATT MTU 23 - 3 bytes header


def build_message(command: str, payload: str = "") -> str:
    """'T' + payload length (2 hex digits) + command (1 char) + payload + 'W'"""
    return f"T{len(payload):02X}{command}{payload}W"


def split_packets(message: str) -> list[bytes]:
    data = message.encode("ascii")
    return [data[i:i + MAX_PACKET] for i in range(0, len(data), MAX_PACKET)]


def speed_field(value: int, flag: str = "0") -> str:
    """value -0x7FFF..0x7FFF -> flag digit + 4 hex digits (bit 15 = reverse)"""
    speed = min(abs(value), 0x7FFF)
    if value < 0:
        speed |= 0x8000
    return f"{flag}{speed:04X}"


def speed_message(values) -> str:
    """command '4': speed of all six channels"""
    assert len(values) == CHANNELS
    return build_message("4", "".join(speed_field(v) for v in values))


def position_message(targets, speed: float = 0.625) -> str:
    """command '3': target positions, None = idle channel"""
    assert len(targets) == CHANNELS
    speed_value = int(min(abs(speed), 1.0) * 0x7FFF)
    payload = ""
    for target in targets:
        if target is None:
            payload += "8000" + "00000000"
        else:
            payload += f"{speed_value | (0x8000 if target >= 0 else 0):04X}{abs(target):08X}"
    return build_message("3", payload)


def mask(channel: int) -> str:
    """motor bitmask (bit 0 = A ... bit 5 = F) as two hex digits"""
    return f"{1 << channel:02X}"


def parse_version(payload: str):
    """answer payload of 'E': hardware digit, software digit, decimal edition"""
    hardware, software, edition = int(payload[0]), int(payload[1]), int(payload[2:6])
    display = f"V{edition // 100 + 1}.{edition // 10 % 10}.{edition % 10}"
    return hardware, software, edition, display


if __name__ == "__main__":
    print(speed_message([0] * 6))                  # T1E4000000000000000000000000000000W
    print(speed_message([0x7FFF] + [0] * 5))       # T1E407FFF0000000000000000000000000W
    print(position_message([None] * 6))            # 77 characters
    print(build_message("9", mask(4) + "+000186A0-000186A0"))  # T14910+000186A0-000186A0W
```

---

## 8. Test vectors

Rows marked "verified" were captured on the real hub (2026-12-19, V1.1.1, motors on A and B; rows marked "2026-12-20": same hub, motors on E and F); rows marked "constructed" were built with the reference implementation and have not been seen on a real hub. All length fields were checked with a script.

| Message | Direction | Parsed (command, payload) |
|---|---|---|
| `T041AABBW` / `T01712W` | request / response | `71`, `2` → handshake (verified) |
| `T00EW` / `T067E610011W` | request / response | `7E`, `610011` → hardware 6, edition 11 → H6.0, V1.1.1 (verified) |
| `T006W` / `T0076W` | request / response | `76`, empty payload (verified) |
| `T01F1W` / `T017F1W` | request / response | `7F`, `1` → stall protection on (verified) |
| `T00CW` / `T027C3CW` | request / response | `7C`, `3C` → no motor on C, D, E, F (verified) |
| `T00CW` / `T027C0FW` | request / response | `7C`, `0F` → no motor on A, B, C, D (verified 2026-12-20) |
| `T1E4000000000000000000000000000000W` | controller → hub | `4`, all six ports stop, 35 characters (verified) |
| `T1E404CCC0000000000000000000000000W` | controller → hub | `4`, A forward 0.6 (verified) |
| `T1E40CCCC0000000000000000000000000W` | controller → hub | `4`, A reverse 0.6 (verified) |
| `T1E40000004CCC00000000000000000000W` | controller → hub | `4`, B forward 0.6 (verified) |
| `T1E40000000000000000000004CCC00000W` | controller → hub | `4`, E forward 0.6 (verified 2026-12-20) |
| `T1E4000000000000000000000000004CCCW` | controller → hub | `4`, F forward 0.6 (verified 2026-12-20) |
| `T027401W` | hub → controller | `74`, `01` → port A stopped by the hub (no motor on port A; verified 2026-12-20) |
| `T1E407FFF0000000000000000000000000W` | controller → hub | `4`, A full forward (constructed) |
| `T483CFFF00024414800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, A → +148500 (+90°), 77 characters (verified) |
| `T4834FFF00024414800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, A → −148500 (−90°) (verified) |
| `T027301W` | hub → controller | `73`, `01` → move of port A ended by the hub, seen after a port-A move (verified) |
| `T027300W` | hub → controller | `73`, `00` → position message processed, after every `3` on E and F, also for dropped targets (verified 2026-12-20) |
| `T4838000000000008000000000008000000000008000000000008000000000004FFF0000203AW` | controller → hub | `3`, F → −8250 (−5°), pre-message of section 3.2.2 (verified 2026-12-20) |
| `T483800000000000800000000000800000000000800000000000800000000000CFFF00000000W` | controller → hub | `3`, F → 0 (verified 2026-12-20) |
| `T483800000000000800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, all idle (constructed) |
| `T02A01W` / `T0A7A1+0002404BW` | request / response | `7A`, `1+0002404B` → A at +147531 (verified) |
| `T02A03W` / `T0A7A1-0021B79DW` + `T0A7A2-00356262W` | request / responses | `7A`, A at −2209693 and B at −3498594, one answer per port (verified) |
| `T02A30W` / `T0A7A5-00000331W` + `T0A7A6…W` | request / responses | `7A`, E at −817 (≈ −0.5°) and an answer for F, one answer per port (verified 2026-12-20) |
| `T02A20W` / `T0A7A6…W` | request / response | `7A`, motor digit `6` for port F (verified; empty ports report 0 or small values) |
| `T00BW` / `T6C7B+00000000+00000000+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240W` | request / response | `7B`, 12 items of sign + hex8, 108 characters (verified; layout see section 3.4) |
| `T14910+000186A0-000186A0W` | controller → hub | `9`, limits +100000 / −100000 on port E (constructed) |
| `T002W` / `T0072W` | request / response | `72`, empty payload → disconnect (constructed) |

---

## 9. Hardware

Six motor ports (A–F). Section 9.1 shows the closed housing, sections 9.2–9.4 the board and the battery (own photos of the opened hub, board dated 2020); part functions are interpretations unless stated otherwise.

### 9.1 Housing

<table>
<tr><td align="center" valign="top"><img src="img/mkh6_housing_perspective2.png" alt="Angled view of the MKH6.0 hub with the button, the Micro-USB socket and the ports A, C and E" width="330"></td><td align="center" valign="top"><img src="img/mkh6_housing_perspective.png" alt="Angled view of the MKH6.0 hub from the other side with the Mould King logo and the ports B, D and F" width="330"></td></tr>
<tr><td align="center" valign="top"><img src="img/mkh6_housing_top.png" alt="Top view of the MKH6.0 hub: six 6-pin ports, 2 x 6 round studs, button and Micro-USB socket" width="380"></td><td align="center" valign="top"><img src="img/mkh6_housing_end2.png" alt="End face of the MKH6.0 hub: three Technic holes in the white lid and three in the grey lower shell" width="250"></td></tr>
<tr><td align="center" valign="top"><img src="img/mkh6_housing_side.png" alt="Long side of the MKH6.0 hub with a cross axle hole in each corner" width="380"></td><td align="center" valign="top"><img src="img/mkh6_housing_bottom.png" alt="Bottom of the MKH6.0 hub with 4 x 6 anti-stud tubes" width="380"></td></tr>
</table>

*Angled views of both long sides (first row), top view and end face (second row), long side and bottom (third row). Own photos; angled views cropped, all other views cut out (background removed).*

- **Housing**: white lid on a dark-grey lower shell. Counted from the module grid (1 stud = 8 mm): about **5 x 9 studs** in plan (width = 5 hole/stud pitches on the end face, length = 9 pitches on the bottom), about **4 modules (32 mm)** high without the studs; the lid takes about the upper third of the height. Same footprint as the [MK6.0](MK6.0.md#81-housing-lid-on).
- **Top**: 12 hollow round studs in **2 rows of 6** in the middle of the lid.
- **Ports**: six 6-pin sockets (two rows of 3 pins each, same style as on the [MKH4.0](MKH4.0.md#71-housing)), three along each long side. The letters `A`, `C`, `E` are moulded next to one row of sockets and `B`, `D`, `F` next to the other row (A/B at the button end). Plug, socket and contact numbering: [Connectors/MouldKing-H.md](../Connectors/MouldKing-H.md).
- **Button, Micro-USB, LED**: at one end of the lid a round dark push button in an oval recess and a Micro-USB socket with the marking `DC5V` and a small hole next to it (probably a light opening for the status LED of section 9.3; not confirmed). The opposite end carries an embossed Mould King logo.
- **End faces** (both ends alike): three round Technic holes in a raised strip at the top edge of the white lid and three in a raised strip at the bottom edge of the grey shell (2 x 3 holes per end face, 1 module pitch).
- **Long sides**: four cross axle holes, one in each corner – two in the white lid near the top edge, two in the grey shell near the bottom edge. No other openings.
- **Bottom**: **4 x 6 anti-stud tubes** in a recessed field, a round recess (probably a screw hole) in each of its four corners, and a raised end rail with a shallow notch at both short ends.

### 9.2 Board

<table>
<tr><td align="center" valign="top"><img src="img/mkh6_board_front_left.png" alt="Front (component side) of the MKH6.0 board HF-JMH6.0RX, LED end: RGB LED, ANT pad, wire antenna, SA8321 drivers" width="400"></td><td align="center" valign="top"><img src="img/mkh6_board_front_right.png" alt="Front of the MKH6.0 board HF-JMH6.0RX, USB end: SA8321 drivers, R750 shunt, Micro-USB socket, push button" width="400"></td></tr>
<tr><td align="center" valign="top"><img src="img/mkh6_board_back.png" alt="Back of the MKH6.0 board HF-JMH6.0RX with the MM32SPIN05PF MCU, the JieLi SOP-8 chip, the 24.000 MHz crystal and the battery wires" width="400"></td><td align="center" valign="top"><img src="img/mkh6_board_power.png" alt="Back of the MKH6.0 board, USB end: SOP-8 without readable marking, SOT-23 parts, S4 diode, battery pads B-, 3.7V and B+" width="400"></td></tr>
</table>

*First row: front (component side with the port headers), left half (LED end) and right half (USB end). Front: `2020/04/23` and `HF-JMH6.0RX` in the middle, six `SA8321` / `347` driver ICs, two 3-pin headers in each of the six port positions, RGB LED and the pads `ANT` and `NC` at the LED end, push button, Micro-USB socket and the `R750` shunt at the USB end, battery wires (red / white / black) at the top right. Second row: back (component side of the logic), full view and USB end. Back: `HF-JMH6.0RX`, `2020/04/22`, `H6.0R` (twice), `MM32SPIN05PF` in the middle, the JieLi SOP-8 with the 24.000 MHz crystal and an unpopulated SOP-8 footprint at the LED end, a further SOP-8, small SOT-23 parts and the `B-` / `3.7V` / `B+` pads at the USB end. Own photos.*

| Property | Value |
|---|---|
| Board name | `HF-JMH6.0RX` (front and back), `H6.0R` (back, twice) |
| Date codes | `2020/04/23` (front), `2020/04/22` (back) |
| MCU | `MM32SPIN05PF`, LQFP-48, in the middle of the back (see 9.3) |
| Bluetooth LE chip | JieLi SOP-8 (`JL` logo, marking `BP0K22A-28A2`, partly legible), with a 24.000 MHz crystal, at the LED end of the back (see 9.3) |
| 2.4 GHz chip | none: unlike the [MKH4.0](MKH4.0.md#72-board) there is no Panchip `PAN2025` and no `CC1130T` on this board |
| Antenna | a short stranded wire with clear insulation soldered to the plated pad next to the silkscreen `NC` at the LED end of the front; its other end is free. The pad labelled `ANT` next to it is empty. Interpretation: wire antenna of the Bluetooth chip (the trace route was not followed) |
| Motor drivers | 6 x `SA8321` / `347`, SOP-8, in two rows of three (one per port, probable) |
| Output connectors | 6 positions (three on each long side), each with two 3-pin headers: 6 pins per port, consistent with the six sockets in 9.1 |
| User interface | 1 tact button (USB end), 1 RGB LED (5050, LED end), 1 small SMD part with a clear body next to the battery pads (probably an LED) |
| Charging | Micro-USB socket at the USB end |
| Battery | three pads in a row on the back, silkscreen `B-` / `3.7V` / `B+`, with black / white / red wires (see 9.4) |
| Unpopulated | SOP-8 footprint with a row of small pads at the LED end of the back; a small multi-pin footprint between the MCU and the USB end |
| Mounting | 2 mounting holes, further plated holes around the edge |

### 9.3 Components

| Marking | Package | Probable function |
|---|---|---|
| MindMotion logo, `ARM` logo, `MM32SPIN` / `05PF` + lot code (partly legible) | LQFP-48, back | MindMotion MM32SPIN05 microcontroller (Arm Cortex-M0, motor-control family), according to the marking; probably runs the hub firmware and drives the six bridges |
| `JL` logo, `BP0K22A-28A2` (middle characters uncertain, faint marking) | SOP-8, back, next to the 24.000 MHz crystal | interpretation: JieLi Bluetooth LE chip that provides the GATT service `0xAE3A` – same suffix `-28A2` and same package as the [`BP2A835-28A2`](../Chips/BP2A835.md) on the MKH4.0 |
| [`SA8321`](../Chips/SA8321.md) / `347` | 6 x SOP-8, front | probable: H-bridge motor driver, one per port (date code `347`) |
| `7333` | SOT-23, back, next to the MCU | probable: 3.3 V LDO regulator (e.g. HT7333) |
| marking not legible | SOP-8, back, near the battery pads | unknown; position next to the battery pads and the Micro-USB path suggests a LiPo charger / protection IC (guess) |
| `R750` | SMD resistor, front, next to the Micro-USB socket | 0.75 Ω, probably a current-sense shunt (charge or motor current; not traced) |
| `S4` | SMD diode, back | probable: Schottky diode |
| `22FS`, `23AS` | 2 x SOT-23, back, USB end | unknown (small transistors / MOSFETs; marking read from the photo) |
| further SOT-23 parts | back | markings not legible |
| orange `J1`-like mark | small SMD part, back | unknown (same kind of part as the `J1` on the [MK6.0](MK6.0.md#83-components)) |
| 5050 RGB LED (6 pads) | SMD, front, LED end | status LED, shines through the lid (probable) |
| `24.000 MHz` | SMD crystal (4-pad), back | clock of the JieLi chip |
| `0` | SMD resistor, front, next to the `NC` pad | 0 Ω link |
| `331` / `102` / `103` / `101` / `472` / `2R2` etc. | small SMD resistors | not analysed |

<table>
<tr><td align="center" valign="top"><img src="img/mkh6_chip_mcu.jpg" alt="Close-up of the MM32SPIN05PF MCU (LQFP-48) and the 7333 regulator" width="400"></td><td align="center" valign="top"><img src="img/mkh6_chip_rf.jpg" alt="Close-up of the JieLi SOP-8 chip and the 24.000 MHz crystal" width="400"></td></tr>
</table>

*Left: `MM32SPIN05PF` (MindMotion and `ARM` logos) with the `7333` regulator at the bottom right. Right: JieLi SOP-8 (marking very faint in the photo, readable only with contrast enhancement) and the 24.000 MHz crystal. Own photos.*

Observation only: compared with the MKH4.0 the MKH6.0 uses a general-purpose motor-control MCU plus a separate JieLi Bluetooth chip and has no Panchip 2.4 GHz transceiver, which fits a hub that is controlled only via the GATT connection of this document.

### 9.4 Battery

<img src="img/mkh6_battery.png" alt="MKH6.0 board (back) with the battery pack wrapped in black foam and the white plug" height="300">

*Board (back) and battery pack. Own photo.*

| Property | Value |
|---|---|
| Type | LiPo pouch pack (silver foil, protection strip visible at one end), wrapped in black foam; label covered by the foam (voltage and capacity not readable) |
| Board side | three wires red / white / black from the pads `B+` / `3.7V` / `B-` into a white plug |
| Battery side | red and blue wires visible at the plug |

The pad name `3.7V` suggests a single-cell (3.7 V) pack; not measured. On the [MKH4.0](MKH4.0.md#73-battery) the same three-pad scheme is used with a 7.4 V two-cell pack, so the pad name alone is no proof.

### 9.5 Where to buy

The hub is available from Storfinger Modellspielwaren, a German model-toy shop that also sells on eBay:

- Shop: [storfinger-spielwaren.de](http://www.storfinger-spielwaren.de/)
- eBay store: [Storfinger Modellspielwaren on eBay](https://ebay.io/m/TgKUTn)

---

## 10. Implementation notes and open questions

A controller that supports both hubs has to generalise the channel count (4 or 6), the motor masks (up to `0x20`) and the channel selector (6 instead of 4 channels), and has to decide the hub type by the name prefix (section 1).

Settled by the hardware test of 2026-12-19: name prefix `YX-02`, `C` mask polarity, 20-byte chunking of `4`, motor digits `1`–`6` of the `A` answer, multi-bit `A` masks, length of the `B` answer. Settled by the retest of 2026-12-20: driving ports E and F with `4`, ports E and F with `3`, the `A` mask `30` (E + F), the speed answer `74`, the position rules of port F and the workaround for lower targets (sections 3.2.1 and 3.2.2), the cancelling of position moves by `4` (section 3.1), the `73` answer `00` after position messages (none for a replaced port-F target).

BrickController2 keeps the servo range of the MKH6.0 at ±180° because of these rules; the MKH4.0 allows up to ±1000 turns there ([MKH4.0 section 2.1](MKH4.0.md#21-implementation-notes-brickcontroller2-not-part-of-the-protocol)).

A controller has to send a lowering pre-message (port-F speed `0x7FFF`, real target at least 500 ms later, not triggered by the `73` answer) for every port-F target that is not higher than the previous port-F target (section 3.2.2) and must not send `4` messages (periodic stop, keep-alive) while a position move is running.

Open questions:

- Whether the port-F rule (section 3.2.1) also applies to ports B, C and D (not tested in position mode), or only to the last port (then port D of the [MKH4.0](MKH4.0.md#49-3--move-to-position-servo) would be affected).
- The exact threshold of the rule (between 2145 and 2310 units) and the role of the current position.
- The exact formula of the port-F processing window (rule 4: distance, speed field, base time) and whether its distance is measured from the current port-F position or from the stored reference.
- Limits for E/F with `9` (`10` / `20`), written with `9` and read back with `B`.
- A reproducible test of the port-mask answers `73` / `74` (block a motor with the stall protection on), and why port F's dropped targets also get `73` + `00`.
- Whether a larger ATT MTU allows the 77-character position message in one write.
- The `YX-06` variant (name prefix and minimum edition 14).
- The minimum edition 7 for `YX-02`.
- Polarity of the speed flag digit in command `4` (`0` works).
- Meaning of the handshake answer `2` and of the empty `6` answer.
- Whether any MKH6.0-only command exists (none known).
