# Bluetooth Protocols

Descriptions of the radio / Bluetooth protocols of remote-controlled building-block modules and receivers.

Two kinds of protocols are covered:

- **BLE advertising** – the protocols used by smartphone apps (e.g. BrickController2): the phone sends the control telegrams as BLE advertising packets.
- **Original 2.4 GHz remote controls** – the protocols of the vendors' own handsets, which transmit natively with an XN297L-compatible chip ([MK4.0 handset](MouldKing/MK4.0-Remote.md), [SCM8 handset](JieStar/SCM8-Remote.md)), captured with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware).

**Key finding:** on air both paths produce the same bytes. The app pre-computes a complete XN297L frame (preamble `71 0F 55`, scrambled address, payload and CRC-16) and pre-compensates the BLE whitening, so the bytes the phone transmits are exactly the bytes of a native XN297L frame – the same frame format the original handsets send. The receiver cannot tell the two apart at the frame layer; only frequency, address and telegram content differ. Details: [MK4.0 handset vs. app](MouldKing/MK4.0-Remote-vs-BLE.md), [XN297L](Chips/XN297L.md).

Example – the Mould King MK4.0 Command telegram `7D 7B A7 88 88 88 88 88 88 82` on its way from the app to the air. Rows a–e build the wanted XN297L frame and the BLE whitening sequence, row ① is what the app hands to the BLE stack, row ② what the phone transmits; read MSB first (row ③) it is byte for byte the XN297L frame (row ④):

![MK4.0 Command telegram (neutral): from the raw telegram to the bytes on air](MouldKing/img/mk4.0_command_neutral.svg)

