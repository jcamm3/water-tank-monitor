# Water Tank Monitor: how to use it

Measures the water in a horizontal cylindrical tank with an ultrasonic sensor in the top, and shows the level on LEDs, an OLED, the web page and Home Assistant.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page (example readings)](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **water-tank**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | **Tank Full** (%) as a ring, plus Tank Volume, Water Height and Drain Rate |
| **Alerts** | Low Water Alert, High Water Alert, Fast Drain Alert, Sensor Fault |
| **Controls** | Power Switch |
| **Settings** | Calibrate Empty / Full, tank size and the alert limits |
| **Device** | LEDs, buzzer, night mode, OLED settings, Alert Melody |
| **Diagnostics** | Distance to Water, Tank Capacity, Calibrated Empty / Full, plus the usual Status, Uptime and so on |

**Drain Rate** is gallons lost over the last 5 minutes: positive while the tank drains, negative while it fills.

**LEDs:** the red, two yellow and green LEDs are a level bar (red whenever the level is known, then at 25 %, 50 % and 75 %). The blue LED is steady while all is fine and blinks during an alert (if **Blue LED Alert Mode** is on).

## Calibrating

1. Under Settings, set **Tank Radius** and **Tank Length** in inches.
2. With the tank empty (or at the level you want to call 0 %), press **Calibrate Empty**, or hold the Empty button on the box for 3–10 s.
3. With the tank full, press **Calibrate Full** (or hold the Full button).

The device refuses a calibration with no sensor reading, or one that would put Empty above Full. **Calibrated Empty** and **Calibrated Full** in Diagnostics show the saved distances.

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

Off: the alerts and Sensor Fault stay clear, so the buzzer and blue blink stop, and the OLED, tank LEDs and Status LED go dark. Readings keep updating. On: the Status LED comes back if it was on, then the tank LEDs and the OLED.

## Alerts

| Alert | Turns on when | What to do |
|---|---|---|
| **Low Water Alert** | Tank Full is below **Low Water Level** (default 10 %) | Refill, or check the supply. |
| **High Water Alert** | Tank Full is above **High Water Level** (default 98 %) | Check the fill valve or float. |
| **Fast Drain Alert** | More than **Fast Drain Limit** (default 50 gal) lost in 5 minutes | A leak, a burst line or a tap left open. It needs 5 minutes of readings after a restart before it can trip. |
| **Sensor Fault** | No distance reading for 30 s | See Troubleshooting. |

During an alert the OLED wakes, the blue LED blinks and the **Alert Melody** plays, repeating after 5 s. The buzzer stays quiet when **Alert Sounds** is off, or when **Night Mode** is on and it's between **Night Start** and **Night End**. **Test Alert Sound** plays the melody now.

## Settings and Device options

| Setting | Default | Range |
|---|---|---|
| Tank Radius | 26 in | 10–30 in |
| Tank Length | 120 in | 60–180 in |
| Low Water Level | 10 % | 1–50 % |
| High Water Level | 98 % | 80–100 % |
| Fast Drain Limit | 50 gal per 5 min | 10–200 gal |
| Blue LED Blink Speed | 0.5 s | 0.1–2 s |
| Night Start / Night End | 22.0 / 6.5 h | 0–23.5 h (6.5 = 6:30) |
| OLED Timeout | 0 min (always on) | 0–120 min; **Wake Display** turns it back on |

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: INFO after every restart. Raise it to DEBUG while you chase a problem; it goes back to INFO at the next restart. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Sensor Fault** is on | The ultrasonic sensor stopped answering: check its 5 V supply, the plug and the wire, and that its face is clean and dry. |
| Volume or Tank Full is wrong | Check Tank Radius and Tank Length, then calibrate Empty and Full again. |
| Calibration does nothing | It is refused with no sensor reading or if Empty would be above Full. The Log says why. |
| The buzzer is silent during an alert | **Alert Sounds** is off, or Night Mode is on and it's inside the night window. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
