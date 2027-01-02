# LEGO

Protocol descriptions of the LEGO Bluetooth hubs (Powered Up / Technic CONTROL+).
Overview of all vendors: [../README.md](../README.md).

The LEGO hubs are real BLE peripherals and are controlled via a **GATT connection**. The Powered Up hubs speak the officially
documented [LEGO Wireless Protocol 3.0](https://lego.github.io/lego-ble-wireless-protocol-docs/) (LWP3, service
`00001623-1212-EFDE-1623-785FEABCD123`) and are recognised by the LEGO company ID `0x0397` in the advertising manufacturer data.

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/technichub_render.png" alt="" height="48"> | [TechnicHub.md](TechnicHub.md) | Technic Hub 88012 – LWP3 over GATT, 4 LPF2 ports A–D, internal LED / current / voltage / temperature / IMU ports; advertising (`0x0397`, device byte `0x80`), message format, motor, servo and stepper commands as BrickController2 sends them |
| <img src="img/wedo2_render.png" alt="" height="48"> | [WeDo2.md](WeDo2.md) | WeDo 2.0 Smarthub – hardware page (housing, photos, dimensions); the BLE GATT protocol is not documented here yet |
|  | [img/](img/README.md) | own photos and 3D renders used by these documents |
|  | [models/](models/README.md) | own 3D models of the Technic Hub and the WeDo 2.0 Smarthub (glTF binary, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">3D viewer</a>) |
