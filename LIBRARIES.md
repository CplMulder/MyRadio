# Libraries for MyRadio

Everything the generated sketch needs, with the exact names to search for.
Generated 2026-11-27 12:45.

## Install these

| Library | Author | Search for this in Arduino Library Manager | Version | Needed by |
|---|---|---|---|---|
| [lvgl](https://github.com/lvgl/lvgl) | LVGL Kft. | `lvgl` | **9.4.0** | The GUI library the whole UI is built on |
| [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio) | Earle F. Philhower, III | `ESP8266Audio` | **2.4.1** | Decodes and plays the audio stream |
| [GFX Library for Arduino](https://github.com/moononournation/Arduino_GFX) | Moon On Our Nation | `GFX Library for Arduino` | **1.6.9** | Drives the ILI9341 panel |
| [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) | Adafruit | `Adafruit NeoPixel` | newest | "RgbLed" (NeoPixel string (WS2812 / SK6812)) |

Where a version is given, install that one: the export was built against it, and a
newer release is not known to compile.

> **lvgl** - Configured by the generated lv_conf.h, which the ESP32 core reads from the sketch folder - nothing to copy.

> **ESP8266Audio** - Chosen over ESP32-audioI2S because it decodes on a board with no PSRAM, which is what most of these panels are.

## Already on your machine

Bundled with the board core - nothing to install.

- **WiFi** - Joining a network - part of the ESP32 Arduino core, nothing to install
- **Wire** - FT6236 / FT6336U is read directly by the generated sketch - no driver library needed
- **SD_MMC** - "SDCard" - bundled with the core
- **SPI** - SPI bus - bundled with the core

## Installing

### Arduino IDE

**Sketch > Include Library > Manage Libraries**, then search for each name in the
table above and click Install. Where the table gives a version, pick it from the list beside the Install button first.

### Arduino CLI

```bash
arduino-cli lib install "lvgl@9.4.0"
arduino-cli lib install "ESP8266Audio@2.4.1"
arduino-cli lib install "GFX Library for Arduino@1.6.9"
arduino-cli lib install "Adafruit NeoPixel"

arduino-cli compile --fqbn esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=custom,CDCOnBoot=cdc .
```

### PlatformIO

Already written into `platformio.ini`, so `pio run` fetches them for you:

```ini
lib_deps =
    lvgl/lvgl@9.4.0
    earlephilhower/ESP8266Audio@2.4.1
    moononournation/GFX Library for Arduino@1.6.9
    adafruit/Adafruit NeoPixel
```

## Versions this project was generated against

| | |
|---|---|
| LVGL | 9.4.0 (API 9.x) |
| Board core | ESP32-S3 - `esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,PartitionScheme=custom,CDCOnBoot=cdc` |
| Graphics backend | GFX Library for Arduino |

LVGL 8 and 9 are not source compatible. If you switch major version, re-export
from LCD Wizard rather than hand-patching the generated files.
