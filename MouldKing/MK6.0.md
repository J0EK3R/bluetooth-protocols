# Mould King MK6.0 – Bluetooth Protocol

> Source: [J0EK3R/brickcontroller2](https://github.com/J0EK3R/brickcontroller2) – `DeviceManagement/MouldKing/MK6.cs`, `MKBaseByte.cs`, `MouldKing.cs`, `Protocols/MKProtocol.cs`, `Protocols/CryptTools.cs`, `DeviceManagement/BluetoothAdvertisingDeviceHandler.cs`, the platform `MKPlatformService.cs` files and `MouldKingMK6DatagramTests.cs`; own photos of the opened module (section 8).
> Last updated: 2026-12-23
> AppId behaviour (sections 1, 4, 9): [discussion #6](https://github.com/J0EK3R/bluetooth-protocols/discussions/6) by pink0D, **partly verified by own test** (2026-12-23, one receiver).

*Not to be confused with the [MKH6.0](MKH6.0.md) hub (GATT connection, ASCII protocol).*

<img src="img/mk6_image.png" alt="Mould King MK6.0 module" height="180"> <img src="img/mk6_render.png" alt="Mould King MK6.0 module (own 3D render)" height="180"> <img src="img/mk6_render_iso.png" alt="Mould King MK6.0 module (own 3D render, 3/4 view)" height="180">

*Images: first BrickController2 (`UI/Images/mk6_image.png`, MIT License), then own 3D renders (`img/mk6_render.png` top view, `img/mk6_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mk6" target="_blank" rel="noopener">3D view</a>

## Overview

| Property | Value |
|---|---|
| Device | Mould King MK6.0 module (6-port receiver) |
| Transport | **BLE advertising** (broadcast), no GATT connection |
| Direction | app → receiver only (no back channel, no battery voltage) |
| Manufacturer ID | `0xFFF0` |
| Devices | 3 slots (Device 1, 2, 3), **one telegram per device** |
| Channels per device | 6 (port A … F), one **byte** each, bidirectional analog |
| Raw telegrams | Connect (8 bytes), Command (10 bytes) |
| Encoding | XN297L-compatible frame + BLE whitening compensation, identical to [MK4.0](MK4.0.md#5-encoding-into-ble-advertising-data) (see [XN297L](../Chips/XN297L.md)) |

The MK6.0 uses the same radio layer as the MK4.0: the phone builds the advertising data so that, after BLE whitening, an XN297L frame (preamble `71 0F 55`, address `C1 … C5`, CRC16, scrambler) appears on air. Only the raw telegrams differ.

### Differences to MK4.0 at a glance

| Topic | MK4.0 | MK6.0 |
|---|---|---|
| Channels per device | 4 | **6** |
| Channel resolution | 4-bit nibble, 7 steps per direction | **8-bit byte**, 128 steps per direction |
| Neutral value | `0x8` | `0x80` |
| Telegram per device | one **shared** telegram for all 3 devices | **separate** telegram per device |
| Device in telegram | byte position | **telegram identifier** (`0x61` / `0x62` / `0x63`) |
| Connect telegram | `AD … 80 80 80 4F 52` | `6D … 80 80 80 80 92` |
| Advertisers in BC2 | one shared | **one per device** |

---

## 1. Sequence

```
App starts advertising
        │
        ▼
 Send Connect telegram        → receiver (freshly powered on) selects Bluetooth mode
        │
        ▼
 Send Command telegram(s)     → channel values for ONE device (1, 2 or 3)
        │
        ▼
 Stop: end advertising
```

- When advertising starts, the **Connect telegram** is sent first. It puts the receiver into **Bluetooth mode** (app control) instead of remote-control mode. There is no real pairing, but the receiver binds to the AppId of the first Connect telegram (see section 4).
- Afterwards the **Command telegram** of the respective device carries its six channel values (section 3).
- The sender has to transmit continuously; BLE advertising repeats the current data at every advertising interval. Measured telegram spacing and how long to keep the neutral Command on air before stopping: [MK4.0 §1.3](MK4.0.md#13-sender-timing-own-test-2026-12-23).

Verified by own test (2026-12-23, one receiver, details in section 2.1):

- **Connect telegram needed after power-on:** a freshly powered-on receiver did not react to about 5.5 s of Command telegrams without a Connect telegram (one trial).
- **Failsafe timeout:** without valid Command telegrams the receiver stops the motor by itself after about 2 s. Connect telegrams do not reset this timer.

The choice between Bluetooth mode and remote-control mode (first telegram after power-on wins, change only by power cycle) is documented for the [MK4.0](MK4.0.md#1-sequence). The same behaviour is **expected but not verified** for the MK6.0 with an original handset (see section 9).

### 1.1 Implementation notes (BrickController2, not part of the protocol)

The following behaviour is a design decision in BrickController2 and is **not required by the receiver**:

- Each MK6.0 device (Device 1, 2, 3) gets its **own** `BluetoothAdvertisingDeviceHandler` and therefore its own advertising set (comment in `MK6.cs`: *needs a BluetoothAdvertiser per module*). Controlling three MK6.0 devices means three advertisers running in parallel.
- If all channels of a device stay at 0 for longer than `ReconnectTimeSpan` = **3 s**, BC2 sends the Connect telegram again (lets a receiver that was power-cycled re-enter Bluetooth mode).
- Advertising parameters: minimum interval, maximum TX power.
- Data is updated immediately on every change (loop with at least 100 ms delay) and refreshed at least every 2 s without changes.
- In the app the devices appear as `MK 6.0 Device 1` … `MK 6.0 Device 3`; device addresses are the strings `Device1`, `Device2`, `Device3` (no real BLE address).

### 1.2 Device selection on the receiver

The device slot (Device 1, 2 or 3) of an MK6.0 receiver is selected with the **push button** on the receiver, the same way as on the [MK4.0](MK4.0.md#12-device-selection-on-the-receiver). The receiver then evaluates only the Command telegram with the matching identifier (`0x61`, `0x62` or `0x63`).

- After power-on the receiver always starts as **Device 1** (the selection is not stored).
- Each button press switches to the next device: 1 → 2 → 3 → 1 → …
- The LED shows the selected device by its blink pattern:

| Device | Telegram identifier | LED pattern |
|---|---|---|
| 1 | `0x61` | blinks once per cycle |
| 2 | `0x62` | blinks twice per cycle |
| 3 | `0x63` | blinks three times per cycle |

---

## 2. Connect telegram (8 bytes, raw)

| Offset | Value | Meaning |
|---|---|---|
| 0 | `0x6D` | telegram identifier (start) |
| 1 | `AppId[0]` | app identifier byte 0 (latched by the receiver, reported, section 4) |
| 2 | `AppId[1]` | app identifier byte 1 (latched by the receiver, reported, section 4) |
| 3 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 4 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 5 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 6 | `0x80` | not evaluated by the receiver for binding (any value accepted, own test 2026-12-23, section 2.1); send `0x80` |
| 7 | `0x92` | telegram identifier (end) |

The Connect telegram is the same for all three device slots. Start and end identifier are bitwise complements: `0x6D + 0x92 = 0xFF`.

Compared to the MK4.0 (`AD … 80 80 80 4F 52`) the bytes 3 … 6 are all `0x80` – which looks like the neutral value of four channels. Whether this is a coincidence is unknown. They do not act as channel values: on a bound receiver the motor on port A did not move during Connect telegrams with other values (section 2.1).

### 2.1 Bytes 3 … 6 and Connect telegrams to a bound receiver (own test, 2026-12-23)

Same setup as for the [MK4.0](MK4.0.md#21-bytes-3--6-and-connect-telegrams-to-a-bound-receiver-own-test-2026-12-23): an Android phone sent the raw telegrams, a sniffer recorded the telegram times, a camera the motor motion.

- **Freshly powered-on receiver:** Connect telegrams with bytes 3 … 6 = `FF FF FF FF`, `00 00 00 00` and `12 34 56 78` were all accepted, each after a power cycle and with a new AppId. The following Command telegrams with that AppId turned the motor.
- **Bound receiver:** it ignores Connect telegrams, with its own AppId (`80 80 80 80`, all `FF`, all `00`, each byte alone `FF`; 3 trials each) as well as with a foreign one (3 trials). They did not start the motor. A foreign Connect telegram also did not release the binding: Command telegrams with the own AppId worked afterwards.
- **Running motor, then only Connect telegrams:** the motor stops although Connect telegrams are still on air, so they do not reset the failsafe timer. They are not a stop command either: a neutral Command telegram stops the motor much earlier.

| Telegram after the running Command | Last motion after the first such telegram on air |
|---|---|
| Connect, own AppId, all variants | 1.65 … 1.90 s |
| Connect, foreign AppId | 1.65 … 1.83 s |
| neutral Command | 0.70 … 0.79 s |

The times include the camera delay and the run-down of the motor, and the last valid Command telegram was slightly earlier; they are not the exact receiver timeout.

Limits: one receiver, device slot 1, a motor on port A only, three non-standard patterns with one trial each on the freshly powered-on receiver. An effect on the motor speed was not measurable. Why the original values `80 80 80 80` are used remains unknown. Senders should keep sending them.

---

## 3. Command telegram (10 bytes, raw)

| Offset | Content | Meaning |
|---|---|---|
| 0 | `0x61` / `0x62` / `0x63` | telegram identifier (start) = Device 1 / 2 / 3 |
| 1 | `AppId[0]` | app identifier byte 0 (must match the latched AppId, reported, section 4) |
| 2 | `AppId[1]` | app identifier byte 1 (must match the latched AppId, reported, section 4) |
| 3 | `CH0` | channel 0 / port A |
| 4 | `CH1` | channel 1 / port B |
| 5 | `CH2` | channel 2 / port C |
| 6 | `CH3` | channel 3 / port D |
| 7 | `CH4` | channel 4 / port E |
| 8 | `CH5` | channel 5 / port F |
| 9 | `0x9E` / `0x9D` / `0x9C` | telegram identifier (end) = `0xFF − start` |

In general, for device `d` (1 … 3) and channel `c` (0 … 5):

```
start      = 0x60 + d          // 0x61, 0x62, 0x63
end        = 0xFF - start      // 0x9E, 0x9D, 0x9C
byteOffset = 3 + c
```

Unlike the MK4.0 there is **no shared telegram**: each device sends only its own values, so controlling Device 2 does not touch Device 1 or 3 (verified by the unit test `TryGetTelegram_CommandDatagram_InstanceInteraction`).

Port letters A … F are the default MK channel letters in BC2 (`DeviceChannelLabel._mkDefaultChannelLetters`). In the BC2 channel selector the ports are arranged as 1/3/5 on the left side and 0/2/4 on the right side of the module image (bottom to top).

### 3.1 Channel value (byte)

| Byte | Meaning |
|---|---|
| `0x00` | full reverse |
| `0x01` … `0x7F` | reverse, decreasing speed |
| `0x80` | **stop / neutral** (default) |
| `0x81` … `0xFE` | forward, increasing speed |
| `0xFF` | full forward |

Conversion from the app value `v` ∈ [-1.0 … +1.0] (`MKBaseByte.SetOutput_AnalogChannel`, float → byte by truncation):

```
v > 0   →  byte = min(0xFF, 0x80 + v * 0x80)     // 0x80 … 0xFF
v < 0   →  byte = max(0x00, 0x80 - (-v) * 0x80)  // 0x00 … 0x80
v = 0   →  byte = 0x80                           // stop
```

Values outside [-1.0 … +1.0] are clamped before conversion. Because of the truncation the mapping is slightly asymmetric for small values (e.g. `+0.01` → `0x81`, `-0.01` → `0x7E`). The forward range ends at `0xFF` (= 127 steps), the reverse range at `0x00` (= 128 steps).

| `v` | +1.0 | +0.5 | +0.25 | 0 | −0.5 | −1.0 |
|---|---|---|---|---|---|---|
| byte | `FF` | `C0` | `A0` | `80` | `40` | `00` |

Neutral Command telegram for Device 1: `61 <AppId0> <AppId1> 80 80 80 80 80 80 9E`.

### 3.2 Examples (AppId = `7B A7`)

| Device | Channels (A … F) | Raw telegram |
|---|---|---|
| 1 | 0, 0, 0, 0, 0, 0 | `61 7B A7 80 80 80 80 80 80 9E` |
| 1 | +1, 0, 0, 0, 0, 0 | `61 7B A7 FF 80 80 80 80 80 9E` |
| 1 | 0, 0, 0, 0, 0, −1 | `61 7B A7 80 80 80 80 80 00 9E` |
| 1 | +0.5, −0.5, 0, 0, 0, 0 | `61 7B A7 C0 40 80 80 80 80 9E` |
| 2 | +1, +1, +1, +1, +1, +1 | `62 7B A7 FF FF FF FF FF FF 9D` |
| 3 | −1, −1, −1, −1, −1, −1 | `63 7B A7 00 00 00 00 00 00 9C` |

---

## 4. App identifier

- Bytes 1 and 2 of both telegrams contain the same **2-byte app identifier** as for the MK4.0 (random, generated on first launch, stored in the app settings; placeholder `APPID = 0x00` in the source code is replaced when the device is created).
- **Reported in [discussion #6](https://github.com/J0EK3R/bluetooth-protocols/discussions/6) by pink0D (2026-11-15):** the receiver evaluates these bytes.
  - After power-on, a searching receiver latches the AppId of the first Connect telegram it receives and afterwards reacts only to Command telegrams with that AppId. Own test (2026-12-23): the receiver accepts the AppId of the Connect telegram; that it ignores Command telegrams with a foreign AppId is **not yet verified**.
  - An already connected receiver does not react to further Connect telegrams with a different AppId. **Confirmed (own test, 2026-12-23):** a foreign Connect telegram had no effect on a running motor beyond the timeout, and Command telegrams with the own AppId still worked afterwards (section 2.1).
  - If one Connect telegram reaches several searching receivers, all of them bind to that AppId (not verified by own test).
  - pink0D uses the last two bytes of the ESP32 Bluetooth MAC address as AppId in Connect and Command telegrams.
- This is not real pairing (no handshake). The binding is **lost on a power cycle** (own test, 2026-12-23): after each of three power cycles the receiver accepted a Connect telegram with a new AppId. The [MK4.0](MK4.0.md#4-app-identifier) behaves the same.
- That Command telegrams with a foreign AppId are ignored was **verified by own test for the MK4.0** (2026-11-15, [MK4.0 section 4](MK4.0.md#4-app-identifier)); for the MK6.0 it is still to be verified.
- If confirmed, several phones can control several MK6.0 receivers independently in range, even with the same device slot. BrickController2 uses a random AppId per installation.
---

## 5. Encoding into BLE advertising data

Identical to the MK4.0 – see [MK4.0 §5](MK4.0.md#5-encoding-into-ble-advertising-data) and [XN297L §6](../Chips/XN297L.md#6-emulation-with-other-radios). Summary:

| Item | Value |
|---|---|
| Preamble | `71 0F 55` |
| RF address (`TX_ADDR`) | `C1 C2 C3 C4 C5` (on air `C5 … C1`) |
| CRC | CRC-16/CCITT, init `0xFFFF`, over address + telegram (bit-reversed), little endian in the buffer |
| Scrambling 1 | `CTX = 0x3F` (XN297L scrambler) over address + telegram + CRC |
| Scrambling 2 | `CTX = 0x25` (BLE whitening, channel 37) over the whole buffer |
| `headerOffset` / length | Android 15 (12 without Flags, see [XN297L §6.1](../Chips/XN297L.md#android-with-and-without-the-flags-field)) / 24 bytes (padding `index + 1`), iOS 13 / 26 bytes (padding `0x12, 0x13, …`), Windows 15 / 27 bytes |

Result length before padding: Connect 18 bytes, Command 20 bytes – the same as for the MK4.0, so all MK6.0 telegrams fit into one advertisement.

### 5.1 Byte-by-byte comparison: BLE packet vs. XN297L frame (Android)

AppId = `7B A7`, `headerOffset` = 15. Same layout as [MK4.0 §5.5](MK4.0.md#55-byte-by-byte-comparison-ble-packet-vs-xn297l-frame-android).

**How to read the tables:** each column is one byte in transmission order, each row is one view of the same packet. The coloured image shows the table with field colours (legend below each image; light and dark mode); the Markdown table under it contains the same bytes as text, with bold marking the bytes that match.

| Row | Meaning |
|---|---|
| ① | The BLE advertising packet as the phone's BLE stack assembles it, before whitening (LSB first). From PDU byte 15 on this is the manufacturer data from `GetRfPayload()` – it looks completely different from ④, because it is scrambled twice (XN297 scrambler + pre-compensated BLE whitening). |
| ② | The same packet after BLE whitening (channel 37) – the bytes the radio actually sends, LSB first. Preamble and access address are not whitened. The XN297 preamble shows up as `8E F0 AA` = `71 0F 55` with reversed bit order. |
| ③ | Row ② with every byte bit-reversed, i.e. read MSB first like an XN297L receiver does. **Bold** bytes are identical to row ④. |
| ④ | What an XN297L (the original handset chip) would transmit for this telegram with `TX_ADDR = C1 … C5`: preamble, address, telegram, CRC – scrambled, MSB first. `··` = the XN297L sends nothing there. |
| ③ = ④ | ✓ = byte matches the XN297L frame. |

The tables below show the computation in between; their additional rows `a` … `e` (all in processing order, top to bottom) are:

| Row | Meaning |
|---|---|
| a | The raw telegram `T0 …` – the only input. |
| b | The XN297L frame in clear, in LSB-first notation: preamble `71 0F 55` and address `C5 C4 C3 C2 C1` bit-reversed (`8E F0 AA`, `A3 23 C3 43 83`), telegram unchanged, then the CRC-16 (bit-reversed form of the CRC in section 5). |
| c | The XN297 scrambler sequence (`CTX = 0x3F`) – applied to address, telegram and CRC, **not** to the preamble. |
| d | The frame the radio has to send, as BLE sends it (LSB first) = b ⊕ c. Identical to row ② from PDU byte 15 on. |
| e | The BLE whitening sequence W of channel 37 (`CTX = 0x25`) at PDU bytes 0 … end of the frame – including the header bytes. |
| ① | d ⊕ e from PDU byte 15 on (pre-compensation); ② = ① ⊕ W = d; ③ and ④ as above. |

Field abbreviations: `Pre` BLE preamble, `AA` access address, `Hdr` PDU header, `AdvA` advertiser address, `Flg` Flags AD, `AD` AD length/type, `CID` company ID `0xFFF0`; **Pre** XN297 preamble, **Adr** XN297 address, **T0 …** raw telegram bytes, **CRC** XN297 CRC.

The BLE part (PDU bytes 0 … 14) does not match – there is nothing to match: for the XN297L receiver it is just noise in front of its preamble `71 0F 55`. Only the *length* of this part (`headerOffset` = 15) matters for the encoding, not its content; the header values are examples (see [XN297L §6.1](../Chips/XN297L.md#61-example-ble-advertising-packet-vs-xn297l-frame)). Padding and the 3-byte BLE CRC after the XN297 CRC are omitted; the receiver stops reading after its CRC.

#### Connect telegram `6D 7B A7 80 80 80 80 92`

![MK6.0 Connect telegram: BLE packet vs. XN297L frame](img/mk6.0_connect.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `6D` | `7B` | `A7` | `80` | `80` | `80` | `80` | `92` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `6D` | `7B` | `A7` | `80` | `80` | `80` | `80` | `92` | `AE` | `8A` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `50` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `DA` | `38` | `FD` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `88` | `66` | `59` | `38` | `D1` | `7A` | `AA` | `26` | `49` | `5E` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `50` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `DA` | `38` | `FD` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`0A`** | **`3B`** | **`83`** | **`0C`** | **`AF`** | **`8D`** | **`89`** | **`5B`** | **`1C`** | **`BF`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `0A` | `3B` | `83` | `0C` | `AF` | `8D` | `89` | `5B` | `1C` | `BF` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

#### Command telegram, Device 1 neutral `61 7B A7 80 80 80 80 80 80 9E`

![MK6.0 Command telegram (Device 1, neutral): BLE packet vs. XN297L frame](img/mk6.0_command_dev1_neutral.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **T8** | **T9** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `61` | `7B` | `A7` | `80` | `80` | `80` | `80` | `80` | `80` | `9E` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `61` | `7B` | `A7` | `80` | `80` | `80` | `80` | `80` | `80` | `9E` | `59` | `09` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `5C` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `C8` | `16` | `E9` | `A1` | `EA` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` | `F4` | `55` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `84` | `66` | `59` | `38` | `D1` | `7A` | `AA` | `34` | `67` | `4A` | `55` | `BF` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `5C` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `C8` | `16` | `E9` | `A1` | `EA` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`3A`** | **`3B`** | **`83`** | **`0C`** | **`AF`** | **`8D`** | **`89`** | **`13`** | **`68`** | **`97`** | **`85`** | **`57`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `3A` | `3B` | `83` | `0C` | `AF` | `8D` | `89` | `13` | `68` | `97` | `85` | `57` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Compared to the MK4.0 tables, PDU bytes 0 … 22 (BLE header, XN297 preamble and address) are identical; only the telegram bytes and the CRC differ.

---

## 6. Reference implementation (Python)

Encoder part identical to the MK4.0 reference; verified against the MK4.0 test vectors from `CryptToolsTests.cs` (Android and iOS) before generating the MK6.0 vectors in section 7.

```python
# Mould King MK6.0 - reference encoder for BLE advertising payloads.
# Re-implementation of BrickController2 CryptTools.GetRfPayload()
# plus the MK6.0 telegram builder.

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


def get_rf_payload(data: list[int], platform: str = "android") -> list[int]:
    """Convert a raw MK telegram into advertising data.

    platform "android": header_offset 15, 24 bytes, padding index + 1
    platform "ios":     header_offset 13, 26 bytes, padding 0x12, 0x13, ...
    """
    header_offset, total_len = (13, 26) if platform == "ios" else (15, 24)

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
    # fill up to the platform specific length
    if platform == "ios":
        return out + [0x12 + i for i in range(total_len - len(out))]
    return out + [i + 1 for i in range(len(out), total_len)]


# --- MK6.0 telegram builder --------------------------------------------------
def channel_byte(value: float) -> int:
    """Map -1.0..+1.0 to the MK6.0 channel byte (0x00 full reverse, 0x80 stop, 0xFF full forward).

    Mirrors MKBaseByte.SetOutput_AnalogChannel() including the float->byte truncation.
    """
    value = max(-1.0, min(1.0, value))          # CutOutputValue()
    if value < 0:
        return int(max(0x00, 0x80 - min(0x80, -value * 0x80)))
    if value > 0:
        return int(min(0xFF, 0x80 + min(0x80, value * 0x80)))
    return 0x80


def connect_telegram(app_id: tuple[int, int]) -> list[int]:
    """Connect telegram: selects Bluetooth mode on a freshly powered-on receiver."""
    return [0x6D, app_id[0], app_id[1], 0x80, 0x80, 0x80, 0x80, 0x92]


def command_telegram(app_id: tuple[int, int], device: int, channels: list[float]) -> list[int]:
    """Command telegram for ONE device.

    device:   1, 2 or 3 (receiver slot)
    channels: 6 channel values (-1.0..+1.0) for ports A..F
    """
    start = 0x60 + device           # 0x61 / 0x62 / 0x63
    end = 0xFF - start              # 0x9E / 0x9D / 0x9C (bitwise complement)
    return [start, app_id[0], app_id[1]] + [channel_byte(v) for v in channels] + [end]


if __name__ == "__main__":
    hexs = lambda a: " ".join(f"{x:02X}" for x in a)
    app = (0x7B, 0xA7)
    print(hexs(get_rf_payload(connect_telegram(app))))
    # -> 6D B6 43 CF 7E 8F 47 11 88 66 59 38 D1 7A AA 26 49 5E 13 14 15 16 17 18
    print(hexs(get_rf_payload(command_telegram(app, 1, [0] * 6))))
    # -> 6D B6 43 CF 7E 8F 47 11 84 66 59 38 D1 7A AA 34 67 4A 55 BF 15 16 17 18
```

---

## 7. Test vectors

AppId = `7B A7` (same as the MK4.0 vectors). Generated with the reference implementation above; BC2 has no encoded MK6.0 vectors in `CryptToolsTests.cs`.

| Raw telegram | CRC16 | Platform | Encoded data (`0xFFF0`) |
|---|---|---|---|
| `6D 7B A7 80 80 80 80 92` (Connect) | `0x8AAE` | Android | `6D B6 43 CF 7E 8F 47 11 88 66 59 38 D1 7A AA 26 49 5E` + padding |
| | | iOS | `F9 08 49 22 47 BA C4 BC 03 EF 19 8A 6D B9 B5 11 03 01` + padding |
| `61 7B A7 80 80 80 80 80 80 9E` (Device 1, neutral) | `0x0959` | Android | `6D B6 43 CF 7E 8F 47 11 84 66 59 38 D1 7A AA 34 67 4A 55 BF` + padding |
| | | iOS | `F9 08 49 22 47 BA C4 BC 0F EF 19 8A 6D B9 B5 03 2D 15 D0 49` + padding |
| `62 7B A7 80 80 80 80 80 80 9D` (Device 2, neutral) | `0x4FAB` | Android | `6D B6 43 CF 7E 8F 47 11 87 66 59 38 D1 7A AA 34 67 49 A7 F9` + padding |
| | | iOS | `F9 08 49 22 47 BA C4 BC 0C EF 19 8A 6D B9 B5 03 2D 16 22 0F` + padding |
| `63 7B A7 80 80 80 80 80 80 9C` (Device 3, neutral) | `0x7205` | Android | `6D B6 43 CF 7E 8F 47 11 86 66 59 38 D1 7A AA 34 67 48 09 C4` + padding |
| | | iOS | `F9 08 49 22 47 BA C4 BC 0D EF 19 8A 6D B9 B5 03 2D 17 8C 32` + padding |

Padding: Android `13 14 15 …` (Connect) / `15 16 17 18` (Command); iOS `12 13 14 …`.

The first 8 encoded bytes (preamble + address) are identical for all MK telegrams of one platform, since they do not depend on the telegram.

---

## 8. Hardware

The module has a transparent (smoke-grey) lid, so the board is visible from the top. The push button and LED are used for device selection (see section 1.2). Sections 8.1 (housing) and 8.2 (board without housing) are based on own photos; part functions are best guesses (interpretation) unless stated otherwise.

The BC2 image shows the board in a transparent housing with six output connectors (three on each side) and a USB socket at the bottom.

<img src="img/mk6_image.png" alt="Mould King MK6.0 module" height="300">

### 8.1 Housing (lid on)

<table>
<tr><td align="center" valign="top"><img src="img/mk6_housing_top.png" alt="Top view of the MK6.0 module through the smoky transparent lid, with the Mould King logo button and the ports A to F" width="190"></td><td align="center" valign="top"><img src="img/mk6_housing_perspective.jpg" alt="Angled view of the MK6.0 module showing the housing shape" width="325"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk6_housing_side.png" alt="Long side of the MK6.0 module: dark lower body with two cross-shaped axle holes, transparent lid strip on top" width="340"></td><td align="center" valign="top"><img src="img/mk6_housing_end.png" alt="End face of the MK6.0 module: three Technic holes in the dark lower body and three in the transparent lid" width="270"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk6_housing_bottom.png" alt="Bottom of the MK6.0 module with 4 x 6 hollow tubes, corner recesses and end tabs" width="190"></td><td></td></tr>
</table>

*Top row: top view through the lid (left) and angled view (right). Top view: transparent Mould King logo button at the top end, six output sockets (three per long side, each with two rows of 3 pins) labelled F / E, D / C and B / A from top to bottom (letters moulded into the lid sides), 12 rings in the lid, push button and Micro-USB socket `HF-XN6.0RX` at the bottom edge, board label `JM6.0R` printed twice. Middle row: long side (dark lower body with a cross-shaped axle hole near each end and the transparent lid strip on top, lid at the top of the picture) and end face (three Technic holes in the lower body, three more in the lid). Bottom row: underside with 4 x 6 hollow tubes, four round corner recesses and a notched tab at each end. The housing is 5 x 9 studs in plan (counted from the tube grid) and about 4 bricks high. Own photos.*

The lid carries round openings (brick-stud style) above the board and the end walls have round openings, so the module can be mounted on bricks. Interpretation, not confirmed: the six sockets are the six motor/light outputs A-F.

Connectors: the 3 + 3 sockets have the same style as the Mould King H port ([Connectors/MouldKing-H.md](../Connectors/MouldKing-H.md)); the PF plug and its signals: [Connectors/PF.md](../Connectors/PF.md).

### 8.2 Board (lid removed)

<table>
<tr><td align="center" valign="top"><img src="img/mk6_board_front.png" alt="Front (component side) of the MK6.0 board JM6.0R" width="520"></td><td align="center" valign="top"><img src="img/mk6_board_back.png" alt="Back of the MK6.0 board HF-XN6.0RX" width="520"></td></tr>
</table>

*Front (left, component side) and back (right) of the board. Front: push button, Micro-USB socket and the red / black battery wires at the left, `CC1130T` SOP-14 left of the center, six `SA8321` driver ICs in the center and right of it, 16.000 MHz crystal, `PAN2025B50X` RF chip and the PCB meander antenna at the right end, 12 pin headers (two 3-pin headers in each of the six output positions), silkscreen `JM6.0R` (twice), `HF-XN6.0RX` (along the left edge, partly hidden by the USB socket) and `2021/12/22`. Back: only solder joints and traces, battery wires (black / white / red) at the top left, silkscreen `HF-XN6.0RX` and `2021/11/23`. Own photos.*

| Property | Value |
|---|---|
| Board name | `JM6.0R` (front, twice), `HF-XN6.0RX` (front, along the left edge, and back) |
| Date codes | `2021/12/22` (front), `2021/11/23` (back) |
| RF chip | `PAN2025B50X` / `2336BAb`, QFN with about 32 pins, next to the antenna (see 8.3) |
| Crystal | 16.000 MHz (SMD), next to the RF chip |
| Antenna | PCB meander antenna (copper trace on a keep-out area at the right end of the board) |
| Output connectors | 12 three-pin headers: two side by side in each of six positions (three on each long side), so 6 pins per output socket, consistent with 8.1. Pin assignment: not determined |
| Motor drivers | 6 x `SA8321` (marking `327`), one per output (probable: H-bridge motor driver). All six are SOP-8: four in two pairs right of the center, two rotated by 90° and placed next to each other in the center (each with its own marking and pin-1 dot, so the pair shows 8 pads per column) |
| User interface | 1 push button at the left end (device selection, see section 1.2), 2 SMD LEDs next to the antenna, 1 further SMD LED next to the battery pads |
| Charging | Micro-USB socket at the left end |
| Battery | three pads in a row, silkscreen `B+` / `3.7V` / `B-`, with a red / white / black cable (same as on the [MK4.0](MK4.0.md#81-board)). The white wire is visible on the back only |
| Back side | no components; solder joints of the headers, traces, 2 mounting holes, the antenna area without solder mask |

The silkscreen suggests a 2-cell pack with a middle tap (as on the MK4.0): red = `B+`, white = `3.7V`, black = `B-` (not verified).

### 8.3 Components

| Marking | Package | Probable function |
|---|---|---|
| [`PAN2025B50X`](../Chips/PAN2025.md) / `2336BAb` | QFN | Panchip 2.4 GHz RF SoC/transceiver. Interpretation: XN297L-compatible, which would fit the XN297L frame in section 5; no datasheet checked |
| `W` logo, [`CC1130T`](../Chips/CC1130T.md), `T1D0C293` | SOP-14 (7 pins per side on the photo) | same marking as the receiver board of the [MK4.0](MK4.0.md#82-components) (there `L1D0C281`, also SOP-14). Function unknown: MCU or charge/power management IC |
| [`SA8321`](../Chips/SA8321.md) / `327` | 6 x SOP-8 | probable: H-bridge motor driver, one per output |
| `7333` | SOT-23, next to the antenna | probable: 3.3 V LDO regulator (e.g. HT7333) |
| `J3Y` | SOT-23 | probable: NPN transistor (S8050) |
| `2300` | 2 x SOT-23, next to the push button | probable: N-channel MOSFET (e.g. SI2300) |
| `3AX` | SOT-23 | unknown (small transistor or diode) |
| `S4` | 2 x small SMD diode package | probable: Schottky diode |
| `J1` | SMD, next to a diode | unknown (SMD part with a `J1` marking next to the `S4` diodes) |
| `16.000 MHz` | SMD crystal | reference clock of the RF chip |
| `101` / `103` / `102` / `223` / `201` etc. | small SMD resistors | not analysed |

<table>
<tr><td align="center" valign="top"><img src="img/mk6_chip_rf.jpg" alt="Close-up of the right half of the MK6.0 board with the PAN2025B50X RF chip, crystal and antenna" width="400"></td><td align="center" valign="top"><img src="img/mk6_chip_left.jpg" alt="Close-up of the left half of the MK6.0 board with CC1130T, push button, Micro-USB and battery pads" width="400"></td></tr>
</table>

*Left: right half of the board with `PAN2025B50X` / `2336BAb`, 16.000 MHz crystal, meander antenna, `7333` LDO, 2 LEDs and four `SA8321`. Right: left half with `W` `CC1130T` `T1D0C293`, two `SA8321`, `2300` (2x), `3AX`, `J3Y`, `S4`, `J1`, push button, Micro-USB and the `B+` / `3.7V` / `B-` pads. Own photos.*

The 16 MHz crystal matches the reference clock of XN297L-class transceivers, which supports the protocol interpretation in section 5.

---

## 9. Open questions

- ~~Meaning of the constant bytes `80 80 80 80` in the Connect telegram~~ – answered: not evaluated by the receiver, all tested values are accepted (own test 2026-12-23, section 2.1). Why these values are used is unknown.
- ~~Whether a Connect telegram is needed after power-on and whether a failsafe timeout exists as on the MK4.0~~ – answered: yes to both (own test 2026-12-23, sections 1 and 2.1). The exact timeout is open.
- Whether the first telegram after power-on also decides between Bluetooth mode and remote-control mode (original handset) as on the MK4.0.
- ~~Whether a foreign Connect telegram takes over a bound receiver and whether the binding is lost on a power cycle~~ – answered: no take-over, binding lost on a power cycle (own test 2026-12-23, sections 2.1 and 4).
- **Verify** the rest of the AppId behaviour reported in discussion #6 by own test: foreign Command telegrams ignored; device slot still applies in addition; foreign Command telegrams and the failsafe timer.
- Whether the receiver uses the full 8-bit resolution or quantises internally (e.g. dead band around `0x80`).
- ~~IC markings of the RF chip and motor drivers~~ - answered by the photos with the lid removed (section 8.3). Still open: pin assignment of the six output sockets, exact function of `CC1130T`, `3AX` and `J1`, and whether `PAN2025B50X` is really XN297L-compatible (datasheet).
- Whether the original 2.4 GHz handset uses the same RF address `C1 … C5` and telegram format (no capture yet).
