# Changelog

All notable changes to the Watertank Monitor. The version matches `project: version` in the YAML.

## v1.12.3 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device.

## v1.12.2 — 2026-12-15

### Changed
- Wi-Fi never reboots the device when the network drops (`wifi: reboot_timeout: 0s`, now set for every device in esphome-common v2.11.0).
- Removed `show_test_card: false` from the display (it is the default).
- The buzzer's RTTTL id is `rtttl_buzzer`, as on the other devices (was `buzzer`).

## v1.12.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device starts at INFO, as before, and can be raised to DEBUG.

## v1.12.0 — 2026-12-12

### Changed
- Shorter entity names, so they fit on one line on the web page and in Home Assistant. Units move out of the names into the unit shown beside the value. Tank Full (%) → **Tank Full**; Drain Rate (gal per 5 min) → **Drain Rate** (unit gal/5 min); Low Water Alert Threshold (%) → **Low Water Level**; High Water Alert Threshold (%) → **High Water Level**; Fast Drain Trigger (gal per 5 min) → **Fast Drain Limit** (unit gal/5 min); Tank Radius (in) → **Tank Radius**; Tank Length (in) → **Tank Length**; Night Start (hour) → **Night Start**; Night End (hour) → **Night End**; OLED Timeout (min) → **OLED Timeout**.

### Upgrading
- Each renamed entity appears in Home Assistant as a new entity. Give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it. A reading whose unit changed (Drain Rate, Fast Drain Limit) may raise a statistics notice in Home Assistant about the unit; accept the new unit there.

## v1.11.1 — 2026-12-12

### Changed
- Web page: Low Water Alert Threshold, High Water Alert Threshold, Fast Drain Trigger and Blue LED Blink Speed moved from Alerts to **Settings**; Test Alert Sound, Alert Melody, Blue LED Alert Mode, Alert Sounds moved from Alerts to **Device**. The Alerts group now holds only the alerts themselves (on/off).

## v1.11.0 — 2026-12-12

### Added
- **Power Switch** (esphome-common `power.yaml`), first row of Controls. Off: the alerts and Sensor Fault stay clear (no melody, no blue blink), the OLED, tank LEDs and Status LED go dark, and Tank Status shows "Paused"; readings keep updating. On: everything comes back as it was. Needs esphome-common v2.6.0 (`power.yaml`).

## v1.10.0 — 2026-12-12

### Added
- **Sensor Fault** (problem) in Alerts: on when the A02YYUW has given no reading for 30 s. Sounds the alert melody, wakes the display, and Tank Status shows "Sensor Fault".
- `rtttl_play` action: Home Assistant can play any RTTTL tune on the buzzer.

### Changed
- **Alert Sounds** replaces Buzzer Mute, the same name as the other devices. On = alerts sound (Buzzer Mute was on = silent). It starts on.

### Upgrading
- Buzzer Mute stays in Home Assistant as unavailable; delete it, and update any automation that used it.

## v1.9.0 — 2026-12-11

### Changed
- **Night Mode** replaces Night Mode (Buzzer) and Night Mode (LEDs): one switch for the night window.
- Removed **OLED Always On** (same as OLED Timeout 0) and **Alert Summary** (the three alert sensors stay).
- Tank Capacity and Distance to Water moved to Diagnostics.
- Needs esphome-common v2.1.0.

### Upgrading
- Removed entities stay in Home Assistant as unavailable; delete them from the device page.

## v1.8.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). Device groups: Alerts. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.

## v1.7.9 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Status LED, OLED Always On, Wake Display and OLED Timeout moved to the shared **Device** group; the Status group (only the Status LED) is removed.

## v1.7.8 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Water level monitor`.

## v1.7.7 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.7.6 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:tank`, which picks the device drawing.

## v1.7.5 — 2026-12-08

### Changed
- OTA migration finished: updates are encrypted with the device's API key; the temporary `password` / `allow_plaintext_upload` lines and their secret are removed.
- Browser upload enabled (`ota: platform: web_server`), protected by the web login.

## v1.7.4 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `water_tank_monitor__encryption_key`.

## v1.7.3 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `water_tank_monitor_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.

## v1.7.2 — 2026-12-08

### Changed
- File renamed to `water-tank-monitor.yaml`, and the device name set to `water-tank-monitor` / "Water Tank Monitor", to match Home Assistant. The repo, the device and the file now share one name.
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)) instead of a copy inside this file. Same entities as before, plus a **Safe Mode** button.

## v1.7.1 — 2026-12-06

### Changed (shared layout for all jcamm3 ESPHome projects)
- `watertank.yaml` moved from `.esphome/` to the repository root.
- Fonts come from Google Fonts at compile time (Arimo replaces Arial), so no font files are needed.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new.

## v1.7.0 — 2026-12-05

### Fixed
- The fast-drain alert now works. Drain rate is calculated from a rolling 5-minute volume history and shown as "Drain Rate (gal per 5 min)". In earlier versions it was always 0.
- Buzzer melodies no longer block the main loop. The `delay()` calls inside a lambda were replaced with the RTTTL player. Before, an alert could stall Wi-Fi, the API and the web UI, and risk a watchdog reset.
- The Melody Selector is now used. Before, Melody 1 always played.
- Calibration, tank geometry, thresholds, blink speed and the night window are now saved across reboots.
- Tank Radius and Tank Length now appear in the web UI and in Home Assistant. They were `internal`.
- The usable fill height now follows calibration (the hard-coded 49 in was removed). It is capped at the tank diameter, so the volume math can't return NaN.
- The blue LED no longer blinks during the LED night window.
- Level no longer reads NaN for the first minute after boot.
- The night window is ignored until SNTP time is valid.
- Calibration rejects missing readings and inverted Empty/Full values.
- The buzzer is no longer muted after every reboot (the old Sleep Mode used `ALWAYS_ON`).

### Added
- "Buzzer Mute" switch (silences all alert sounds) and "Night Mode (Buzzer)" switch (silences only during the night window).
- Night Start / Night End hour sliders.
- OLED sleep timeout, "OLED Always On" switch and "Wake Display" button. Alerts wake the display.
- "Test Alert Sound" button.
- `state_class` / `device_class` on sensors, so Home Assistant keeps long-term statistics.

### Changed
- Physical calibration buttons need a 3–10 s hold.
- Secrets renamed: `api_encryption_key`, `wifi_ap_password`, `web_user`, `web_pass`. OTA is encrypted with the API key instead of a password. The web UI uses digest authentication.
- Logger level set to INFO so calibration events show in the logs.
- Removed the fixed-tone "Buzzer" switch (use Test Alert Sound instead).
- README, wiring table and docs now match the firmware.

## v1.6.0 — 2025-06-17
- Set the tank_state text sensor to internal to reduce Home Assistant entity clutter.

## v1.5.0 — 2025-06-17
- Moved the tank-level LED logic into its own script (`update_tank_leds`).

## v1.4.0 — 2025-06-16
- Added the LED night-mode window, blue LED alert blink and adjustable blink speed.

## v1.3.0 — 2025-06-12
- Added LED and buzzer night modes.

## v1.2.0 — 2025-06-07
- Added buzzer alert.

## v1.1.0 — 2025-06-07
- Added physical calibration buttons.

## v1.0.0 — 2025-06-06
- Initial release: ultrasonic tank monitor, web/OLED UI, runtime calibration.
