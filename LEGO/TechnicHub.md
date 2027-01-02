# LEGO Technic Hub (88012) – Bluetooth Protocol

> Source: official [LEGO Wireless Protocol 3.0.00 documentation](https://lego.github.io/lego-ble-wireless-protocol-docs/) (LWP3); [J0EK3R/brickcontroller2](https://github.com/J0EK3R/brickcontroller2) (branch `main`, LEGO code identical to upstream `vicocz/default`) – `DeviceManagement/TechnicHubDevice.cs`, `ControlPlusDevice.cs`, `Lego/WirelessProtocolBasedDevice.cs`, `Lego/LegoDeviceManager.cs`, `Lego/Lego.cs`, `Protocols/LegoWirelessProtocol.cs`, `UI/Controls/Devices/TechnicHubChannelSelectorView.xaml` and `BrickController2.Tests/DeviceManagement/Lego/LegoDeviceManagerTests.cs`; hub-specific port and IO type IDs that the LWP3 document does not list: [sharpbrick/docs](https://github.com/sharpbrick/docs) (`hubs/technicmediumhub.md`, `README.md`, `devices/*.md`) and [node-poweredup](https://github.com/nathankellenicki/node-poweredup) (`src/hubs/technicmediumhub.ts`, `src/consts.ts`); hardware: [LEGO product page 88012](https://www.lego.com/product/technic-hub-88012), [Brickset 88012-1](https://brickset.com/sets/88012-1/Technic-Hub), [Pybricks Technic Hub API](https://docs.pybricks.com/en/latest/hubs/technichub.html).
> Last updated: 2027-01-02

<img src="img/technichub_render.png" alt="LEGO Technic Hub (own 3D render, top view)" height="180"> <img src="img/technichub_render_iso.png" alt="LEGO Technic Hub (own 3D render, 3/4 view)" height="180">

*Images: own 3D renders (`img/technichub_render.png` top view, `img/technichub_render_iso.png` standard 3/4 view; parametric model, no vendor artwork). The 3D model contains the detachable battery block as a separate part.*

<a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/#technichub" target="_blank" rel="noopener">3D view</a>

## Overview

| Property | Value |
|---|---|
| Device | LEGO Technic Hub, set **88012** (Powered Up / Technic CONTROL+ system); called "Technic Medium Hub" in several open-source libraries |
| Transport | **BLE GATT connection** (the hub is a BLE peripheral), LEGO Wireless Protocol 3.0 (LWP3) |
| GATT | service `00001623-1212-EFDE-1623-785FEABCD123`, one characteristic `00001624-1212-EFDE-1623-785FEABCD123` (write + notify) |
| Scan identification | manufacturer data with LEGO company ID `0x0397`, system type / device number byte `0x80` |
| Size | about 71 × 56 mm body (7 × 9 modules), 40 mm high (light-grey shell 16 mm, dark-grey lower body 24 mm); a raised block over the full width at one end, the port end with two recessed shoulders carrying the four LPF2 sockets (two per side); four dark ears (8 mm thick, at mid-height) with two vertical pin holes and one horizontal Technic hole each, about 72 mm across the ears; dimensions cross-checked against the LDraw part 22127 "Control+ Hub" |
| External ports | 4 LPF2 (Powered Up) ports **A**, **B**, **C**, **D** (port IDs `0x00` … `0x03`) |
| Internal ports | RGB status LED, current, voltage, 2 × temperature, accelerometer, gyro, tilt, gesture (port IDs `0x32` … `0x64`, see section 5) |
| Power | 6 × AA batteries (not included, according to the LEGO product page) |
| Sensors | built-in IMU: 3-axis accelerometer, 3-axis gyro, derived tilt (LEGO only calls it an "integrated tilt sensor"); battery voltage and current |
| Controls | one button (power on / off, connect); RGB status light |
| Message format | binary LWP3 messages: common header (length, hub ID, message type) + payload, little-endian multi-byte values |
| Back channel | notifications on the same characteristic: hub properties, attached I/O events, port values (motor positions), command feedback, errors |
| BrickController2 | device type `TechnicHub`, 4 channels (A–D), output types normal motor, servo and stepper on every channel |

The Technic Hub speaks the documented LEGO Wireless Protocol – in contrast to the advertising-based modules of this repository,
nothing has to be reverse engineered at the frame layer. This document therefore concentrates on the subset that a controller
like BrickController2 actually uses, with the exact bytes it sends.

Sold separately as 88012 since 2020 ([Brickset](https://brickset.com/sets/88012-1/Technic-Hub): theme Powered Up, LEGO item numbers NA 6395069 / EU 6318493); the same hub is part of the Technic CONTROL+ sets. According to the LEGO product page it works with the Technic CONTROL+ app and the Powered Up app.

## Housing

<table>
<tr><td align="center" valign="top"><img src="img/technichub_housing_top.png" alt="Top of the Technic Hub: stepped light-grey shell, port markings C A / D B, green button, light pipe, LEGO logo frame, four dark ears" width="320"></td><td align="center" valign="top"><img src="img/technichub_housing_bottom.png" alt="Bottom of the Technic Hub: battery cover with four screws and three rows of five slots, four ears with pin holes" width="320"></td></tr>
<tr><td align="center" valign="top"><img src="img/technichub_housing_end_a.png" alt="Port side of the Technic Hub with two LPF2 sockets, ears with Technic holes and the ribbed battery latch" width="320"></td><td align="center" valign="top"><img src="img/technichub_housing_end_b.png" alt="Opposite port side of the Technic Hub with two LPF2 sockets" width="320"></td></tr>
<tr><td align="center" valign="top"><img src="img/technichub_housing_side_left.png" alt="First long side of the Technic Hub with stepped dark-grey lower body and light-grey shell" width="320"></td><td align="center" valign="top"><img src="img/technichub_housing_side_right.png" alt="Second long side of the Technic Hub" width="320"></td></tr>
</table>

*Own photos (cropped, background removed); see "Image credits" in the [main README](../README.md#image-credits). Top and bottom view as photographed, side faces with the top of the housing up. The four ports A, C (one side) and B, D (other side) are LPF2 (Powered Up) sockets with six contacts, marked with moulded frames on the lobe; the button is green and square, the light pipe is a grey slot at the lobe end.*

### Battery block

<table>
<tr><td align="center" valign="top"><img src="img/technichub_base_open.png" alt="Technic Hub base without the battery block: battery bay with screw bosses, spring contacts and moulded markings" width="260"></td><td align="center" valign="top"><img src="img/technichub_battery_inside.png" alt="Battery block, inner side: three channels with springs and contact plates, AA 1.5V and plus / minus markings" width="260"></td><td align="center" valign="top"><img src="img/technichub_battery_cover_outside.png" alt="Battery cover, outside: four screws, three rows of five slots" width="200"></td><td align="center" valign="top"><img src="img/technichub_battery_cover_inside.png" alt="Battery cover, inside: ribs and slots" width="200"></td></tr>
<tr><td align="center" valign="top" colspan="2"><img src="img/technichub_battery_side.png" alt="Battery block, long side with the ribbed latch tab" width="420"></td><td align="center" valign="top"><img src="img/technichub_battery_end.png" alt="Battery block, end face with contact windows" width="200"></td><td align="center" valign="top"><img src="img/technichub_battery_end2.png" alt="Battery block, other end face with latch" width="200"></td></tr>
</table>

*Own photos (cropped, background removed). The hub takes 6 × AA (LR06) cells in a detachable battery block that is clipped to the bottom of the hub; the cells sit in three channels with springs and contact plates, the cover is held by four screws and has 3 × 5 slots. Visible in the empty battery bay: model `Hub No. 2`, `IC: 3072A-22127`, `FCC ID: NPI-22127`.*

---

## 1. Advertising / discovery

While it is waiting for a connection (LED flashing) the hub advertises connectable. The advertising data contains the device name
(default name of the hub, changeable via hub property `0x01`) and a manufacturer-specific data structure (AD type `0xFF`):

| Byte (AD structure) | Byte (BC2 `manufacturerData`) | Field | Value (Technic Hub) | Source |
|---|---|---|---|---|
| 0 | – | length | `0x09` | LWP3 |
| 1 | – | AD type | `0xFF` (manufacturer specific data) | LWP3 |
| 2–3 | 0–1 | company ID (little-endian) | `97 03` = `0x0397` (LEGO System A/S) | LWP3 |
| 4 | 2 | button state | `0x00` released / `0x01` pressed | LWP3 |
| 5 | 3 | system type and device number `SSS DDDDD` | **`0x80`** (`100 00000`) | not in the LWP3 table, see below |
| 6 | 4 | device capabilities (bit field) | `0x01` central role, `0x02` peripheral role, `0x04` LPF2 devices, `0x08` remote controller | LWP3 |
| 7 | 5 | last network ID | `0` unknown, `1`–`250` last connection, `251`–`254` defaults, `255` not implemented | LWP3 |
| 8 | 6 | status | `0x01` can be peripheral, `0x02` can be central, `0x20` request window, `0x40` request connect | LWP3 |
| 9 | 7 | option | future use | LWP3 |

The LWP3 document only lists system types `000` WeDo 2.0, `001` Duplo and `010` / `011` LEGO System (devices WeDo hub `0x00`,
Duplo train `0x20`, Boost hub `0x40`, 2-port hub `0x41`, 2-port handset `0x42`). The value **`0x80`** for the Technic Hub
(system type `100`, device number 0) is not in the official table; it comes from BrickController2 (`LegoDeviceManager.cs`,
unit test `LegoDeviceManagerTests.cs`), [sharpbrick/docs](https://github.com/sharpbrick/docs) (system type `0x80`
"TechnicMediumHub", 88012) and node-poweredup (`TECHNIC_MEDIUM_HUB_ID = 128`). Interpretation of the top three bits `100` as a
"LEGO Technic" system type is derived (not documented).

Example manufacturer data as BC2 sees it (without length and AD type; the trailing bytes are illustrative, only the first four are evaluated):

```
97 03 00 80 06 00 41 00
│     │  │  └─ capabilities / last network / status / option (illustrative)
│     │  └──── 0x80 = Technic Hub
│     └─────── button not pressed
└───────────── company ID 0x0397 (LEGO), little-endian
```

### 1.1 Recognition in BrickController2

`LegoDeviceManager.TryGetDeviceByManufacturerData` receives the complete manufacturer data including the company ID and
matches on:

- company ID `0x0397` and at least 4 bytes of manufacturer data,
- byte 3 (system type / device number): `0x20` Duplo train hub, `0x40` Boost, `0x41` Powered Up hub (2-port hub),
  `0x42` Powered Up remote (input device), **`0x80` Technic Hub**, `0x84` Technic Move hub,
- a non-empty device name (a hub without a name in the scan result is ignored; tested for the Boost hub).

The button-state byte is not evaluated. WeDo 2.0 is recognised by a different path (its 128-bit service UUID in the
advertisement), not by manufacturer data.

---

## 2. GATT service

| Service | Characteristic | Properties | Use |
|---|---|---|---|
| `00001623-1212-EFDE-1623-785FEABCD123` (LEGO Hub Service) | `00001624-1212-EFDE-1623-785FEABCD123` (LEGO Hub Characteristic) | write without response, notify (LWP3) | **all** LWP3 messages in both directions |
| `00001625-1212-EFDE-1623-785FEABCD123` (LEGO Hub Boot Loader Service) | `00001626-1212-EFDE-1623-785FEABCD123` | write, notify | firmware update only (boot-loader mode), not used for control |

- In boot-loader mode the hub advertised a different Bluetooth address than with the LEGO firmware (one byte differed; observed 2026-12-27), so a controller that stored the hub's address does not see it as the same device in that mode.
- The controller enables notifications on `0x1624` (CCCD) right after service discovery; all upstream messages (hub → controller)
  arrive as notifications on that characteristic.
- BrickController2 (`WirelessProtocolBasedDevice.ValidateServicesAsync`) looks for exactly this service / characteristic and
  enables notifications; a hub without them is rejected. Before disconnecting it disables the notifications again.
- BC2 writes most messages **with response** (`WriteAsync`), although the LWP3 document lists "write without response" for the
  characteristic; the hub evidently accepts both (BC2 works with it). Only the unused virtual-port helper (section 6.7) uses
  write without response.
- BC2 also reads the characteristic (`ReadAsync`) after a hub property request (section 4.1) and treats the read value as the
  answer, in addition to the notification path.

---

## 3. Message format

Every message (downstream and upstream) starts with the **common header**:

| Field | Size | Value |
|---|---|---|
| Length | 1 or 2 bytes | total message length **including** the header. 1–127: one byte. ≥ 128: two bytes, bit 7 of the first byte set (`0x80 0x01` = 128; first byte = length & 0x7F with bit 7 set, second byte = length >> 7) |
| Hub ID | 1 byte | always `0x00` |
| Message type | 1 byte | see table |

All messages that BC2 sends to the Technic Hub are shorter than 128 bytes, so the length is always one byte and the layout is
`len 00 type …`. Multi-byte values are little-endian (`int32 45` = `2D 00 00 00`).

Message types (LWP3) relevant for a hub:

| Type | Name | Direction | Used by BC2 for the Technic Hub |
|---|---|---|---|
| `0x01` | Hub Properties | both | FW / HW version, battery level (section 4.1) |
| `0x02` | Hub Actions | both | no (only logged in debug builds) |
| `0x03` | Hub Alerts | both | no (logged in debug builds) |
| `0x04` | Hub Attached I/O | up | yes, list of attached motors (section 4.2) |
| `0x05` | Generic Error Messages | up | no (logged in debug builds) |
| `0x08` | H/W Network Commands | both | no |
| `0x21` / `0x22` | Port (Mode) Information Request | down | no |
| `0x41` | Port Input Format Setup (Single) | down | yes, servo setup (section 6.3) |
| `0x42` | Port Input Format Setup (CombinedMode) | down | yes, servo setup (section 6.3) |
| `0x43` / `0x44` | Port (Mode) Information | up | no (logged in debug builds) |
| `0x45` | Port Value (Single) | up | yes, motor position (section 4.3) |
| `0x46` | Port Value (CombinedMode) | up | yes, motor position (section 4.3) |
| `0x47` / `0x48` | Port Input Format (Single / CombinedMode) | up | no (logged in debug builds) |
| `0x61` | Virtual Port Setup | down | no |
| `0x81` | Port Output Command | down | yes, all motor commands (section 6) |
| `0x82` | Port Output Command Feedback | up | no (logged in debug builds) |

---

## 4. Messages from the hub (upstream)

### 4.1 Hub Properties (`0x01`)

Layout: `len 00 01 property operation [payload]`.

| Property | ID | Payload in the update |
|---|---|---|
| Advertising Name | `0x01` | ASCII name |
| Button | `0x02` | `0x00` released / `0x01` pressed |
| FW Version | `0x03` | int32 version, BCD-coded (see below) |
| HW Version | `0x04` | int32 version, BCD-coded |
| RSSI | `0x05` | int8 dBm |
| Battery Voltage | `0x06` | uint8, **percent** (0–100) |
| Battery Type | `0x07` | `0x00` normal, `0x01` rechargeable |
| Manufacturer Name | `0x08` | ASCII |
| Radio Firmware Version | `0x09` | ASCII |
| LEGO Wireless Protocol Version | `0x0A` | uint16, BCD |
| System Type ID | `0x0B` | same `SSS DDDDD` byte as in the advertisement (`0x80` expected for the Technic Hub, not verified) |
| H/W Network ID | `0x0C` | uint8 |
| Primary / Secondary MAC Address | `0x0D` / `0x0E` | 6 bytes |
| Hardware Network Family | `0x0F` | uint8 |

Operations: `0x01` Set, `0x02` Enable Updates, `0x03` Disable Updates, `0x04` Reset, `0x05` **Request Update** (downstream),
`0x06` **Update** (upstream).

BC2 (`RequestHubPropertiesAsync`, only when device information is requested on connect) sends three requests, 100 ms apart:

```
05 00 01 03 05    request update: FW version
05 00 01 04 05    request update: HW version
05 00 01 06 05    request update: battery voltage (percent)
```

and accepts answers with operation `0x06`:

```
09 00 01 03 06 v0 v1 v2 v3    FW version (int32 LE)
09 00 01 04 06 v0 v1 v2 v3    HW version (int32 LE)
06 00 01 06 06 pp             battery level pp % (e.g. 06 00 01 06 06 5A = 90 %)
```

Version decoding (BC2 `GetVersionString`, matches the LWP3 version number encoding `0MMM mmmm` `bbbbbbbb` `BBBBBBBB BBBBBBBB`):
major = `v3 >> 4`, minor = `v3 & 0x0F`, bug fix = BCD `v2`, build = BCD `v1 v0`. Example: `v0..v3` = `00 00 00 11` → `1.1.0.0`
(value reported by a Technic Hub with the LEGO firmware 1.1.00.0000, checked 2026-12-27). BC2 displays the battery level with the unit "%".

### 4.2 Hub Attached I/O (`0x04`)

After the connection the hub reports every port – external and internal – with an *attached* event; later events follow when a
motor is plugged in or removed.

| Event | Value | Layout |
|---|---|---|
| Detached I/O | `0x00` | `05 00 04 port 00` |
| Attached I/O | `0x01` | `0F 00 04 port 01 typeLo typeHi hw0 hw1 hw2 hw3 sw0 sw1 sw2 sw3` (IO type ID uint16, HW and SW revision int32) |
| Attached Virtual I/O | `0x02` | `09 00 04 port 02 typeLo typeHi portA portB` |

Port ID ranges (LWP3): `0`–`49` hub connectors, `50`–`100` internal, `101`–`255` reserved.

IO type IDs that occur on the Technic Hub (official LWP3 list up to `0x0028`; the higher IDs are not in the LWP3 document and
come from sharpbrick/docs and node-poweredup):

| IO type ID | Device | Source |
|---|---|---|
| `0x0001` | Motor (simple medium linear motor, no encoder) | LWP3 |
| `0x0002` | System train motor | LWP3 |
| `0x0008` | LED light (Powered Up lights 88005) | LWP3 |
| `0x0014` | Voltage (internal) | LWP3 |
| `0x0015` | Current (internal) | LWP3 |
| `0x0017` | RGB light (internal status LED) | LWP3 |
| `0x0025` | Vision sensor (Color & Distance sensor 88007) | LWP3 |
| `0x0026` | External motor with tacho (Boost medium motor 88008) | LWP3 |
| `0x002E` | Technic Large motor (88013) | sharpbrick, node-poweredup |
| `0x002F` | Technic XL motor (88014) | node-poweredup |
| `0x0030` / `0x0031` | Technic medium / large angular motor (SPIKE) | node-poweredup |
| `0x0036` | Technic Hub gesture sensor (internal) | sharpbrick, node-poweredup |
| `0x0039` | Technic Hub accelerometer (internal) | sharpbrick, node-poweredup |
| `0x003A` | Technic Hub gyro sensor (internal) | sharpbrick, node-poweredup |
| `0x003B` | Technic Hub tilt sensor (internal) | sharpbrick, node-poweredup |
| `0x003C` | Technic Hub temperature sensor (internal) | sharpbrick, node-poweredup |
| `0x004B` / `0x004C` | Technic medium / large angular motor, grey | node-poweredup |

Example (illustrative revision bytes): a Technic Large motor on port A:

```
0F 00 04 00 01 2E 00 00 00 00 10 00 00 00 10
         │  │  └──┴─ IO type 0x002E = Technic Large motor
         │  └─────── 0x01 = attached
         └────────── port 0x00 = A
```

BC2 (`TryProcessMessageData`) only processes events for ports `0x00`–`0x03` (`TryGetChannelIndex`: port ID < number of
channels); internal ports are ignored. For attached / attached virtual it stores the IO type ID per channel, for detached it
removes the entry. After connecting, `AwaitPeripheralsAttachedAsync` waits up to **1 s** until at least one port has been reported
and the reports have stopped changing; only then does BC2 continue with the setup. BC2 does not use the IO type ID to choose the
command set – the user selects the output type per channel.

### 4.3 Port Value (`0x45` single, `0x46` combined)

**Single mode** (`0x45`): `len 00 45 port value…`; the size of the value follows the port's input format (5 bytes total for
uint8, 6 for uint16, 8 for uint32 / float). BC2 interprets it by the total length:

| Length | Interpretation in BC2 | Example |
|---|---|---|
| 6 | int16 = **absolute position** (mode 3 `APOS`, −180 … 179°) | `06 00 45 00 5A 00` → port A at +90° |
| 8 | int32 = **relative position** (mode 2 `POS`, degrees since the last encoder reset) | `08 00 45 00 68 01 00 00` → port A at +360° |

The mapping "16 bit = APOS, 32 bit = POS" is a heuristic of BC2 (comment "assume 16bit data is ABS"), valid for the LPF2 motors
with encoder (Technic L / XL and angular motors: mode 2 `POS` int32, mode 3 `APOS` int16, see sharpbrick
`devices/techniclargelinearmotor.md`).

**Combined mode** (`0x46`): `len 00 46 port ptrLo ptrHi values…`. According to LWP3 the two bytes after the port ID are a uint16
bit pointer to the mode/dataset entries contained in the message. BC2 reads **byte 5** as the bit mask and the values from byte 6:
bit 0 → int16 absolute position (first entry of the combination, mode 3), bit 1 → relative position (second entry, mode 2; int32
if ≥ 4 bytes remain, otherwise int16 / int8). That the bit numbers refer to the positions in the combination set up in section 6.3
(not to the mode numbers) and the byte order of the pointer are derived from the BC2 code, not verified against the LWP3 text.

The positions are used for the servo functions (speed calculation, encoder reset, auto calibration), see section 6.4.

---

## 5. Port mapping

| Port ID | Hex | Port / device | IO type | Used by BC2 |
|---|---|---|---|---|
| 0 | `0x00` | external port **A** | attached motor / sensor | channel 0 |
| 1 | `0x01` | external port **B** | attached motor / sensor | channel 1 |
| 2 | `0x02` | external port **C** | attached motor / sensor | channel 2 |
| 3 | `0x03` | external port **D** | attached motor / sensor | channel 3 |
| 50 | `0x32` | RGB status LED | `0x0017` | no |
| 59 | `0x3B` | current sensor | `0x0015` | no |
| 60 | `0x3C` | voltage sensor | `0x0014` | no |
| 61 | `0x3D` | temperature sensor 1 | `0x003C` | no |
| 96 | `0x60` | temperature sensor 2 | `0x003C` | no |
| 97 | `0x61` | accelerometer | `0x0039` | no |
| 98 | `0x62` | gyro sensor | `0x003A` | no |
| 99 | `0x63` | tilt sensor | `0x003B` | no |
| 100 | `0x64` | gesture sensor | `0x0036` | no |
| assigned by the hub (value not observed) | – | virtual port (two ports synchronised, created with message `0x61`) | `0x02` attached-virtual event | no (see 6.7) |

The internal port IDs are not part of the LWP3 document (the hub reports them itself with *Attached I/O* events after the
connection); they are taken from sharpbrick/docs (`hubs/technicmediumhub.md`) and node-poweredup (`technicmediumhub.ts`; it does not
list the temperature and gesture ports). Why the hub has two temperature sensors is an open question there too.

Some details of the internal devices (from sharpbrick/docs, not verified here): tilt sensor mode 0 = angular position as an int16
triplet (x, y, z) in degrees (−180 … 180), mode 1 = impact counts (int32 triplet); WriteDirectModeData modes 3 / 5 / 6 of the tilt
sensor preset the impact count, configure the orientation and the impact threshold (LWP3 appendix).

BC2 channel *n* = port ID *n* (`GetPortId(channel) => channel`), labelled A–D in the UI
(`DeviceChannelLabel`, `TechnicHubChannelSelectorView`: A and C on the left, B and D on the right, i.e. in the physical arrangement
of the hub's ports – derived from the layout, not documented).

---

## 6. Messages to the hub (downstream, as BrickController2 sends them)

### 6.1 Port Output Command (`0x81`) – layout

`len 00 81 port startupCompletion subCommand payload…`

**Startup and completion information** `ssss cccc`: startup `0000` buffer if necessary, `0001` execute immediately; completion
`0000` no action, `0001` command feedback. BC2 always uses **`0x11`** (execute immediately + feedback) for the motor commands;
the hub then answers with `0x82` feedback messages that BC2 does not evaluate.

Sub-commands (LWP3):

| ID | Name | Parameters |
|---|---|---|
| `0x02` | StartPower(Power1, Power2) | int8, int8 (virtual port) |
| `0x05` / `0x06` | SetAccTime / SetDecTime | int16 time 0–10000 ms, int8 profile no. |
| `0x07` | StartSpeed(Speed, MaxPower, UseProfile) | int8, int8, int8 |
| `0x08` | StartSpeed(Speed1, Speed2, MaxPower, UseProfile) | virtual port |
| `0x09` | StartSpeedForTime | int16 time, int8 speed, MaxPower, EndState, UseProfile |
| `0x0B` | StartSpeedForDegrees | int32 degrees, int8 speed, MaxPower, EndState, UseProfile |
| `0x0D` | GotoAbsolutePosition | int32 position, int8 speed (1–100), MaxPower, EndState, UseProfile |
| `0x50` | WriteDirect | raw payload + checksum |
| `0x51` | WriteDirectModeData | uint8 mode + payload; mode 0 of a motor = **StartPower(Power)**, mode 2 = **PresetEncoder(int32)** |

Special values: Power `0` = float, `127` = brake, `-100`…`-1` counter-clockwise, `1`…`100` clockwise. EndState `0` = float,
`126` (`0x7E`) = hold, `127` = brake. UseProfile bit 0 = acceleration profile, bit 1 = deceleration profile.

### 6.2 Normal motor: WriteDirectModeData, mode 0 (StartPower)

BC2 (`GetOutputCommand`) sends for every changed channel value:

| Byte | Value | Meaning |
|---|---|---|
| 0 | `08` | length |
| 1 | `00` | hub ID |
| 2 | `81` | Port Output Command |
| 3 | `00`–`03` | port A–D |
| 4 | `11` | execute immediately, feedback |
| 5 | `51` | WriteDirectModeData |
| 6 | `00` | mode 0 (power) |
| 7 | power | channel value −100 … 100 |

Examples:

```
08 00 81 00 11 51 00 64    port A, +100 %
08 00 81 01 11 51 00 32    port B, +50 %
08 00 81 02 11 51 00 00    port C, 0 = float (stop)
08 00 81 03 11 51 00 CD    port D, BC2 value −50 (see note)
```

- The output value (−1.0 … 1.0 from the controller) becomes an integer −100 … 100.
- **Note (derived from the code):** BC2 encodes negative values as `255 + value` (`GetChannelValue`), not as two's complement
  `256 + value`. −50 therefore becomes `0xCD` (= −51 as int8), −100 becomes `0x9B` (= −101, outside the documented range) and −1
  becomes `0xFE` (= −2). The hub evidently clamps / accepts this (works in practice); the deviation is one percent.
- A value is written once per change (send attempts counter: 10 on change, reset after a successful write); there is no periodic
  re-send for the Technic Hub (`ResendDelay_NormalMotor = TimeSpan.MaxValue`). After each write BC2 waits 10 ms; the four
  channels are processed in a loop.
- Stop = power `00` (float). BC2 does not send brake (`0x7F`) for normal motors.

### 6.3 Servo setup: Port Input Format Setup (`0x41` / `0x42`)

For channels configured as **servo**, BC2 (`SetupChannelForPortInformationAsync`) sets up a combined-mode subscription of the
absolute and the relative position, 20 ms between the writes:

```
05 00 42 pp 02                      0x42 sub-command 0x02: lock LPF2 device for setup
0A 00 41 pp 03 02 00 00 00 01       0x41 single setup: mode 3 (APOS), delta 2, notifications on
0A 00 41 pp 02 02 00 00 00 01       0x41 single setup: mode 2 (POS),  delta 2, notifications on
08 00 42 pp 01 00 30 20             0x42 sub-command 0x01: combination index 0 = mode 3 / dataset 0, mode 2 / dataset 0
05 00 42 pp 03                      0x42 sub-command 0x03: unlock and start with multi-update enabled
```

(`pp` = port ID `00`–`03`.)

| Message | Layout (LWP3) |
|---|---|
| `0x41` | port, mode, uint32 delta interval (change that triggers an update), notification enabled `0`/`1` |
| `0x42` | port, sub-command: `0x01` set mode/dataset combination (combination index + bytes `MMMM DDDD`), `0x02` lock, `0x03` unlock + start multi-update enabled, `0x04` unlock + multi-update disabled, `0x06` reset sensor (to legacy mode 0) |

After this the hub sends `0x46` combined port values (section 4.3) whenever the position changes by ≥ 2°.

### 6.4 Servo: GotoAbsolutePosition (`0x0D`)

BC2 (`GetServoCommand`) sends:

| Byte | Value | Meaning |
|---|---|---|
| 0–2 | `0E 00 81` | length 14, hub ID, Port Output Command |
| 3 | port | `00`–`03` |
| 4 | `11` | execute immediately, feedback |
| 5 | `0D` | GotoAbsolutePosition |
| 6–9 | int32 LE | target position in degrees = max. servo angle × value / 100 |
| 10 | speed | 20–100, see below |
| 11 | `32` | max. power 50 % |
| 12 | `7E` | end state hold |
| 13 | `00` | no acceleration / deceleration profile |

Examples (default max. servo angle 90°):

```
0E 00 81 02 11 0D 2D 00 00 00 32 32 7E 00    port C to +45° (stick at +50 %), speed 50, max. power 50
0E 00 81 00 11 0D A6 FF FF FF 64 32 7E 00    port A to −90° (stick at −100 %), speed 100, max. power 50
```

- **Speed** (`CalculateServoSpeed`): if a new relative position has arrived since the last command, speed = |current position −
  target| clamped to 20 … 100 (far away = fast, close = slow); if no position has been received yet or the last one is older than
  200 ms, speed = 50; otherwise (a position is known but has not changed) the command is skipped for this cycle.
- GotoAbsolutePosition refers to the **relative** encoder position (mode 2 `POS`), not to the absolute one (mode 3 `APOS`; see the
  sharpbrick motor notes). BC2 therefore resets the encoder so that `POS` 0 is the configured base angle (section 6.5).

### 6.5 Servo reset and auto calibration (PresetEncoder, StartPower 0, GotoAbsolutePosition)

On connect (for every servo channel, 300 ms after the setup of 6.3), and when the user resets a channel, BC2 runs
`ResetServoAsync` with the configured base angle (clamped to −180 … 179):

```
0B 00 81 pp 11 51 02 00 00 00 00                  preset encoder: POS := 0
08 00 81 pp 11 51 00 00                           power 0 (float)
0E 00 81 pp 11 0D 00 00 00 00 28 64 7E 00         goto position 0, speed 40, max. power 100, hold
   (50 ms)
08 00 81 pp 11 51 00 00                           power 0
0B 00 81 pp 11 51 02 r0 r1 r2 r3                  preset encoder: POS := normalize(APOS − baseAngle)
0E 00 81 pp 11 0D 00 00 00 00 28 64 7E 00         goto position 0 (= base angle), speed 40
   (500 ms)
08 00 81 pp 11 51 00 00                           power 0
```

If the absolute position afterwards differs from the base angle by more than 5°, BC2 assumes a mechanical limit and rebases to the
current position (preset 0, goto 0, stop) "not to stress the plastic".

The **PresetEncoder** command is WriteDirectModeData mode 2 with an int32 (`0B 00 81 pp 11 51 02 v0 v1 v2 v3`, LWP3 appendix).

**Auto calibration** (`AutoCalibrateServoAsync`, user action): preset 0 + goto 0, then goto −160° and +160° (speed 60, 600 ms each,
stop, 500 ms settle), reading the absolute position at 0, −160 and +160. The middle of the two end positions (or the opposite
direction, whichever is closer to the start) is rounded to the nearest multiple of 90° and stored as the new base angle (returned as
angle / 180); the encoder is then preset so that `POS` 0 = this base angle.

### 6.6 Stepper: StartSpeedForDegrees (`0x0B`)

For channels configured as **stepper** BC2 sends one command when the channel value changes to exactly ±100 % (e.g. a button
press):

```
0E 00 81 pp 11 0B 5A 00 00 00 32 32 7E 00    turn +90° (default stepper angle), speed +50, max. power 50, hold
0E 00 81 pp 11 0B 5A 00 00 00 CE 32 7E 00    turn  90° in the other direction (speed −50 = 0xCE)
```

| Byte | Value |
|---|---|
| 6–9 | int32 degrees = configured stepper angle (default 90 = `5A 00 00 00`) |
| 10 | speed `0x32` (+50) or `0xCE` (−50); the sign gives the direction |
| 11 | max. power `0x32` (50 %) |
| 12 | end state `0x7E` hold |
| 13 | `0x00` no profile |

Other values (e.g. back to 0) send nothing.

### 6.7 Virtual ports (not used)

LWP3 allows combining two ports of the same motor type into one **virtual port** with message `0x61` (connect: `06 00 61 01 pA pB`,
disconnect: `05 00 61 00 pV`); the hub answers with an *Attached Virtual I/O* event (`0x04`, event `0x02`) that names the new port
ID. Both motors can then be driven with the dual sub-commands (`0x02` StartPower(Power1, Power2), `0x08` StartSpeed(Speed1,
Speed2, …)).

`ControlPlusDevice` contains a helper `SendOutputValueVirtualAsync` with the buffer `08 00 81 vp 00 02 p1 p2` (StartPower(Power1,
Power2), startup `0x00` = buffered, no feedback, write without response), but it is **never called**, and BC2 never sends `0x61`.
For the Technic Hub, all four ports are driven individually.

### 6.8 Not used by BC2

BC2 does not use the Technic Hub's internal devices: no status LED colour (port `0x32`; BC2 only sets the LED of the Technic Move
hub, port `0x3F`), no IMU / tilt values, no current / voltage / temperature subscriptions, no hub actions (switch off, disconnect),
no StartSpeed (`0x07`) and no acceleration profiles. The battery level is read only once, on connect (property `0x06`).

---

## 7. Connection sequence in BrickController2

1. Scan: recognise the hub by manufacturer data `97 03 xx 80` and a non-empty name (section 1.1).
2. Connect, discover services, find `0x1623` / `0x1624`, enable notifications (section 2).
3. Wait up to 1 s for the *Hub Attached I/O* reports to settle (section 4.2).
4. Optional (device information requested): request FW version, HW version, battery level (section 4.1).
5. For every servo channel: input format setup (6.3), 300 ms, servo reset to the base angle (6.5).
6. Output loop: for each of the 4 channels, according to its output type, normal motor (6.2), servo (6.4) or stepper (6.6) commands.
   On connect all output values are reset to 0.
7. Disconnect: disable notifications.

`TechnicHubDevice` itself only sets the device type and the number of channels (4); all protocol logic is shared with the other
LWP3 hubs in `ControlPlusDevice` / `WirelessProtocolBasedDevice`.

---

## 8. Notes and differences to other hubs

- **Same driver as other LEGO hubs:** BC2 drives the Powered Up hub 88009 (`PoweredUpDevice`, 2 channels A/B), the Boost Move hub
  (`BoostDevice`, 4 channels with port IDs 0–3) and the Technic Hub with the same `ControlPlusDevice` code; only the number of
  channels differs. The Technic Move hub (`0x84`) and the Duplo train hub (`0x20`) have own implementations (fixed internal ports,
  e.g. `0x32`–`0x36` and `0x3F` on the Technic Move hub). WeDo 2.0 does not speak LWP3.
- **Compared with the GATT hubs of this repository** (Mould King [MKH4.0](../MouldKing/MKH4.0.md) with an ASCII protocol on
  service `0xAE3A`, [DIY module](../MouldKing/MK-DIY.md) with a binary frame): the LWP3 protocol is officially documented, has a
  self-describing port model (attached I/O events with IO type IDs, port mode information) and absolute / relative encoder
  positions as notifications; servo positioning is done by the hub (GotoAbsolutePosition) instead of by the app.
- **No failsafe documented:** the LWP3 document does not describe a timeout that stops the motors when the controller stops sending.
  BC2 does not send keep-alive messages; a disconnect is detected by the BLE link supervision. Whether the hub stops the motors on a
  link loss is not documented here (to be verified).
- The **IO type IDs** above `0x0028`, the system type `0x80` and the internal port IDs come from open-source libraries, not from the
  LEGO document; they are consistent between sharpbrick/docs, node-poweredup and BC2.

---

## 9. References

- LEGO Wireless Protocol 3.0.00 documentation: <https://lego.github.io/lego-ble-wireless-protocol-docs/> – GATT service, advertising,
  common header, message types, hub properties, attached I/O, port input format setup, port value, port output command and its
  sub-commands, WriteDirectModeData appendix.
- BrickController2: <https://github.com/J0EK3R/brickcontroller2> (upstream <https://github.com/vicocz/brickcontroller2>), files listed in
  the source block above.
- sharpbrick/docs (implementation-independent LWP3 device documentation): <https://github.com/sharpbrick/docs> –
  `hubs/technicmediumhub.md`, `devices/techniclargelinearmotor.md`, `devices/technicmediumhub-tiltsensor.md`.
- node-poweredup: <https://github.com/nathankellenicki/node-poweredup> – `src/hubs/technicmediumhub.ts` (port map),
  `src/consts.ts` (device types, manufacturer data IDs).
- Pybricks Technic Hub API (hardware features: status light, centre button, IMU with acceleration / angular velocity / tilt, battery
  voltage and current): <https://docs.pybricks.com/en/latest/hubs/technichub.html>.
- LEGO product page: <https://www.lego.com/product/technic-hub-88012> (4 I/O ports, integrated tilt sensor, 6 × AA, Technic CONTROL+ and
  Powered Up apps).
- Brickset: <https://brickset.com/sets/88012-1/Technic-Hub> (year, theme, item numbers).

---

## 10. Open questions

- Exact advertising data of a real Technic Hub (bytes after the system type, default device name), and whether the hub answers
  property `0x0B` with `0x80`.
- Byte order and bit meaning of the uint16 pointer in *Port Value (CombinedMode)* – BC2 evaluates only byte 5 (section 4.3).
- Whether the hub clamps BC2's off-by-one negative power values (`0x9B` for −100, section 6.2) to −100 or treats them otherwise.
- Behaviour of the hub on BLE link loss (do the motors stop?) and whether there is any command timeout.
- Port ID that the Technic Hub assigns to a virtual port (not observed).
- Purpose of the second temperature sensor (port `0x60`) and of the gesture sensor (port `0x64`) modes.
- Internal hardware (MCU, BLE chip, motor drivers, IMU chip) – not opened / photographed yet.
