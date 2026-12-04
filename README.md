# N.E.R.D. 1 – Clark Watermakers Controller

ESP32-S3 Touch Edition

Developed by CobrAm GmbH – Blue Gold Watermakers.

## Overview

Marine watermaker controller designed for energy recovery
systems based on the Clark pump.

## Hardware

- Waveshare ESP32-S3 Touch LCD 4.3B
- 800 x 480 touch display
- ESP32-S3-WROOM remote sensor node
- RS485 Modbus RTU four-channel relay board
- Internal NVS persistent storage

## Features

- Independent control of two feed pumps
- Single or dual pump operation
- Clark high-pressure monitoring
- Permeate flow measurement
- TDS monitoring
- Automatic production by time or volume
- Freshwater flushing
- Operating hours and production counters
- Persistent settings and counters
- Alarm management

## RS485 configuration

- Baud rate: 9600
- Serial configuration: 8N1
- Sensor node Modbus ID: 1
- Relay board Modbus ID: 10

## Relay mapping

| Channel | Function |
|---------|----------|
| 0 | PUMP 1 |
| 1 | PUMP 2 |
| 2 | FLUSH |
| 3 | TANK/TEST |

## Development environment

- Ubuntu
- Arduino IDE
- ESP32S3 Dev Module
- LVGL 8
- CPU frequency: 240 MHz
- Flash: 16 MB
- Flash mode: DIO 80 MHz
- PSRAM: OPI PSRAM
- Partition: 16M Flash (3MB APP/9.9MB FATFS)

The existing validated library and ESP32 Arduino Core
versions must be preserved.

## Companion project

NERD_1_CLARK_Watermakers_Controller_ESP32_S3_WROOM

## Version

1.0.0 – Clark Standard baseline

## Copyright

Copyright (c) 2026 CobrAm GmbH.
All rights reserved for proprietary project code.
Third-party components retain their original licenses.
