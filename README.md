# seeed-sticky

ESPHome bedroom remote for a Seeed Studio reTerminal Sticky (ESP32-S3R8, 3.97" 800x480 SSD1677 e-paper, GT911 touch, portrait). Archived snapshot.

<p align="center"><img src="mockup.svg" alt="Screen mockup: lamp, blinds, thermostat and music controls" width="360"></p>

*Mockup of the 480x800 portrait screen, drawn from the display lambda's coordinates (lamp off, blinds closed, music playing). The real panel is black and white e-paper.*

## Files
- `sticky-bedroom.yaml` - the whole config (substitutions at the top)
- `secrets.yaml.example` - secret names the config expects (`wifi_ssid`, `wifi_password`, `api_key`, `ap_password`)

## What it does
- Lamp toggle, blinds `[v][stop][^]`, thermostat `[v] setpoint [^]`, music `[vol-][play/pause][vol+]`
- Deep sleep after 5 min idle; wakes on the Power/AI button (GPIO4, ext0). Up/Down (GPIO5/6) are reserved.
- Panel mirrors HA state. All redraws go through one 500 ms dispatcher (`ui_version` / `refresh_min_gap_ms`) because epaper_spi logs "Display already in state X" if `update()` is called mid-refresh.

## Hardware notes
- Power latch: GPIO45 (hold) + GPIO46 (clock), 74AHC1G79. Pin mapping taken from a community reference, not verified against the schematic.
- Touch: GT911 on its own I2C bus (SDA3/SCL2), supply switch on GPIO42. Axes calibrated from a four-corner test: `swap_xy: false`, `mirror_y: true`.
- Battery: BQ27220 at I2C 0x55, StateOfCharge register 0x2C.
- Buzzer: GPIO48 via ledc + rtttl.

## Requirements
ESPHome 2026.9.0, esp-idf. HA: enable "Allow the device to perform Home Assistant actions" for the device.

## Status at archive time
- `esphome config` validates; the last revision was not compiled or run on the device.
- Unresolved: the music section showed "Nothing playing" and `VOL --` while HA reported the title and volume correctly. Logging (`ha` and `draw` tags) and a second redraw after API connect were added to diagnose it; the cause was not confirmed.
- Thermostat entity corrected to `climate.thermostat` in the last revision; touch mapping and wake behavior were not confirmed after the final changes.
