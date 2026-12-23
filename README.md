# STIX
# STIX — Custom Firmware & Configurator for GameSir G7 Pro 8K PC

STIX is a custom Windows app and on-chip firmware suite built specifically for the **GameSir G7 Pro 8K PC**.

Everything runs directly on the controller's built-in chip (up to 8,000 Hz). Once you tune your settings and hit **Save to Controller**, you can close STIX completely and your setup stays saved on the controller — even if you unplug it or move to another PC.

> **Supported Controller:** GameSir G7 Pro 8K PC only. The built-in flasher verifies your exact controller hardware before writing anything, so it will block any other controller for safety.

---

## Download & Install

1. Go to the **[Latest Release](https://github.com/oldarb/STIX/releases/latest)** and download **`STIX-Setup.exe`** (or grab **`STIX-G7Pro8K-Release.zip`** if you prefer a portable version with no install).
2. Run `STIX-Setup.exe`. Because this is an independent, unsigned app, Windows SmartScreen may show a warning — click **More info → Run anyway** to install.
3. Plug your GameSir G7 Pro 8K straight into a motherboard USB port and open STIX.
4. Click **Firmware** in the top bar and follow the quick walkthrough to install STIX firmware (it automatically backs up your profiles first).

---

## Custom Firmware vs. Stock GameSir 2.3.9

STIX firmware (`2.3.9-STIX-v4.2`) is built cleanly on top of official stock `2.3.9` without altering any stock functions. Everything defaults to 100% stock passthrough until you turn it on.

| Feature | Stock GameSir 2.3.9 | STIX Custom Firmware (v4.2) |
|---|---|---|
| Polling Rate | Up to 8,000 Hz | Up to 8,000 Hz |
| Stick Response Curves | Basic presets | Full 10-point custom curves per stick + intensity slider + share codes |
| RC Filter (Smooth / Jitter) | Not available | Bipolar `-100` to `+100` per stick (smooth low-pass or 7-pattern jitter) |
| Velocity-Adaptive Micro-Stability | Not available | Keeps slow micro-aim steady, drops smoothing to 0 ms on fast flicks |
| Target Circularity | Fixed | Adjustable `0.0%` – `15.0%` per stick |
| Stick Precision (Bit-Depth) | Single shared setting (8–12 bit) | Independent 4-zone radial bit-depth (`8–12 bit`) per stick |
| Hardware Turbo & Latch | Basic | On-chip 1–60 Hz Turbo & toggle-hold Latch (works on L4/R4/L5/R5 too) |
| Trigger Rapid Trigger | Basic trigger stops | On-chip Hall-Effect dynamic reset Rapid Trigger on LT & RT |
| Stock Recovery | Separate tool | Official Stock `2.3.9` bundled inside STIX for 1-click restore anytime |

---

## App Features

- **Full Onboard Profile Control:** Manage all 4 onboard profiles (`P1–P4`), polling rate (`250`–`8,000 Hz`), deadzones, anti-deadzones, button remaps, triggers, rumble, motion/gyro, and RGB.
- **Precision Lab:** Live stick telemetry, 32-sector circularity tester, sensor noise profiler, multi-game sensitivity simulator, aim trainer with Smart Curve generator, and a 1-click USB Port Check.
- **Built-In Calibration Guide:** Visual step-by-step guide inside **Sticks & Curves** showing how to run the G7 Pro's hardware stick and trigger calibration.
- **OBS Stream Overlay:** Built-in local browser-source overlay for showing live controller inputs on stream.
- **1-Click Software Updates:** Checks GitHub automatically in the top bar so future app updates install in one click without wiping your profiles.
- **Safe Backups & Stock Restore:** Automatically saves profile backups to `Documents\STIX Backups`, and lets you switch back to official stock `2.3.9` firmware anytime from the **Firmware** menu.
