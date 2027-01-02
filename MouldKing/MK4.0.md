# Mould King MK4.0 – Bluetooth Protocol

> Source: [J0EK3R/brickcontroller2](https://github.com/J0EK3R/brickcontroller2) – `DeviceManagement/MouldKing/MK4.cs`, `MKBaseNibble.cs`, `Protocols/MKProtocol.cs`, `Protocols/CryptTools.cs`, `DeviceManagement/BluetoothAdvertisingDeviceHandler.cs` and the corresponding unit tests; own photos of the receiver board (section 8).
> Last updated: 2027-01-02
> AppId behaviour (sections 1, 4, 9): own tests (two phones, 2026-11-15; Connect telegram, 2026-12-23) and [discussion #6](https://github.com/J0EK3R/bluetooth-protocols/discussions/6) by pink0D.

<img src="img/mk4_image.png" alt="Mould King MK4.0 module" height="180"> <img src="img/mk4_render.png" alt="Mould King MK4.0 module (own 3D render)" height="180"> <img src="img/mk4_render_iso.png" alt="Mould King MK4.0 module (own 3D render, 3/4 view)" height="180">

*Images: first BrickController2 (`UI/Images/mk4_image.png`, MIT License), then own 3D renders (`img/mk4_render.png` top view, `img/mk4_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mk4" target="_blank" rel="noopener">3D view</a>

## Overview

| Property | Value |
|---|---|
| Device | Mould King MK4.0 receiver (e.g. board HF-XKL4.0RX) |
| Transport | **BLE advertising** (broadcast), no GATT connection |
| Direction | app → receiver only (no back channel, no battery voltage) |
| Manufacturer ID | `0xFFF0` |
| Devices per telegram | 3 (Device 1, 2, 3) |
| Channels per device | 4, one **nibble** (4 bits) each, bidirectional analog |
| Raw telegrams | Connect (8 bytes), Command (10 bytes) |
| Encoding | XN297L-compatible frame (preamble, address, CRC16, scrambling) + BLE whitening compensation |

The MK4.0 receiver is not a real BLE device but a 2.4 GHz radio receiver (XN297L-like). The phone therefore builds the advertising data so that, *after* BLE whitening, it looks exactly like an XN297L packet on air. This is why the raw telegrams from sections 2 and 3 are not visible directly; they are encoded as described in section 5.

Comparison with the original 2.4 GHz handset (layer by layer, with example frames): [MK4.0 Remote vs. BLE](MK4.0-Remote-vs-BLE.md).

---

## 1. Sequence

```
App starts advertising
        │
        ▼
 Send Connect telegram        → receiver (freshly powered on) selects Bluetooth mode
        │
        ▼
 Send Command telegram(s)     → channel values for Device 1…3
        │
        ▼
 Stop: end advertising
```

- When advertising starts, the **Connect telegram** is sent first. It puts the receiver into **Bluetooth mode** (app control) instead of **remote-control mode** (original 2.4 GHz handset). There is no real pairing, but the receiver latches the AppId of the first Connect telegram (see section 4).
- **Mode selection:** after power-on the receiver locks into the mode of the **first telegrams it receives**:
  - Connect telegram from the app → Bluetooth mode
  - telegrams from the original handset → remote-control mode (handset protocol: [MK4.0 Remote](MK4.0-Remote.md))
- The mode can only be changed again by a **power cycle**.
- A Command telegram without a preceding Connect telegram does not select Bluetooth mode: a freshly powered-on receiver did not react to about 5.5 s of Command telegrams, and accepted a Connect telegram afterwards (own test 2026-12-23, one trial).
- Afterwards the **Command telegram** carries the channel values (section 3).
- **Failsafe timeout:** if the receiver gets no valid Command telegram for about **2 s**, it stops all outputs. Connect telegrams do not reset this timer (section 2.1). The sender therefore has to transmit continuously (BLE advertising repeats the current data at every advertising interval, so this is satisfied as long as advertising is running; measured spacing and advice for stopping: section 1.3).

### 1.1 Implementation notes (BrickController2, not part of the protocol)

The following behavior is a design decision in BrickController2 and is **not required by the receiver**:

- If all channels of all three devices stay at 0 for longer than `ReconnectTimeSpan` = **3 s**, BC2 sends the Connect telegram again. This lets receivers that were power-cycled in the meantime enter Bluetooth mode without restarting the app.
- Advertising parameters: minimum interval, maximum TX power.
- Data is updated immediately on every change (loop with at least 100 ms delay), and refreshed at least every 2 s without changes.

### 1.2 Device selection on the receiver

The device slot (Device 1, 2 or 3) of an MK4.0 receiver is selected with the **push button** on the receiver. The receiver then evaluates only its two bytes in the shared Command telegram (see section 3).

- After power-on the receiver always starts as **Device 1** (the selection is not stored).
- Each button press switches to the next device: 1 → 2 → 3 → 1 → …
- The LED shows the selected device by its blink pattern:

| Device | LED pattern |
|---|---|
| 1 | blinks once per cycle |
| 2 | blinks twice per cycle |
| 3 | blinks three times per cycle |

### 1.3 Sender timing (own test, 2026-12-23)

Measured with BLE advertising from Android devices, a sniffer for the telegrams on air and a camera for the motor motion. The spacing is a property of the sender, so it matters for the other receivers controlled by BLE advertising as well.

- **Telegram spacing:** a phone (Android 12) with the minimum advertising interval sent each advertising set about every **137 ms** (median), not every 100 ms. The longest gaps between two telegrams heard by the sniffer were about 280 … 420 ms. A telegram that is on air for only about 120 ms may therefore be missed completely.
- **Stopping:** keep the neutral Command telegram on air for a while before ending advertising. If the receiver misses it, the motor only stops through the failsafe timeout after about 2 s. Comparison on MK4.0, [MK6.0](MK6.0.md) and [SCM8](../JieStar/SCM8.md), advertising ended while the motor was running:

| Neutral Command on air before the end | Neutral telegrams heard by the sniffer | Last motion 1.5 s or more after the command |
|---|---|---|
| about 120 ms (nominal) | mostly 1 (0 … 3) | 22 of 83 |
| 350 ms | mostly 2 … 3 (1 … 4) | 5 of 81 |

- 350 ms reduces late stops but does not exclude them: the sniffer heard at least two neutral telegrams in all five remaining cases. Their cause is unknown. The SCM8 also stopped late in single cases while the neutral Command simply stayed on air.
- **Parallel advertising sets:** the usable number depends on the sending device. A tablet (Android 13) allowed 5; a phone (Android 12) ran 16, its limit was not reached. A sender that needs more sets than available has to share them, which increases the gaps between the telegrams of one device.

- **Other senders** (own test 2026-12-30, sniffer on one advertising channel, so only the ratios count): a Raspberry Pi 5 with the Linux kernel advertiser (controller without extended advertising) used an advertising interval of 100 … 150 ms although 20 ms was requested, i.e. about 7 telegrams per second on the sniffer channel (155 in 21.4 s), longest gap about 305 ms; with two devices the kernel rotated its instances and the total stayed the same (156), so each device got half of it. A USB advertising stick ([ble-usb-advertiser](https://github.com/J0EK3R/ble-usb-advertiser)) with two sets sent about 39 telegrams per second per set on the same channel (1674 in 21.4 s for both), longest gap about 35 … 40 ms.

Limits: one phone, one tablet (only the number of sets), one receiver of each type. The spacing is what the sniffer heard, so telegrams it missed lengthen the gaps. The 1.5 s threshold was chosen after seeing the data; the motion times include command, camera and motor run-down delays. The 120 ms and 350 ms series were run one after the other and include runs with shared advertising sets. Other phones may behave differently.

---

## 2. Connect telegram (8 bytes, raw)

| Offset | Value | Meaning |
|---|---|---|
| 0 | `0xAD` | telegram identifier (start) |
| 1 | `AppId[0]` | app identifier byte 0 (**latched** by the receiver, section 4) |
| 2 | `AppId[1]` | app identifier byte 1 (**latched** by the receiver, section 4) |
| 3 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 4 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 5 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 6 | `0x4F` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x4F` |
| 7 | `0x52` | telegram identifier (end) |

**Purpose:** selects Bluetooth mode (app control) on a freshly powered-on receiver that has not yet received any telegrams. It also latches the AppId of this telegram (section 4); this binding is lost on power off. Once a mode is selected, it only changes after a power cycle (see section 1).

The Connect telegram is identical to that of the [MK5.0](MK5.0.md#2-connect-telegram-8-bytes-raw). The MK5.0 also uses the same Command identifiers `7D` / `82` (see [MK5.0 §9](MK5.0.md#9-open-questions)).

### 2.1 Bytes 3 … 6 and Connect telegrams to a bound receiver (own test, 2026-12-23)

An Android phone sent the raw telegrams, a sniffer recorded the telegram times, a camera the motor motion.

- **Freshly powered-on receiver:** Connect telegrams with bytes 3 … 6 = `FF FF FF FF`, `00 00 00 00` and `12 34 56 78` were all accepted, each after a power cycle and with a new AppId. The following Command telegrams with that AppId turned the motor.
- **Bound receiver:** it ignores Connect telegrams, with its own AppId (usual value, all `FF`, all `00`, single bytes changed; 3 trials each) as well as with a foreign one (3 trials). They did not start the motor and did not change its speed at the next Command telegram. A foreign Connect telegram also did not release the binding: Command telegrams with the own AppId worked directly afterwards.
- **Running motor, then only Connect telegrams:** the motor stops although Connect telegrams are still on air, so they do not reset the failsafe timer. They are not a stop command either: a neutral Command telegram stops the motor much earlier.

| Telegram after the running Command | Last motion after the first such telegram on air |
|---|---|
| Connect, own AppId, all variants | mostly 2.0 … 2.4 s, single values 1.5, 1.8 and 1.9 s (26 of 27 trials usable) |
| Connect, foreign AppId | 2.0 … 2.2 s |
| neutral Command | 0.5 … 0.7 s |

The times include the camera delay and the run-down of the motor, and the last valid Command telegram was slightly earlier; they are not the exact receiver timeout.

Limits: one receiver, device slot 1, a motor on port A only, three non-standard patterns with one trial each on the freshly powered-on receiver. Why the original values `80 80 80 4F` are used remains unknown. Senders should keep sending them.

## 3. Command telegram (10 bytes, raw)

| Offset | Content | Meaning |
|---|---|---|
| 0 | `0x7D` | telegram identifier (start) |
| 1 | `AppId[0]` | app identifier byte 0 (must match the latched AppId, section 4) |
| 2 | `AppId[1]` | app identifier byte 1 (must match the latched AppId, section 4) |
| 3 | `C0 │ C1` | Device 1: channel 0 / port A (high nibble), channel 1 / port B (low nibble) |
| 4 | `C2 │ C3` | Device 1: channel 2 / port C (high nibble), channel 3 / port D (low nibble) |
| 5 | `C0 │ C1` | Device 2: port A, port B |
| 6 | `C2 │ C3` | Device 2: port C, port D |
| 7 | `C0 │ C1` | Device 3: port A, port B |
| 8 | `C2 │ C3` | Device 3: port C, port D |
| 9 | `0x82` | telegram identifier (end) |

In general, for device `d` (0…2) and channel `c` (0…3):

```
byteOffset = 3 + d * 2 + (c / 2)
nibble     = (c even) ? high nibble : low nibble

channel 0 = port A, 1 = port B, 2 = port C, 3 = port D
```

All three devices share **one** telegram. In BrickController2 it is therefore static (`SharedTelegram`): whoever controls Device 2 always transmits the values of Device 1 and 3 as well.

Notably, the start and end identifiers are bitwise complements of each other: `0xAD + 0x52 = 0xFF`, `0x7D + 0x82 = 0xFF`. The same holds for most other MK modules (e.g. [MK6.0](MK6.0.md): `0x6D`/`0x92`, [MK3.0](MK3.0.md): `0xAA`/`0x55`), but not for the [MK3.8](MK3.8.md) (`0xB1`/`0xC1`).

### 3.1 Channel value (nibble)

| Nibble | Meaning |
|---|---|
| `0x0` | stop (not used by BC2) |
| `0x1` … `0x7` | reverse, `0x1` = slowest, `0x7` = full |
| `0x8` | **stop / neutral** (default) |
| `0x9` … `0xF` | forward, `0x9` = slowest, `0xF` = full |

Conversion from the app value `v` ∈ [-1.0 … +1.0] (7 steps per direction):

```
v ≥ +1/7  →  nibble = min(0xF, (int)(v * 7) + 8)     // 0x9 … 0xF
v ≤ -1/7  →  nibble = min(0x7, (int)(-v * 7))        // 0x1 … 0x7
else      →  nibble = 0x8                            // stop
```

Neutral Command telegram: `7D <AppId0> <AppId1> 88 88 88 88 88 88 82`.

### 3.2 Examples (AppId = `61 62`)

| Device | Channels (0, 1, 2, 3) | Raw telegram |
|---|---|---|
| 1 | 0, 0, 0, 0 | `7D 61 62 88 88 88 88 88 88 82` |
| 1 | +1, 0, 0, 0 | `7D 61 62 F8 88 88 88 88 88 82` |
| 1 | 0, +1, 0, 0 | `7D 61 62 8F 88 88 88 88 88 82` |
| 1 | -1, 0, 0, 0 | `7D 61 62 78 88 88 88 88 88 82` |
| 1 | 0, 0, 0, -1 | `7D 61 62 88 87 88 88 88 88 82` |
| 2 | +1, +1, +1, +1 | `7D 61 62 88 88 FF FF 88 88 82` |
| 3 | -1, -1, -1, -1 | `7D 61 62 88 88 88 88 77 77 82` |

---

## 4. App identifier

- Bytes 1 and 2 of both telegrams contain a **2-byte app identifier**.
- It is generated randomly on first launch and stored persistently in the app settings (`AppIdentifierService`).
- In the source code, the placeholder `APPID = 0x00` is used there initially and replaced when the device is created.
- **The receiver evaluates these bytes.** After power-on, a searching receiver **latches the AppId of the first Connect telegram** it receives. From then on it reacts only to Command telegrams carrying **that** AppId; Command telegrams with another AppId are ignored.
- **Verified (own test, 2026-11-15):** one MK4.0 and two Android phones, each running BrickController2 (each with its own random AppId). The MK4.0 reacted only to the BrickController2 instance whose Connect telegram it received first (the one that "paired" it); the Command telegrams of the other phone were ignored.
- **Reported in [discussion #6](https://github.com/J0EK3R/bluetooth-protocols/discussions/6) by pink0D:**
  - An already connected receiver does not react to further Connect telegrams with a different AppId. **Confirmed (own test, 2026-12-23):** a foreign Connect telegram had no effect on a running motor beyond the timeout, and the receiver stayed bound to its own AppId (section 2.1).
  - If one Connect telegram reaches several receivers that are all searching after power-on, **all of them** bind to that AppId (not verified by own test).
  - pink0D uses the last two bytes of the ESP32 Bluetooth MAC address as AppId in Connect and Command telegrams.
- This is **not real pairing**: there is no handshake, and the binding is **not kept over a power cycle** (own test, 2026-11-15): after power off / on the receiver is searching again and latches the AppId of the next Connect telegram it receives.
- Consequences:
  - Several phones/transmitters can control several MK4.0 receivers independently in range, even with the same device slot, as long as each receiver got the Connect telegram of its own transmitter first.
  - BrickController2 uses a random AppId per installation, so two phones normally have different AppIds.
  - The device slot (section 1.2) is a separate selection; whether it still applies in addition to the AppId is an open question (section 9).
---

## 5. Encoding into BLE advertising data

The raw telegrams are converted into the actual manufacturer data by `CryptTools.GetRfPayload()`.

### 5.1 Constants (`MKProtocol`)

| Name | Value | Interpretation |
|---|---|---|
| `ManufacturerID` | `0xFFF0` | company ID in the advertisement |
| `HeaderArray` | `71 0F 55` | XN297L preamble |
| `SeedArray` | `C1 C2 C3 C4 C5` | 5-byte RF address |
| `CTXValue1` | `0x3F` | XN297L scrambler seed |
| `CTXValue2` | `0x25` (= 37) | BLE whitening seed for advertising channel 37 |

The interpretation (XN297L, BLE channel 37) is derived and not documented in the code. It does, however, explain all constants consistently.

### 5.2 Buffer layout

```
[ headerOffset × 0x00 ][ preamble 3 ][ address 5 ][ raw telegram n ][ CRC16 2 ]
                        bit-reversed  reversed      unchanged          little endian
                                      byte order,
                                      bit-reversed
```

`headerOffset` is the number of BLE PDU bytes preceding the payload. This keeps the whitening sequence in sync with the real position on air:

| Platform | `headerOffset` | Explanation | Payload |
|---|---|---|---|
| Android, connectable | 15 | PDU header 2 + AdvA 6 + Flags 3 + AD length/type 2 + company ID 2 | 24 bytes manufacturer data |
| Android, non-connectable | 12 | no Flags AD, see [XN297L §6.1](../Chips/XN297L.md#android-with-and-without-the-flags-field) | 24 bytes manufacturer data |
| iOS | 13 | PDU header 2 + AdvA 6 + Flags 3 + AD length/type 2 | 26 bytes, as 16-bit service UUIDs |
| Windows | 15 | like Android, payload starting at offset 3 | 27 bytes |

### 5.3 Steps

1. Insert the preamble `71 0F 55` and the address in reversed order (`C5 C4 C3 C2 C1`), then **bit-reverse every byte** → `8E F0 AA A3 23 C3 43 83`.
2. Append the raw telegram unchanged.
3. Compute **CRC16-CCITT** (polynomial `0x1021`, initial value `0xFFFF`):
   - over the address in order `C5 … C1`,
   - then over the raw telegram, each byte bit-reversed,
   - bit-reverse the 16-bit result and XOR with `0xFFFF`,
   - append little endian.
4. **Scrambling 1** (`CTX = 0x3F`) over address + telegram + CRC (excluding the preamble).
5. **Scrambling 2** (`CTX = 0x25`) over the entire buffer starting at index 0.
6. Cut out length `3 + 5 + n + 2` starting at `headerOffset`.
7. Pad to the platform length: Android/Windows with `index + 1`, iOS with `0x12, 0x13, …`.

Result length: Connect 18 bytes, Command 20 bytes (before padding).

### 5.4 Whitening LFSR (7 bits)

```
init(v):  ctx = [1, v5, v4, v3, v2, v1, v0]   // bits of v, MSB first

next():   t3, t6 = ctx[3], ctx[6]
          ctx[3], ctx[2], ctx[1], ctx[0] = ctx[2], ctx[1], ctx[0], ctx[6]
          ctx[6], ctx[5] = ctx[5], ctx[4]
          ctx[4] = t3 ^ t6
          return ctx[0]

encode:   for each byte, bit 0 → bit 7: bit ^= next()
```

### 5.5 Byte-by-byte comparison: BLE packet vs. XN297L frame (Android)

AppId = `7B A7`, `headerOffset` = 15.

**How to read the tables:** each column is one byte in transmission order, each row is one view of the same packet. The coloured image shows the table with field colours (legend below each image; light and dark mode); the Markdown table under it contains the same bytes as text, with bold marking the bytes that match.

| Row | Meaning |
|---|---|
| ① | The BLE advertising packet as the phone's BLE stack assembles it, before whitening (LSB first). From PDU byte 15 on this is the manufacturer data from `GetRfPayload()` – it looks completely different from ④, because it is scrambled twice (XN297 scrambler + pre-compensated BLE whitening). |
| ② | The same packet after BLE whitening (channel 37) – the bytes the radio actually sends, LSB first. Preamble and access address are not whitened. The XN297 preamble shows up as `8E F0 AA` = `71 0F 55` with reversed bit order. |
| ③ | Row ② with every byte bit-reversed, i.e. read MSB first like an XN297L receiver does. **Bold** bytes are identical to row ④. |
| ④ | What an XN297L (the original handset chip) would transmit for this telegram with `TX_ADDR = C1 … C5`: preamble, address, telegram, CRC – scrambled, MSB first. `··` = the XN297L sends nothing there. |
| ③ = ④ | ✓ = byte matches the XN297L frame. |

The Connect and Command telegram tables below show the computation in between; their additional rows `a` … `e` (all in processing order, top to bottom) are:

| Row | Meaning |
|---|---|
| a | The raw telegram `T0 … T9` (section 3) – the only input. |
| b | The XN297L frame in clear, in LSB-first notation: preamble `71 0F 55` and address `C5 … C1` bit-reversed (`8E F0 AA`, `A3 23 C3 43 83`), telegram unchanged, then the CRC-16 (`1D 90`). |
| c | The XN297 scrambler sequence (section 5.3) – applied to address, telegram and CRC, **not** to the preamble. |
| d | The frame the radio has to send, as BLE sends it (LSB first) = b ⊕ c. Identical to row ② at PDU bytes 15 … 34. |
| e | The BLE whitening sequence W of channel 37 (section 5.4) at PDU bytes 0 … 34 – including the header bytes. |
| ① | d ⊕ e from PDU byte 15 on (pre-compensation); ② = ① ⊕ W = d; ③ and ④ as above. |

How row ① is computed from the telegram, byte by byte: section [5.6](#56-step-by-step-how-the-ble-manufacturer-data-is-computed).

Field abbreviations: `Pre` BLE preamble, `AA` access address, `Hdr` PDU header, `AdvA` advertiser address, `Flg` Flags AD, `AD` AD length/type, `CID` company ID `0xFFF0`; **Pre** XN297 preamble, **Adr** XN297 address, **T0 …** raw telegram bytes, **CRC** XN297 CRC.

The BLE part (PDU bytes 0 … 14) does not match – there is nothing to match: for the XN297L receiver it is just noise in front of its preamble `71 0F 55`. Only the *length* of this part (`headerOffset` = 15) matters for the encoding, not its content; the header values are examples (see [XN297L §6.1](../Chips/XN297L.md#61-example-ble-advertising-packet-vs-xn297l-frame)). Padding and the 3-byte BLE CRC after the XN297 CRC are omitted; the receiver stops reading after its CRC.

#### Connect telegram `AD 7B A7 80 80 80 4F 52`

![MK4.0 Connect telegram: BLE packet vs. XN297L frame](img/mk4.0_connect.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `AD` | `7B` | `A7` | `80` | `80` | `80` | `4F` | `52` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `AD` | `7B` | `A7` | `80` | `80` | `80` | `4F` | `52` | `D3` | `AB` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `90` | `DC` | `C1` | `30` | `F5` | `B1` | `5E` | `1A` | `45` | `DC` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `48` | `66` | `59` | `38` | `D1` | `7A` | `65` | `E6` | `34` | `7F` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `90` | `DC` | `C1` | `30` | `F5` | `B1` | `5E` | `1A` | `45` | `DC` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`09`** | **`3B`** | **`83`** | **`0C`** | **`AF`** | **`8D`** | **`7A`** | **`58`** | **`A2`** | **`3B`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `09` | `3B` | `83` | `0C` | `AF` | `8D` | `7A` | `58` | `A2` | `3B` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

#### Command telegram, neutral `7D 7B A7 88 88 88 88 88 88 82`

![MK4.0 Command telegram (neutral): BLE packet vs. XN297L frame](img/mk4.0_command_neutral.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **T8** | **T9** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `7D` | `7B` | `A7` | `88` | `88` | `88` | `88` | `88` | `88` | `82` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `7D` | `7B` | `A7` | `88` | `88` | `88` | `88` | `88` | `88` | `82` | `1D` | `90` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `40` | `DC` | `C1` | `38` | `FD` | `B9` | `99` | `C0` | `1E` | `F5` | `E5` | `73` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` | `F4` | `55` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `98` | `66` | `59` | `30` | `D9` | `72` | `A2` | `3C` | `6F` | `56` | `11` | `26` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `40` | `DC` | `C1` | `38` | `FD` | `B9` | `99` | `C0` | `1E` | `F5` | `E5` | `73` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`02`** | **`3B`** | **`83`** | **`1C`** | **`BF`** | **`9D`** | **`99`** | **`03`** | **`78`** | **`AF`** | **`A7`** | **`CE`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `02` | `3B` | `83` | `1C` | `BF` | `9D` | `99` | `03` | `78` | `AF` | `A7` | `CE` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 5.6 Step by step: how the BLE manufacturer data is computed

Row ① (the manufacturer data handed to the BLE stack) is computed **backwards** from the frame that has to appear on air:

```
telegram 7D 7B A7 88 … 82
   │ 1. build the frame: preamble + address + telegram + CRC   (LSB-first notation)
   │ 2. XN297 scrambler (XOR, not over the preamble)
   ▼
②  the wanted frame on air, as BLE sends it (LSB first)
   │ 3. XOR with the BLE whitening sequence W of channel 37   (pre-compensation)
   ▼
①  manufacturer data passed to the BLE stack
   │ 4. the BLE stack whitens: ① ⊕ W = ② ⊕ W ⊕ W = ②
   ▼
②  on air
```

- **① = ② ⊕ W** – this is the whole trick. W is the whitening sequence of BLE channel 37 (section 5.4, seed `0x25`) at the PDU position of each byte; the stack XORs it again when sending, so it cancels out.
- **② = ④ with the bits of every byte reversed.** BLE sends bit 0 of each byte first; an XN297L receiver reads MSB first. Row ④ is the XN297L view, row ② the BLE view of the same bits (`71` = `0111 0001` ↔ `8E` = `1000 1110`).
- **Preamble and address are bit-reversed** in step 1 (the XN297L sends them MSB first); the address is additionally in reversed byte order (`C5 … C1`, `TX_ADDR` convention). **Telegram bytes stay unchanged** – the XN297L sends payload bytes LSB first, exactly like BLE.
- The **CRC-16** is computed over address + telegram in clear (on-air form, section 5.3) and then scrambled together with them.
- The BLE header in front (PDU bytes 0 … 14) is built by the stack; only its **length** (`headerOffset` = 15) matters, so that the preamble meets W at PDU byte 15 (`W[15]` = `E3`).

All 20 bytes of the neutral Command telegram (AppId `7B A7`). "Value" is the byte in XN297L notation (MSB first, clear); the columns ④, ② and ① are identical to the rows of the table above:

| PDU byte | Field | Value | Clear (LSB first) | XN297 scrambler | ② | ④ | Whitening W | ① = ② ⊕ W |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 15 | Pre | `71` | `8E` | – | `8E` | `71` | `E3` | `6D` |
| 16 | Pre | `0F` | `F0` | – | `F0` | `0F` | `46` | `B6` |
| 17 | Pre | `55` | `AA` | – | `AA` | `55` | `E9` | `43` |
| 18 | Adr | `C5` | `A3` | `C7` | `64` | `26` | `AB` | `CF` |
| 19 | Adr | `C4` | `23` | `8D` | `AE` | `75` | `D0` | `7E` |
| 20 | Adr | `C3` | `C3` | `D2` | `11` | `88` | `9E` | `8F` |
| 21 | Adr | `C2` | `43` | `57` | `14` | `28` | `53` | `47` |
| 22 | Adr | `C1` | `83` | `A1` | `22` | `44` | `33` | `11` |
| 23 | T0 | `7D` | `7D` | `3D` | `40` | `02` | `D8` | `98` |
| 24 | T1 | `7B` | `7B` | `A7` | `DC` | `3B` | `BA` | `66` |
| 25 | T2 | `A7` | `A7` | `66` | `C1` | `83` | `98` | `59` |
| 26 | T3 | `88` | `88` | `B0` | `38` | `1C` | `08` | `30` |
| 27 | T4 | `88` | `88` | `75` | `FD` | `BF` | `24` | `D9` |
| 28 | T5 | `88` | `88` | `31` | `B9` | `9D` | `CB` | `72` |
| 29 | T6 | `88` | `88` | `11` | `99` | `99` | `3B` | `A2` |
| 30 | T7 | `88` | `88` | `48` | `C0` | `03` | `FC` | `3C` |
| 31 | T8 | `88` | `88` | `96` | `1E` | `78` | `71` | `6F` |
| 32 | T9 | `82` | `82` | `77` | `F5` | `AF` | `A3` | `56` |
| 33 | CRC | `B8` | `1D` | `F8` | `E5` | `A7` | `F4` | `11` |
| 34 | CRC | `09` | `90` | `E3` | `73` | `CE` | `55` | `26` |

---

## 6. Reference implementation (Python)

Verified against the test vectors from `CryptToolsTests.cs` (Android, `headerOffset = 15`).

```python
# Mould King MK4.0 - reference encoder for BLE advertising payloads.
# Re-implementation of BrickController2 CryptTools.GetRfPayload()
# plus the MK4.0 telegram builder.

# --- Protocol constants (MKProtocol.cs) --------------------------------------
MANUFACTURER_ID = 0xFFF0                    # company ID used for advertising
SEED   = [0xC1, 0xC2, 0xC3, 0xC4, 0xC5]     # 5-byte RF address
HEADER = [0x71, 0x0F, 0x55]                 # XN297L preamble
CTX1   = 0x3F                               # scrambler seed (address+data+CRC)
CTX2   = 0x25                               # BLE whitening seed (channel 37)


def rev8(b: int) -> int:
    """Reverse the bit order of one byte (0b00000001 -> 0b10000000)."""
    return int(f"{b:08b}"[::-1], 2)


def rev16(w: int) -> int:
    """Reverse the bit order of a 16-bit word."""
    return int(f"{w:016b}"[::-1], 2)


def crc16(seed: list[int], data: list[int]) -> int:
    """CRC16-CCITT as used by the MK protocol.

    - seed is processed in reverse order, bytes as-is
    - data is processed in forward order, each byte bit-reversed
    - result is bit-reversed and inverted
    """
    crc = 0xFFFF
    for b in list(reversed(seed)) + [rev8(x) for x in data]:
        crc ^= b << 8
        for _ in range(8):
            # shift left, apply polynomial 0x1021 when the MSB falls out
            crc = ((crc << 1) ^ 0x1021) if crc & 0x8000 else (crc << 1)
            crc &= 0xFFFF
    return rev16(crc) ^ 0xFFFF


def whitening_init(value: int) -> list[int]:
    """7-bit LFSR state: fixed 1 followed by bits 5..0 of value."""
    return [1] + [(value >> s) & 1 for s in (5, 4, 3, 2, 1, 0)]


def whitening_next(ctx: list[int]) -> int:
    """Advance the LFSR by one step and return the output bit."""
    v3, v6 = ctx[3], ctx[6]
    ctx[3], ctx[2], ctx[1], ctx[0] = ctx[2], ctx[1], ctx[0], ctx[6]
    ctx[6], ctx[5] = ctx[5], ctx[4]
    ctx[4] = v3 ^ v6
    return ctx[0]


def whitening(buf: list[int], start: int, length: int, value: int) -> None:
    """XOR buf[start:start+length] in place with the LFSR bit stream (LSB first)."""
    ctx = whitening_init(value)
    for i in range(start, start + length):
        out = 0
        for bit in range(8):
            out |= (whitening_next(ctx) ^ ((buf[i] >> bit) & 1)) << bit
        buf[i] = out


def get_rf_payload(data: list[int], header_offset: int = 15, total_len: int = 24) -> list[int]:
    """Convert a raw MK telegram into advertising manufacturer data.

    header_offset: 15 for Android/Windows (manufacturer data), 13 for iOS (service UUIDs)
    total_len:     24 on Android; remaining bytes are filled with index + 1
    """
    # leading dummy bytes keep the whitening stream aligned with the real BLE PDU
    buf = [0] * header_offset
    # preamble + address (reversed order), every byte bit-reversed
    buf += [rev8(b) for b in HEADER + SEED[::-1]]
    # raw telegram unchanged
    buf += list(data)
    # CRC16, little endian
    crc = crc16(SEED, data)
    buf += [crc & 0xFF, crc >> 8]

    # scrambling 1: address + data + CRC (skips the 3 preamble bytes)
    whitening(buf, header_offset + len(HEADER), len(SEED) + len(data) + 2, CTX1)
    # scrambling 2: pre-compensates the BLE whitening over the whole PDU
    whitening(buf, 0, len(buf), CTX2)

    out = buf[header_offset:]
    # fill up to the platform specific length (Android scheme)
    return out + [i + 1 for i in range(len(out), total_len)]


# --- MK4.0 telegram builder --------------------------------------------------
def nibble(value: float) -> int:
    """Map -1.0..+1.0 to the MK4.0 nibble (0x1..0x7 reverse, 0x8 stop, 0x9..0xF forward)."""
    if value >= 1 / 7:
        return min(0xF, int(value * 7) + 8)
    if value <= -1 / 7:
        return min(0x7, int(-value * 7))
    return 0x8


def connect_telegram(app_id: tuple[int, int]) -> list[int]:
    """Connect telegram: selects Bluetooth mode on a freshly powered-on receiver."""
    return [0xAD, app_id[0], app_id[1], 0x80, 0x80, 0x80, 0x4F, 0x52]


def command_telegram(app_id: tuple[int, int], devices: list[list[float]]) -> list[int]:
    """Command telegram for all three devices.

    devices: 3 lists with 4 channel values each (-1.0..+1.0)
    """
    t = [0x7D, app_id[0], app_id[1]]
    for channels in devices:
        # two channels per byte: even channel -> high nibble, odd channel -> low nibble
        t.append((nibble(channels[0]) << 4) | nibble(channels[1]))
        t.append((nibble(channels[2]) << 4) | nibble(channels[3]))
    t.append(0x82)
    return t


if __name__ == "__main__":
    hexs = lambda a: " ".join(f"{x:02X}" for x in a)
    # test vectors from CryptToolsTests.cs (Android)
    print(hexs(get_rf_payload([0xAD, 0x7B, 0xA7, 0x80, 0x80, 0x80, 0x4F, 0x52])))
    # -> 6D B6 43 CF 7E 8F 47 11 48 66 59 38 D1 7A 65 E6 34 7F 13 14 15 16 17 18
    print(hexs(get_rf_payload([0x7D, 0x7B, 0xA7, 0x88, 0x88, 0x88, 0x88, 0x88, 0x88, 0x82])))
    # -> 6D B6 43 CF 7E 8F 47 11 98 66 59 30 D9 72 A2 3C 6F 56 11 26 15 16 17 18
```

## 7. Test vectors

| Raw telegram | Platform | Encoded manufacturer data (`0xFFF0`) |
|---|---|---|
| `AD 7B A7 80 80 80 4F 52` (Connect) | Android | `6D B6 43 CF 7E 8F 47 11 48 66 59 38 D1 7A 65 E6 34 7F` + padding |
| `7D 7B A7 88 88 88 88 88 88 82` (Command, neutral) | Android | `6D B6 43 CF 7E 8F 47 11 98 66 59 30 D9 72 A2 3C 6F 56 11 26` + padding |
| `AD 7B A7 80 80 80 4F 52` (Connect) | iOS | `F9 08 49 22 47 BA C4 BC C3 EF 19 8A 6D B9 7A D1 7E 20` |
| `7D 7B A7 88 88 88 88 88 88 82` (Command, neutral) | iOS | `F9 08 49 22 47 BA C4 BC 13 EF 19 82 65 B1 BD 0B 25 09 94 D0` |

CRC16 of the Connect telegram above: `0xABD3`.

---

## 8. Hardware (receiver board)

<img src="img/mk4_image.png" alt="Mould King MK4.0 module" height="240">

### Housing

<table>
<tr><td align="center" valign="top"><img src="img/mk4_housing_top.png" alt="Top view of the MK4.0 housing with port labels A, B, C, D, Micro-USB socket and green light pipe" width="150"></td><td align="center" valign="top"><img src="img/mk4_housing_perspective.jpg" alt="MK4.0 housing seen at an angle, showing the top and a side with pin hole and openings" width="300"></td><td align="center" valign="top"><img src="img/mk4_housing_bottom.png" alt="Bottom of the MK4.0 housing with 3 x 7 hollow tubes and four round recesses" width="300"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk4_housing_side_left.png" alt="Left long side of the MK4.0 housing with pin hole, slot and the light/dark split" width="300"></td><td align="center" valign="top"><img src="img/mk4_housing_side_right.png" alt="Right long side of the MK4.0 housing, mirror image of the left side" width="300"></td><td align="center" valign="top"><img src="img/mk4_housing_end.png" alt="End face of the MK4.0 housing with three pin holes" width="180"></td></tr>
</table>

*Own photos of the housing. First row: top view with the port labels **A** (top left), **B** (top right), **D** (bottom left) and **C** (bottom right), the Micro-USB socket with the `DC5V` marking above it and a green light pipe (LED or button, not confirmed) below it in the center; housing at an angle; bottom with 3 × 7 hollow tubes (anti-studs) and four round recesses. Second row: the two long sides (top of the housing up, the end with the pin hole on the side where the three-hole end face is) and the end face with three pin holes. The sides show a light upper and a darker lower shell with a stepped, rounded boundary and a pin hole with a rectangular slot near the end face.*

The BC2 image at the top shows the port labels **B** (top left), **C** (top right), **A** (bottom left) and **D** (bottom right). The photos show the same clockwise order A-B-C-D, only rotated, so the port layout is identical.

Observation from the photos (not verified): every port socket has 4 pins (2 + 2). This would explain the 8 × 2-pin headers on the board (two headers per port). The pin assignment is unknown.

The 2 + 2 sockets match the LEGO Power Functions plug; plug, pin assignment and signals: [Connectors/PF.md](../Connectors/PF.md).

Part identifications from SMD markings (read from own photos of the receiver board) are best guesses unless stated otherwise.

### 8.1 Board

<table>
<tr><td align="center" valign="top"><img src="img/mk4_board_front.jpg" alt="Front side of the MK4.0 receiver board HF-XKL4.0RX" width="238"></td><td align="center" valign="top"><img src="img/mk4_board_back.jpg" alt="Back side of the MK4.0 receiver board HF-XKL4.0RX" width="216"></td></tr>
</table>

*Front (left) and back (right) of the receiver board. Front: antenna wire at the top edge, SOP-16 `2148dMC` with the 16.000 MHz crystal at the top, SOP-14 `CC1130T` at the left, push button and Micro-USB socket in the center, 2 SMD LEDs, four SOP-8 ICs, silkscreen `4.0RX` / `2020/04/12` / `HF-XKL4.0RX`, battery wires (red / white / black) at the left, 2-pin headers in the four corners. Back: silkscreen `XKL4.0RX` / `2021/03/12` / `HF-XKL4.0RX`, group of small test pads in the center. Own photos.*

| Property | Value |
|---|---|
| Board name | `HF-XKL4.0RX` (front), `XKL4.0RX` / `HF-XKL4.0RX` (back) |
| Date codes | `2020/04/12` (front), `2021/03/12` (back) |
| Antenna | single wire antenna at the top edge |
| Crystal | 16.000 MHz (HC-49/SMD) |
| User interface | 1 push button (device selection, see section 1.2), 2 SMD LEDs |
| Charging | Micro-USB socket |
| Battery | 3-wire cable red / white / black, silkscreen `B+` / `3.7V` / `B-` |
| Motor outputs | 8 × 2-pin headers: two side by side in each of the four corners (presumably one pair per output channel A–D) |
| Test pads | group of small pads in the center of the back side (possibly programming/debug); a cluster of tiny pads surrounded by a few larger solder pads |

The silkscreen suggests a 2-cell pack with a middle tap: red = `B+`, white = `3.7V` (mid tap), black = `B-` (unverified).

### 8.2 Components

| Marking | Package | Probable function |
|---|---|---|
| [`2148dMC`](../Chips/2148dMC.md) | SOP-16, next to the 16 MHz crystal and the antenna | RF transceiver / RF SoC (XN297L-compatible 2.4 GHz). Marking looks like a date/lot code only; exact part unknown |
| `W` logo, [`CC1130T`](../Chips/CC1130T.md), `L1D0C281` | SOP-14 (7 pins per side), left of the push button, above the battery pads | unknown; MCU or charge/power management IC |
| (no readable marking) | 4 × SOP-8 | H-bridge motor drivers, one per output channel |
| `2301` | 2 × SOT-23 | P-channel MOSFET (e.g. SI2301), power switching |
| `2300` | 2 × SOT-23 | N-channel MOSFET (e.g. SI2300) |
| `J3Y` | SOT-23 | NPN transistor (S8050) |
| `7333` | SOT-23 | 3.3 V LDO regulator (e.g. HT7333) |

<table>
<tr><td align="center" valign="top"><img src="img/mk4_chip_2148dmc.jpg" alt="Close-up of the SOP-16 marked 2148dMC next to the 16.000 MHz crystal" width="292"></td><td align="center" valign="top"><img src="img/mk4_chip_cc1130t.jpg" alt="Close-up of the SOP-14 marked CC1130T with two 2301 SOT-23 parts" width="220"></td></tr>
</table>

*Left: SOP-16 `2148dMC` below the 16.000 MHz crystal (an SOP-8 and a 2-pin header are visible at the bottom). Right: SOP-14 with `W` logo, `CC1130T` and `L1D0C281`, the push button and Micro-USB socket at the right, two `2301` SOT-23 parts below the IC, a `2300` at the bottom, the `2148dMC` and the crystal at the top right. Own photos.*

The 16 MHz crystal matches the reference clock of XN297L-class transceivers, which supports the protocol interpretation in section 5.1.

---

## 9. Open questions

- ~~Meaning of the constant bytes `80 80 80 4F` in the Connect telegram~~ – answered: not evaluated by the receiver, all tested values are accepted (own test 2026-12-23, section 2.1). Why these values are used is unknown.
- Whether the receiver also treats nibble value `0x0` as stop.
- ~~Whether a Command telegram received first (without a preceding Connect telegram) also selects Bluetooth mode~~ – answered: no, no reaction to about 5.5 s of Command telegrams (own test 2026-12-23, one trial, section 1).
- Exact duration of the failsafe timeout (approx. 2 s; measured with camera delay and motor run-down in section 2.1).
- Exact part numbers of the RF chip (`2148dMC`) and the `CC1130T` IC.
- Function of the white battery wire (`3.7V` mid tap?) and the test pads on the back.
- ~~Is the AppId binding lost on a power cycle?~~ – answered: yes, after power off the receiver latches the AppId of the next Connect telegram (own test, 2026-11-15, section 4).
- Does a Command telegram with a foreign AppId reset the failsafe timer (does it keep a receiver alive)? A foreign Connect telegram does not (section 2.1).
- Does the device-slot selection still apply in addition to the AppId?
- Interference with the [MK5.0](MK5.0.md), which uses identical Connect and Command identifiers.
- ~~Whether the original 2.4 GHz handset uses the same RF address `C1 … C5` and telegram format~~ – answered: no, the handset uses its own frequencies, addresses and telegrams with binding, see [MK4.0 Remote](MK4.0-Remote.md).
