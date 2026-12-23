# Capture workflow – human and AI

> How measurement runs with the [XN297L sniffer](https://github.com/J0EK3R/ble-sniffer-firmware) (XN297L and BLE interface) are done
> when a person operates the hardware and an AI assistant plans and analyses: timed runs from a PowerShell console
> instead of Wireshark captures. Complements the [reverse engineering guide](Reverse-Engineering-Guide.md).
> Example of a complete programme: [Mecanum capture plan, runs done](../Huajiang/Mecanum-Capture-Plan.md#11-runs-done).
> Last updated: 2026-12-02

## Contents

1. [Why a console runner instead of Wireshark](#1-why-a-console-runner-instead-of-wireshark)
2. [Roles](#2-roles)
3. [Block 0 – setup](#3-block-0--setup)
4. [Runs](#4-runs)
5. [Practical rules](#5-practical-rules)

---

## 1. Why a console runner instead of Wireshark

| Problem with Wireshark runs | Console runner |
|---|---|
| runs were stopped by hand and too early (14 … 20 s instead of the planned 60 s) | every run lasts exactly the planned number of seconds |
| actions (switch on, press a key) had to be timed and noted by hand | the runner prints and beeps each action at the right second – no manual timing notes |
| capture options are set in the extcap dialog, easy to get wrong or to carry over from the previous run | the options are part of the pasted line, visible in the log header |
| the AI has to parse `.pcapng` files and display filters can hide packets | one plain text log per run with a fixed name; all logs go into **one ZIP** the AI parses directly |

The AI hands out ready-to-paste PowerShell blocks; the human only pastes them and watches the device. Wireshark stays
useful for interactive viewing (e.g. browsing decoded frames), not for the planned measurement runs.

## 2. Roles

| Who | Does |
|---|---|
| AI | plans the runs: **always a reference run with the device OFF**, then one changed variable per run (device state, channel, rate, sync word, key); writes Block 0 and one line per run with the run name, duration, options and cues |
| Human | pastes Block 0 once, then each run line one at a time; follows the printed cues; adds short notes per run (LED states, anything odd); sends the ZIP |
| AI | analyses the logs (channels, timing, byte patterns, CRC results) and documents the result |

## 3. Block 0 – setup

Paste once per PowerShell session (multi-line paste is fine for this block). Replace `<Device>` and the port;
the port is shown by `& $Py $Sn --list-ports` after the first four lines.

```powershell
$Py   = (py -3 -c "import sys; print(sys.executable)")
$Sn   = "$env:APPDATA\Wireshark\extcap\xn297l_sniffer.py"
$Port = "COM8"
$Out  = "$HOME\Capture-<Device>"
New-Item -ItemType Directory -Force $Out | Out-Null
Set-Location $Out
function Run($Name, $Sec, $Opts, $Cues = @{}) {
  Write-Host "`n=== $Name ($Sec s) starts in 3 s ===" -ForegroundColor Cyan
  Start-Sleep 3
  $log = Join-Path $Out "$Name.log"
  $p = Start-Process $Py -ArgumentList "-u `"$Sn`" --print --port $Port $Opts" -NoNewWindow -PassThru -RedirectStandardOutput $log -RedirectStandardError "$log.err"
  for ($t = 0; $t -lt $Sec; $t++) {
    if ($Cues.ContainsKey($t)) { [console]::Beep(1000,200); Write-Host ("{0,3} s: {1}" -f $t, $Cues[$t]) -ForegroundColor Yellow }
    if ($p.HasExited) { Write-Host "Sniffer stopped early!" -ForegroundColor Red; break }
    Start-Sleep -Milliseconds 1000
  }
  if (-not $p.HasExited) { Stop-Process $p.Id -Force }
  [console]::Beep(600,500)
  $n = @(Get-Content $log | Where-Object { $_ -notmatch '^#' }).Count
  Write-Host "$Name done: $n lines -> $log" -ForegroundColor Green
  Get-Content "$log.err" -ErrorAction SilentlyContinue
}
```

| Part | Meaning |
|---|---|
| `$Py` | full path of the real `python.exe` resolved via the `py` launcher – the runner starts this one directly (see §5) |
| `$Sn` | the sniffer script in the Wireshark extcap folder ([installation](https://github.com/J0EK3R/ble-sniffer-firmware#31-installation)); it doubles as the console tool (`--print`) |
| `$Port` | serial port of the dongle (`COM8` is an example; `--list-ports` lists the ports) |
| `$Out` | one folder per device; all logs of all runs go there |
| `Run $Name $Sec $Opts $Cues` | one run: 3 s lead time, then starts the sniffer with `-u` (unbuffered, so nothing is lost when the process is killed) and `--print`, stdout → `<Name>.log`, stderr → `<Name>.log.err` |
| cue loop | once per second; if the second is a key of `$Cues`, it beeps and prints the action; stops early (red message) if the sniffer exits on its own, e.g. port busy |
| end | kills the sniffer after `$Sec` seconds, long beep, counts the data lines (lines starting with `#` are status lines of the sniffer and are not counted) and shows any error output |

## 4. Runs

One line per run, pasted **one at a time** (wait for the green "done" line). Names follow the plan (`A1`, `B2`, …)
so that log names and plan agree. Examples:

```powershell
# BLE check: does the device advertise? (reference with the device off first)
Run "A1" 30 "--interface xn297l_ble"
Run "A2" 60 "--interface xn297l_ble" @{0="device ON, press every button"}

# raw scan over the whole band, unknown transmitter
Run "B1" 120 "--mode raw --sync AAAAAA --raw-length 64 --channels 0-83 --dwell 30 --rate nrf1m"
Run "B2" 120 "--mode raw --sync AAAAAA --raw-length 64 --channels 0-83 --dwell 30 --rate nrf1m" @{0="device ON"}

# one fixed channel, behaviour with cues
Run "E1" 60 "--mode raw --sync AAAAAA --raw-length 250 --channels 40 --dwell 0" @{0="device ON, do not touch"; 20="hold A right"; 30="release"; 40="device OFF"; 50="device ON"}

# at the end: everything into one ZIP for the analysis
Compress-Archive -Path "$Out\*" -DestinationPath "$HOME\Capture-<Device>.zip" -Force
```

Cue keys are seconds after the start of the capture (after the 3 s lead time). Options are those of the sniffer
console mode ([XN297L](https://github.com/J0EK3R/ble-sniffer-firmware#33-console-mode-without-wireshark),
[BLE](https://github.com/J0EK3R/ble-sniffer-firmware#62-capturing-in-wireshark)); `--show-bad` adds frames with a bad CRC in promiscuous
and address mode.

## 5. Practical rules

- **Close Wireshark** (and every terminal program) first – otherwise the COM port is busy and the run ends at once
  with "Sniffer stopped early!".
- Start the **real `python.exe`**, not the `py` launcher: the launcher starts Python as a child process, and
  `Stop-Process` would only end the launcher, leaving the port blocked for the next run.
- Device **5 … 10 cm** from the dongle, 2.4 GHz **Wi-Fi off**.
- **Always an OFF reference run** with the same options before calling a hit a device.
- **Wi-Fi beacon pitfall:** raw hits (bursts of ~1.3 … 1.9 ms) locked to a **102.4 ms grid** are Wi-Fi access point
  beacons, not the device – check the timing grid.
- **Unknown transmitter:** raw mode with sync word `AAAAAA` and `555555` (preamble patterns) finds transmitters of any
  frame format; then lock onto the found channels with `--dwell 0`.
- **Bit-pair patterns** in the raw bytes (every second sample constant, e.g. `d0 d0`, runs of 4 … 5 equal bits) mean
  the transmitter is slower than the capture rate – e.g. 250 kbps, which the nRF52840 does not support.
