# STIX

***STIX will always be free to use. Donations are never expected or required, but if the app has been helpful and you'd like to support future updates and controller support, anything is genuinely appreciated:*** ☕ ***[Support STIX on Ko-fi](https://ko-fi.com/bradlo)***

Have issues? DM me on TikTok @bradlo_

Custom firmware and Windows configurator for the **GameSir G7 Pro 8K PC** and **GameSir Tarantula 8K**.
STIX lets you tune sticks, triggers, buttons, gyro, and profiles, then save everything directly to the controller's built-in memory. Once you save to the controller, you can close STIX completely and your settings stay on the hardware even if you unplug it or move to another PC.
> **Supported Controllers:** **GameSir G7 Pro 8K PC** and **GameSir Tarantula 8K**. The built-in flasher verifies your exact hardware before writing anything and blocks unsupported controllers automatically.
---
## Download & Install
1. Open the **[Latest Release](https://github.com/oldarb/STIX/releases/latest)** and download **`STIX-Setup.exe`** (or **`STIX-Release.zip`** for the portable version).
2. Run `STIX-Setup.exe`. Because this is an independent unsigned app, Windows SmartScreen may show a warning. Click **More info**, then **Run anyway** to install.
3. Plug your controller directly into a motherboard USB port and open STIX.
4. Click **Firmware** in the top bar and follow the walkthrough to install the latest STIX firmware (**`2.3.9-STIX-v4.16`** for G7 Pro 8K or **`2.5.4-STIX-v4.9-rc9`** for Tarantula 8K). Your profiles are backed up automatically before flashing.
Official stock firmware is included inside the updater so you can restore back to stock anytime with one click.
---
## App Features (`v1.5.5`)
### Overview & Button Mapping
* **Polling Rate:** Choose from 250, 500, 1,000, 2,000, 4,000, or 8,000 Hz.
* **Onboard Profile Slots (`P1` to `P4`):** Manage and switch between all 4 profiles stored in the controller's memory. On G7 Pro 8K (`v4.16`), every custom DSP setting is stored independently per slot so profiles do not bleed into each other even with STIX closed.
* **Interactive Button Mapping:** Click any button or paddle on the controller diagram to edit remaps, multi-binds, keyboard binds, Turbo (`1 to 60 Hz`), or Latch.
* **Live Status Bar:** Displays connection state, polling rate, firmware version, and update status at a glance.
### Sticks
* **Independent Left & Right Stick Tuning:** Configure custom response curves (up to 10 points per stick), built-in presets, curve intensity, and `0.1%` step deadzones and anti-deadzones separately for each stick.
* **Multi-Zone Bit-Depth & Precision:** Run a shared base bit-depth or split each stick independently into up to 4 radial zones with its own precision setting.
* **Smoothing, Anti-Snapback & Reversal:** Per-stick RC smoothing with trigger activation (`Always`, `LT`, `RT`, `LT+RT`, `LT or RT`), Flick-Safe smoothing that drops to `0 ms` on fast flicks, Anti-Snapback with hold guard, and Rapid Reversal.
* **Target Circularity:** Adjustable `0.0% to 15.0%` per stick.
* **Swap Sticks & D-Pad 4-Way Lock:** Available per profile directly on hardware.
### Triggers & Haptics
* **Live Trigger Gauges & Curves:** Real-time pressure bars and custom response curves for `LT` and `RT`.
* **0.1% Trigger Deadzones:** Fine-tune `LT` and `RT` min and max deadzones in `0.1%` increments with one-decimal readouts.
* **Hair-Trigger & Rapid Trigger:** Resting sweet-spot finder for hair-trigger calibration plus adjustable lift-to-reset Rapid Trigger sensitivity.
* **Rumble Controls:** Adjust motor rumble settings directly in the app.
### Gyro
* **Aim & Tilt Controls:** Dedicated Gyro Aim and Gyro Tilt tuning with `0.1%` deadzone and anti-deadzone sliders.
### The Lab
* **Dual-Stick Circularity Tester:** Live 32-sector circularity readout for both sticks.
* **Aim Trainer & Smart Curve Maker:** Tracking drill (`30s`, `45s`, `60s`) that measures tracking error and overshoot, then builds a custom curve you can apply straight to your sticks.
* **Game Sensitivity Simulator:** Matches turn speed, FOV, and response curve math for Call of Duty, Apex Legends, Halo Infinite, Fortnite, Overwatch 2, and Rainbow Six Siege.
* **Movement Heatmap & CSV Export:** 2D stick-position map and tilt distribution breakdown for placing Precision Zones, plus raw telemetry recording and CSV export.
### System, Languages & Profiles
* **Display Languages:** English, Spanish, Chinese, and Japanese selectable inside System settings.
* **PC Profile Library:** Save unlimited profiles with mini curve previews on each card.
* **Share Codes (`STIX.`):** Copy your full setup as a short code to share, or paste someone else's in.
* **Light & Dark Mode:** Switch themes from the top bar.
* **System Tray & Startup:** Minimize STIX to the system tray (near-zero CPU usage when idle) and optionally launch with Windows.
* **OBS Stream Overlay:** Built-in local browser-source overlay for live controller inputs on stream.
* **Automatic Updates & Backups:** Checks GitHub for app updates and saves automatic profile backups to `Documents\STIX Backups`.
* **Stock Recovery:** Built-in 1-click restore to official stock GameSir firmware for both supported controllers.
