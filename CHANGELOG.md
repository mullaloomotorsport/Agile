# Agile - Changelog

Changes that matter to users of Agile, newest first.

## Firmware v1.2.0 (not yet released)

- **Automatic display backlight** from the ambient light sensor on board v1.2. Works unchanged on older boards, with manual brightness.

## Firmware v1.1.0 (not yet released)

- **G-meter on the web Live page:** the force the driver feels, coloured by phase (braking, cornering, accelerating, coasting).

## Firmware v1.0.0 (not yet released)

First release, built on the lessons of the 36-hour Collie race (November 2026). Not yet run on hardware.

- **Recovers mid-race.** After an unplanned restart near the stored circuit, the sector map is reused automatically, so no recon lap is lost. The race lap count survives a restart.
- **Faster start-up:** about 2 s from a warm restart and 3-4 s from power-on, plus satellite acquisition.
- **Holds up under pit wall load.** Limits on web and WebSocket clients, and graceful back-off when busy, so a slow mobile link can't stall the unit.
- **Steadier pit detection:** a short GNSS glitch no longer flips the car in and out of the pits.
- **Cleaner sector timing:** a sector passed far off the racing line, or in the pits, is shown grey and left out of the delta. A lap can't start in the pit lane.
- New boot screen with the MME logo.
- Status strip on the web page: link, firmware, uptime, GNSS, car state, lap and any restart.

## Firmware v0.23

- **Predicted lap time** on the dash and the web page, from the reference lap, recent clean laps and current form. A one-off mistake stays on the clock but isn't projected onto the rest of the lap.

## Firmware v0.22

- **Pit lane zone** from pit entry to pit exit. Several zones of each type per circuit, each with its own name.

## Firmware v0.21

- Engineer view on the web page: what the driver's display shows now, the recon and sector map, and a live event log.
- Keep or redo the sector map from the pit wall.
- Pits zone works without a pit entry line. Run on track at Collie, 12 November 2026.

## Firmware v0.20

- The stretch from the last sector to the line is now a timed sector of its own.
- More accurate sector timing at each boundary.
- Fuel zone works from any car state.

## Firmware v0.18-v0.19

- Display brightness 10-100 % with Day, Dusk and Night presets.
- The unit can be mounted either way up: Level Now learns the orientation.

## Firmware v0.17

- The series first used with the Orb pit wall.

## Board v1.2 (in development)

- Ambient light sensor for the automatic backlight.

## Board v1.0

- First board: ESP32-S3, MAX-F10S GNSS, LSM6DSV16X IMU, 512 MB flash, 284 × 76 TFT, angled 3D-printed enclosure.
