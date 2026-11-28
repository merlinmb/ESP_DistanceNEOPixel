# ESP_DistanceNEOPixel

An ESP8266 (NodeMCU) sketch that measures distance with an **HC-SR04** ultrasonic sensor and shows it as a bar graph on an **8-LED NeoPixel stick**.

It builds on [ESP_Distance](https://github.com/merlinmb/ESP_Distance).

## Hardware

| Part | NodeMCU pin |
|------|-------------|
| HC-SR04 Trig | D1 |
| HC-SR04 Echo | D2, through a logic level shifter (5 V output) |
| NeoPixel stick DIN (8 × WS2812, GRB) | D4 |

For the NeoPixels, put a 1000 µF capacitor across the power leads and a 300–500 Ω resistor in series with the data line.

## How it works

Every 250 ms the sketch averages two distance readings and lights LEDs in proportion to the distance within the current 100-unit band. The colour shows which band it is in:

| Distance | Colour |
|----------|--------|
| 0–100 | Red |
| 100–200 | Green |
| 200–300 | Blue |
| > 300 | White |

The distance and the number of lit pixels are also printed to serial at 115200 baud.

> **Note:** as in ESP_Distance, the conversion multiplies by `0.393701`, so the value is really in inches, even though it is labelled `cm`.

## Build

Arduino IDE with the ESP8266 core and the [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) library. Open `ESP_DistanceNEOPixel.ino`, select NodeMCU, and upload.
