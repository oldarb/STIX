# STIX

***STIX will always be free to use. Donations are never expected or required, but if the app has been helpful and you'd like to support future updates and controller support, anything is genuinely appreciated:*** ☕ ***[Support STIX on Ko-fi](https://ko-fi.com/bradlo)***

Have issues? DM me on TikTok `@bradlo_`

Custom firmware and Windows configurator for the **GameSir G7 Pro 8K PC** and **GameSir Tarantula 8K**.

STIX lets you tune sticks, triggers, buttons, gyro, lighting, and profiles, then save everything directly to the controller's onboard memory. Once your settings are saved to the controller, you can close STIX completely and every setting stays active on the hardware even if you unplug it or move to another PC.

> **Supported Controllers:** **GameSir G7 Pro 8K PC** (`0x3537:0x10C5`) and **GameSir Tarantula 8K** only. The built-in flasher verifies your exact hardware before writing anything and blocks unsupported controllers automatically.

---

## Download & Install

1. Open the **[Latest Release](https://github.com/oldarb/STIX/releases/latest)** and download **`STIX-Setup.exe`** (or **`STIX-Release.zip`** for the portable no-install version, or **`STIX.exe`** standalone).
2. Run `STIX-Setup.exe`. Because this is an independent unsigned app, Windows SmartScreen may show a warning. Click **More info**, then **Run anyway** to install.
3. Plug your controller directly into a motherboard USB port and open STIX.
4. Click **Firmware** in the top bar and follow the walkthrough to install the latest STIX firmware:
   * **GameSir G7 Pro 8K PC:** `2.3.9-STIX-v4.16` (built on stock `v2.3.9`)
   * **GameSir Tarantula 8K:** `2.5.4-STIX-v4.9-rc9` (built on stock `v2.5.4`)
5. Your profiles are backed up automatically before flashing. Official stock firmware for both controllers is bundled inside the app and updater so you can restore back to stock anytime with one click.

---

## Onboard Hardware & Profile Support

* **4 Onboard Profile Slots (`P1`, `P2`, `P3`, `P4`):** Switch, edit, and save profiles directly into the controller's built-in memory.
* **G7 Pro 8K `v4.16` Per-Slot Persistent DSP:** Every custom DSP setting on the G7 Pro 8K is stored in its own dedicated flash slot per profile (`P1` through `P4`). Custom stick curves, target circularity, smoothing, anti-snapback, rapid reversal, precision zones, Rapid Trigger, on-chip Turbo, Swap Sticks, and D-pad 4-Way Lock all stay completely isolated after switching slots, closing STIX, and power-cycling.
* **Auto-Save to Controller:** Enabled by default. Any change you make in the app is automatically written to the active controller slot so you do not have to manually re-flash after every tweak.
* **Live Hardware Verification:** STIX reads back and verifies firmware version and active slot state on save so settings always land in the intended profile slot.

---

## App Features (`v1.5.5`)

### Overview & Button Mapping
* **Polling Rate:** Select 250, 500, 1,000, 2,000, 4,000, or 8,000 Hz.
* **Interactive Controller Diagram:** Click any face button, bumper, trigger, stick click, D-pad direction, or rear/top extra button (`L4`, `R4`, `L5`, `R5` on G7 Pro 8K; `L4` through `T3` on Tarantula 8K) to jump straight to its mapping settings.
* **Filter Tabs:** Quickly view All Buttons, Extra Buttons, Face & Bumpers, or D-pad & System controls.
* **Remap, Multi-Bind & Keyboard Bind:** Reassign inputs to any controller button, combine multiple buttons onto one input, or bind keyboard keys.
* **Hardware Turbo (`1 to 60 Hz`) & Latch:** Set adjustable Turbo repeat rate or toggle-hold Latch directly on hardware, including rear/top extra buttons.
* **Swap Sticks & D-Pad 4-Way Lock:** Per-profile hardware toggles to swap left/right thumbsticks or lock the D-pad to 4 cardinal directions.
* **Live Status Bar:** Shows connection state, detected controller model, active profile slot, polling rate, firmware version, and app update status.

### Sticks (Independent Left & Right Tuning)
* **10-Point Custom Response Curves:** Build custom stick curves per stick with up to **10 control points maximum**. Drag dots directly on the graph, right-click or press `Delete` to remove points, double-click the graph to add points back (capped at 10), or pick from built-in curve presets with an intensity slider and exact point coordinate readouts.
* **0.1% Deadzone & Anti-Deadzone Precision:** Dual-thumb sliders for both **Deadzone (Initial / Max)** and **Anti-Deadzone (Initial / Max)** adjust in **`0.1%` increments** (for example `89.9%` or `99.9%`) and save natively to hardware at `0.1%` resolution (`0 to 1000`).
* **Deadzone Shape:** Choose **Radial (Circle)** for uniform 360° diagonal response or **Axial (Cross)** for flat horizontal/vertical center walls.
* **Edge Shape & Target Circularity:** Switch between **Circular** and **Raw** outer edge feel, and dial in **Target Circularity (`0.0% to 15.0%`)** per stick.
* **Multi-Zone Bit-Depth (Precision Zones):** Choose a shared base bit-depth (`4-bit` through `14-bit` locked stepping or `≥15-bit` uncapped) or split the Left Stick and Right Stick independently into up to **4 concentric radial zones**, each with its own precision setting and live step readout. Built-in resolution presets are included for quick switching.
* **Stick Smoothing (RC Filter):** Adjustable `0 to 100` per-stick smoothing with trigger activation modes (`Always`, `LT`, `RT`, `LT+RT`, `LT or RT`).
* **Flick-Safe Smoothing:** Keeps slow micro-aiming steady while dropping smoothing to `0 ms` during fast flicks.
* **Anti-Snapback:** Filters center-return rebound with an active-hold guard so fast flicks are not clipped.
* **Rapid Reversal:** Adjustable sensitivity (`1 to 10`) that skips the center deadzone during fast left-to-right direction changes while leaving slow movement untouched.
* **1-Click Undo & Calibration:** Step back immediately if you dislike a stick change, plus guided stick calibration.

### Triggers & Haptics
* **Live Trigger Gauges & 5-Point Curves:** Real-time pressure bars, adjustable curve exponent (`0.30 to 3.00`), and custom trigger response curves for `LT` and `RT`.
* **0.1% Trigger Deadzones:** Independent `LT` and `RT` min and max deadzone sliders in **`0.1%` increments** with one-decimal readouts (`.1%`).
* **Analog & Hair-Trigger Modes:** Run standard analog deadzone scaling or instant digital Hair Trigger with a resting sweet-spot finder and adjustable trigger threshold (`1% to 50%`).
* **Rapid Trigger:** Dynamic lift-to-reset Rapid Trigger on `LT` and `RT` with adjustable reset sensitivity (`2% to 20%`).
* **Rumble Controls:** Adjust motor rumble settings directly in the app for supported controllers.

### Gyro
* **Gyro Aim & Gyro Tilt:** Dedicated configuration sections for both Aim and Tilt modes.
* **0.1% Gyro Deadzones & Anti-Deadzones:** Fine-tune Initial and Max deadzone and anti-deadzone values in **`0.1%` increments** for both Gyro Aim and Gyro Tilt.

### RGB Lighting
* **Controller-Specific Lighting Controls:** Dedicated lighting panel automatically adapts to your connected model (G7 Pro 8K or Tarantula 8K) with per-zone color, effect, and brightness controls (including light bar and home LED where supported).

### The Lab
* **Dual-Stick Circularity Tester:** Live 32-sector circularity error readout for both sticks.
* **Aim Trainer & Smart Curve Maker:** Tracking drill (`30s`, `45s`, `60s`) that measures tracking error and overshoot, then generates a custom curve you can apply directly to your sticks.
* **Game Sensitivity Simulator:** Matches turn speed, FOV, and response curve math for Call of Duty, Apex Legends, Halo Infinite, Fortnite, Overwatch 2, and Rainbow Six Siege.
* **Right Stick Movement Heatmap & CSV Export:** 2D stick-position map and `0 to 100%` tilt distribution breakdown (useful for placing Precision Zones), plus raw telemetry recording and CSV export.

### System, Languages, Overlay & Profiles
* **Display Languages:** Switch between **English**, **Spanish**, **Chinese**, and **Japanese** inside System settings. Defaults to English.
* **PC Profile Library:** Save unlimited local profiles with mini curve previews on each card, plus quick edit, duplicate, rename, and delete controls.
* **Share Codes (`STIX.`):** Copy your full profile setup as a short share code or paste someone else's code in to import it.
* **Game Auto-Switcher:** Automatically switch profiles based on the running game executable.
* **Light & Dark Mode:** Toggle between light and dark themes from the top bar.
* **System Tray & Windows Startup:** Minimize STIX to the system tray (near-zero CPU usage when idle) and optionally start silently with Windows.
* **OBS Stream Overlay:** Built-in local browser-source overlay displaying live controller inputs, trails, triggers, and customizable color options.
* **Automatic Updates & Backups:** Checks GitHub for 1-click app updates and writes automatic profile backups to `Documents\STIX Backups`.
* **Built-In Firmware Updater & Stock Recovery:** Verifies bootloader identity and exact controller model before flashing, includes `STIX-Firmware-Updater.zip` for standalone recovery, and bundles official stock firmware (`v2.3.9` for G7 Pro 8K and `v2.5.4` for Tarantula 8K) for 1-click restoration anytime.
