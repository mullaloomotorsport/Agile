# Agile - Predictive Lap Timer with micro-sector analysis

Agile is a GPS lap timer and driver display for circuit racing. It times laps and micro-sectors, predicts the lap time as the lap unfolds, knows when the car is in the pit lane, fuel bay or pit exit, and shows pit-board messages and race-control flags sent from the pit wall on the driver's dash.

Part of the Mullaloo Motorsport Engineering (MME) in-car system, with Sentinel (brake, tyre temperature and pressure monitor) and Iris (corner infrared sensors). The **Orb** pit wall talks to Agile over Wi-Fi.

![Agile v1.0](photos/agile_v1.0.jpg)

![Racing dash: gaining 0.8 s](screens/race_gaining.svg)

## Features

- GNSS lap trigger on a start/finish **line** laid across track and pit lane, with the crossing time interpolated to the millisecond
- Recon lap that builds micro-sectors automatically from the car's braking, cornering and acceleration (up to 32 sectors, about one per 150 m)
- Live time delta against the best clean lap, with an auto-ranging delta bar, and a predicted lap time
- Geofences for pit entry, pit lane, pits, fuel bay and pit exit. Pit-aware timing: a pitted lap never becomes the reference
- Pit-board messages and latched race-control flags (yellow, safety car, red) that the driver cannot dismiss
- 6-axis IMU for sector detection, levelling and GPS-assisted heading
- Session logs on on-board flash, downloadable over Wi-Fi or mounted as a USB drive
- Wi-Fi web app: live view, circuit and zone editor, diagnostics, firmware update. WebSocket and HTTP API for pit wall clients
- Recovers from an unplanned restart mid-race without losing its sector map

## How a session runs

1. Load a circuit (start/finish line and pit zones) from the web app.
2. Drive across the line. The first lap is a **recon lap**: Agile records the track and finds the braking, cornering and acceleration points.
3. At the line it builds the micro-sectors and keeps the map. Lap 2 is timed against the recon lap.
4. Every faster lap that did not touch the pits becomes the new reference. Pit visits are shown full-screen and left out of the timing.
5. Next time at the same circuit, the stored map can be reused and the recon lap skipped.

| Idle, waiting for the line | Recon lap | Sector map ready | Lap complete |
|---|---|---|---|
| ![](screens/idle_drive_to_line.svg) | ![](screens/recon_lap.svg) | ![](screens/approve.svg) | ![](screens/race_lap_complete.svg) |

| Losing time | Pit wall: PIT NOW | Latched yellow flag | Latched safety car | In the pits |
|---|---|---|---|---|
| ![](screens/race_losing.svg) | ![](screens/pit_now.svg) | ![](screens/flag_yellow.svg) | ![](screens/flag_safety_car.svg) | ![](screens/car_pits.svg) |

## Headline specification

| Parameter | Value |
|---|---|
| GNSS | u-blox MAX-F10S, multi-band (GPS L1, Galileo E1/E5a, BeiDou B1C/B2a), 10 Hz |
| IMU | ST LSM6DSV16X, 6-axis |
| Display | 284 × 76 colour TFT, adjustable backlight (automatic from board v1.2) |
| Controls | OK, UP, DOWN buttons |
| Storage | 512 MB on-board flash, CSV session logs |
| Connectivity | Wi-Fi: web app, WebSocket and HTTP API; USB drive mode for log export |
| MCU | Espressif ESP32-S3 (16 MB flash, 8 MB PSRAM) |

## Inside Agile

```mermaid
flowchart LR
    GNSS[GNSS<br/>u-blox MAX-F10S] -->|UART| MCU[MCU<br/>Espressif ESP32-S3]
    IMU[IMU<br/>ST LSM6DSV16X] -->|SPI| MCU
    BTN[OK / UP / DOWN] --> MCU
    ALS[Ambient light sensor<br/>board v1.2] -->|I2C| MCU
    MCU -->|SPI| TFT[284 x 76 TFT]
    MCU -->|SPI| NAND[(512 MB flash<br/>session logs)]
    MCU <-.->|Wi-Fi| NET((Browser, Orb))
    MCU -.->|USB| PC[PC: log export]
```

| | |
|---|---|
| ![Inside Agile v1.0: main board](photos/agile_v1.0_inside_main.jpg) | ![Inside Agile v1.0: display board](photos/agile_v1.0_inside_display.jpg) |
| Main board with the ESP32-S3 and the GNSS receiver, behind the connector panel | Display board in its angled mount |

## Status

**Prototype, board v1.0 (v1.2 in development).** Raced at the 36-hour Collie endurance race (November 2026). The lessons from that race are in firmware v1.0.0 and later (see the [changelog](CHANGELOG.md)). Firmware v1.0.0-v1.2.0 is not yet released: it has not run on hardware.

## Documentation

| Document | Contents |
|---|---|
| [User manual](USER_MANUAL.md) | Installation, first power-up, the display, the web interface, logs, firmware updates, troubleshooting |
| [Interface](INTERFACE.md) | WebSocket and HTTP API for pit wall clients |
| [Changelog](CHANGELOG.md) | Firmware and board changes |

## Engineering repository

This is a public showcase. The engineering repository (design files, firmware source and test data) is private, and is available to investors and partners under NDA. Ask through the contact below.

## Contact

Mullaloo Motorsport Engineering: [mullaloomotorsport.com](https://mullaloomotorsport.com), info@mullaloomotorsport.com

## Licence

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.

Earlier revisions of Agile documentation and hardware files that were published under CERN-OHL-S-2.0 or CC BY 4.0 stay under those licences.

This repository is published automatically from the private engineering repository on each release. Please don't open pull requests here: use the contact above.
