# STIX

***STIX will always be free to use. Donations are never expected or required, but if the app has been helpful and you'd like to support future updates and controller support, anything is genuinely appreciated:*** ☕ ***[Support STIX on Ko-fi](https://ko-fi.com/bradlo)***

**WEB VERSION** **https://stixcontroller.netlify.app/** **FIRMWARE DOWNLOAD AND UPDATE IS REQUIRED FOR ALL FEATURES TO WORK** 

Some features are limited to the desktop app, have issues? DM me on TikTok @bradlo_

Custom firmware and Windows configurator for the **GameSir G7 Pro 8K PC**.

STIX lets you tune your sticks, triggers, buttons, and profiles, then save everything directly to the controller's built-in memory. Once you click **Save to Controller**, you can close STIX completely and your settings stay on the controller even if you unplug it or use another PC.

> **Supported Controller:** **GameSir G7 Pro 8K PC only**. This does **not** work with the original Xbox-licensed G7 Pro Tri-Mode (1,000 Hz). The built-in flasher verifies your exact hardware before writing anything and automatically blocks unsupported controllers.

---

## Download & Install

1. Open the **[Latest Release](https://github.com/oldarb/STIX/releases/latest)** and download **`STIX-Setup.exe`** (or **`STIX-G7Pro8K-Release.zip`** for the portable no-install version).
2. Run `STIX-Setup.exe`. Because this is an independent, unsigned app, Windows SmartScreen may show a warning — click **More info → Run anyway** to install.
3. Plug your GameSir G7 Pro 8K straight into a motherboard USB port and open STIX.
4. Click **Firmware** in the top bar and follow the walkthrough to install **`2.3.9-STIX-v4.3.3`**. Your profiles are backed up automatically before flashing.

---

## STIX Firmware (`2.3.9-STIX-v4.3.3`) vs. Stock GameSir `2.3.9`

STIX firmware is built on top of official GameSir `2.3.9` without altering any stock functions. Every feature defaults to standard stock behavior until you turn it on, and official stock `2.3.9` is included inside the app for 1-click recovery anytime.

| Feature | Stock GameSir 2.3.9 | STIX Firmware (`v4.3.3`) |
|---|---|---|
| Stick Response Curves | Basic presets | 10-point custom curves per stick, built-in curve presets, intensity slider, and `STIX.` share codes |
| Stick Precision (Bit-Depth) | One shared setting (`8–12 bit`) | Shared base (`8–12 bit`) or up to **4 independent radial zones per stick** |
| Anti-Snapback | None | Per-stick Anti-Snapback with an active-hold guard so fast flicks aren't clipped |
| Stick Smoothing (RC Filter) | None | `0–100` smoothing per stick with trigger activation (`Always`, `LT`, `RT`, `LT+RT`, `LT or RT`) |
| Flick-Safe Smoothing | None | Steadies slow micro-aiming while dropping smoothing to `0 ms` on fast flicks |
| Target Circularity | Fixed | Adjustable `0.0% – 15.0%` per stick (round vs. square outer feel) |
| Turbo & Latch | Basic | Hardware Turbo (`1–60 Hz`) and toggle-hold Latch, including `L4/R4/L5/R5` |
| Rapid Trigger | Basic trigger controls | Dynamic lift-to-reset Rapid Trigger on `LT` and `RT` with adjustable sensitivity |
| Stock Recovery | Separate tool | Official stock `2.3.9` built into STIX for 1-click restore anytime |

---

## Stick Precision & Multi-Zone Bit-Depth

STIX lets you set how finely your sticks step movement — from **8-bit (256 steps)** up to **12-bit (4,096 steps)** — with live zone and step readouts for both sticks:

- **Base Stick Precision:** Choose one global bit-depth (`8`, `9`, `10`, `11`, or `12-bit`) for both sticks when Multi-Zone is off.
- **Independent Multi-Zone Bit-Depth:** Split the **Left Stick** and **Right Stick** independently into up to **4 concentric radial zones**, each with its own bit-depth (`8–12 bit`). For example, you can run `12-bit` near the center for fine aim control and a lower bit-depth on the outer ring, or run completely separate setups on your movement and aim sticks.
- **Resolution Presets:** Built-in presets (including Classic 8-Bit) let you switch setups quickly without configuring each ring by hand.

---

## App Features (`v1.1.0`)

### Overview & Button Mapping
- **Polling Rate:** Choose from **250, 500, 1,000, 2,000, 4,000, or 8,000 Hz**.
- **Onboard Profile Slots (`P1–P4`):** Manage and switch between all 4 profiles saved in the controller's memory.
- **Interactive Button Mapping:** Click any button or paddle on the controller diagram to jump straight to its remap, multi-bind, keyboard bind, Turbo, or Latch settings.
- **Live Status Bar:** Shows connection status, polling rate, and firmware version at a glance.

### Sticks
- **Independent Left & Right Stick Tuning:** Configure 10-point response curves, curve presets, deadzones, anti-deadzones, target circularity, Anti-Snapback, RC smoothing, and Multi-Zone bit-depth separately for each stick.
- **1-Click Undo:** Step back immediately if you don't like a change.

### Triggers & Haptics
- **Live Trigger Gauges & Curves:** Real-time pressure bars and custom response curves for `LT` and `RT`.
- **Hair-Trigger Calibration:** Resting sweet-spot finder for dialing in trigger deadzones.
- **Rapid Trigger & Rumble:** Adjustable Rapid Trigger reset sensitivity and motor rumble controls.

### The Lab
- **Dual-Stick Circularity Tester:** Live 32-sector circularity error readout for both sticks.
- **Aim Trainer & Smart Curve Maker:** Tracking drill (`30s / 45s / 60s`) that measures tracking error and overshoot, then generates a custom `STIX` curve you can apply directly to your sticks.
- **Game Sensitivity Simulator:** Matches turn speed, FOV, and response curve math for Call of Duty (BO6 / Warzone / BO7 / MW4), Apex Legends, Halo Infinite, Fortnite, Overwatch 2, and Rainbow Six Siege.
- **Right Stick Movement Heatmap & CSV Export:** 2D stick-position map and 0–100% tilt distribution breakdown (useful for placing Precision Zones), plus raw telemetry recording and CSV export.

### System & Profiles
- **PC Profile Library:** Save unlimited profiles with mini curve previews on each card.
- **1-Click Profile Share Codes (`STIX1.`):** Copy your full setup as a short code to share with friends, or paste theirs in.
- **Light & Dark Mode:** Switch between light and dark themes from the top bar.
- **System Tray & Windows Startup:** Minimize STIX to the system tray and optionally start silently with Windows.
- **OBS Stream Overlay:** Built-in local browser-source overlay for displaying live controller inputs on stream.
- **Automatic Updates & Backups:** Checks GitHub for 1-click app updates, saves automatic profile backups to `Documents\STIX Backups`, and lets you restore official stock `2.3.9` firmware anytime.
