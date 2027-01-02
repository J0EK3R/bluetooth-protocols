# Mould King MKH4.0 – Bluetooth Protocol

> Source: [J0EK3R/brickcontroller2](https://github.com/J0EK3R/brickcontroller2) (branch `wip/MKH4.0_MKH6.0`) – `DeviceManagement/MouldKing/MKControlPlusBase.cs`, `MKH4.cs`, `MKControlPlusMotorParameters.cs`, `MouldKingDeviceManager.cs` and the commit history of the MKH4 driver (the comments there quote BLE captures of the original Mould King app); own bench tests on a real hub (dates and firmware versions given in the text).
> Last updated: 2027-01-02

<img src="img/mkh4_housing_perspective.png" alt="Mould King MKH4.0 hub" height="180">

*Image: own photo (background removed). The BrickController2 image `UI/Images/mkh4_image.png` is identical to the MK4.0 image, so it is not used here.*

<img src="img/mkh4_render.png" alt="Mould King MKH4.0 hub (own 3D render, top view)" height="140"> <img src="img/mkh4_render_iso.png" alt="Mould King MKH4.0 hub (own 3D render, 3/4 view)" height="140">

*Own 3D renders (`img/mkh4_render.png` top view, `img/mkh4_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mkh4" target="_blank" rel="noopener">3D view</a>

## Overview

| Property | Value |
|---|---|
| Device | Mould King MKH4.0 hub, shown as hardware `H4.0` in the original app |
| Transport | **BLE GATT connection** |
| Direction | bidirectional: commands on `0xAE3B`, responses / notifications on `0xAE3C` |
| Scan identification | advertised device name prefix `YX-01` (H4.0) / `YX-05` (second H4.0 variant); see section 1.1 |
| Ports | 4 (A, B, C, D) |
| Port modes | normal motor (speed, command `4`) or servo (absolute position, command `3`, needs a motor with encoder, e.g. MK+ motor) |
| Message format | ASCII text `T` + length + command + payload + `W` |
| Max. write size | 20-byte writes (default ATT MTU 23) are the proven way; a complete 53-character message in one write is accepted with a larger MTU, but was less reliable in a short test (section 1) |
| Back channel | version, motor connection status / heartbeat, motor position, limits, "position move finished", "port stopped by the hub" |
| Battery / charging | **not reported**: no command returns the battery level, the voltage or the charging state, and no notification carries them (not checked on an MKH4.0 while charging; checked on the [MKH6.0](MKH6.0.md#overview)) |

The protocol is a plain ASCII command protocol on top of a "serial port" style GATT service. All numbers inside a message are hexadecimal digits.

---

## 1. GATT layout

All UUIDs are 16-bit UUIDs on the Bluetooth base UUID (`0000xxxx-0000-1000-8000-00805f9b34fb`).

| Service | Characteristic | Properties (as known) | Use |
|---|---|---|---|
| `0xAF30` | – | – | only seen in the **advertisement** (complete or incomplete list of 16-bit service UUIDs); BC2 uses it for device detection |
| `0xAE30` | `0xAE01` | no notify | not needed for control |
| | `0xAE02` | notify | not needed for control |
| | `0xAE03` | no notify | not needed for control |
| | `0xAE04` | notify | not needed for control |
| | `0xAE05` | no notify | not needed for control |
| | `0xAE10` | no notify | not needed for control |
| `0xAE3A` | `0xAE3B` | write without response | **commands** controller → hub (and the ACK byte) |
| | `0xAE3C` | notify | **responses / notifications** hub → controller |

- Notifications are enabled by writing the CCCD of `0xAE3C` right after service discovery. No notifications on `0xAE02` / `0xAE04` are needed, and no `0xAE30` characteristic is read in the captured sessions.
- `0xAE3B` is used with *write without response*. Writes *with* response are probably accepted as well (unverified).
- **MTU:** a controller can request a larger ATT MTU after connecting (512 is suggested). Splitting every message into 20-byte writes (default MTU 23) is always valid and is proven to work. A complete 53-character `3` message in **one** write is accepted and executed (bench test 2026-12-19, FW V1.1.2, XL motor on port B, Windows controller, 15 alternating runs): 6 of 8 single writes ended with `T027300W` at the target, 2 of 8 (both early in the session, both with target 0) ended without `T027300W` about 40° short; the 7 runs with 20-byte writes all reached the target. Too few runs to tell whether the single write is less reliable or whether these were the occasional position jumps of section 4.11; 20-byte writes stay the recommendation.
- Service `0xAE3A` / characteristic `0xAE3B` are also used by the Mould King **DIY** module ([MK-DIY.md](MK-DIY.md)), but with a different (binary) payload `CC AA BB 01 …`. The first BC2 draft of the MKH4 driver used that binary packet; it was replaced by the text protocol described here.

### 1.1 Identification

The hub is recognised by the **advertised device name prefix** (the suffix is irrelevant, the RSSI is irrelevant):

| Name prefix | Hub |
|---|---|
| `YX-01` (verified on hardware, 2026-12-31, FW V1.1.0) | MKH4.0 (this document) |
| `YX-05` (unverified on hardware) | MKH4.0, second variant (same protocol) |
| `YX-02` (verified on MKH6.0 hardware, 2026-12-19), `YX-06` (unverified on hardware) | MKH6.0, 6-port hub, see [MKH6.0](MKH6.0.md) |

- The service `0xAF30` is also seen in the advertisement, but it is not needed to recognise the hub (assumption: the BC2 rule "service `0xAF30` + non-empty name" works for the observed hubs).
- After connecting, the hardware digit of the answer to `E` (4 = H4.0, 6 = H6.0, section 4.3) confirms the model.
- Rule for implementers: decide by name prefix first, use `0xAF30` only as a fallback, confirm with `E`.

---

## 2. Sequence

```
Scan: advertisement with name prefix YX-01 / YX-05 (service UUID 0xAF30 as fallback)
        │
        ▼
GATT connect, service discovery, (request ATT MTU 512)
        │
        ▼  short pauses (about 50-200 ms) between the steps
Enable notifications on 0xAE3C (CCCD)
        │
        ▼
Init requests (each repeated until answered):
   T041AABBW → T01711W         handshake
   T00CW     → T027C02W        motor connection status
   T00EW     → T067E410012W    version / edition check
   T006W     → T1576…W         stored configuration
   T01F1W    → T017F1W         stall protection on
        │
        ▼
Control: T144…W (speed) and/or T303…W (position)
         hub → T027300W (position move finished), T02730xW / T02740xW (port x stopped)
         controller → 0x01 after every notification (ACK)
         T00CW polled periodically (heartbeat)
        │
        ▼
Stop: T14400000000000000000000W, T002W (disconnect request), close the BLE link
```

- **Timing:** the handshake `1` is resent every 1 s (up to about 3 attempts). Other requests are repeated every 2–3 s with a timeout of about 6 s. A request with command `X` is answered by a notification with command `7X`. Rapid repeats about every **30 ms** (9 to 11 times until the answer arrived) are seen in the captures; much slower retries (1–3 s) are sufficient (assumption).
- **ACK:** the original app writes a single byte **`0x01`** (not a `T…W` message) to `0xAE3B` after **every** notification it receives. The hub's command parser does not evaluate it: any characters before a `T` are discarded (section 3.1). Sending it is harmless, omitting it does not change the command handling.
- **Heartbeat / connection loss:** `C` (motor connection status, section 4.4) is polled periodically (about every 1 s to 5 s). Besides the unplugged motors it shows that the link is still alive. Without these requests the hub's LED blinks while the link stays up (observed 2026-12-18 on a connection that sent no `C` for a while). The hub does not close an idle link: in a test without any write for 8 s, at rest and during a position move, the link stayed up (2027-01-01, FW V1.1.0); a new handshake 0.9 s after `T002W` on a new connection was answered normally.
- **No command timeout:** a speed set with `4` stays active as long as the BLE connection is up; the hub does not stop a motor because no new message arrives. A motor stops on a new `4` / `3` message, when the hub stops the port itself (stall or missing motor, section 4.16), or by the idle auto-off; for the loss of the BLE connection see the next item. A lost "stop" message on a working connection therefore leaves a motor running.
- **Connection loss:** the hub does **not** stop a running position move (`3`) when the BLE connection ends; the motor runs on to its target. Measured 2026-12-31 (FW V1.1.0, port A, move speed `0x4FFF`), position read after reconnecting: after a disconnect without a stop message (two runs) and after a radio loss (controller's Bluetooth adapter switched off, one run) the motor stood at its target (within about 1000 units), although the link had ended up to about 10 million units before it. The controller cannot stop such a move without a new connection. That a motor running with a speed message (`4`) is switched off when the connection drops is **unverified** (not tested on the MKH4.0).
- **Idle auto-off:** after about 30 minutes without activity the hub switches its outputs off (approximate; the exact time was not measured on hardware).
- **Disconnect:** a controller sends `T002W` (answer `T0072W`, command `72` with an empty payload) and then closes the BLE link. No stop-all message is sent before it, so BC2's all-zero speed message before disconnecting (section 2.1) is the safer behaviour: it also cancels a running position move (section 4.8), which would otherwise continue after the link is closed. Whether `T002W` alone stops a move was not tested.
- **Torn message:** in one run (2027-01-01, FW V1.1.0) a `3` message was cut off after its first 20-byte write and an all-zero `4` message followed directly; the hub stopped the running move anyway. A controller should nevertheless always complete a message it has started before sending the next one.
- **Position counter:** the encoder position counter of each port is **volatile**. After a power cycle it starts at 0 at the current shaft position (verified by test: the same target moves the motor again after a power cycle). Confirmed on the test bench (2026-12-19, FW V1.1.2, XL motor on port B, position read with command `A`, two runs): before the power cycle the counter read +147540 / −148227 units (≈ ±90°), right after power-on +53 / −769 units (< 0.5°) with the shaft unmoved, and a servo connect with center 0° did not move the motor. Command `8` resets it to 0 at the current position.

### 2.1 Implementation notes (BrickController2, not part of the protocol)

- Requests are repeated every 100 ms until the answer arrives (the hub answers after about 42–60 ms): the first handshake up to 20 times (about 2 s), every later request up to 8 times (about 0.8 s). A connect whose link is lost early is retried, up to 3 attempts with a 500 ms pause.
- A keep-alive `T00CW` is sent once per second by its own loop while the hub is connected, also when no outputs are processed (e.g. on the channel setup page).
- The output loop runs every 10 ms and sends speed (`4`) and position (`3`) messages only when values changed. As a safety net the last speed values are resent after 1 s without a change (with servo ports only while a motor is running, because a `4` message cancels a running position move, section 4.8).
- Speeds are scaled from −1…1 to −`0x7FFF`…`0x7FFF`; the move speed of position messages is 0.625 (`0x4FFF`). Servo positions are converted with a per-port motor type: XL 594000 units per turn (1650 units/degree), L and M 395000 units per turn (≈ 1097.2 units/degree).
- Servo range: the largest servo angle is 360000° (±1000 turns) on the MKH4.0 and 180° on the MKH6.0 (port-F position rules, [MKH6.0 section 3.2.1](MKH6.0.md#321-position-rules-of-port-f)). With the XL motor 1000 turns are 594,000,000 units, which the hub accepts (section 4.9); such a move takes about 8 minutes and runs on after a link loss (section 2).
- Servo center = zero of the volatile counter + configured base angle. "Center here" (auto calibration) sends **nothing**: the last commanded target, rounded to whole degrees, becomes the new base angle. `T028XXW` is not used because the first move after it lands off (section 4.11).
- Every packet of a message is tried up to 4 times (10 ms apart); a message whose first packet was written is completed even when the output loop is cancelled at that moment (limit 1 s), so no torn message precedes the stop message.
- Before disconnecting, BC2 sends an all-zero speed message (best effort, 500 ms timeout).
- Writes to `0xAE3B` (messages and ACK bytes) are serialized so that the 20-byte packets of one message are never interleaved.

---

## 3. Message format

### 3.1 Controller → hub (request / command)

```
'T'  LL  C  payload…  'W'
```

| Field | Size | Content |
|---|---|---|
| `T` | 1 char | start character |
| `LL` | 2 hex digits | **number of payload characters** (not bytes), uppercase, e.g. `14` = 20 characters |
| `C` | 1 char | command, one character (`1`–`6`, `8`, `9`, `a`, `A`, `b`, `B`, `C`, `D`, `E`, `F`); `a` / `b` are case sensitive and differ from `A` / `B` |
| payload | `LL` chars | hex digits (and `+` / `-` for signed values) |
| `W` | 1 char | end character |

- All hex digits are upper case. `+` / `-` signs are separate characters, magnitudes are absolute values, zero padded to the stated width.
- The whole message is sent as ASCII. With the default MTU, a message longer than 20 characters is split into several writes of at most 20 bytes; the hub reassembles them up to the `W`. With a larger MTU it can be sent in one write (accepted by the hub, but less proven, section 1).
- **No checksum:** a `T…W` message has no CRC or checksum; the length field and the closing `W` are the only framing checks.
- **Reassembly:** the hub treats the writes as one character stream. Characters before a `T` are discarded (e.g. the `0x01` ACK byte); a message is complete when `LL` payload characters have been received and the next character is `W`. The split points between writes are therefore irrelevant.
- **Errors:** a message with an unknown command or a wrong length / end character is ignored. The hub sends no error or negative answer, so a controller only notices it by the missing answer.
- Commands `3` and `4` get **no immediate answer**; `73` / `74` are separate notifications (section 4.16).

### 3.2 Hub → controller (response / notification)

```
'T'  LL  7C  payload…  'W'
```

Same format, but the command has **two** characters: `7` followed by the command it belongs to (`7E` answers `E`). A leading `7` therefore marks an answer. The length field again counts payload characters only and should be validated.

- A notification may contain a **fragment** of a message, or **several** messages at once (e.g. `T017b1WT027300W`). Receivers collect characters until `W` and discard anything before the next `T`.
- The command character keeps the case seen on the wire (`7b`, lowercase, in the captures), so parsers should not assume uppercase.

### 3.3 Common fields

| Field | Format | Notes |
|---|---|---|
| Motor bitmask `XX` | 2 hex digits | bit 0 = A, bit 1 = B, bit 2 = C, bit 3 = D (`01`, `02`, `04`, `08`); the mask has 4 significant bits for the MKH4.0 and 6 for the [MKH6.0](MKH6.0.md) |
| Motor digit `X` | 1 digit | `1` = A … `4` = D (in responses) |
| Speed `SSSS` | 4 hex digits | **sign-magnitude**: bits 0–14 = magnitude `0x0000`…`0x7FFF`, bit 15 = direction flag: **reverse sets bit 15**, forward and zero clear it |
| Position `PPPPPPPP` | 8 hex digits | unsigned magnitude in encoder units; the sign is given separately (`+`/`-` or the direction bit) |

The direction bit of the position command `3` has the opposite sense: bit 15 **set** = target position ≥ 0 (section 4.9).

**Position units:** positions, targets and limits (`3`, `9`, `a`, `A`, `B`) are counts of the motor's magnetic angle sensor, **16384 counts per sensor revolution**, accumulated without wrap-around. The units per output-shaft turn depend on the motor's gearbox: about **590000** for the XL motor (≈ 1640 units/degree; BC2 uses 594000 = 1650 units/degree, measured with an MK+ motor) and about **395000** for the L and M motors (≈ 1097 units/degree). Camera checks: 10 XL turns commanded with 594000 units per turn (5,940,000 units) turned one XL motor about 40° too far, i.e. about 588000 units per turn (2027-01-01, by eye, one motor); servo series with an M motor matched 395000 units per turn (2026-12-17, by eye).

**Position jumps of the M motor:** in servo series on ports A and B (2026-12-17, two cameras, 30 % and 63 % move speed) an M motor shifted its real center in steps of about 15° while the position counter still read about 0; an XL motor on the same ports never did. 15° on the M motor are about 16384 units (16384 / 395000 × 360° = 14.93°), one sensor revolution – the same amount as the offset after `8` (section 4.11); derived interpretation. At 63 % move speed occasional jumps of about 10° were also seen with the XL motor on ±180° moves. For precise positioning the XL motor is the better choice.

---

## 4. Command reference

> **Confidence:** commands `5`, `9`, `a`, `b`, `B`, `D`, `F` and the version / edition rule are derived, not verified on hardware (not tested on a real hub). Items marked (unverified) or (assumption) in the tables need hardware confirmation.

### 4.1 Overview of all known commands

| Cmd | Request (controller → hub) | Response (hub → controller) | Function | Status |
|---|---|---|---|---|
| `1` | `T041AABBW` | `T01711W` | handshake; `AABB` is a constant, not an identifier; the answer payload is the device type (informational only) | used |
| `2` | `T002W` | `T0072W` | disconnect request, followed by closing the BLE link | answer verified (2026-12-31, FW V1.1.0) |
| `3` | `T303` + 4 × `SSSSPPPPPPPP` + `W` | no immediate answer; later `T027300W` (move finished) or `T02730xW` (port stopped), section 4.16 | move to absolute position (servo) | used |
| `4` | `T144` + 4 × `FSSSS` + `W` | no immediate answer; `T02740xW` when the hub stops port x (section 4.16) | set speed of all 4 ports | used |
| `5` | `T155` + 21 chars + `W` | `T0075W` | write the configuration blob (see `6`) | seen in the captures (end of calibration), not used by BC2 |
| `6` | `T006W` | `T1576` + 21 chars + `W` | read the configuration blob; its first bytes are presumably the product type index (assumption) | used (logged only) |
| `8` | `T028XXW` | `T0278XXW` (`78` + mask) | set the current position of the ports in `XX` as zero | used |
| `9` | `T149XX` + sign + hex8 + sign + hex8 + `W` | `T027900W` (payload always `00`) | set the limit values (upper, lower) of the ports in `XX` (section 4.13) | derived, unverified |
| `a` | `T0BaXX` + sign + hex8 + `W` | `7a` + 1 digit | write a position value (set the counter to a given value); semantics unverified; the answer digit is always `1` | derived, unverified |
| `A` | `T02AXXW` | `T0A7AX±PPPPPPPPW` | read the position of one port | used |
| `b` | `T02bVVW` | `T017b1W` (constant) | set the motor strength / stall force of all ports, `VV` = percent (hex2) | derived, unverified |
| `B` | `T00BW` | `T487B` + 72 chars + `W` | read the stored limits of all 4 ports, per port maximum then minimum (section 4.13) | derived |
| `C` | `T00CW` | `T027CXXW` | motor status (bit set = no motor or port stopped), also used as heartbeat | used |
| `D` | `T00DW` | `T007DW` | switch to firmware-update mode (**do not send**, section 4.14) | derived |
| `E` | `T00EW` | `T067EVVVVVVW` | hardware / firmware version | used |
| `F` | `T01F1W` / `T01F0W` | `T017F1W` (always `1`) | stall (rotation-blocking) protection on / off | used (`1`) |
| – | `01` (single raw byte) | – | ACK after every notification; ignored by the command parser (section 2) | used |

### 4.2 `1` – handshake

```
→ T041AABBW
← T01711W
```

First message after enabling notifications. The payload `AABB` (4 characters) is a constant and does not identify the controller. The answer payload is the device type and is only informational. Whether other payloads are accepted is unknown.

### 4.3 `E` – version

```
→ T00EW
← T067E410012W          payload 4 1 0012
```

The answer payload is six hex digits `h s eeee`:

| Part | Example | Meaning |
|---|---|---|
| `h` | `4` | hardware digit (4 = H4.0, 6 = H6.0) |
| `s` | `1` | software / major digit |
| `eeee` | `0012` | **decimal** edition number (not a hex value) |

Display version = `V(eeee / 100 + 1).(eeee / 10 % 10).(eeee % 10)`, integer divisions. The sample `410012` is hardware 4, edition 12 → **H4.0 / V1.1.2**. The earlier "nibble" reading of this layout gave the same result for this sample but was only a derived guess.

Minimum edition (unverified on hardware):

| Name prefix | Minimum edition |
|---|---|
| `YX-01` (H4.0) | 6 |
| `YX-05` (H4.0, variant 2) | 12 |

Below the minimum, a firmware update is recommended (a controller may show a warning). The minimums of the MKH6.0 are listed in [MKH6.0](MKH6.0.md).

### 4.4 `C` – motor connection status

```
→ T00CW
← T027C02W              02 = port B not connected
```

Payload = motor bitmask (section 3.3), **bit set = port not usable**: no motor connected at that port (verified on MKH6.0, 2026-12-19: `T027C3CW` with motors on A and B only; and on the MKH4.0, 2026-12-31, FW V1.1.0: `T027C0CW` with motors on A and B only), or the port has been stopped by the hub after a stall (section 4.16). `00` = all four ports connected, `0F` = none. The command is also polled periodically as a heartbeat (section 2).

### 4.5 `6` – read configuration blob

```
→ T006W
← T15760B0100030003+0279E999W
```

Payload (21 characters): fixed prefix `0B0100030003` (12 hex digits) + sign + 8 hex digits (here `+0x0279E999`; an earlier capture showed `+0x02AD4AEC`).

- The hub keeps this value between connections, and it is not reset on its own like the position counter.
- The original app updates it with command `5` at the end of a calibration: *new value = old value + position of motor A*.
- The first bytes are presumably a product type index (assumption). The remaining meaning is unknown (possibly a calibration offset of the plotter). The prefix may be a separate field.

### 4.6 `5` – write configuration blob

```
→ T155 0B0100030003±PPPPPPPP W      (spaces only for readability)
← T0075W                            answer 75, empty payload
```

Payload in the same 21-character format as the answer to `6`.

### 4.7 `F` – stall protection

```
→ T01F1W                protection on
← T017F1W
→ T01F0W                protection off
```

Switches the stall (rotation-blocking) protection on (`1`) or off (`0`). The answer is always `T017F1W`, also for `T01F0W`; it confirms the receipt, not the new state. It is sent as the last step of the connect sequence. With the protection on, the hub stops a port whose motor stays blocked for a short time (about 0.3 s, approximate) and reports it with `73` / `74` (section 4.16).

### 4.8 `4` – set speed (normal motor)

```
T 14 4 [F SSSS]A [F SSSS]B [F SSSS]C [F SSSS]D W
```

Payload: 4 × 5 characters = 20 (`0x14`), always all four ports.

| Field | Content |
|---|---|
| `F` | flag digit per port: whether the speed may be limited by the stored limit positions (`9` / `B`). Assumption: `1` = limit enabled, `0` = not limited (unverified). A protocol README uses `0` for all ports; the original app sent `1` for port A and `0` for ports C and D (port B not documented). BC2 sends `0` everywhere, which works. |
| `SSSS` | speed, sign-magnitude: `0x0000`…`0x7FFF` = forward, bit 15 set = reverse (`0x8000`…`0xFFFF`) |

Examples:

| Message | Meaning |
|---|---|
| `T14400000000000000000000W` | all ports stop |
| `T14407FFF000000000000000W` | A full forward |
| `T1440FFFF000000000000000W` | A full reverse |
| `T14403FFF000000BFFF00000W` | A half forward, C half reverse |

- The hub sends no immediate answer. `T02740xW` reports that the hub has stopped port x (section 4.16).
- The hub keeps the values until the next `4` message; there is no timeout (section 2).
- **A `4` message cancels a running position move (`3`)**, also when it drives another port. Measured 2026-12-31 (FW V1.1.0, one run per test unless noted): an all-zero message stopped a move of port A within about 0.7 s, the motor kept its position; a message that switched on port B (`T1440000003FFF0000000000W`) cancelled the move of port A as well (two runs). The hub does not resume the move, the controller has to send the target again. On the MKH6.0 every `4` message (also the all-zero stop message) cancels a running position move (verified on ports E and F, see [MKH6.0 section 3.1](MKH6.0.md#31-4--set-speed)).

### 4.9 `3` – move to position (servo)

```
T 30 3 [SSSS PPPPPPPP]A [SSSS PPPPPPPP]B [SSSS PPPPPPPP]C [SSSS PPPPPPPP]D W
```

Payload: 4 × 12 characters = 48 (`0x30`), always all four ports. Total message length 53 characters → 3 writes (20 + 20 + 13) with the default MTU.

| Field | Content |
|---|---|
| `SSSS` | move speed `0x0000`…`0x7FFF` (100 % = `0x7FFF`; original app: `0x4FFF`, BC2: 0.625); **bit 15 set = target position is positive (≥ 0)**, cleared = negative |
| `PPPPPPPP` | absolute target position (magnitude) in encoder units, relative to the zero of the volatile counter |
| idle port | `8000` + `00000000` (as sent by the original app) |

Note that the direction bit has the opposite sense to command `4` (here: set = positive).

**Idle fields stop a running motor:** a `3` message with the idle field `8000` + `00000000` for a port stops that port if it is running with a `4` message (measured 2026-12-31, FW V1.1.0, one run: B running with `4`, then a target for A with B idle: A moved, B stopped). Because a `4` message in turn cancels a position move (section 4.8), speed control on one port and position control on another cannot run at the same time with these plain messages.

**Move speed:** with the speed field `0x4FFF` a move ran at about 1.27 million units/s in both directions (measured 2026-12-31, FW V1.1.0, port A, position polled with `A`). The speed stayed constant over a move of 443 s (next paragraph).

**Range:** a target of +564,300,000 units (`T303CFFF21A288E0…W`, 950 turns with 594000 units per turn) was accepted and reached, followed by the move back to 0 (measured 2026-12-31, FW V1.1.0, port A, speed field `0x4FFF`, one run). Each direction took about 443 s; the motor came to rest 105 units before the target and 84 units past 0. Reading the position with `A` about twice per second did not disturb the move. Larger targets were not tested.

The hub sends no immediate answer. When the position move has finished, it sends **`T027300W`** (payload `00`, no port information). If the hub instead stops a port during the move (stall with the protection on, or no motor at the port), it sends `T02730xW` with the port bit x (`1`, `2`, `4`, `8`) of that port (section 4.16). On the MKH6.0 `T027300W` follows the `3` messages (50 ms to about 1.3 s), also when the target is dropped, so it means "processed" rather than "target reached" there; with several ports in one message it does not show which port is done ([MKH6.0 section 3.2](MKH6.0.md#32-3--move-to-position)). On the MKH4.0 (2026-12-31, FW V1.1.0, port A) `T027300W` marked the arrival in the two long moves (564.3 million units each): it came exactly once per move, about 443 s after the `3` message, and the first position readings after it (30 ms and 90 ms later) were within about 8200 and 1800 units of the target. In two short moves (about 130000 and 148000 units) it came 0.18 s after the `3` message. This may be the arrival as well (at least 0.10 s and 0.12 s of travel at the measured speed, plus acceleration), but the position readings logged 30 ms and 60 ms before it were still at the start, so with the transmission delays these moves are too short to decide it. After a move cancelled by a `4` message no `T027300W` was seen.

> **MKH6.0 position rules (not seen on port A of the MKH4.0, port D untested):** on the MKH6.0 (firmware V1.1.1) port F executes a `3` target only if it is higher than the last port-F target; lower or equal targets are dropped but become the new reference, an idle field does not change the reference, a `4` message resets it, and a dropped target only becomes the reference after a processing window that grows with the distance and with a lower speed field (a `3` message inside the window replaces it). A pre-message with a lower target and full port-F speed, followed by the real target at least 500 ms later, works around it. Details and the workaround: [MKH6.0 sections 3.2.1 and 3.2.2](MKH6.0.md#321-position-rules-of-port-f). These rules were observed on port F of the MKH6.0 only; on the MKH4.0 (2026-12-31, FW V1.1.0) port A executed targets lower than its previous target, so the rule did not show there. Its last port D is untested.

Examples (BC2 scale 1650 units/degree, i.e. 90° = 148500 = `0x00024414`):

| Message | Meaning |
|---|---|
| `T303CFFF00024414800000000000800000000000800000000000W` | A → +90°, speed `0x4FFF` |
| `T3038000000000004FFF00024414800000000000800000000000W` | B → −90°, speed `0x4FFF` |

Split into writes: `T303CFFF000244148000` · `00000000800000000000` · `800000000000W`.

### 4.10 `A` – read position

```
→ T02AXXW               XX = motor bitmask, e.g. T02A01W for port A
← T0A7AX±PPPPPPPPW      e.g. T0A7A1-00336153W
```

Answer payload (10 characters): motor digit (`1` = A … `4` = D), sign, 8 hex digits. The example means port A at −`0x00336153` = −3367251 units (≈ −2040° with 1650 units/degree). Several bits may be set in `XX`: the hub then sends one answer per selected port (verified on MKH6.0, 2026-12-19: `T02A03W` → `T0A7A1-0021B79DW` + `T0A7A2-00356262W`; not yet checked on an MKH4.0).

### 4.11 `8` – reset position counter

```
→ T028XXW               XX = motor bitmask, e.g. T02804W for port C
← T027800W              answer: 78 + mask
```

Sets the current position of the selected port(s) as zero (position counter 0 at the current shaft position). Seen in the calibration capture of the original app (`T02804W` for port C).

**First move after a reset lands off:** after `T02802W` (port B) the **first** following position move ended about 10° clockwise of the expected position (bench test 2026-12-18, XL motor, camera, 10 runs); the direction was always the same, independent of the direction of the preceding move, of the move speed (30 % / 63 %) and of single or repeated `T028`. Later moves were stable. 10° on the XL motor are about 16384 units (16384 / 594000 × 360° = 9.93°), i.e. one revolution of the magnetic angle sensor (section 3.3) – derived interpretation, not confirmed. Without `T028` no such offset was seen at 30 % move speed. A controller can define a new center in software instead (section 2.1).

**Answer timing:** the answer `T027800W` usually came 30–90 ms after the request; now and then it came 170–460 ms late, with the answers of repeated requests bundled (2026-12-18).

### 4.12 `2` – disconnect

```
→ T002W
← T0072W                answer 72, empty payload (verified 2026-12-31, FW V1.1.0)
```

Announces the disconnect. The controller closes the BLE link afterwards.

### 4.13 Position, limits and servo mode

- The encoder position counter is volatile (section 2). The **limit values** are stored in the hub and survive a power cycle (assumption).
- `9` sets the limits of the ports in `XX`: `T149XX` + sign + hex8 (upper limit) + sign + hex8 (lower limit) + `W`. The larger value comes first; values with an absolute value below 1000 are sent as 0. Example (limits +100000 / −100000 = `000186A0`, port A): `T14901+000186A0-000186A0W`. The answer is `T027900W` (payload always `00`, not the mask).
- `B` reads them back: `T00BW` → `T487B` + 72 characters + `W`, i.e. 8 items of sign + hex8 (4 ports × 2 values). The items are consecutive pairs per port, in port order A–D: item 2*i*−1 = maximum (upper limit), item 2*i* = minimum (lower limit) of port *i* (consistent with the MKH6.0 answer, [MKH6.0 section 3.4](MKH6.0.md#34-b--read-limits)).
- `a` writes a position value: `T0BaXX` + sign + hex8 + `W` (e.g. `T0Ba04+00000000W`), answer `7a` + 1 digit; it presumably sets the counter to the given value (unverified).
- A controller may use ±100000 units as default limits (controller-side default, not a hub value). Mapping a lever position linearly between the limits is a controller-side implementation hint.
- A **servo** is position mode (`3`) together with limits; there is no separate servo command.

### 4.14 `D` – firmware-update mode

`T00DW` → `T007DW` switches the hub to firmware-update mode. **Do not send it.** The framing changes afterwards (`G…R` instead of `T…W`), and the bootloader may need the power button held (unverified). No further details are documented.

### 4.15 `b` – motor strength / stall force

```
→ T02b32W               VV = 0x32 = 50 %
← T017b1W
```

Sets the motor strength (stall force) as a percentage, `VV` = hex2 (assumption: 0–100, range unverified). The value applies to all ports at once (there is no port mask). The answer `T017b1W` is constant and does not echo the value. The answer `7b` is also seen inside other notifications (`T017b1WT027300W`).

### 4.16 Unsolicited notifications

| Notification | Meaning |
|---|---|
| `T027300W` | position move of a `3` command finished. Payload `00`, it does not identify the port. On the MKH6.0 it follows the `3` messages, also dropped ones ([MKH6.0 section 3.2](MKH6.0.md#32-3--move-to-position)); on the MKH4.0 it came at the arrival in long moves (section 4.9). |
| `T02730xW` | a position move of port x was ended by the hub: the motor was blocked (stall protection on) or no motor is connected. x = port bit (`1` = A, `2` = B, `4` = C, `8` = D). |
| `T02740xW` | the speed output of port x was stopped by the hub, for the same reasons as `T02730xW` (blocked motor or no motor), x = port bit. Example `T027408W` = port D. A stopped port also shows up as a set bit in `C` (section 4.4). In the original app's captures `T0274…W` was seen about every 90 ms during speed control (the trigger there is not known); on the MKH6.0 `T027401W` was seen for port A without a motor, and none for driven ports E and F with motors ([MKH6.0 section 3.1](MKH6.0.md#31-4--set-speed)). |
| `T017b1W` | answer to `b` (section 4.15). |

---

## 5. Reference implementation (Python)

```python
# Mould King MKH4.0 - reference builder/parser for the ASCII "T...W" protocol.
# Re-implementation of BrickController2 MKH4.BuildMessage(), BuildSpeedPayload(),
# BuildPositionPayload() and the notification parser, plus the version rule.

CHANNELS = 4
MAX_PACKET = 20          # default ATT MTU 23 - 3 bytes header (a larger MTU allows one write)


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


def speed_message(values, flags="0000") -> str:
    """command '4': speed of all four channels"""
    return build_message("4", "".join(speed_field(v, f) for v, f in zip(values, flags)))


def position_message(targets, speed: float = 0.625) -> str:
    """command '3': target positions, None = idle channel"""
    speed_value = int(min(abs(speed), 1.0) * 0x7FFF)
    payload = ""
    for target in targets:
        if target is None:
            payload += "8000" + "00000000"
        else:
            payload += f"{speed_value | (0x8000 if target >= 0 else 0):04X}{abs(target):08X}"
    return build_message("3", payload)


def parse_version(payload: str):
    """answer payload of 'E': hardware digit, software digit, decimal edition"""
    hardware, software, edition = int(payload[0]), int(payload[1]), int(payload[2:6])
    display = f"V{edition // 100 + 1}.{edition // 10 % 10}.{edition % 10}"
    return hardware, software, edition, display


def mask(channel: int) -> str:
    """motor bitmask (bit 0 = A ... bit 3 = D) as two hex digits"""
    return f"{1 << channel:02X}"


def parse(message: str):
    """'T' + length (2) + command (2, '7X' answers request X) + payload + 'W'"""
    assert message[0] == "T" and message[-1] == "W"
    length = int(message[1:3], 16)
    command, payload = message[3:5], message[5:-1]
    assert len(payload) == length, "length field mismatch"
    return command, payload


if __name__ == "__main__":
    print(speed_message([0x7FFF, 0, 0, 0]))                    # T14407FFF000000000000000W
    print(position_message([round(90 * 1650.0), None, None, None]))
    print(build_message("A", mask(0)), build_message("8", mask(2)))  # T02A01W T02804W
    print(parse("T0A7A1-00336153W"))                           # ('7A', '1-00336153')
    print(parse_version("410012"))                             # (4, 1, 12, 'V1.1.2')
```

---

## 6. Test vectors

| Message | Direction | Parsed (command, payload) |
|---|---|---|
| `T041AABBW` | app → hub | `1`, `AABB` |
| `T01711W` | hub → app | `71`, `1` |
| `T00EW` / `T067E410012W` | request / response | `7E`, `410012` → hardware 4, edition 12 → H4.0, V1.1.2 |
| `T00CW` / `T027C02W` | request / response | `7C`, `02` → port B not connected |
| `T006W` / `T15760B0100030003+0279E999W` | request / response | `76`, `0B0100030003+0279E999` |
| `T01F1W` / `T017F1W` | request / response | `7F`, `1` → stall protection on (answer constant) |
| `T01F0W` | controller → hub | `F`, `0` → stall protection off (constructed) |
| `T02A01W` / `T0A7A1-00336153W` | request / response | `7A`, `1-00336153` → A at −3367251 |
| `T02804W` / `T027800W` | request / response | `78`, `00` |
| `T002W` / `T0072W` | request / response | `72`, empty payload → disconnect |
| `T00BW` / `T487B+000186A0-000186A0+000186A0-000186A0+000186A0-000186A0+000186A0-000186A0W` | request / response | `7B`, 8 items of sign + hex8, per port maximum then minimum (constructed) |
| `T14901+000186A0-000186A0W` | controller → hub | `9`, limits +100000 / −100000 on port A (constructed, unverified) |
| `T0Ba04+00000000W` | controller → hub | `a`, value 0 for port C (constructed, unverified) |
| `T02b32W` | controller → hub | `b`, 50 % (constructed, unverified) |
| `T14400000000000000000000W` | app → hub | `4`, all stop |
| `T303CFFF00024414800000000000800000000000800000000000W` | app → hub | `3`, A → +148500 at speed `0x4FFF` |
| `T027300W` | hub → app | `73`, `00` → position move finished |
| `T027408W` | hub → app | `74`, `08` → port D stopped by the hub |

All length fields above were checked with the reference implementation. Rows marked "constructed" were built with it and have not been seen on a real hub.

---

## 7. Hardware

Four motor ports (A–D) with encoder support for Mould King MK+ motors. Section 7.1 shows the closed housing, section 7.2 the board and the battery (own photos of the opened hub); part functions are interpretations unless stated otherwise.

### 7.1 Housing

Own photos of the closed hub; part functions are interpretations unless stated otherwise.

<table>
<tr><td align="center" valign="top"><img src="img/mkh4_housing_perspective.png" alt="Angled view of the MKH4.0 hub" width="358"></td><td align="center" valign="top"><img src="img/mkh4_housing_top.png" alt="Top view of the MKH4.0 hub with the four ports A to D" width="188"></td></tr>
<tr><td align="center" valign="top"><img src="img/mkh4_housing_side.png" alt="Long side of the MKH4.0 hub" width="189"></td><td align="center" valign="top"><img src="img/mkh4_housing_end.png" alt="End face of the MKH4.0 hub" width="325"></td></tr>
<tr><td align="center" valign="top"><img src="img/mkh4_housing_bottom.png" alt="Bottom of the MKH4.0 hub" width="184"></td><td></td></tr>
</table>

*Angled view and top view (first row), long side and end face (second row), bottom (third row). Own photos, background removed.*

- **Housing**: white lid with light-grey lower shell. The lid carries 12 hollow round studs (4 + 2 + 2 + 4 in the top view) like a brick.
- **Ports**: four 6-pin sockets (two rows of 3 pins each), two at each end of the lid. The letters `A` and `B` (one end) and `D` and `C` (other end) are moulded into the lid next to them. Plug, socket and contact numbering: [Connectors/MouldKing-H.md](../Connectors/MouldKing-H.md).
- **Micro-USB and button**: a Micro-USB socket in an oval opening in the middle of the lid with the marking `DC5V` next to it (partly mirrored in the photo), below it a square light-grey button (probably also the light pipe) with the marking `ON/OFF` and a power symbol. Small dots next to both are probably openings for LEDs or the button; not confirmed.
- **Sides**: the long side shows the grey shell and the white lid with a round pin hole and a rectangular slot near the end face. The boundary between white and grey is stepped: a diagonal step near the pin hole end and a rounded bump at the other end. The end face has three round pin holes in the white part and a plain grey part below a straight split.
- **Bottom**: grey plate with 3 x 7 anti-studs (tubes), two round recesses in the corners at one end and two at the opposite end wall (probably screw or ejector positions) and a tiny hole in one anti-stud.
- Observation only: the overall layout (brick-style lid with studs, six-pin sockets, Micro-USB and button in the middle) is similar to the other Mould King modules, e.g. the [MK6.0](MK6.0.md#81-housing-lid-on).

### 7.2 Board

<table>
<tr><td align="center" valign="top"><img src="img/mkh4_board_front.png" alt="Front (component side) of the MKH4.0 board ZN4.0RX" width="400"></td><td align="center" valign="top"><img src="img/mkh4_board_back.png" alt="Back of the MKH4.0 board ZN4.0RX" width="400"></td></tr>
</table>

*Front (left, component side) and back (right) of the board. Front: four `SA8321` in two pairs (top left and top right), the battery pads between them, push button and Micro-USB socket in the center, `PAN2025D50X` with the 16.000 MHz crystal and the wire antenna at the bottom left, `BP2A835-28A2` with the 24.000 MHz crystal at the bottom right, silkscreen `ZN4.0RX` and `2022/08/19`, two 3-pin headers in each of the four corners, red / white / black battery wires at the top edge (cut off). Back: `CC1130T`, `7333`, small SOT-23 parts, the three battery pads with the soldered red / white / black wires, the wire antenna soldered at the top. Own photos.*

| Property | Value |
|---|---|
| Board name | `ZN4.0RX` (front, along the left edge) |
| Date | `2022/08/19` (front, bottom edge) |
| 2.4 GHz chip | `PAN2025D50X` / `2430DAa`, QFN (about 8 pads per side) |
| BLE chip | `BP2A835-28A2` with the `JL` logo, SOP-8 |
| Crystals | 16.000 MHz (next to the `PAN2025D50X`), 24.000 MHz (next to the `BP2A835-28A2`) |
| Antenna | wire antenna soldered to a pad next to the `PAN2025D50X`, runs out of the board (the second chip has no antenna of its own visible) |
| Motor drivers | 4 x `SA8321` / `419`, SOP-8, two stacked pairs (probable: one H-bridge driver per port) |
| Output connectors | 4 positions (one in each corner), each with two 3-pin headers: 6 pins per port, consistent with the four ports in 7.1 |
| User interface | 1 push button, 2 SMD LEDs (next to the button and next to the Micro-USB socket) |
| Charging | Micro-USB socket |
| Battery | three pads in a row (front), the red / white / black wires are soldered to them from the back (see 7.3) |
| Back side | SOP-14, regulator and small SOT-23 parts, header solder joints, 2 mounting holes |

**Components**

| Marking | Package | Probable function |
|---|---|---|
| [`PAN2025D50X`](../Chips/PAN2025.md) / `2430DAa` | QFN | Panchip 2.4 GHz RF SoC/transceiver, same family as the `PAN2025B50X` on the [MK6.0](MK6.0.md#83-components). Interpretation, no datasheet checked |
| `JL` logo, [`BP2A835-28A2`](../Chips/BP2A835.md) | SOP-8 | interpretation: JieLi Bluetooth LE chip that provides the GATT connection described in this document (service `0xAE3A`); no datasheet found |
| [`SA8321`](../Chips/SA8321.md) / `419` | 4 x SOP-8 | probable: H-bridge motor driver, one per port (same marking as on the [MK6.0](MK6.0.md#83-components), date code `419` instead of `327`) |
| `W` logo, [`CC1130T`](../Chips/CC1130T.md), `11G0C 4A2` | SOP-14 (7 pins per side), back | same marking as on the receiver board of the [MK4.0](MK4.0.md#82-components) and the [MK6.0](MK6.0.md#83-components). Function unknown: MCU or charge/power management IC |
| `7333` | SOT-23, back | probable: 3.3 V LDO regulator |
| `J3Y` | SOT-23, back | probable: NPN transistor |
| `23AX` | SOT-23, back | unknown |
| `22F…` (2x) | SOT-23, back | unknown (the last character is hard to read) |
| `23AS` (2x) | SOT-23, back | unknown |
| `S4` | 2 x SMD diode (front and back) | probable: Schottky diode |
| a dark SMD part with a small orange mark | SOD-123 style, back, left of the `23AX` | unknown (marking not readable; may be the `J1`-like part seen on the MK6.0) |
| `103` / `102` / `101` etc. | small SMD resistors | not analysed |

<table>
<tr><td align="center" valign="top"><img src="img/mkh4_chip_pan2025.jpg" alt="Close-up of the PAN2025D50X, the 16.000 MHz crystal, the antenna wire and two SA8321" width="400"></td><td align="center" valign="top"><img src="img/mkh4_chip_bp2a835.jpg" alt="Close-up of the BP2A835-28A2 with the 24.000 MHz crystal, Micro-USB socket and two SA8321" width="400"></td></tr>
</table>

*Left: upper left part of the front with `ZN4.0RX`, `2022/08/19`, `PAN2025D50X` / `2430DAa`, the 16.000 MHz crystal, the antenna wire and two `SA8321` / `419`. Right: lower part with `BP2A835-28A2` (`JL` logo), the 24.000 MHz crystal, the Micro-USB socket, the `S4` diode and the two `SA8321` / `419` on the right. Own photos.*

Observation only: the hub carries both a Panchip 2.4 GHz chip (the same family that the other Mould King receivers use for the XN297L-style advertising link) and a JieLi chip that probably provides the GATT service. Whether the `PAN2025D50X` is used at all in the BLE-GATT mode, or serves for a different (original-remote) link, is open.

### 7.3 Battery

<img src="img/mkh4_battery.png" alt="Battery pack of the MKH4.0" height="200">

*Battery pack with the label side up; the wires leave at the left end. Own photo.*

| Property | Value |
|---|---|
| Label | `-ZN 802540`, `7.4V 600mAh`, `+241124`, `4.44Wh`, crossed-out wheelie-bin (disposal) symbol |
| Type | LiPo pouch cell pack, silver foil; the dark-green tape at the wire end probably covers a protection circuit (not opened) |
| Wires | red / white / black, soldered to the three pads of the board |

`802540` is a common pouch-cell size code (about 8 mm x 25 mm x 40 mm, probably) and `+241124` probably a production date (24-11-24). Interpretation: 7.4 V means two cells in series with the white wire as the middle tap, i.e. red = B+, white = middle tap, black = B- (same wiring as on the [MK4.0](MK4.0.md#81-board) and the [MK6.0](MK6.0.md#82-board-lid-removed); not measured).

### 7.4 Where to buy

The hub and matching motors are available from Storfinger Modellspielwaren, a German model-toy shop that also sells on eBay:

- Shop: [storfinger-spielwaren.de](http://www.storfinger-spielwaren.de/)
- eBay store: [Storfinger Modellspielwaren on eBay](https://ebay.io/m/TgKUTn)
- eBay listings:
  - [Mould King H 4.0 battery box, 4 channels, grey/white ("Hall 4.0" module)](https://ebay.io/m/oZW8ED)
  - [Mould King H L motor, spare motor with ~20 cm cable](https://ebay.io/m/w4R2yT)
  - [Mould King H M motor, spare motor with ~20 cm cable](https://ebay.io/m/YAP0AL)

---

## 8. Open questions

- Full name and piece count of model 17025 (only "excavator" in the MK+ app), and whether 17036, 17044 and 13181 (MK Plus models according to the Mould King FAQ) also contain the MKH4.0.
- Whether real hubs advertise the name prefix `YX-05` (`YX-01` is verified), and whether the minimum editions (6 / 12) are correct.
- Polarity of the speed flag digit in command `4` (assumed `1` = limit enabled).
- Meaning of the configuration blob (commands `5` / `6`), of its prefix `0B0100030003`, and the answer payload of `5`.
- Range of the motor strength in command `b` (assumed percent 0–100), and semantics of command `a`.
- Exact trigger timing of `T02730xW` / `T02740xW` (section 4.16), and why the original app's captures show `T0274…W` about every 90 ms.
- Whether the MKH6.0 port-F position rules ([MKH6.0 section 3.2.1](MKH6.0.md#321-position-rules-of-port-f)) also apply to port D of the MKH4.0 (needs a servo motor on port D). Port A accepted lower targets (section 4.9); ports B and C are untested.
- Whether command `8` accepts a bitmask with more than one port (`A` does, verified on MKH6.0), and whether `A` does so on the MKH4.0 too.
- The exact idle auto-off time (about 30 minutes, section 2).
- Whether writes with response are accepted on `0xAE3B`.
- Whether a motor running with a `4` message stops when the BLE connection drops (section 2).
- Details of the firmware-update mode (`D`).
- Whether the `JL` / `BP2A835-28A2` is really a JieLi BLE chip (no datasheet), and what the `PAN2025D50X` does in the GATT mode (the board carries only one antenna, at the `PAN2025D50X`).
- Pin assignment of the output headers and of the three battery pads (red / white / black; not measured).
- Meaning of the `22F…`, `23AX`, `23AS` SOT-23 parts and of the `CC1130T`.
- Purpose of service `0xAE30` (`0xAE01` … `0xAE10`) and of the advertised service `0xAF30`.
- Exact units per turn of the XL, L and M motors (section 3.3; only checked by eye with a camera).
- Cause of the position jumps of the M motor and of the offset after `8` (both about one sensor revolution, sections 3.3 and 4.11).
- Whether a complete message in one write (larger ATT MTU) is as reliable as 20-byte writes (2 of 8 single writes missed the target, section 1).

---

## 9. Sets with the MKH4.0

The following models can be selected in the **MK+ app** (Mould King app for the MKH motors) and contain the MKH4.0. Names and piece counts come from the Mould King online store and from the [Merlins Bricks SetDB](https://www.merlinsbricks.com/setdb/eol/brand/mouldking/) (as of 2026-11). Images: Mould King online store (product photos, © Mould King); 17025: MK+ app.

| Model | Image | Name | Pieces | Mould King | SetDB / other |
|---|---|---|---|---|---|
| 10159 | <img src="img/mkh4_set_10159.png" alt="Mould King 10159" width="80"> | Cyberpunk Mechanical Clock | 3,181 | [mouldkingcorp.com](https://mouldkingcorp.com/products/10159-cyberpunk-mechanical-clock) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-10159/) |
| 10160 | <img src="img/mkh4_set_10160.png" alt="Mould King 10160" width="80"> | Motorized Mechanical Gear Clock | 3,675 | [mouldkingcorp.com](https://mouldkingcorp.com/products/10160-motorized-mechanical-gear-clock-building-set) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-10160) |
| 17007 | <img src="img/mkh4_set_17007.png" alt="Mould King 17007" width="80"> | Liebherr LTM 11200 mobile crane (white) | 8,506 | [mouldkingcorp.com](https://mouldkingcorp.com/products/mould-king-17007-liebherr-11200-mobile-crane) | – |
| 17008 | <img src="img/mkh4_set_17008.png" alt="Mould King 17008" width="80"> | Liebherr LTM 11200 mobile crane (red) | 8,506 | [mouldkingcorp.com](https://mouldkingcorp.com/products/mould-king-17007-liebherr-11200-mobile-crane) (same page as 17007) | – |
| 17025 | <img src="img/mkh4_set_17025.png" alt="Mould King 17025" width="80"> | Excavator (white, name and image as listed in the MK+ app) | – | listed only in the [FAQ](https://mouldkingcorp.com/pages/help) as a model that requires MK Plus | – |
| 17047 | <img src="img/mkh4_set_17047.png" alt="Mould King 17047" width="80"> | Mechanical Crane C+ (mobile crane) | 2,688 | [mouldkingcorp.com](https://mouldkingcorp.com/products/17047-mechanical-crane) | [brickmo](https://www.brickmo.com/en/thematic-world/vehicles/64164/mould-king-remote-control-crane-c-17047?c=6089) |
| 17048 | <img src="img/mkh4_set_17048.png" alt="Mould King 17048" width="80"> | Liebherr R 9800 mining excavator (white), 2023 | 4,468 | [mouldkingcorp.com](https://mouldkingcorp.com/products/liebherr-r-9800-mining-excavator) (the 17048 page redirects to the 17070 page) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17048/) |
| 17049 | <img src="img/mkh4_set_17049.png" alt="Mould King 17049" width="80"> | Liebherr PR766 bulldozer | 3,568 | [mouldkingcorp.com](https://mouldkingcorp.com/products/mould-king-17049-ultimate-edition-bulldozer) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17049/) |
| 17062 | <img src="img/mkh4_set_17062.png" alt="Mould King 17062" width="80"> | Demolition excavator | 4,195 | [mouldkingcorp.com](https://mouldkingcorp.com/products/17062-rc-demolition-excavator-building-set) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17062) |
| 17070 | <img src="img/mkh4_set_17070.png" alt="Mould King 17070" width="80"> | Liebherr R 9800 mining excavator (yellow), 2024 (variant of 17048) | 4,767 | [mouldkingcorp.com](https://mouldkingcorp.com/products/liebherr-r-9800-mining-excavator) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17070/) |
| 17071 | <img src="img/mkh4_set_17071.png" alt="Mould King 17071" width="80"> | Liebherr R 9800 mining excavator (red), 2024 (variant of 17048 / 17070) | 4,767 | [mouldkingcorp.com](https://mouldkingcorp.com/products/liebherr-r-9800-mining-excavator) (same page as 17070) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17071/) |
| 17075 | <img src="img/mkh4_set_17075.png" alt="Mould King 17075" width="80"> | LTM 1110 crane truck (white) | 3,248 | [mouldkingcorp.com](https://mouldkingcorp.com/products/17075-remote-controlled-ltm-1110-crane-truck-building-set) | [Merlins Bricks](https://www.merlinsbricks.com/sets/mou-17075/) |

Notes:

- The Mould King [FAQ](https://mouldkingcorp.com/pages/help) lists the models that require the MK Plus app as 17007, 17008, 17025, 17036, 17044, 17047, 17048, 17049 and 13181. 17036 (backhoe loader), 17044 (forklift) and 13181 (plotter) are not in the app's model list above. 13181 is presumably the "2D plotter set" mentioned in the BC2 source.
- The store page of 10160 calls the included hub "**BH4.0** Power Module" (with a "BH L Motor"). This is presumably a different name for the MKH4.0.
