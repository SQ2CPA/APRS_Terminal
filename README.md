# APRS Terminal

Standalone APRS terminal with touchscreen

> **EXPERIMENTAL** - This software is in early development stage and may change significantly. Use at your own risk. Please report any bugs, issues, or feature requests at [GitHub Issues](https://github.com/SQ2CPA/APRS_Terminal/issues).

![APRS Terminal - Proof of Concept](assets/proof-of-concept.jpg)

## About

APRS Terminal is a standalone device for receiving and sending APRS messages, tracking stations, and viewing bulletins. It connects to a TNC (e.g. Direwolf or hardware TNC) via WiFi using the KISS protocol.

Built on ESP32-S3 with a 4" 480x480 IPS capacitive touchscreen and LVGL graphics library.

## Features

- Initial setup wizard (callsign, WiFi, TNC configuration)
- Home screen with real-time status: WiFi connection, TNC connection, received stations, last frame, message count
- Two-way APRS messaging with ACK/retry mechanism
- Conversation view (messenger-style chat interface)
- Station tracking with 188+ APRS symbols
- Weather and telemetry data display
- Bulletin list
- Beacon transmission (automatic every 30 minutes)
- Display settings
- Statistics screen

## Supported Hardware

Currently supported board:

**ESP32S3 LVGL Display Touch 4 inch**

- ESP32-S3 microcontroller
- 4" 480x480 IPS LCD with capacitive touch
- 16MB Flash + PSRAM
- [Where to buy](https://go.lora-aprs.pl/search/display-esp32s3-4inch-480x480)

More hardware variants may be supported in the future.

## Installation

The easiest way to flash the firmware is using the web flasher:

1. Connect the ESP32 board to your computer via USB
2. Open the [Web Flasher](https://flasher.lora-aprs.pl/)
3. Select the APRS Terminal firmware and flash

No build tools or IDE required.

## Getting Started

After flashing, the setup wizard will appear on first boot:

1. **Callsign** - enter your amateur radio callsign (automatically converted to uppercase)
2. **WiFi** - enter your WiFi SSID and password (case-sensitive, must match exactly)
3. **TNC** - enter the TNC address and port (KISS protocol)

Connect the device to a KISS-compatible TNC such as LoRa APRS device, Direwolf or a hardware TNC, and you're ready to go.

## Author

**Damian SQ2CPA**

[lora-aprs.pl](https://lora-aprs.pl/)
