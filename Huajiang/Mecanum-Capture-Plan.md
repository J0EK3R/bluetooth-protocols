# Huajiang Mecanum Chassis – Capture plan for the original remote control

> Purpose: step-by-step measurement guide for the original 2.4 GHz remote control ([Mecanum-Remote.md](Mecanum-Remote.md), board `JF-LK03T-2.4G`) and the chassis receiver ([Mecanum.md](Mecanum.md), main board `JF-LK03R-2.4G`) with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware) (firmware 2.1, XN297L **and** BLE interface on the same dongle).
> Status: **closed** (2026-12-02) – Q1 and Q4 answered, Q2 and Q5 partly, Q6 meaning known from the manual (telegram open), Q3, Q7 open. The remote transmits a
> proprietary signal, most likely at 250 kbps, which the nRF52840 cannot demodulate; see the
> [result](Mecanum-Remote.md#5-radio-parameters-measured), the [conclusion](Mecanum-Remote.md#6-conclusion) and the
> [runs actually done](#11-runs-done).
> Last updated: 2026-12-02

## Contents

1. [Purpose and open questions](#1-purpose-and-open-questions)
2. [Equipment and preparation](#2-equipment-and-preparation)
3. [Session order](#3-session-order)
4. [Session 0 – BLE check](#4-session-0--ble-check)
5. [Session 1 – Find the remote](#5-session-1--find-the-remote)
6. [Session 2 – Lock onto the remote](#6-session-2--lock-onto-the-remote)
7. [Session 3 – Remote + chassis](#7-session-3--remote--chassis)
8. [Session 4 – Button mapping](#8-session-4--button-mapping)
9. [Optional – `DAT` side channel](#9-optional--dat-side-channel)
10. [Recording the results](#10-recording-the-results)
11. [Runs done](#11-runs-done)

---

## 1. Purpose and open questions

Nothing is known about the radio link yet. Remote and chassis each carry an unmarked SOP-16 with a 24 MHz crystal
and a PCB antenna – the same arrangement as the XN297L-type handsets of the [MK4.0](../MouldKing/MK4.0-Remote.md)
and the [SCM8](../JieStar/SCM8-Remote.md). This plan therefore starts with the settings that found those handsets.

| # | Question | Status |
|---|---|---|
| Q1 | BLE (advertising) or proprietary 2.4 GHz frame? | **answered:** proprietary 2.4 GHz, no BLE advertiser (A1 / A2) |
| Q2 | Frequency / frequencies, data rate | **partly:** 2408 / 2424 / 2440 / 2456 MHz measured; rate inferred (below 1 Mbps, most likely 250 kbps), not confirmed |
| Q3 | Address (on-air bytes), payload length, framing (XN297L scrambler + CRC?) | open – no valid XN297L / nRF24 frame at 1 or 2 Mbps (C1 / C2) |
| Q4 | Does the remote transmit continuously when switched on, or only while a button is pressed? | **answered:** continuously, with or without key press (E1) |
| Q5 | Bind phase (fixed channel / address) and operation phase (hopping)? Identity fixed or generated at power-on? | **partly:** no separate bind channel; linked state visible as a period change 19.05 → ~19.9 ms (F1); identity fixed or generated: open |
| Q6 | Telegram layout: which bit / byte is which of the 10 buttons; mapping to ports `A` … `D` | **meaning per manual** (not verified by capture): the pads are motion commands, not ports – `A1` / `A2` forward / backward, `B1` / `B2` sideways left / right, `C1` / `C2` diagonal, `D1` / `D2` rotate; holding two buttons of the same label for > 3 s switches the direction of movement ([Mecanum-Remote.md §4](Mecanum-Remote.md#4-controls)). Telegram layout and whether the mixing is done in the remote or the chassis: open (not pursued) |
| Q7 | Function of the 2 square buttons (speed step, mode, light, sound?) | open (not pursued; not explained in the manual) |

Writing convention as in the [SCM8 capture plan](../JieStar/SCM8-Capture-Plan.md): only measured values go into the
result document ([Mecanum-Remote.md](Mecanum-Remote.md)); interpretations are marked as such.

---

## 2. Equipment and preparation

| Item | Needed for |
|---|---|
| nRF52840 MDK USB dongle with **XN297L sniffer firmware 2.1** (contains the BLE interface as well) | all sessions |
| Mecanum remote control with fresh 2 x AAA | all sessions |
| Mecanum chassis, charged (USB-C) – reassembled or open | sessions 3, 4 |
| PC with Wireshark (extcap) or Python 3 + `pyserial` for `--print` | all sessions |
| logic analyzer (optional) | section 9 |

Console command (run from the repository root, replace `<PORT>`, e.g. `COM5`):

```bash
SNIFF="python -u ble-sniffer-firmware/extcap/xn297l_sniffer.py --print --show-bad --port <PORT>"
# each run: $SNIFF <options> | tee R<run>.log
```

Hints: dongle 0.5 … 1 m from the remote; 2.4 GHz Wi-Fi off if possible; keep each run below 70 minutes. For every
run note what you did and when (pressed buttons with times, LED state of remote and chassis). Raw logs are **not**
committed; send them for the analysis.

> In practice the runs were done with the timed PowerShell runner of the
> [capture workflow](../Tools/Capture-Workflow.md) and with the remote only **5 … 10 cm** from the dongle (the
> signal never exceeded −69 dBm even there); see [section 11](#11-runs-done).

**Q4 first:** since the remote has only buttons, it may transmit only while a button is pressed. Unless a run says
otherwise, **hold one button (upper pad, `A` right)** for the whole run, or press it repeatedly – then a silent
remote is not mistaken for "nothing found".

---

## 3. Session order

| Session | Device state | Runs | Questions | Time | Status |
|---|---|---|---|---|---|
| 0 BLE check | remote on, chassis off | R0.1, R0.2 | Q1 | 10 min | **done** as A1 / A2 |
| 1 Find | remote on, chassis off | R1.a, R1.1 … R1.5 | Q1, Q2, Q3 | 15 … 30 min | **done** as B1 … B3 (raw scan) and C1 / C2 (promiscuous on the found channels) |
| 2 Lock on | remote on, chassis off | R2.1 … R2.3 | Q3, Q4, Q5 | 20 min | **done** as D1 … D4 and E1 (R2.3 not possible: no address) |
| 3 Remote + chassis | chassis on, binding | R3.1 … R3.3 | Q2, Q5 | 30 min | **partly done** as F1; rest not pursued |
| 4 Mapping | bound | R4.1 … R4.3 | Q6, Q7 | 30 min | not pursued (frames cannot be decoded) |

Stop session 1 as soon as a run finds the remote and go on with session 2. The runs actually done are listed in
[section 11](#11-runs-done); the optional `DAT` side channel (section 9) was not pursued either.

---

## 4. Session 0 – BLE check

Interface **BLE sniffer (nRF52840 dongle)** in Wireshark (no reflashing needed).

| Run | State | Duration |
|---|---|---|
| R0.1 | everything off (reference: BLE devices around) | 30 s |
| R0.2 | remote **on**, chassis off; press every button a few times | 60 s |

Filter: `btle.advertising_header && btle.rssi > -60`, dongle close to the remote. A new advertiser in R0.2 with data
that changes with the buttons → Q1 = BLE, send the JSON export, the rest of this plan is replaced. Nothing new → session 1.

---

## 5. Session 1 – Find the remote

Interface / console: **XN297L**. Chassis **off**, so that a possible bind phase of the remote stays active.

### R1.a – Known bind channel first

The MK4.0 and SCM8 handsets were both found on 2411 MHz at 1 Mbps.

| Run | Options | Duration |
|---|---|---|
| R1.a | `--mode promiscuous --address-length 5 --payload-length 0 --channels 11 --dwell 0 --rate nrf1m` | 60 s |

Switch the remote on at the start of the run; after 20 s hold `A` right for 10 s; after 40 s switch it off and on
again. Frames with `CRC ok` and RSSI > −85 dBm → remote found, go to session 2.

### R1.1 … R1.4 – Full channel scan

| Run | State | Options | Duration |
|---|---|---|---|
| R1.1 reference | everything off | `--mode promiscuous --address-length 5 --payload-length 0 --channels 0-83 --dwell 50 --rate nrf1m` | 120 s |
| R1.2 | remote on, button held | same as R1.1 | 120 s |
| R1.3 | remote on, button held | same, `--rate nrf2m` | 120 s |
| R1.4 | remote on, button held | same, `--rate ble1m` | 120 s |

During R1.2 … R1.4 switch the remote off and on every ~40 s. Wireshark filter: `xn297l.crc_ok == 1 && xn297l.hdr.rssi > -85`.

| Observation | Meaning | Next step |
|---|---|---|
| frames with `CRC ok`, RSSI > −85 dBm, not in R1.1 | remote found: channel, rate, address, payload length | session 2 |
| strong repeated hits (> −70 dBm) on one channel, CRC always bad | transmitter present, framing does not match | on that channel only: `--address-length 3` / `4`, other rates, `--no-scramble` |
| hits on 2–3 neighbouring channels, CRC bad | copies of one strong transmitter | take the strongest channel |
| nothing at all | non-XN297L chip or other preamble | R1.5 |

### R1.5 – Raw mode (only if R1.1 … R1.4 found nothing)

| Run | Options | Duration |
|---|---|---|
| R1.5a | `--mode raw --sync AAAAAA --raw-length 64 --channels 0-83 --dwell 50 --rate nrf1m` | 120 s |
| R1.5b | same with `--sync 555555` | 120 s |
| R1.5c | R1.5a and R1.5b with `--rate nrf2m` | 2 x 120 s |

Look for a channel with strong, regularly repeated captures whose first bytes are always the same – that is the sync
word of the remote (see [sniffer README §1](https://github.com/J0EK3R/ble-sniffer-firmware#1-sync-modes), example:
[CaDA CJV8011 plan](../CaDA/CJV8011-Capture-Plan.md)).

---

## 6. Session 2 – Lock onto the remote

Settings from session 1 (channel, rate, address). Chassis still off.

| Run | Options | Action | Answers |
|---|---|---|---|
| R2.1 | found channel, `--dwell 0`, promiscuous | remote on, **no button** for 30 s, then `A` right for 10 s, then nothing for 20 s | Q4 (continuous or only on key press), frame interval |
| R2.2 | as R2.1 | switch the remote off / on 5 times, 10 s each, no buttons | Q5: bind payload / address constant across power-ons? |
| R2.3 | address mode with the found `TX_ADDR`, `--payload-length <n>` | 60 s, press each button once | robust reception, first look at the payload |

---

## 7. Session 3 – Remote + chassis

| Run | Options | Action | Answers |
|---|---|---|---|
| R3.1 | bind channel, `--dwell 0` | remote on, after 10 s chassis on; note when the chassis LED changes (bound) | when the bind phase ends; reply from the chassis? |
| R3.2 | promiscuous, `--channels 0-83 --dwell 50`, rate as found | bound, hold `A` right for the whole run | Q2: operating channels (hopping?) |
| R3.3 | one operating channel from R3.2, `--dwell 0` | bound, press `A` right / left alternately | complete operating capture, frame interval |

If R3.1 shows the bind channel stays in use after binding, R3.2 can be skipped.

---

## 8. Session 4 – Button mapping

Settings: a channel where the bound remote is received completely (R3.3 or the bind channel), `--dwell 0`. Wheels in
the air. Press each control **3 times for ~1 s, 2 s apart**, and note the order and which wheel turns in which
direction.

| Run | Buttons | Answers |
|---|---|---|
| R4.1 | upper pad: `A` left, `A` right, `B` up, `B` down; lower pad: `C` left, `C` right, `D` up, `D` down | Q6: bit / byte per button, port → wheel |
| R4.2 | the two square buttons, each 3 x; then hold each for 3 s | Q7 (also watch for sound / light on the chassis) |
| R4.3 | combinations: `A` right + `C` right, `B` up + `D` up, all four forward buttons together | Q6: several ports at the same time, mecanum mixing in the remote or in the chassis? |

Note (added after the plan was closed): per the manual the pads are motion commands `A1` … `D2` (forward / backward,
sideways, diagonal, rotate), not one button pair per port, see [Mecanum-Remote.md §4](Mecanum-Remote.md#4-controls).
In R4.1 / R4.3 note the motion of the whole chassis and the turning direction of each wheel.

---

## 9. Optional – `DAT` side channel

The main board drives the module `JF-LK03B` in the top shell over a single line `DAT`
([Mecanum.md §3](Mecanum.md#3-inside)). With the chassis open and powered: logic analyzer on `DAT` against `GND`
(≥ 1 MS/s), repeat R4.1 / R4.2. Shows what the chassis sends to the module (sound / light commands probable) and
whether it reacts to the square buttons.

---

## 10. Recording the results

- Measured values → [Mecanum-Remote.md](Mecanum-Remote.md) (new sections: radio parameters, bind phase, telegram
  layout, capture settings); status per question → section 1 of this plan.
- Port → wheel mapping → [Mecanum.md](Mecanum.md).
- Logs / `.pcapng` are not committed.

---

## 11. Runs done

The runs were done on 2026-12-01 / 2026-12-02 with the PowerShell runner of the
[capture workflow](../Tools/Capture-Workflow.md) (one console log per run, run name = log name), remote 5 … 10 cm
from the dongle, 2.4 GHz Wi-Fi off. Logs are not committed. Channel numbers are MHz − 2400.

| Run | Interface / options | State / action | Result |
|---|---|---|---|
| A1 | `--interface xn297l_ble` | remote off (reference) | BLE devices around only |
| A2 | `--interface xn297l_ble` | remote on, every button pressed | no new advertiser → not BLE (Q1) |
| B1 | `--mode raw --sync AAAAAA --channels 0-83 --dwell 30 --rate nrf1m` | remote off (reference) | nothing on 8 / 24 / 40 / 56 |
| B2 | as B1 | remote on | hits on 8 / 24 / 40 / 56 |
| B3 | as B1, `--sync 555555` | remote on | hits / best RSSI: ch 8 41 / −72 dBm, ch 24 55 / −72 dBm, ch 40 64 / −71 dBm, ch 56 99 / −71 dBm |
| C1 | `--mode promiscuous --show-bad --address-length 5 --channels 8,24,40,56 --dwell 30 --rate nrf1m` | remote on, 60 s | no frame with a valid CRC |
| C2 | as C1, `--rate nrf2m` | remote on, 60 s | no frame with a valid CRC |
| D1 … D4 | `--mode raw --raw-length 250 --dwell 0 --rate nrf1m`, `--channels 8` / `24` / `40` / `56` | remote on | one burst of ~1.4 … 1.5 ms every 19.05 ms on every channel; bit-pair patterns → rate below 1 Mbps |
| E1 | `--mode raw --sync AAAAAA --raw-length 64 --channels 40 --dwell 0 --rate nrf1m` | 60 s: idle → key held → remote off → remote on | continuous transmission, independent of keys; resumes within ~0.5 s after power-on (Q4) |
| F1 | as E1 | 60 s: remote on, chassis switched on at 10 s | ~2 s later period 19.05 → ~19.9 ms and new burst structure, stays; LEDs steady green (Q5) |

Pitfall seen in an early scan: some hits on 2440 / 2456 MHz were Wi-Fi beacons (102.4 ms grid). Only the runs with
Wi-Fi off and the reference runs B1 / A1 make the channel list reliable.
