# JIESTAR

Protocol descriptions of the JIESTAR Smart Creative Modules (SCM) and of the original SCM8 handset.
Overview of all vendors: [../README.md](../README.md).

The modules are controlled via **BLE advertising** (manufacturer ID `0xFFF0`); on air the
telegrams appear as XN297L frames, the same radio layer as Mould King
(see [../Chips/XN297L.md](../Chips/XN297L.md)).

## Contents

| Image | File | Content |
|---|---|---|
| <img src="img/jiestarscm4_image.png" alt="" height="48"> | [SCM4.md](SCM4.md) | SCM4 module – 4 analog channels (nibble) × 3 devices, slot = BLE channel 37/38/39 |
| <img src="img/jiestarscm8_image.png" alt="" height="48"> | [SCM8.md](SCM8.md) | SCM8 module – 8 analog channels (nibble) × 3 devices, one telegram per device; receiver photos |
| <img src="img/scm8_remote_front.png" alt="" height="48"> | [SCM8-Remote.md](SCM8-Remote.md) | original SCM8 2.4 GHz handset – native XN297L frames, measured with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware): binding, channel hopping, telegram layout; handset photos |
|  | [SCM8-Manual.md](SCM8-Manual.md) | summary of the printed operating instructions (receiver "J101", handset, series mode, direction reversal, module 1 … 3) with links to the measurements |
|  | [SCM8-Capture-Plan.md](SCM8-Capture-Plan.md) | step-by-step measurement plan for the SCM8 handset (in progress, results go to SCM8-Remote.md) |
|  | [img/](img/README.md) | device images, photos and SVG frame diagrams used by these documents |
|  | [models/](models/README.md) | own 3D models of the SCM4 and SCM8 (glTF binary, shown in the <a href="https://j0ek3r.github.io/bluetooth-protocols/viewer/" target="_blank" rel="noopener">3D viewer</a>) |
