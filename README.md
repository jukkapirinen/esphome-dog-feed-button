# ESPHome Dog Feed Button

Wemos D1 Mini (`ESP8266EX`) physical dog feeding tracker with two status LEDs, a pushbutton, Home Assistant state sync (survives power cuts), visual LED blink reminders, and midnight reset.

## Hardware Pinout (Wemos D1 Mini / ESP8266)

| Function | ESP8266 GPIO | D1 Mini Pin | Electrical Details |
| :--- | :--- | :--- | :--- |
| **LED 1 (Morning / Bottom)** | `GPIO12` | `D6` | Active HIGH (via current-limiting resistor) |
| **LED 2 (Evening / Top)** | `GPIO13` | `D7` | Active HIGH (via current-limiting resistor) |
| **Pushbutton** | `GPIO14` | `D5` | `INPUT`, active HIGH (`3V3` → button → `D5` + pull-down resistor to `GND`) |

- **Short press:** 1st press marks **Morning Fed** (LED 1 ON), 2nd press marks **Evening Fed** (LED 2 ON).
- **Long press (hold ≥ 2 s):** Resets both feeds to OFF and clears any active reminder.
- **Midnight (`00:00` EET/EEST):** Resets automatically via SNTP (update `timezone:` in `dog-feed-button.yaml` if you are outside EET/EEST).

## Using in ESPHome Device Builder (via GitHub `packages:`)

Create a new device named `dog-feed-button` in your ESPHome Device Builder Web UI and paste:

```yaml
esphome:
  name: dog-feed-button
  friendly_name: Dog Feed Button

packages:
  dog_feed:
    url: https://github.com/jukkapirinen/esphome-dog-feed-button
    file: dog-feed-button.yaml
    ref: main
    refresh: 0s

wifi:
  ssid: !secret wifi_ssid_iot
  password: !secret wifi_password_iot

ota:
  - platform: esphome
    id: !extend ota_esphome
    password: !secret ota_password
```

*(Optional: add `api: encryption: key: !secret dog_feed_api_key` to enable Noise API encryption, or `use_address:` under `wifi:` if ESPHome Device Builder is on a separate VLAN without mDNS.)*

## Home Assistant Setup (Power-Cut Sync & Reminders)

1. **Add device in Home Assistant:**
   - **Settings → Devices & Services → Discovered (ESPHome)** (or **+ Add Integration → ESPHome** and enter the device hostname/IP, port `6053`).
   - Open **Configure** on the `Dog Feed Button` integration entry and enable **"Allow the device to perform Home Assistant actions"**.
2. **Helpers & Reminder Blueprint:**
   - Load `ha-reminder-automation.yaml` as a Home Assistant package (`/config/packages/dog_feed.yaml`) to create the `input_boolean` and `input_datetime` helpers.
   - Import the UI-configurable automation blueprint under **Settings → Automations & Scenes → Blueprints → Import Blueprint**:
     `https://github.com/jukkapirinen/esphome-dog-feed-button/blob/main/dog-feed-reminder-blueprint.yaml`
   - **Power-cut recovery:** On boot/reconnect, the ESP immediately pulls the latest state from those Home Assistant helpers and updates the LEDs to match, while also persisting feed state and `Last Fed` time locally in flash.
   - **Visual reminders:** Turning on `input_boolean.dog_feed_reminder` blinks the next unlit LED every 600 ms until the dog is fed.

### Entities Exposed to Home Assistant
*(Note: If you assign the device to an Area in Home Assistant — e.g. `Kitchen` — HA may prefix these entity IDs with `<area>_`, such as `sensor.kitchen_dog_feed_button_feeding_status`.)*
- `switch.dog_feed_button_morning_fed` / `switch.dog_feed_button_evening_fed`
- `switch.dog_feed_button_reminder_active`
- `button.dog_feed_button_reset_today`
- `sensor.dog_feed_button_feed_count` (`0`, `1`, `2`)
- `sensor.dog_feed_button_feeding_status` (`Not fed` / `Morning fed` / `Evening fed` / `Fed twice`)
- `sensor.dog_feed_button_last_fed` (`HH:MM`)
- `binary_sensor.dog_feed_button_physical_button`
- `sensor.dog_feed_button_wifi_signal`
