# Watertank Monitor

Monitors the water level in a horizontal cylindrical tank using an A02YYUW ultrasonic sensor on a Seeed Studio XIAO ESP32-C6 running ESPHome. Tank geometry and calibration are adjustable at runtime and survive reboots. The device has an OLED display, LED level bar, buzzer alert melodies, a web interface and Home Assistant integration.

**Current version:** 1.7.0 — see [changelog.md](changelog.md).

## Features

- A02YYUW (SEN0311) waterproof ultrasonic sensor (UART, 3–450 cm range)
- Volume calculated for a horizontal cylinder (circular-segment formula), in US gallons
- Runtime-configurable tank radius and length; all settings persist across reboots
- Field calibration of "empty" and "full" distances from the web UI or physical buttons (hold 3 s)
- Alerts: low level, high level, and fast drain (gallons lost over a rolling 5-minute window)
- 5-LED status display: red/yellow/yellow/green level bar plus blue status/alert LED (steady = OK, blinking = alert)
- Passive buzzer alert melodies (selectable), with a mute switch and a night-time quiet window
- LED night mode with configurable start/end hour
- SSD1306 OLED with four rotating pages (time/distance/height, volume, level %, status) and optional sleep timeout
- Web interface (ESPHome web server v3) with grouped controls
- Home Assistant integration via encrypted native API
- OTA firmware updates

## Hardware

- Seeed Studio XIAO ESP32-C6
- A02YYUW (SEN0311) ultrasonic distance sensor (UART, 5 V)
- SSD1306 128×64 OLED display (I²C, address `0x3C`)
- 5 discrete LEDs with series resistors (red, yellow ×2, green, blue)
- Passive piezo buzzer (driven by PWM)
- 2 momentary push buttons (to GND) for calibration
- Optional external antenna on the U.FL connector (the firmware selects the external antenna at boot)

## Wiring

| Component                    | ESP32-C6 GPIO | XIAO pin        | Notes                                   |
|------------------------------|---------------|-----------------|-----------------------------------------|
| Ultrasonic sensor TX         | GPIO17        | D7 (RX)         | UART RX, 9600 baud                      |
| Ultrasonic sensor RX         | GPIO16        | D6 (TX)         | UART TX (not used by the sensor)        |
| OLED SDA                     | GPIO22        | D4              | I²C                                     |
| OLED SCL                     | GPIO23        | D5              | I²C                                     |
| Blue LED                     | GPIO2         | D2              | Status / alert blink                    |
| Red LED                      | GPIO7         | back pad MTDO   | On whenever level is known              |
| Yellow LED 1                 | GPIO6         | back pad MTCK   | ≥ 25 %                                  |
| Yellow LED 2                 | GPIO5         | back pad MTDI   | ≥ 50 % — strapping pin, see note        |
| Green LED                    | GPIO4         | back pad MTMS   | ≥ 75 % — strapping pin, see note        |
| Buzzer                       | GPIO19        | D8              | Passive piezo, PWM                      |
| Calibrate Empty button       | GPIO18        | D10             | To GND, internal pull-up; hold 3–10 s   |
| Calibrate Full button        | GPIO20        | D9              | To GND, internal pull-up; hold 3–10 s   |
| Onboard user LED             | GPIO15        | —               | Built in, inverted                      |
| RF switch power / select     | GPIO3 / GPIO14| —               | Built in; set at boot for external antenna |

> The sensor is powered at 5 V. Everything else is powered at 3.3 V.
>
> GPIO4–7 are on the JTAG pads on the back of the XIAO, not on the edge headers. GPIO4 and GPIO5 are strapping pins. Driving LEDs from them through series resistors is fine, but don't add external pull-up or pull-down resistors to them.

## Getting Started

1. Copy everything in the `.esphome/` folder (`watertank.yaml`, `fonts/`, `images/`) into your Home Assistant `esphome/` config folder.
2. Add these keys to your ESPHome `secrets.yaml`:
   ```yaml
   wifi_ssid: "..."
   wifi_password: "..."
   wifi_ap_password: "..."      # fallback hotspot "water-tank" password
   web_user: "..."              # web UI username
   web_pass: "..."              # web UI password
   api_encryption_key: "..."    # 32-byte base64 key (ESPHome dashboard can generate one)
   ```
   OTA updates are encrypted with the same API key, so no OTA password is needed.
3. Compile and flash `watertank.yaml` from the ESPHome dashboard (USB the first time, OTA after that).
4. Power the device (a 5 V barrel jack is recommended).
5. Open `http://<device-ip>` (digest authentication), or adopt the device in Home Assistant.
6. Under **Config**, set **Tank Radius** and **Tank Length** in inches.
7. Calibrate the device (see below).

## Calibration

- **Calibrate Empty**: with the tank empty (or at the lowest level you want to call 0 %), press the web button or hold the physical Empty button for 3–10 s. This saves the sensor-to-water distance as the empty reference.
- **Calibrate Full**: at the maximum fill level, do the same with the Full button.
- The usable fill height is *Empty − Full*, capped at the tank diameter. **Tank Capacity** and **Tank Full (%)** are calculated against that usable height.
- The firmware rejects a calibration if there is no sensor reading, or if Empty would end up above Full (or Full below Empty). The values are saved to flash.

Defaults before calibration: Empty = 52 in, Full = 3 in, radius = 26 in, length = 120 in.

## Alerts

| Alert       | Trigger                                                          |
|-------------|------------------------------------------------------------------|
| Low water   | Level below **Low Water Alert Threshold (%)** (default 10 %)      |
| High water  | Level above **High Water Alert Threshold (%)** (default 98 %)     |
| Fast drain  | Volume dropped by more than **Fast Drain Trigger** gallons in the last 5 minutes (default 50) |

When an alert is active:

- The blue LED blinks, if **Blue LED Alert Mode** is on.
- The OLED wakes up.
- The selected **Alert Melody** plays, then repeats after a 5-second gap.

The buzzer stays silent when **Buzzer Mute** is on, or when **Night Mode (Buzzer)** is on and the time is inside the night window. **Test Alert Sound** plays the selected melody on demand.

The fast-drain check needs 5 minutes of samples after boot before it can trigger. **Drain Rate** is positive while the tank is draining and negative while it is filling.

## Night Mode and Display

- **Night Start / Night End (hour)** set the night window, in half-hour steps. The default is 22:00–06:30, local time from SNTP. The window is ignored until the clock has synced.
- **Night Mode (LEDs)** turns all LEDs off during the window.
- **Night Mode (Buzzer)** silences the buzzer during the window.
- **OLED Timeout (min)** turns the screen off after that many minutes. 0 means it never turns off.
- **OLED Always On** overrides the timeout. **Wake Display** turns the screen back on. Alerts and calibration also wake it.

## Upgrading from 1.6.x

- Secrets were renamed: add `api_encryption_key`, `wifi_ap_password`, `web_user` and `web_pass` to `secrets.yaml`. OTA now uses the API encryption key instead of a password.
- The web UI now uses **digest** authentication.
- Calibration values are reset to the defaults once (1.6.x never saved them), so recalibrate after flashing.
- Some Home Assistant entities are new or renamed: Tank Radius, Tank Length, Night Start, Night End, OLED Timeout, OLED Always On, Alert Melody, Buzzer Mute, Night Mode (Buzzer), Drain Rate, Test Alert Sound, Wake Display. The old **Buzzer** and **Sleep Mode (Buzzer)** switches have been removed and will show as unavailable, and you can delete them in Home Assistant.
- The physical calibration buttons now need a 3-second hold.

## License

MIT License
© 2025 John Camm