Step-by-step explanation of every row: [MK4.0 §5.5](MouldKing/MK4.0.md#55-byte-by-byte-comparison-ble-packet-vs-xn297l-frame-android) (table) and [MK4.0 §5.6](MouldKing/MK4.0.md#56-step-by-step-how-the-ble-manufacturer-data-is-computed) (how row ① is computed).

All documents are written in Markdown and in English. Protocol details are derived from the BrickController2 source code and unit tests, the official [LEGO Wireless Protocol documentation](https://lego.github.io/lego-ble-wireless-protocol-docs/) (LEGO hubs), datasheets and own analysis; derived (not documented) interpretations are marked as such in the documents.

All devices described here except the Mould King **MKH4.0**, **MKH6.0**, the **DIY module** and the **LEGO** hubs are controlled via BLE advertising (the MK4.0 handset is the radio source, not a controlled device); the MKH4.0 / MKH6.0 use a GATT connection with an ASCII command protocol, the DIY module a GATT connection with a binary command frame and the LEGO Technic Hub a GATT connection with the documented LEGO Wireless Protocol 3.0 (LWP3). The Mould King, JIESTAR and PowerBox telegrams contain a 2-byte app identifier, which the **MK4.0 and the SCM8 evaluate (verified by own tests)**: after power-on the receiver latches the app identifier of the first Connect telegram and then reacts only to Command telegrams with that identifier (no real pairing, see [MK4.0 §4](MouldKing/MK4.0.md#4-app-identifier) and [SCM8 §4](JieStar/SCM8.md#4-app-identifier)). For the **MK6.0** this is partly verified: it binds to the identifier of the Connect telegram, but that it ignores foreign Command telegrams is only reported ([MK6.0 §4](MouldKing/MK6.0.md#4-app-identifier)). For the other Mould King, JIESTAR and PowerBox modules this is not verified. The **CaDA** RaceCar is the exception: it is paired with the app identifier during discovery.

## Contents

### Mould King

The Mould King modules in the first table (except the MK4.0 handset, which transmits native XN297L frames) are controlled via **BLE advertising**: the app encodes its telegrams so that an XN297L-compatible 2.4 GHz frame appears on air (see [XN297L](Chips/XN297L.md)).

| Image | Document | Device | Channels | Connect / Command identifiers |
|---|---|---|---|---|
| <img src="MouldKing/img/mk3_image.png" alt="" height="48"> | [MouldKing/MK3.0.md](MouldKing/MK3.0.md) | MK3.0 module | 2 analog (byte) + 2 on/off functions | `AA…55` / `66…99` |
| <img src="MouldKing/img/mk3_8_image.png" alt="" height="48"> | [MouldKing/MK3.8.md](MouldKing/MK3.8.md) | MK3.8 module | 4 analog (nibble) + left/right | `B1…C1` / `81…C2` |
| <img src="MouldKing/img/mk4_image.png" alt="" height="48"> | [MouldKing/MK4.0.md](MouldKing/MK4.0.md) | MK4.0 receiver | 4 analog (nibble) × 3 devices, shared telegram | `AD…52` / `7D…82` |
| <img src="MouldKing/img/mk4_remote_front.png" alt="" height="48"> | [MouldKing/MK4.0-Remote.md](MouldKing/MK4.0-Remote.md) | MK4.0 original 2.4 GHz handset (native XN297L, captured with the XN297L sniffer) | 4 analog (byte) + 2 three-state, 1 receiver, binding | bind on 2411 MHz, hopping 2423/2441/2458/2466 MHz; [capture plan](MouldKing/MK4.0-Capture-Plan.md) for the open questions |
| <img src="MouldKing/img/mk5_image.png" alt="" height="48"> | [MouldKing/MK5.0.md](MouldKing/MK5.0.md) | MK5.0 tank module | drive, turret, shot, turn + turret lock | `AD…52` / `7D…82` (same as MK4.0) |
| <img src="MouldKing/img/mk6_image.png" alt="" height="48"> | [MouldKing/MK6.0.md](MouldKing/MK6.0.md) | MK6.0 module | 6 analog (byte) × 3 devices, telegram per device | `6D…92` / `61…63` |

Comparison of the original MK4.0 handset and the app: [MouldKing/MK4.0-Remote-vs-BLE.md](MouldKing/MK4.0-Remote-vs-BLE.md) – layer-by-layer comparison with side-by-side on-air example frames (shared XN297L frame layer, different frequency, address and telegram format).

The MKH4.0 and MKH6.0 hubs are real BLE peripherals and are controlled via a **GATT connection**:

| Image | Document | Device | Channels | Transport / commands |
|---|---|---|---|---|
| <img src="MouldKing/img/mkh4_housing_perspective.png" alt="" height="48"> | [MouldKing/MKH4.0.md](MouldKing/MKH4.0.md) | MKH4.0 hub | 4 ports, normal motor (speed) or servo (absolute position, encoder motor) | GATT service `0xAE3A` (write `0xAE3B`, notify `0xAE3C`), ASCII messages `T…W`, complete command set |
| <img src="MouldKing/img/mkh6_housing_perspective2.png" alt="" height="48"> | [MouldKing/MKH6.0.md](MouldKing/MKH6.0.md) | MKH6.0 hub | 6 ports, speed or position | GATT service `0xAE3A`, same ASCII messages `T…W` as the MKH4.0, name `YX-02` / `YX-06` |

The Mould King DIY module is also a real BLE peripheral (GATT, same service `0xAE3A` as the MKH4.0) with a binary command frame:

| Image | Document | Device | Channels | Transport / commands |
|---|---|---|---|---|
| <img src="MouldKing/img/mkdiy_housing_perspective.png" alt="" height="48"> | [MouldKing/MK-DIY.md](MouldKing/MK-DIY.md) | DIY module (board HF-DL4.0RX, JieLi AC6965E) | 4 motor ports (speed byte each) | GATT service `0xAE3A` (write `0xAE3B`, notify `0xAE3C`), 18-byte frame `CC AA BB 01 … cs 33`; manufacturer ID `0xAC33` |

### JIESTAR

Same radio layer as Mould King (BLE advertising → XN297L frame, manufacturer ID `0xFFF0`).

| Image | Document | Device | Channels | Connect / Command identifiers |
|---|---|---|---|---|
| <img src="JieStar/img/jiestarscm4_image.png" alt="" height="48"> | [JieStar/SCM4.md](JieStar/SCM4.md) | SCM4 Smart Creative Module | 4 analog (nibble) × 3 devices, slot = BLE channel 37/38/39 | `A4…5B` / `40…BF` |
| <img src="JieStar/img/jiestarscm8_image.png" alt="" height="48"> | [JieStar/SCM8.md](JieStar/SCM8.md) | SCM8 Smart Creative Module | 8 analog (nibble) × 3 devices, telegram per device; [operating instructions summary](JieStar/SCM8-Manual.md) | `A4…5B` / `41…43` |
| <img src="JieStar/img/scm8_remote_front.png" alt="" height="48"> | [JieStar/SCM8-Remote.md](JieStar/SCM8-Remote.md) | SCM8 original 2.4 GHz handset (native XN297L, captured with the XN297L sniffer) | 4 analog (byte) + 2 further bytes, 1 receiver, binding | bind on 2411 MHz, hopping 2416/2433/2450/2469 MHz; [capture plan](JieStar/SCM8-Capture-Plan.md) for the open questions |

### PowerBox

Same radio layer as Mould King, manufacturer ID `0xFF00`.

| Image | Document | Device | Channels | Connect / Command identifiers |
|---|---|---|---|---|
| <img src="PowerBox/img/powerboxaseries_image.png" alt="" height="48"> | [PowerBox/A-Series.md](PowerBox/A-Series.md) | A Series | 4 analog (nibble) | `A4…5B` / `40…BF` |
| <img src="PowerBox/img/powerboxmbattery_image.png" alt="" height="48"> | [PowerBox/M-Battery.md](PowerBox/M-Battery.md) | M Battery | 1 analog (special byte, sent twice) | `A4…5B` / `40…BF` |

### XPBlock

Radio protocol not known yet; so far only the hardware of the XC5 receiver is documented (own photos).

| Image | Document | Device | Channels | Notes |
|---|---|---|---|---|
| <img src="XPBlock/img/xc5_housing_perspective.png" alt="" height="48"> | [XPBlock/XC5.md](XPBlock/XC5.md) | XC5 receiver (board `JM060RX V2.1`) | 6 motor outputs `A` … `F` (6 pins each) | hardware only: components, battery; radio protocol and controller chip still open |

### Huajiang

Mecanum chassis of Guangzhou Huajiang Technology (name from the box label). Hardware documented (own photos); the remote control uses a proprietary 2.4 GHz link (not BLE, most likely 250 kbps), which cannot be decoded with the nRF52840 sniffer or emulated via BLE advertising – **analysis closed**.

| Image | Document | Device | Channels | Notes |
|---|---|---|---|---|
| <img src="Huajiang/img/mecanum_housing_top.png" alt="" height="48"> | [Huajiang/Mecanum.md](Huajiang/Mecanum.md) | Huajiang Mecanum chassis (4 built-in motors for mecanum wheels, own remote control) | 4 motor outputs `A` … `D` | hardware only: main board `JF-LK03R-2.4G` (unmarked SOP-16 radio chip, 24 MHz crystal, 2 x `SA8302` motor drivers, `TC4056A` charger), 4 motors, Li-ion cell; radio: proprietary 2.4 GHz, analysis closed |
| <img src="Huajiang/img/mecanum_remote_front.png" alt="" height="48"> | [Huajiang/Mecanum-Remote.md](Huajiang/Mecanum-Remote.md) | Huajiang Mecanum original 2.4 GHz remote control (board `JF-LK03T-2.4G`) | 2 cross pads (`A`/`B`, `C`/`D`; per manual motion commands, not ports) + 2 buttons | not BLE: proprietary 2.4 GHz on 2408 / 2424 / 2440 / 2456 MHz, continuous, ~250 kbps (inferred), probably bidirectional; frame format unknown, no BLE emulation possible; [capture plan](Huajiang/Mecanum-Capture-Plan.md) (closed), [manual summary](Huajiang/Mecanum-Manual.md) |

### CaDA

| Image | Document | Device | Channels | Notes |
|---|---|---|---|---|
| <img src="CaDA/img/cada_racecar_image.png" alt="" height="48"> | [CaDA/RaceCar.md](CaDA/RaceCar.md) | RaceCar (Rev1 and Rev2) | throttle, steering (byte), front/rear lights | Rev1: CaDA encryption + XN297L frame (address "CAR") on BLE channel 38; Rev2: plain manufacturer data; pairing via app identifier |
| <img src="CaDA/img/cjv1010_receiver_top.png" alt="" height="48"> | [CaDA/CJV1010.md](CaDA/CJV1010.md) | CJV1010 4-channel 2.4 GHz receiver / battery box | 4 ports (1 red, 2 blue, 3 black, 4 yellow), three states each: neutral / plus / minus | original 2.4 GHz handset CJV8011 only; accepts any CaDA handset without explicit pairing |
| <img src="CaDA/img/cjv8011_remote_front.png" alt="" height="48"> | [CaDA/CJV8011.md](CaDA/CJV8011.md) | CJV8011 original 4-channel 2.4 GHz handset | 4 channels (2 levers + 2 pairs of shoulder buttons), three states each, direction-reversal switch per channel; steering-wheel variant | not BLE, not XN297L: DSSS-like frames, 64-chip codewords = 4 bits, 1 Mchip/s, 2406 / 2427 / 2446 / 2462 MHz; control = two direction masks; no smartphone emulation possible, own transmitter feasible; [capture plan](CaDA/CJV8011-Capture-Plan.md) |

### LEGO

The LEGO hubs are real BLE peripherals and are controlled via a **GATT connection**; recognised by the LEGO company ID `0x0397` in the advertising manufacturer data. Overview in [LEGO/README.md](LEGO/README.md).

| Image | Document | Device | Channels | Transport / commands |
|---|---|---|---|---|
| <img src="LEGO/img/technichub_render.png" alt="" height="48"> | [LEGO/TechnicHub.md](LEGO/TechnicHub.md) | Technic Hub 88012 (Powered Up / Technic CONTROL+) | 4 LPF2 ports A–D: motor (power), servo (absolute position), stepper; internal LED, current, voltage, temperature, IMU | GATT service `00001623-1212-EFDE-1623-785FEABCD123` (characteristic `…1624…`, write + notify), LWP3 messages `len 00 type …`; device byte `0x80` |
| <img src="LEGO/img/wedo2_render.png" alt="" height="48"> | [LEGO/WeDo2.md](LEGO/WeDo2.md) | WeDo 2.0 Smarthub | 2 six-pin ports on the hub, USB-C, one button, light pipe | hardware page only; the GATT protocol is not documented here yet |

### Chips

Radio chips the protocols build on, and the other ICs found on the device boards; overview in [Chips/README.md](Chips/README.md).

| Image | Document | Chip |
|---|---|---|
| <img src="Chips/img/xn297lbw_chip.jpg" alt="" height="48"> | [Chips/XN297L.md](Chips/XN297L.md) | Panchip XN297L 2.4 GHz GFSK transceiver (frame format, scrambler, CRC, BLE emulation) |
| <img src="Chips/img/pan2025b50x_chip.jpg" alt="" height="48"> | [Chips/PAN2025.md](Chips/PAN2025.md) | Panchip PAN2025 2.4 GHz RF SoC / transceiver – MK6.0, MKH4.0 |
| <img src="Chips/img/pan7431_chip.jpg" alt="" height="48"> | [Chips/PAN7431.md](Chips/PAN7431.md) | Panchip PAN7431 radio SoC – SCM8 |
| <img src="Chips/img/2148dmc_chip.jpg" alt="" height="48"> | [Chips/2148dMC.md](Chips/2148dMC.md) | unidentified RF chip `2148dMC` – MK4.0 |
| <img src="Chips/img/ac6965e_chip.jpg" alt="" height="48"> | [Chips/AC6965E.md](Chips/AC6965E.md) | JieLi AC6965E Bluetooth SoC – Mould King DIY module |
| <img src="Chips/img/bp2a835_chip.jpg" alt="" height="48"> | [Chips/BP2A835.md](Chips/BP2A835.md) | JieLi `BP2A835-28A2` Bluetooth LE chip – MKH4.0 |
| <img src="Chips/img/cp2303c_chip.jpg" alt="" height="48"> | [Chips/CP2303C.md](Chips/CP2303C.md) | unidentified IC `CP2303C`, possibly the RF controller – XPBlock XC5 |
| <img src="Chips/img/sa8321_chip.jpg" alt="" height="48"> | [Chips/SA8321.md](Chips/SA8321.md) | Sytatek SA8321 H-bridge motor driver – MK6.0, MKH4.0, DIY module |
| <img src="Chips/img/sa8317e_chip.jpg" alt="" height="48"> | [Chips/SA8317E.md](Chips/SA8317E.md) | Sytatek SA8317E H-bridge motor driver – SCM8 |
| <img src="Chips/img/sa8302_chip.jpg" alt="" height="48"> | [Chips/SA8302.md](Chips/SA8302.md) | Sytatek SA8302 motor driver – Mecanum chassis |
| <img src="Chips/img/mx616_chip.jpg" alt="" height="48"> | [Chips/MX616.md](Chips/MX616.md) | `MX616` motor driver – CaDA CJV1010 |
| <img src="Chips/img/mx6208_chip.jpg" alt="" height="48"> | [Chips/MX6208.md](Chips/MX6208.md) | `MX6208` motor driver – XPBlock XC5 |
| <img src="Chips/img/cc1130t_chip.jpg" alt="" height="48"> | [Chips/CC1130T.md](Chips/CC1130T.md) | unidentified SOP-14 IC `CC1130T` – MK4.0, MK6.0, MKH4.0 |
| <img src="Chips/img/24c64_chip.jpg" alt="" height="48"> | [Chips/24C64.md](Chips/24C64.md) | `24C64` I²C EEPROM – XPBlock XC5 |

### Connectors

Plugs and sockets of the motor ports; overview in [Connectors/README.md](Connectors/README.md).

| Image | Document | Connector |
|---|---|---|
| <img src="Connectors/img/pf_plug_top.png" alt="" height="48"> | [Connectors/PF.md](Connectors/PF.md) | LEGO Power Functions plug (4 contacts `0V` / `C1` / `C2` / `9V`) – MK4.0 and other PF-compatible modules |
| <img src="Connectors/img/h_plug_bottom.png" alt="" height="48"> | [Connectors/MouldKing-H.md](Connectors/MouldKing-H.md) | Mould King H port (6 contacts, pin assignment not confirmed yet) – MKH4.0, MKH6.0, H motors |

### Tools

| Folder | Tool |
|---|---|
| [Tools/nRF52840-MDK-USB-Dongle.md](Tools/nRF52840-MDK-USB-Dongle.md) | <img src="Tools/img/nrf52840_mdk_usb_dongle.jpg" alt="" height="48"> nRF52840 MDK USB Dongle (makerdiary): the USB stick both capture tools run on |
| [Tools/nrf-sniffer-ble](Tools/nrf-sniffer-ble/README.md) | nRF Sniffer for Bluetooth LE on the nRF52840 MDK USB Dongle: firmware backup and installation of the Wireshark capture tool – for BLE advertising and GATT connections |
| [ble-sniffer-firmware](https://github.com/J0EK3R/ble-sniffer-firmware) | XN297L sniffer: firmware for the nRF52840 MDK USB Dongle, Wireshark extcap and Lua dissector – receives XN297L frames (e.g. from original remote controls) and decodes address, payload and CRC; raw mode for unknown chips |
| [Tools/Reverse-Engineering-Guide.md](Tools/Reverse-Engineering-Guide.md) | Guide: decoding the radio link of a new device together with an AI assistant – phases, sniffer settings, analysis techniques, pitfalls, checklist |
| [Tools/Capture-Workflow.md](Tools/Capture-Workflow.md) | Capture workflow – human and AI: timed PowerShell runner for the sniffer console, one log per run, one ZIP for the analysis |

## Repository layout

```
.
├── README.md
├── CaDA/
│   ├── RaceCar.md
│   ├── CJV1010.md
│   ├── CJV8011.md
│   ├── CJV8011-Capture-Plan.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── Chips/
│   ├── XN297L.md
│   ├── …                # one document per IC found on the device boards
│   └── img/
├── Connectors/
│   ├── PF.md            # LEGO Power Functions plug
│   ├── MouldKing-H.md   # Mould King H port (MKH4.0 / MKH6.0)
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── JieStar/
│   ├── SCM4.md
│   ├── SCM8.md
│   ├── SCM8-Remote.md
│   ├── SCM8-Manual.md
│   ├── SCM8-Capture-Plan.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── LEGO/
│   ├── TechnicHub.md
│   ├── WeDo2.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── PowerBox/
│   ├── A-Series.md
│   ├── M-Battery.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── XPBlock/
│   ├── XC5.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── Huajiang/
│   ├── Mecanum.md
│   ├── Mecanum-Remote.md
│   ├── Mecanum-Capture-Plan.md
│   ├── Mecanum-Manual.md
│   ├── img/
│   └── models/          # own 3D models (glTF binary) for the 3D viewer
├── viewer/              # interactive 3D viewer (GitHub Pages) of the models in */models/
├── Tools/
│   ├── nRF52840-MDK-USB-Dongle.md   # the USB stick both tools run on
│   ├── Reverse-Engineering-Guide.md # how to decode a new device together with an AI
│   ├── Capture-Workflow.md          # timed PowerShell capture runs (human + AI)
│   ├── img/             # photos of the dongle
│   ├── nrf-sniffer-ble/ # nRF Sniffer for Bluetooth LE: firmware backup, installation notes
│   └── xn297l-sniffer/  # pointer to the ble-sniffer-firmware repository
└── MouldKing/
    ├── MK3.0.md
    ├── MK3.8.md
    ├── MK4.0.md
    ├── MK4.0-Remote.md
    ├── MK4.0-Capture-Plan.md
    ├── MK4.0-Remote-vs-BLE.md
    ├── MK5.0.md
    ├── MK6.0.md
    ├── MKH4.0.md
    ├── MKH6.0.md
    ├── MK-DIY.md
    ├── models/         # own 3D models (glTF binary) for the 3D viewer
    └── img/            # device images (PNG), board photos (JPEG) and SVG comparison tables (BLE packet vs. XN297L frame)
```

## Conventions

- One folder per vendor, one Markdown file per device or chip, named after the device (`MouldKing/MK4.0.md`, `JieStar/SCM4.md`, `Chips/XN297L.md`).
- Byte sequences are written as hex bytes in transmission order (`71 0F 55`), multi-byte values as `0x…`.
- Every document starts with its sources and a "Last updated" date and ends with a list of open questions.
- Images live in an `img/` folder next to the document that uses them.
- Every folder contains a `README.md` that lists and describes its content.

## Image credits

The device images in `*/img/*_image.png` (Mould King, JIESTAR, PowerBox, CaDA) are taken from [BrickController2](https://github.com/J0EK3R/brickcontroller2) (`BrickController2/UI/Images`), © István Murvai, Vít Německý and Contributors, MIT License. The device renders `*/img/*_render*.png` and the 3D models `*/models/*.glb` (Mould King incl. the H motors, JIESTAR, PowerBox, LEGO, XPBlock, Mecanum, Connectors) are own parametric models and renders (no vendor artwork); interactive <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">3D viewer</a>.

The set images in `MouldKing/img/mkh4_set_*.png` are product photos from the Mould King online store ([mouldkingcorp.com](https://mouldkingcorp.com)), © Mould King, scaled down to 240 × 240 px. The image of 17025 is taken from the Mould King MK+ app.

The image `MouldKing/img/mk4_remote_front.png` is cut out of a product photo on the [amazon.de product page](https://www.amazon.de/Mould-King-wiederaufladbarer-Fernbedienung-programmierbar/dp/B09KY8LL3Y) (MK4.0 handset with receiver), © Mould King / seller, background removed and scaled down.

The board photos `MouldKing/img/mk4_board_*.jpg` and `MouldKing/img/mk4_chip_*.jpg`, the housing photos `MouldKing/img/mk4_housing_*`, the MK6.0 housing photos `MouldKing/img/mk6_housing_*`, the MK6.0 board photos `MouldKing/img/mk6_board_*.png` and `MouldKing/img/mk6_chip_*.jpg`, the Mould King DIY module photos `MouldKing/img/mkdiy_*`, the MKH4.0 housing, board and battery photos `MouldKing/img/mkh4_{housing,board,chip}_*` and `MouldKing/img/mkh4_battery.png`, the MKH6.0 housing, board and battery photos `MouldKing/img/mkh6_{housing,board,chip}_*` and `MouldKing/img/mkh6_battery.png` (PNGs with transparent background, only the close-ups `mkh6_chip_*` are plain cropped JPEGs), the CaDA CJV1010 / CJV8011 photos `CaDA/img/cjv1010_{housing,board,chip}_*`, `CaDA/img/cjv1010_battery.png` and `CaDA/img/cjv8011_{housing,board,chip}_*`, the CaDA RaceCar chassis photos `CaDA/img/racecar_chassis_*`, the PowerBox M Battery housing photos `PowerBox/img/powerboxmbattery_housing_*`, the LEGO WeDo 2.0 housing photos `LEGO/img/wedo2_housing_*`, the LEGO Technic Hub housing and battery photos `LEGO/img/technichub_{housing,base,battery}_*`, and the JIESTAR SCM8 photos `JieStar/img/scm8_{receiver,remote,housing,board,chip,battery}_*`, the XPBlock XC5 photos `XPBlock/img/xc5_{housing,board,chip}_*`, the plug photos `Connectors/img/{pf,h}_plug_*.png` (PNGs with transparent background) and the socket photo `Connectors/img/h_socket_mkh6.jpg`, the Mecanum chassis and remote control photos `Huajiang/img/mecanum_{housing,remote}_*`, `Huajiang/img/mecanum_{board,chip}_*`, `Huajiang/img/mecanum_battery.jpg` are own photos of the repository author (cropped, scaled down, metadata removed; free-standing objects with the background removed; the Mecanum housing, board and remote control photos are PNGs with transparent background, only the close-ups `mecanum_chip_*`, `mecanum_remote_chip` and `mecanum_battery` are plain cropped JPEGs).

The product photos `CaDA/img/cjv1010_receiver_*.png` and `CaDA/img/cjv8011_remote_*.png` are taken from the klemmshop.de product pages ([CJV1010](https://www.klemmshop.de/CaDA-CJV1010-Klemmbaustein-4-Kanal-Empfaenger-/-Akkubox-24-GHz), [CJV8011](https://www.klemmshop.de/CaDA-CJV8011-Klemmbaustein-4-Kanal-Fernsteuerung-24-GHz_2?lang=eng)), © CaDA / klemmshop.de, scaled down to 400 × 400 px (background removed and cropped).

The chip photos `Chips/img/*_chip.jpg` except `xn297lbw_chip.jpg` are cut out of the own board photos listed above (rotated so that the marking is readable).

The chip photo `Chips/img/xn297lbw_chip.jpg` is cut out of the [LCSC product photo](https://www.lcsc.com/product-detail/C20539416.html) of the Vollgo XN297LBW (C20539416), © LCSC, rotated so that the marking is horizontal and cropped.

The photos `Tools/img/nrf52840_mdk_usb_dongle*.jpg` are product photos from the [amazon.de product page](https://www.amazon.de/GeeekPi-nRF52840-MDK-USB-Dongle-Geh%C3%A4use/dp/B07TSJHTSY) of the nRF52840 MDK USB Dongle (makerdiary), scaled down.
