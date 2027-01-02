# Mould King

Protocol descriptions of the Mould King receiver modules and of the original MK4.0 handset.
Overview of all vendors: [../README.md](../README.md).

All modules except the MKH4.0, the MKH6.0 and the DIY module are controlled via **BLE advertising**: the app sends telegrams that
appear on air as XN297L frames (see [../Chips/XN297L.md](../Chips/XN297L.md)). The MKH4.0 / MKH6.0 hubs and the DIY module are
real BLE peripherals and are controlled via a **GATT connection**.

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/mk3_image.png" alt="" height="48"> | [MK3.0.md](MK3.0.md) | MK3.0 module – BLE advertising, 2 analog channels (byte) + 2 on/off functions |
| <img src="img/mk3_8_image.png" alt="" height="48"> | [MK3.8.md](MK3.8.md) | MK3.8 module – BLE advertising, 4 analog channels (nibble) + left/right |
| <img src="img/mk4_image.png" alt="" height="48"> | [MK4.0.md](MK4.0.md) | MK4.0 receiver – BLE advertising, 4 analog channels (nibble) × 3 devices in one shared telegram; photos of housing and receiver board |
| <img src="img/mk4_remote_front.png" alt="" height="48"> | [MK4.0-Remote.md](MK4.0-Remote.md) | original MK4.0 2.4 GHz handset – native XN297L frames, measured with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware): binding, channel hopping, telegram layout |
|  | [MK4.0-Remote-vs-BLE.md](MK4.0-Remote-vs-BLE.md) | layer-by-layer comparison of the original handset and the app (shared XN297L frame layer, different frequency, address and telegram format) |
|  | [MK4.0-Capture-Plan.md](MK4.0-Capture-Plan.md) | measurement plan for the open questions of the MK4.0 handset (hypotheses, no results yet) |
| <img src="img/mk5_image.png" alt="" height="48"> | [MK5.0.md](MK5.0.md) | MK5.0 tank module – BLE advertising, same telegrams as MK4.0: drive, turret, shot, turn + turret lock |
| <img src="img/mk6_image.png" alt="" height="48"> | [MK6.0.md](MK6.0.md) | MK6.0 module – BLE advertising, 6 analog channels (byte) × 3 devices, one telegram per device; housing photos |
| <img src="img/mkh4_housing_perspective.png" alt="" height="48"> | [MKH4.0.md](MKH4.0.md) | MKH4.0 hub – GATT service `0xAE3A`, ASCII command protocol, 4 ports (motor or servo), complete command set, limits, identification by name; list of Mould King sets using the hub |
| <img src="img/mkh6_housing_perspective2.png" alt="" height="48"> | [MKH6.0.md](MKH6.0.md) | MKH6.0 hub – GATT service `0xAE3A`, ASCII command protocol like the MKH4.0 but 6 ports (A–F); not the advertising-based MK6.0; hardware: MM32SPIN05PF MCU, JieLi BLE chip, 6 × SA8321; photos |
| <img src="img/mkdiy_housing_perspective.png" alt="" height="48"> | [MK-DIY.md](MK-DIY.md) | Mould King DIY module – GATT service `0xAE3A`, binary 18-byte command frame with checksum, 4 motor ports; hardware: JieLi AC6965E MCU, 4 × SA8321 motor drivers, 2S LiPo; photos |
|  | [img/](img/README.md) | device images, photos and SVG frame diagrams used by these documents |
|  | [models/](models/README.md) | own 3D models of the modules, hubs and H motors (glTF binary, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">3D viewer</a>) |
