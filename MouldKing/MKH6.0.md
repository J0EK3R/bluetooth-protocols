# Mould King MKH6.0 – Bluetooth Protocol

> Source: own analysis; derived from the [MKH4.0](MKH4.0.md) protocol and BrickController2 behaviour, **tested on a real MKH6.0 on 2026-12-19** (firmware V1.1.1, advertised name `YX-0227X6`, motors on ports A and B, C–F empty).
> Last updated: 2026-12-19

> **Not to be confused with the [MK6.0](MK6.0.md) module.** The MKH6.0 is a hub with a **GATT connection**, an ASCII text protocol, service `0xAE3A` and the device name prefix `YX-02` / `YX-06`. The MK6.0 is controlled via **BLE advertising** (XN297L-style telegrams, 6 channels × 3 devices). The names "H6.0" and "MK6.0" refer to different products.

<img src="img/mkh6_render.png" alt="Mould King MKH6.0 hub (own 3D render, top view)" height="140"> <img src="img/mkh6_render_iso.png" alt="Mould King MKH6.0 hub (own 3D render, 3/4 view)" height="140">

*Images: own 3D renders (`img/mkh6_render.png` top view, `img/mkh6_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mkh6" target="_blank" rel="noopener">3D view</a>

No photos of this hub exist in this repository yet.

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

> **Confidence:** the protocol is derived from the MKH4.0. The following was **verified on a real MKH6.0** (2026-12-19, V1.1.1): name prefix `YX-02`, connect sequence and handshake, `E` answer (hardware digit `6`), `C` 6-bit mask and its polarity, `4` speed (35 characters, ports A and B, direction bit 15), `3` position (77 characters, port A) and its answer, `A` motor digits `1`–`6` and multi-bit masks, the `B` answer (108 characters). Items marked (unverified) or (assumption) still need hardware confirmation, in particular driving ports E/F, `9` limits for E/F, a larger MTU and the `YX-06` variant. The real telegrams are listed in section 8.

---

## 1. Identification and GATT

The GATT layout (services `0xAE3A` / `0xAE30`, characteristics `0xAE3B` write, `0xAE3C` notify), the notification handling, the MTU remarks and the ACK byte `0x01` are identical to [MKH4.0 section 1](MKH4.0.md#1-gatt-layout) and [section 2](MKH4.0.md#2-sequence).

The hub is recognised by the advertised **name prefix** (suffix and RSSI are irrelevant):

| Name prefix | Hub |
|---|---|
| `YX-02` (verified on hardware, 2026-12-19: `YX-0227X6`) | MKH6.0 |
| `YX-06` (unverified on hardware) | MKH6.0, second variant (same protocol) |
| `YX-01`, `YX-05` (unverified on hardware) | [MKH4.0](MKH4.0.md#11-identification) |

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

Payload: 6 × 5 characters = 30 (`0x1E`), always all six ports. Flag digit and speed as in [MKH4.0 section 4.8](MKH4.0.md#48-4--set-speed-normal-motor): sign-magnitude speed, **reverse sets bit 15**, forward and zero clear it. Verified on ports A and B with flag digit `0`; the 35-character message was written as 20 + 15 bytes. Ports E and F were not driven (no motors attached, unverified).

| Message | Meaning |
|---|---|
| `T1E4000000000000000000000000000000W` | all ports stop (verified) |
| `T1E404CCC0000000000000000000000000W` | A forward, `0x4CCC` = 0.6 (verified) |
| `T1E40CCCC0000000000000000000000000W` | A reverse, `0x8000` + `0x4CCC` (verified) |
| `T1E40000004CCC00000000000000000000W` | B forward 0.6 (verified) |
| `T1E407FFF0000000000000000000000000W` | A full forward (constructed) |

### 3.2 `3` – move to position

```
T 48 3 [SSSS PPPPPPPP]A … [SSSS PPPPPPPP]F W
```

Payload: 6 × 12 characters = 72 (`0x48`). Total message length 77 characters → 4 writes with the default MTU (20 + 20 + 20 + 17), or one write with a larger MTU (unverified for the H6.0). Fields as in [MKH4.0 section 4.9](MKH4.0.md#49-3--move-to-position-servo): bit 15 of `SSSS` **set** = target ≥ 0 (opposite sense to command `4`). An idle port is `8000` + `00000000`. Verified on port A (servo, ±90°, 1650 units/degree, i.e. 90° = 148500 = `0x00024414`, speed `0x4FFF`).

| Message | Meaning |
|---|---|
| `T483CFFF00000000800000000000800000000000800000000000800000000000800000000000W` | A → 0 (centre), B–F idle (verified) |
| `T483CFFF00024414800000000000800000000000800000000000800000000000800000000000W` | A → +148500 (+90°) (verified) |
| `T4834FFF00024414800000000000800000000000800000000000800000000000800000000000W` | A → −148500 (−90°) (verified) |
| `T483800000000000800000000000800000000000800000000000800000000000800000000000W` | all six ports idle (constructed) |

When the target is reached the hub answers `T027301W` (`73` + `01`). It was observed after a move of port A only, so it is consistent with a port mask but not proven. Reading the position afterwards gave +147531 (≈ +89.4°) after +90°, −147802 (≈ −89.6°) after −90° and −759 (≈ −0.5°) after the return to the centre.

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

The consecutive-pair reading (max, min per port) gives plausible limits for every port; the interleaved reading gives ports with two equal values. The pair reading is therefore the likely layout, but it is not proven (no limits were written with `9` during the test).

---

## 4. Command table

All commands behave as described in [MKH4.0 section 4](MKH4.0.md#4-command-reference); only the sizes differ.

| Cmd | Function | MKH6.0 difference |
|---|---|---|
| `1` | handshake `T041AABBW` | answer `T01712W` (MKH4.0: `T01711W`) |
| `2` | disconnect `T002W` | none |
| `3` | position | 6 × 12 characters (verified); answer `73` + `01` after a port-A move |
| `4` | speed | 6 × 5 characters (verified on A, B) |
| `5` / `6` | write / read configuration blob | `6` answered `T0076W` (empty payload); `5` not tested |
| `8` | zero the position of the ports in `XX` | 6-bit mask |
| `9` | set limits | 6-bit mask (not tested) |
| `a` | write a position value | 6-bit mask (unverified) |
| `A` | read position | motor digit `1`–`6`; several mask bits → one answer per port (verified) |
| `b` | motor strength | none known (unverified) |
| `B` | read limits | 12 items (verified, section 3.4) |
| `C` | motor connection status / heartbeat | 6-bit mask, bit set = no motor (verified) |
| `D` | firmware-update mode (**do not send**) | see section 6 |
| `E` | version | hardware digit `6` (verified) |
| `F` | stall protection | none |

No MKH6.0-only command is known.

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

Rows marked "verified" were captured on the real hub (2026-12-19, V1.1.1, motors on A and B); rows marked "constructed" were built with the reference implementation and have not been seen on a real hub. All length fields were checked with a script.

| Message | Direction | Parsed (command, payload) |
|---|---|---|
| `T041AABBW` / `T01712W` | request / response | `71`, `2` → handshake (verified) |
| `T00EW` / `T067E610011W` | request / response | `7E`, `610011` → hardware 6, edition 11 → H6.0, V1.1.1 (verified) |
| `T006W` / `T0076W` | request / response | `76`, empty payload (verified) |
| `T01F1W` / `T017F1W` | request / response | `7F`, `1` → stall protection on (verified) |
| `T00CW` / `T027C3CW` | request / response | `7C`, `3C` → no motor on C, D, E, F (verified) |
| `T1E4000000000000000000000000000000W` | controller → hub | `4`, all six ports stop, 35 characters (verified) |
| `T1E404CCC0000000000000000000000000W` | controller → hub | `4`, A forward 0.6 (verified) |
| `T1E40CCCC0000000000000000000000000W` | controller → hub | `4`, A reverse 0.6 (verified) |
| `T1E40000004CCC00000000000000000000W` | controller → hub | `4`, B forward 0.6 (verified) |
| `T1E407FFF0000000000000000000000000W` | controller → hub | `4`, A full forward (constructed) |
| `T483CFFF00024414800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, A → +148500 (+90°), 77 characters (verified) |
| `T4834FFF00024414800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, A → −148500 (−90°) (verified) |
| `T027301W` | hub → controller | `73`, `01` → position reached (verified) |
| `T483800000000000800000000000800000000000800000000000800000000000800000000000W` | controller → hub | `3`, all idle (constructed) |
| `T02A01W` / `T0A7A1+0002404BW` | request / response | `7A`, `1+0002404B` → A at +147531 (verified) |
| `T02A03W` / `T0A7A1-0021B79DW` + `T0A7A2-00356262W` | request / responses | `7A`, A at −2209693 and B at −3498594, one answer per port (verified) |
| `T02A20W` / `T0A7A6…W` | request / response | `7A`, motor digit `6` for port F (verified; empty ports report 0 or small values) |
| `T00BW` / `T6C7B+00000000+00000000+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240+000F4240-000F4240W` | request / response | `7B`, 12 items of sign + hex8, 108 characters (verified; layout see section 3.4) |
| `T14910+000186A0-000186A0W` | controller → hub | `9`, limits +100000 / −100000 on port E (constructed) |
| `T002W` | controller → hub | `2`, disconnect (constructed) |

---

## 9. Hardware

Not documented yet – no photos of the MKH6.0 hub exist in this repository.

### 9.1 Where to buy

The hub is available from Storfinger Modellspielwaren, a German model-toy shop that also sells on eBay:

- Shop: [storfinger-spielwaren.de](http://www.storfinger-spielwaren.de/)
- eBay store: [Storfinger Modellspielwaren on eBay](https://ebay.io/m/TgKUTn)

---

## 10. Implementation notes and open questions

A controller that supports both hubs has to generalise the channel count (4 or 6), the motor masks (up to `0x20`) and the channel selector (6 instead of 4 channels), and has to decide the hub type by the name prefix (section 1).

Settled by the hardware test of 2026-12-19: name prefix `YX-02`, `C` mask polarity, 20-byte chunking of `4`, motor digits `1`–`6` of the `A` answer, multi-bit `A` masks, length of the `B` answer.

Open questions:

- Driving ports E and F with `4` / `3` (no motors were attached).
- Limits for E/F with `9` (`10` / `20`), and a proof of the `B` layout (write limits with `9`, read back with `B`).
- Whether the `73` payload encodes the port (only `01` after a port-A move seen).
- Whether a larger ATT MTU allows the 77-character position message in one write.
- The `YX-06` variant (name prefix and minimum edition 14).
- The minimum edition 7 for `YX-02`.
- Polarity of the speed flag digit in command `4` (`0` works).
- Meaning of the handshake answer `2` and of the empty `6` answer.
- Whether any MKH6.0-only command exists (none known).
