# HA Wordclock ESPHome

## General

This project is just for documentation purposes and our attempt (together with a friend) to build an Wordclock, which is thightly bound to homeassistant using esphome.
It runs on an ESP32 with the ESP-IDF framework and uses the time and `esp32_rmt_led_strip` platforms of esphome. The clock itself is a custom component (`components/wordclock`) that provides the light effect "Wordclock Time".

### Features

- Get time from HA instance
- Controll color and brightness from ha
- Controll individual leds from ha with service calls (while the clock effect is not running)
- uses esphome for OTA/API
- starts the clock effect automatically when the light is turned on

![Image of final wordclock](images/Front.png)

## Shopping list

- Mirror 30x30 (IKEA LOTS - 7.99EUR/4Pack)
- Woodframe
- Wood for Back and inlay
- ESP32
- 180x addressable RGBW LEDs (WS2812 timing, GRB color order)
- Glue, wires and solder

## Maschines needed: (All files are attached in ZIP Package)

- Laser engraver

## Installation

- Mount the LED Stripes to the backplate and solder them based on following layout:

  ```plaintext
  ESXISTXFÜNF    1.......11
  ZEHNZWANZIG    22......12
  DREIVIERTEL    23......33
  XXNACHVORXX    44......34
  HALBXZWÖLFX    45......55
  ZWEINSIEBEN    ....
  XDREIXXFÜNF    ....
  ELFNEUNVIER    ....
  XACHTZEHNRS    ....
  XSECHSXXUHR    109.......101
  ```

![Image of final wordclock](images/Back_leds.png)

- Connect Ground, 5V and the Data Pin of the LED strip to the ESP32 (Data Pin to GPIO22)
- If your strip differs, adjust `pin`, `num_leds`, `rgb_order` and `is_rgbw` in `wordclock.yaml`
- Copy `secrets.yaml.example` to `secrets.yaml` and fill in your values
- Flash the ESP32 from the root of this repository (`wordclock.yaml` loads the component from the local `components` folder):

  ```bash
  uv venv --python 3.12
  uv pip install esphome==2026.7.2
  uv run esphome run wordclock.yaml
  ```

## Home Assistant integration

Add the esphome to your Home Assistant instance.
You should now see the light "Wordclock", which allows you to controll the brightness and color of the Wordclock.
The light is off after a reboot. Turning it on starts the effect "Wordclock Time"; select the effect "None" to use it as a normal light.
Additionaly there is a service esphome.wordclock_setled, which allow you to set color to individual LEDS
This Service takes: number (PIN Number of LED, see above), red (0-255), green (0-255), blue (0-255)
This only works while the light is on with the effect "None", as the clock effect overwrites all LEDs.

```yaml
service: esphome.wordclock_setled
data:
  number: 42
  green: 0
  red: 255
  blue: 0
```
