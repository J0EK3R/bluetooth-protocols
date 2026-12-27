# Mould King MK3.0 – Bluetooth Protocol

> Source: [J0EK3R/brickcontroller2](https://github.com/J0EK3R/brickcontroller2) – `DeviceManagement/MouldKing/MK3.cs`, `MKBaseByte.cs`, `MouldKing.cs`, `Protocols/MKProtocol.cs`, `Protocols/CryptTools.cs`, `UI/Controls/Devices/MK3ChannelSelectorView.xaml` and `MouldKingMK3DatagramTests.cs`.
> Last updated: 2026-12-23

<img src="img/mk3_image.png" alt="Mould King MK3.0 module" height="180"> <img src="img/mk3_render.png" alt="Mould King MK3.0 module (own 3D render)" height="180"> <img src="img/mk3_render_iso.png" alt="Mould King MK3.0 module (own 3D render, 3/4 view)" height="180">

*Images: first BrickController2 (`UI/Images/mk3_image.png`, MIT License), then own 3D renders (`img/mk3_render.png` top view, `img/mk3_render_iso.png` standard 3/4 view; parametric model, no vendor artwork).*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#mk3" target="_blank" rel="noopener">3D view</a>

## Overview

| Property | Value |
|---|---|
| Device | Mould King MK3.0 module |
| Transport | **BLE advertising** (broadcast), no GATT connection |
| Direction | app → receiver only (no back channel, no battery voltage) |
| Manufacturer ID | `0xFFF0` |
| Devices | 1 (no device slots) |
| Channels | 4: port A and B analog (one **byte** each), port C and D **on/off functions** |
| Raw telegrams | Connect (8 bytes), Command (**8 bytes**) |
| Encoding | XN297L-compatible frame + BLE whitening compensation, identical to [MK4.0](MK4.0.md#5-encoding-into-ble-advertising-data) (see [XN297L](../Chips/XN297L.md)) |

The MK3.0 uses the same radio layer as the other MK modules: the phone builds the advertising data so that, after BLE whitening, an XN297L frame (preamble `71 0F 55`, address `C1 … C5`, CRC16, scrambler) appears on air. Only the raw telegrams differ.

### Differences to MK4.0 / MK6.0 at a glance

| Topic | MK4.0 | MK6.0 | MK3.0 |
|---|---|---|---|
| Channels | 4 per device | 6 per device | **2 analog + 2 functions** |
| Channel resolution | nibble | byte | **byte** (analog), **on/off** (functions) |
| Neutral value | `0x8` | `0x80` | `0x80` |
| Device slots | 3 (shared telegram) | 3 (telegram per device) | **none** |
| Command telegram length | 10 bytes | 10 bytes | **8 bytes** |
| Connect telegram | `AD … 80 80 80 4F 52` | `6D … 80 80 80 80 92` | `AA … 00 00 00 00 55` |
| Command identifiers | `7D` / `82` | `61…63` / `9E…9C` | `66` / `99` |

---

## 1. Sequence

```
App starts advertising
        │
        ▼
 Send Connect telegram        → receiver (freshly powered on) selects Bluetooth mode
        │
        ▼
 Send Command telegram(s)     → channel values for ports A … D
        │
        ▼
 Stop: end advertising
```

- When advertising starts, the **Connect telegram** is sent first. It puts the receiver into **Bluetooth mode** (app control). There is **no pairing** (see section 4).
- Afterwards the **Command telegram** carries the channel values (section 3).
- The sender has to transmit continuously; BLE advertising repeats the current data at every advertising interval.

On the [MK4.0](MK4.0.md#1-sequence) and [MK6.0](MK6.0.md#1-sequence) a Connect telegram is needed after power-on, and on both of them and the [SCM8](../JieStar/SCM8.md#1-sequence) the motors stop about 2 s after the last valid Command telegram (failsafe, own tests). That the first telegram after power-on selects the mode (app or original handset) is documented for the MK4.0 only. The same behaviour is **expected, not verified for this device** (see section 9).

### 1.1 Implementation notes (BrickController2, not part of the protocol)

- The MK3.0 is registered as a single device `MK 3.0` (device address string `Device`, no real BLE address).
- It gets its own `BluetoothAdvertisingDeviceHandler` (comment in `MK3.cs`: *MK3.0 needs a BluetoothAdvertiser per module*).
- If all channels stay at 0 for longer than `ReconnectTimeSpan` = **3 s**, BC2 sends the Connect telegram again.
- Advertising parameters: minimum interval, maximum TX power. Data is updated immediately on every change and refreshed at least every 2 s.
- In the BC2 channel selector the ports are shown with icons: A = rotate left/right, B = arrow up/down, C = rocket, D = directions. This suggests A = steering/rotation, B = drive, C and D = special functions (not verified on hardware).

---

## 2. Connect telegram (8 bytes, raw)

| Offset | Value | Meaning |
|---|---|---|
| 0 | `0xAA` | telegram identifier (start) |
| 1 | `AppId[0]` | app identifier byte 0 (evaluation not verified) |
| 2 | `AppId[1]` | app identifier byte 1 (evaluation not verified) |
| 3 | `0x00` | constant (meaning unknown) |
| 4 | `0x00` | constant (meaning unknown) |
| 5 | `0x00` | constant (meaning unknown) |
| 6 | `0x00` | constant (meaning unknown) |
| 7 | `0x55` | telegram identifier (end) |

Start and end identifier are bitwise complements: `0xAA + 0x55 = 0xFF`. Unlike MK4.0/MK6.0 the constant bytes are `0x00`, not `0x80`.

The receivers of the [MK4.0](MK4.0.md#21-bytes-3--6-and-connect-telegrams-to-a-bound-receiver-own-test-2026-12-23), [MK6.0](MK6.0.md#21-bytes-3--6-and-connect-telegrams-to-a-bound-receiver-own-test-2026-12-23) and [SCM8](../JieStar/SCM8.md#21-verification-of-bytes-3--6-own-test-2026-12-20) do not evaluate bytes 3 … 6 of their Connect telegrams (own tests). The same is **expected, not verified for this device**; send the values from the table.

---

## 3. Command telegram (8 bytes, raw)

| Offset | Content | Meaning |
|---|---|---|
| 0 | `0x66` | telegram identifier (start) |
| 1 | `AppId[0]` | app identifier byte 0 (evaluation not verified) |
| 2 | `AppId[1]` | app identifier byte 1 (evaluation not verified) |
| 3 | `CH0` | channel 0 / port A, analog byte |
| 4 | `CH1` | channel 1 / port B, analog byte |
| 5 | `F` | function byte (ports C and D) |
| 6 | `F` | function byte, **same value as offset 5** |
| 7 | `0x99` | telegram identifier (end) |

Start and end identifier are bitwise complements: `0x66 + 0x99 = 0xFF`.

### 3.1 Analog channels (port A, B)

Identical to the [MK6.0 channel byte](MK6.0.md#31-channel-value-byte):

| Byte | Meaning |
|---|---|
| `0x00` | full reverse |
| `0x01` … `0x7F` | reverse, decreasing speed |
| `0x80` | **stop / neutral** (default) |
| `0x81` … `0xFE` | forward, increasing speed |
| `0xFF` | full forward |

```
v > 0   →  byte = min(0xFF, 0x80 + v * 0x80)     // 0x80 … 0xFF
v < 0   →  byte = max(0x00, 0x80 - (-v) * 0x80)  // 0x00 … 0x80
v = 0   →  byte = 0x80                           // stop
```

### 3.2 Function channels (port C, D)

Ports C and D are **on/off** functions. In BC2 they are *virtual* channels: they do not have a byte of their own, but together form one function byte, which is written to **both** offset 5 and offset 6.

| Port C (function 1) | Port D (function 2) | Function byte |
|---|---|---|
| off | off | `0x80` (neutral) |
| on | off | `0xF0` |
| off | on | `0x0F` |
| on | on | `0xFF` |

- Any value ≠ 0 switches the function on – the sign is ignored (`+1` and `−1` both give `0xF0` / `0x0F`).
- Function 1 sets the high nibble to `0xF`, function 2 the low nibble.
- Why the byte is sent twice is unknown (see section 9).

### 3.3 Examples (AppId = `7B A7`)

| Channels (A, B, C, D) | Raw telegram |
|---|---|
| 0, 0, 0, 0 | `66 7B A7 80 80 80 80 99` |
| +1, 0, 0, 0 | `66 7B A7 FF 80 80 80 99` |
| 0, −1, 0, 0 | `66 7B A7 80 00 80 80 99` |
| +0.5, −0.5, 0, 0 | `66 7B A7 C0 40 80 80 99` |
| 0, 0, on, 0 | `66 7B A7 80 80 F0 F0 99` |
| 0, 0, 0, on | `66 7B A7 80 80 0F 0F 99` |
| 0, 0, on, on | `66 7B A7 80 80 FF FF 99` |

---

## 4. App identifier

- Bytes 1 and 2 of both telegrams contain the same **2-byte app identifier** as for the other MK modules (random, generated on first launch, stored in the app settings).
- **Whether the receiver evaluates these bytes is not verified.** The [MK4.0](MK4.0.md#4-app-identifier) and the [SCM8](../JieStar/SCM8.md#4-app-identifier) latch the AppId of the first Connect telegram and ignore Command telegrams with another AppId (own tests). The [MK6.0](MK6.0.md#4-app-identifier) also binds to the AppId of the Connect telegram and is not taken over by a foreign one (own test 2026-12-23); that it ignores foreign Command telegrams is not verified yet. The same behaviour is **expected, not verified for this device**. There is no handshake-based pairing.
- Until verified, assume that two phones controlling MK3.0 receivers nearby may interfere with each other.

---

## 5. Encoding into BLE advertising data

Identical to the MK4.0 – see [MK4.0 §5](MK4.0.md#5-encoding-into-ble-advertising-data) and [XN297L §6](../Chips/XN297L.md#6-emulation-with-other-radios).

| Item | Value |
|---|---|
| Preamble | `71 0F 55` |
| RF address (`TX_ADDR`) | `C1 C2 C3 C4 C5` (on air `C5 … C1`) |
| CRC | CRC-16/CCITT, init `0xFFFF`, over address + telegram (bit-reversed), little endian in the buffer |
| Scrambling 1 | `CTX = 0x3F` (XN297L scrambler) over address + telegram + CRC |
| Scrambling 2 | `CTX = 0x25` (BLE whitening, channel 37) over the whole buffer |
| `headerOffset` / length | Android 15 (12 without Flags, see [XN297L §6.1](../Chips/XN297L.md#android-with-and-without-the-flags-field)) / 24 bytes (padding `index + 1`), iOS 13 / 26 bytes (padding `0x12, 0x13, …`), Windows 15 / 27 bytes |

Result length before padding: Connect 18 bytes, Command **18 bytes** (the Command telegram has only 8 bytes).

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

#### Connect telegram `AA 7B A7 00 00 00 00 55`

![MK3.0 Connect telegram: BLE packet vs. XN297L frame](img/mk3.0_connect.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `AA` | `7B` | `A7` | `00` | `00` | `00` | `00` | `55` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `AA` | `7B` | `A7` | `00` | `00` | `00` | `00` | `55` | `1B` | `2D` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `97` | `DC` | `C1` | `B0` | `75` | `31` | `11` | `1D` | `8D` | `5A` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `4F` | `66` | `59` | `B8` | `51` | `FA` | `2A` | `E1` | `FC` | `F9` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `97` | `DC` | `C1` | `B0` | `75` | `31` | `11` | `1D` | `8D` | `5A` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`E9`** | **`3B`** | **`83`** | **`0D`** | **`AE`** | **`8C`** | **`88`** | **`B8`** | **`B1`** | **`5A`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `E9` | `3B` | `83` | `0D` | `AE` | `8C` | `88` | `B8` | `B1` | `5A` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

#### Command telegram, neutral `66 7B A7 80 80 80 80 99`

![MK3.0 Command telegram (neutral): BLE packet vs. XN297L frame](img/mk3.0_command_neutral.svg)

| PDU byte | – | – | – | – | – | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Field | Pre | AA | AA | AA | AA | Hdr | Hdr | AdvA | AdvA | AdvA | AdvA | AdvA | AdvA | Flg | Flg | Flg | AD | AD | CID | CID | **Pre** | **Pre** | **Pre** | **Adr** | **Adr** | **Adr** | **Adr** | **Adr** | **T0** | **T1** | **T2** | **T3** | **T4** | **T5** | **T6** | **T7** | **CRC** | **CRC** |
| a raw telegram | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `66` | `7B` | `A7` | `80` | `80` | `80` | `80` | `99` | ·· | ·· |
| b frame in clear (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `A3` | `23` | `C3` | `43` | `83` | `66` | `7B` | `A7` | `80` | `80` | `80` | `80` | `99` | `11` | `93` |
| c XN297 scrambler (not over Pre) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `C7` | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` |
| d wanted on air = b ⊕ c (LSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `5B` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `D1` | `87` | `E4` |
| e BLE whitening W, channel 37 | ·· | ·· | ·· | ·· | ·· | `8D` | `D2` | `57` | `A1` | `3D` | `A7` | `66` | `B0` | `75` | `31` | `11` | `48` | `96` | `77` | `F8` | `E3` | `46` | `E9` | `AB` | `D0` | `9E` | `53` | `33` | `D8` | `BA` | `98` | `08` | `24` | `CB` | `3B` | `FC` | `71` | `A3` |
| ① BLE before whitening = d ⊕ e | `AA` | `D6` | `BE` | `89` | `8E` | `42` | `25` | `55` | `44` | `33` | `22` | `11` | `C0` | `02` | `01` | `06` | `1B` | `FF` | `F0` | `FF` | `6D` | `B6` | `43` | `CF` | `7E` | `8F` | `47` | `11` | `83` | `66` | `59` | `38` | `D1` | `7A` | `AA` | `2D` | `F6` | `47` |
| ② BLE on air = ① ⊕ W (LSB first) | `AA` | `D6` | `BE` | `89` | `8E` | `CF` | `F7` | `02` | `E5` | `0E` | `85` | `77` | `70` | `77` | `30` | `17` | `53` | `69` | `87` | `07` | `8E` | `F0` | `AA` | `64` | `AE` | `11` | `14` | `22` | `5B` | `DC` | `C1` | `30` | `F5` | `B1` | `91` | `D1` | `87` | `E4` |
| ③ BLE on air, bits reversed (MSB first) | `55` | `6B` | `7D` | `91` | `71` | `F3` | `EF` | `40` | `A7` | `70` | `A1` | `EE` | `0E` | `EE` | `0C` | `E8` | `CA` | `96` | `E1` | `E0` | **`71`** | **`0F`** | **`55`** | **`26`** | **`75`** | **`88`** | **`28`** | **`44`** | **`DA`** | **`3B`** | **`83`** | **`0C`** | **`AF`** | **`8D`** | **`89`** | **`8B`** | **`E1`** | **`27`** |
| ④ XN297L on air (MSB first) | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | ·· | `71` | `0F` | `55` | `26` | `75` | `88` | `28` | `44` | `DA` | `3B` | `83` | `0C` | `AF` | `8D` | `89` | `8B` | `E1` | `27` |
| ③ = ④ |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## 6. Reference implementation (Python)

Encoder part identical to the MK4.0/MK6.0 reference (verified against the MK4.0 test vectors from `CryptToolsTests.cs`). The telegram builder is verified against all cases of `MouldKingMK3DatagramTests.cs`.

```python
# Mould King MK3.0 - reference encoder for BLE advertising payloads.
# Re-implementation of BrickController2 CryptTools.GetRfPayload()
# plus the MK3.0 telegram builder.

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

# --- MK3.0 telegram builder --------------------------------------------------
def channel_byte(value: float) -> int:
    """Map -1.0..+1.0 to the MK3.0 analog channel byte (0x00 full reverse, 0x80 stop, 0xFF full forward).

    Mirrors MKBaseByte.SetOutput_AnalogChannel() including the float->byte truncation.
    """
    value = max(-1.0, min(1.0, value))          # CutOutputValue()
    if value < 0:
        return int(max(0x00, 0x80 - min(0x80, -value * 0x80)))
    if value > 0:
        return int(min(0xFF, 0x80 + min(0x80, value * 0x80)))
    return 0x80


def function_byte(function1: float, function2: float) -> int:
    """Build the shared function byte (sent twice, at offsets 5 and 6).

    function1 (port C) -> high nibble 0xF0, function2 (port D) -> low nibble 0x0F.
    Any value != 0 switches the function on; both off -> 0x80 (neutral).
    """
    f1, f2 = function1 != 0, function2 != 0
    if not (f1 or f2):
        return 0x80
    return (0xF0 if f1 else 0x00) | (0x0F if f2 else 0x00)


def connect_telegram(app_id: tuple[int, int]) -> list[int]:
    """Connect telegram: selects Bluetooth mode on a freshly powered-on receiver."""
    return [0xAA, app_id[0], app_id[1], 0x00, 0x00, 0x00, 0x00, 0x55]


def command_telegram(app_id: tuple[int, int], channels: list[float]) -> list[int]:
    """Command telegram (8 bytes).

    channels: 4 values (-1.0..+1.0) for ports A, B (analog) and C, D (on/off functions)
    """
    func = function_byte(channels[2], channels[3])
    return [0x66, app_id[0], app_id[1],
            channel_byte(channels[0]),      # offset 3: port A
            channel_byte(channels[1]),      # offset 4: port B
            func, func,                     # offset 5 + 6: functions C / D (same value twice)
            0x99]


if __name__ == "__main__":
    hexs = lambda a: " ".join(f"{x:02X}" for x in a)
    app = (0x7B, 0xA7)
    print(hexs(get_rf_payload(connect_telegram(app))))
    # -> 6D B6 43 CF 7E 8F 47 11 4F 66 59 B8 51 FA 2A E1 FC F9 13 14 15 16 17 18
    print(hexs(get_rf_payload(command_telegram(app, [0, 0, 0, 0]))))
    # -> 6D B6 43 CF 7E 8F 47 11 83 66 59 38 D1 7A AA 2D F6 47 13 14 15 16 17 18
```

---

## 7. Test vectors

AppId = `7B A7`. Generated with the reference implementation above; BC2 has no encoded MK3.0 vectors in `CryptToolsTests.cs`.

| Raw telegram | CRC16 | Platform | Encoded data (`0xFFF0`) |
|---|---|---|---|
| `AA 7B A7 00 00 00 00 55` (Connect) | `0x2D1B` | Android | `6D B6 43 CF 7E 8F 47 11 4F 66 59 B8 51 FA 2A E1 FC F9` + padding `13 14 15 16 17 18` |
| | | iOS | `F9 08 49 22 47 BA C4 BC C4 EF 19 0A ED 39 35 D6 B6 A6` + padding `12 13 14 15 16 17 18 19` |
| `66 7B A7 80 80 80 80 99` (Command, neutral) | `0x9311` | Android | `6D B6 43 CF 7E 8F 47 11 83 66 59 38 D1 7A AA 2D F6 47` + padding `13 14 15 16 17 18` |
| | | iOS | `F9 08 49 22 47 BA C4 BC 08 EF 19 8A 6D B9 B5 1A BC 18` + padding `12 13 14 15 16 17 18 19` |

The first 8 encoded bytes (preamble + address) are identical for all MK telegrams of one platform.

---

## 8. Hardware

The MK3.0 is a self-contained drive module: two motors, battery and receiver board sit in one housing with a push button and a Micro-USB socket. Section 8.1 describes the closed housing, sections 8.2 to 8.4 an opened module, all based on own photos; part functions are interpretations unless stated otherwise, markings with `?` are only partly legible.

<img src="img/mk3_image.png" alt="Mould King MK3.0 module" height="240">

### 8.1 Housing

<table>
<tr><td align="center" valign="top"><img src="img/mk3_housing_perspective.png" alt="Angled view of the MK3.0 module from the head end: hollow studs, side arm with three holes, side block" width="330"></td><td align="center" valign="top"><img src="img/mk3_housing_perspective_tail.png" alt="Angled view of the MK3.0 module from the tail end: tail end face, red axle socket, studs" width="330"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk3_housing_perspective_bottom2.png" alt="Underside of the MK3.0 module from the head end: hook, 2 x 2 tube panel, blue button" width="330"></td><td align="center" valign="top"><img src="img/mk3_housing_perspective_bottom.png" alt="Underside of the MK3.0 module from the tail end: roller, 2 x 3 tube panel, Micro-USB socket, blue button" width="330"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk3_housing_top.png" alt="Top view of the MK3.0 module: 3 x 12 studs on the raised part, sound holes, 8 studs on each side block" width="400"></td><td align="center" valign="top"><img src="img/mk3_housing_bottom.png" alt="Underside of the MK3.0 module: tube panels, blue button ON/OFF, Micro-USB socket DC5V, roller" width="400"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk3_housing_side.png" alt="Long side of the MK3.0 module, head end on the left: arm with two cross axle holes, side block, red axle socket" width="400"></td><td align="center" valign="top"><img src="img/mk3_housing_side2.png" alt="Opposite long side of the MK3.0 module, head end on the right" width="400"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk3_housing_end2.png" alt="Head end face of the MK3.0 module: cross-shaped plate with one large and four Technic holes" width="240"></td><td align="center" valign="top"><img src="img/mk3_housing_end.png" alt="Tail end face of the MK3.0 module: Technic hole with a rectangular recess below it" width="240"></td></tr>
</table>

*Angled views of the top (first row) and of the underside (second row), top view and underside (third row, head end left), both long sides (fourth row), head end and tail end (fifth row). Own photos, cut out (background removed); the straight views are photos too and still show some perspective. Further angled views: [long side from above](img/mk3_housing_perspective_side.png), [other 3/4 view](img/mk3_housing_perspective2.png), [long side from below](img/mk3_housing_perspective_bottom_side.png).*

"Head end" is the end with the cross-shaped plate, "tail end" the end with the red axle sockets. All sizes are counted from the module grid (1 stud / hole pitch = 8 mm).

- **Housing**: black, about **16 x 5 modules (128 x 40 mm)** in plan and **5 modules (40 mm)** high without the studs. A raised middle part 3 studs wide runs along the module; on both sides there is a 9 modules long block that is one brick lower, and near the head end a 5 modules long arm.
- **Top**: **3 x 12 hollow studs** on the raised part, 8 studs on each side block and 2 more rows of 3 studs behind the raised part. A round field of small sound holes lies between the studs of rows 9 and 10 (counted from the head end), which looks like a speaker opening. No speaker or buzzer was found, though: none is visible in the opened module and only the motor and battery wires are connected to the board (sections 8.2 and 8.3).
- **Head end**: cross-shaped plate with four Technic holes and one larger plain round hole. Its upper end is a lug with a cross axle hole, its lower end a 2 modules long hook with two Technic holes across the module.
- **Long sides** (both alike): the arm has a cross axle hole at both ends and three vertical through holes, which stand as tubes in an open tray on the top side of the arm; the side block has Technic holes at its front lower corner and in the two feet below it. At the tail end there are 2 x 3 hole positions: five Technic holes and one **red cross axle socket** (probably a motor output: the module contains two motors, see section 8.2, so probably one per side; not tested).
- **Tail end**: one Technic hole with a small rectangular recess below it; the underside is rounded like a roller around the axle and has one small hole.
- **Underside**: a 2 x 2 and a 2 x 3 field of anti-stud tubes. Between them are a light blue button (power symbol, `ON/OFF`), a **Micro-USB** socket (`DC5V` with the DC sign) and a small hole next to the socket (probably for a status LED: the board has a small LED-like part next to the Micro-USB socket, see section 8.3). A narrow strip next to the 2 x 2 field carries the engraved letters `B` and `D` on both sides of a shallow blank recess.
- **No port sockets** are visible on the outside of this module.

### 8.2 Inside and battery

<table>
<tr><td align="center" valign="top"><img src="img/mk3_inside.png" alt="Opened MK3.0 module from below: two DC motors in the gearbox, receiver board, battery with black foam pad" height="560"></td><td align="center" valign="top"><img src="img/mk3_battery.png" alt="LiPo cell of the MK3.0 with the print 752035, 3.7V 350mAh, 230407 1.29Wh" width="440"></td></tr>
</table>

*Left: opened housing from below. Right: battery cell. Own photos, background removed.*

- **Motors**: two DC motors side by side in one black gearbox block, visible through two windows. Each motor has its own pair of wires to the board (see 8.3).
- **Board**: sits crosswise between the gearbox and the battery compartment; in the picture only the IC pins are visible under the wires.
- **Battery compartment**: between two beams with three round Technic holes each. A black foam pad lies on the cell.

| Property | Value |
|---|---|
| Type | single LiPo pouch cell, protected by yellow tape at the wire end, wrapped with clear thread / film |
| Print, line 1 | `YIYI 752035` (`-` in front of it, next to the black wire). `752035` is probably the cell size 7.5 x 20 x 35 mm |
| Print, line 2 | `3.7V 350mAh` |
| Print, line 3 | `230407 1.29Wh` (`+` in front of it, next to the red wire). `230407` is probably the date 2023-04-07 |
| Wires | red (+) and black (-), soldered directly to the board, no plug and no middle tap |

### 8.3 Board

<table>
<tr><td align="center" valign="top"><img src="img/mk3_board_front.png" alt="Front of the MK3.0 board JMX300RX with push button, Micro-USB socket, 16M12 crystal and wire antenna" width="400"></td><td align="center" valign="top"><img src="img/mk3_board_back.png" alt="Back of the MK3.0 board HF-JMX300RX with one SOP-16 and two SOP-8 ICs, battery and motor wires" width="400"></td></tr>
<tr><td align="center" valign="top"><img src="img/mk3_board_usb.png" alt="Front of the MK3.0 board, USB end: Micro-USB socket, crystal, antenna wire, SOT-23 parts and push button" width="400"></td><td align="center" valign="top"><img src="img/mk3_board_connectors.png" alt="Front of the MK3.0 board, connector end: two unpopulated 4-pin positions, pads B+ and B-" width="400"></td></tr>
</table>

*First row: front (left) and back (right), full view. Second row: front, USB end (left) and connector end (right). Own photos, background removed; wires and board end at the photo edge.*

| Property | Value |
|---|---|
| Board name | `JMX300RX` (front), `HF-JMX300RX` (back) |
| Date code | `2021/01/18` (front, partly covered by the antenna wire, and back) |
| Main IC | SOP-16 on the back, marking `PAN125CDVA?` / `2244GJa?` (see 8.4). It is the only IC with more than 8 pins on the board |
| Crystal | `16M12` (probable: 16 MHz), front |
| Antenna | short stranded wire with clear insulation, soldered to the pad `ANT` and laid along the board edge |
| Motor drivers | 2 x SOP-8 on the back (probable). Two traces run from the SOP-16 to each of them, and their other side leads to the motor pads |
| Motor pads | four pads with the labels `M1+`, `M1-`, `M2+`, `M2-` on the back. Wire colours: `M1+` red, `M1-` black, `M2+` black, `M2-` red, so the colours of motor 2 are swapped |
| Battery pads | `V+` (red wire) and `V-` (black wire) on the back; the same corner pads are labelled `B+` and `B-` on the front |
| Unpopulated | two 4-pin connector positions at the edge next to the battery pads, and a few SMD footprints next to them. Several traces run from the end of the SOP-16 towards these positions |
| User interface | 1 push button, 2 small SMD parts with a clear body (probable: LEDs), one next to the Micro-USB socket and one next to the button |
| Charging | Micro-USB socket |
| Mounting | 2 mounting holes |

### 8.4 Components

| Marking | Package | Probable function |
|---|---|---|
| `PAN125CDVA?` / `2244GJa?` | SOP-16, back | faint laser marking: `PAN12` and `2244` are legible, the remaining characters are uncertain. Interpretation: Panchip 2.4 GHz chip (the `PAN` prefix is also used on the [`PAN2025`](../Chips/PAN2025.md) of the MK6.0 and MKH4.0). As no other controller is visible, it probably contains the microcontroller as well. `2244` is probably the date code (week 44 of 2022). No datasheet checked |
| marking not legible | 2 x SOP-8, back | probable: motor drivers, one per motor (see the traces in 8.3) |
| `16M12` | SMD crystal, front | probable: 16 MHz reference clock of the SOP-16 |
| `?KAF?` (first character probably `3`) | SOT-23-5, front, next to the Micro-USB socket | unknown; the position near the socket suggests a LiPo charger (guess) |
| `23AS` | SOT-23, front | unknown (same marking as on the [MKH4.0](MKH4.0.md#72-board) and [MKH6.0](MKH6.0.md#93-components)) |
| `HRZP` | SOT-23, front | unknown |
| `J3Y` | SOT-23, front | probable: NPN transistor (S8050) |
| `S4` | 2 x SMD diode, front | probable: Schottky diode |
| `102` (4x) / `103` / `222` | SMD resistors, front | 1 kΩ / 10 kΩ / 2.2 kΩ |

<img src="img/mk3_chip_rf.jpg" alt="Close-up of the SOP-16 with the faint marking PAN125CDVA and of the two SOP-8 ICs on the back of the MK3.0 board" width="440">

*Back of the board: SOP-16 with the faint `PAN12...` marking (top) and the two SOP-8 (bottom). Own photo, rotated so that the marking is upright.*

A crystal marked 16M next to a Panchip chip is also found on the [MK6.0](MK6.0.md#82-board-lid-removed), which fits the XN297L-compatible frame of section 5.

The board only drives two motors, which fits the two analog channels (section 3.1). For the function channels C and D (section 3.2) there is no populated output on this module.

---

## 9. Open questions

- Meaning of the constant bytes `00 00 00 00` in the Connect telegram (expected, not verified: not evaluated by the receiver, section 2).
- Why the function byte is sent twice (offsets 5 and 6), and whether the receiver evaluates both bytes.
- Whether the function channels C and D have any effect on this module: its board has no populated output for them (section 8.3). They may belong to the unpopulated 4-pin positions, and the letters `B` and `D` at the blank recess of the housing (section 8.1) may mark ports of another variant (interpretation, not traced).
- Physical meaning of ports A and B: two motors are present (`M1`, `M2`), but which channel drives which motor is not tested.
- Whether mode selection and the failsafe timeout behave as on the MK4.0 (Connect telegram needed after power-on, stop after about 2 s; expected, not verified, section 1).
- Whether the original 2.4 GHz handset uses the same RF address `C1 … C5` and telegram format (no capture yet).
- Hardware: the board, battery and motors are documented (sections 8.2 to 8.4). Open are the full marking and type of the SOP-16 (`PAN12...`), the type of the two SOP-8 and the functions of the `?KAF?`, `HRZP` and `23AS` parts.
