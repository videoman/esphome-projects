# ePaper Temperature Monitor

An ESPHome temperature and humidity monitor with a 4-color ePaper display, spoken time and temperature, and Home Assistant integration.

The display, button, and speech all run on the device, so they keep working when Home Assistant is offline.

## Features

- Temperature in °F and °C (red) and relative humidity (black) on a 1.54" ePaper display
- Spoken time and temperature, built from voice clips stored in the firmware
- Optional hourly announcements from 9 AM to 9 PM
- Two WiFi networks, with automatic fallback to the second
- Home Assistant sensors, announcement switch, and speaker control

## Hardware

| Part | Details |
| --- | --- |
| Board | [Waveshare ESP32-S3-ePaper-1.54G](https://docs.waveshare.com/ESP32-S3-ePaper-1.54G): ESP32-S3-PICO-1-N8R8, 8 MB flash, 8 MB PSRAM |
| Display | 1.54" ePaper, 200 x 200, red/yellow/black/white (on the board) |
| Audio | ES8311 codec and speaker amplifier (on the board) |
| Clock | PCF85063 real-time clock (on the board) |
| Temperature sensor | [7Semi SHT45 breakout, ES-12202](https://7semi.com/7semi-sht4x-rh-digital-humidity-temperature-sensor-breakout-with-4pin-connector/): I2C, ±0.1 °C, ±1.0% RH |

The board also has an SHTC3 temperature sensor. This project doesn't use it, because it sits next to the ESP32 and reads warm.

### Sensor wiring

| SHT45 | Board |
| --- | --- |
| VCC | 3.3V (not 5V) |
| GND | GND |
| SDA | GPIO47 |
| SCL | GPIO48 |

Keep the sensor a few inches from the board, and out of any enclosure that traps heat.

### Pin map

| Function | GPIO | Notes |
| --- | --- | --- |
| ePaper power | 6 | LOW = on |
| ePaper BUSY | 8 | LOW = busy |
| ePaper RST | 9 | |
| ePaper DC | 10 | |
| ePaper CS | 11 | |
| ePaper SCLK | 12 | |
| ePaper MOSI | 13 | |
| I2C SDA | 47 | Shared bus |
| I2C SCL | 48 | Shared bus |
| I2S MCLK | 14 | |
| I2S BCLK | 15 | |
| I2S LRCLK | 38 | |
| I2S data to codec | 45 | |
| Audio codec power | 42 | LOW = on |
| Speaker amplifier | 46 | HIGH = on |
| Battery power latch | 17 | HIGH = stay on |
| BOOT button | 0 | |

### I2C addresses

| Device | Address |
| --- | --- |
| ES8311 audio codec | `0x18` |
| SHT45 | `0x44` |
| PCF85063 clock | `0x51` |
| SHTC3 (unused) | `0x70` |

## Firmware

### Files

| Path | Purpose |
| --- | --- |
| `temp-monitor-epaper-display.yaml` | ESPHome configuration |
| `voice/files.yaml` | List of voice clips, included by the configuration |
| `voice/*.mp3` | 151 voice clips, compiled into the firmware |
| `secrets.yaml` | Your WiFi passwords and keys. You create this; don't commit it |

### Setup

The configuration was validated with ESPHome 2026.12.3.

1. Create `secrets.yaml` next to the configuration:

   ```yaml
   wifi_ssid: "primary-network"
   wifi_password: "primary-password"
   wifi_2_ssid: "backup-network"
   wifi_2_password: "backup-password"
   fallback_ap_password: "at-least-8-characters"
   api_key1: "base64-encoded-32-byte-key"
   ```

   Generate an API key with `openssl rand -base64 32`.

2. In the configuration, change `use_address` to your device's IP address, or remove the line to use mDNS. ESPHome uses this address for updates and logs; it doesn't assign the IP to the device.

3. Set `timezone` if you aren't in US Central time. It appears three times under `time:`.

4. Flash over USB the first time:

   ```bash
   esphome run temp-monitor-epaper-display.yaml --device /dev/cu.usbmodemXXXX
   ```

   Later updates can go over WiFi:

   ```bash
   esphome run temp-monitor-epaper-display.yaml
   ```

To build from the ESPHome dashboard in Home Assistant, copy the whole `voice` folder into `/config/esphome/`, next to the device's YAML file.

### BOOT button

| Action | Result |
| --- | --- |
| Short press (under 1 second) | Speaks the time and temperature |
| Hold 1-5 seconds, then release | Turns hourly announcements on or off |

Don't hold BOOT while powering on, unless you want flash mode.

### Display updates

The sensor is read every 60 seconds. The display redraws only when one of these happens:

- The temperature changes by 0.2 °F or more
- The humidity changes by 2% or more
- 12 hours pass without a redraw

A full redraw takes about 20 seconds and flickers, which is normal for this panel. Waveshare recommends at least 180 seconds between refreshes, so avoid lowering these thresholds.

### WiFi

The device prefers the primary network and uses the second if the first isn't available. It stays on the second until that connection drops or the device restarts. If neither works, it starts its own access point, `ePaper-Display Fallback Hotspot`.

### Clock

The time comes from Home Assistant or an internet time server. The onboard clock chip keeps it across restarts.

### Home Assistant entities

| Entity | Type |
| --- | --- |
| Temperature | Sensor |
| Humidity | Sensor |
| Connected SSID | Text sensor |
| Hourly Announcements | Switch |
| Speaker | Media player |

### Voice clips

The clips were generated with [Piper](https://github.com/OHF-Voice/piper1-gpl) using the LJSpeech voice, which was trained on a public domain dataset. They cover hours, minutes, AM/PM, and temperatures from -120 to 120 °F.

To use a different voice, replace the files in `voice/` with 16 kHz mono MP3s and keep the same names.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `The OTA partition on the ESP is too small` | The device still has the 4 MB flash layout. Flash once over USB. |
| `SCL is held LOW`, or no I2C devices found | The audio codec has no power and is holding the bus. Keep the `audio_power` block. If it's already there, check the sensor wiring. |
| SHT45 missing from the I2C scan | Check for swapped SDA and SCL. Some SHT4x boards use `0x45` or `0x46`; change `address` to match. |
| Display stays blank | Check that GPIO6 is still inverted, and that the sensor is returning readings. The first redraw waits for a reading. |
| No sound | Check the speaker connection and the Speaker volume in Home Assistant. |
| Voice files not found when building | `voice/` must be next to the configuration file. |
| USB port not detected | Unplug the board, hold BOOT, plug it back in, then release. |

## License

[MIT](LICENSE)
