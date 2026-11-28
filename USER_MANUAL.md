# Agile - User Manual (customer edition)

Agile - Predictive Lap Timer with micro-sector analysis. Board v1.0-v1.2, firmware v1.2.0. November 2026.

Firmware v1.x is not yet released: it has not run on hardware. Values marked **TBD** are not confirmed yet.

## 1. What Agile is

Agile is a GPS lap timer and driver display. It times laps and micro-sectors against your best clean lap, predicts the lap time as you drive, knows when the car is in the pit lane, fuel bay or pit exit, and shows pit-board messages and race-control flags from the pit wall.

It works on its own, with its web app on a phone or laptop, or with the **Orb** pit wall.

## 2. Safety

- Agile is a **prototype**. It has no certification of any kind. Use it as an information aid only, never as a safety system.
- Mount it where it cannot move in a crash and does not block the driver's view or controls.
- Don't operate the web app while driving. Settings changes and firmware updates are refused while the car is moving.
- Route the power and antenna cables away from pedals and steering.

## 3. Installation

1. **Mounting:** on the dash, display facing the driver, board vertical. It can also be fitted upside down: see Levelling below.
2. **Power:** connect the vehicle supply to the power input. The supply voltage range and current are **TBD**: ask MME before connecting. From board v1.2 the unit also runs from USB for the bench.
3. **GNSS antenna:** connect an active GNSS antenna and place it with a clear view of the sky.
4. **Wi-Fi:** Agile joins a Wi-Fi network. On the MME car network it is at `192.168.0.41`. To change the network, see section 6.
5. **Levelling:** with the car still on level ground, press **Level Now** in the web app (Config tab, IMU Orientation). Agile measures which way is down. If the unit is fitted upside down, it detects this, saves it and restarts.

## 4. The display

The display shows one screen at a time, by priority: firmware update, button feedback, short messages, pit-board messages and flags, sector map ready, pit lane, idle, and the racing dash.

### Idle

Before the first lap Agile shows satellites, position quality, the circuit name and `S/F:LINE` when a start/finish line is set, and its IP address once Wi-Fi is up.

### Racing dash

| Band | Shows |
|---|---|
| Top | **Delta bar:** red fills left of centre when you're losing time against the reference lap, green fills right when you're gaining. The scale (0.5 to 30 s) adjusts itself and is shown top right |
| Middle | Left: time gained or lost over the completed sectors. Right: **predicted lap time** |
| Bottom | One block per micro-sector: **green** faster, **red** slower, **grey** within ±10 ms or not measured, **white** the sector you're in |

**Predicted lap time:** the lap time you'll do at the pace you're showing. A single mistake stays on the clock but isn't projected onto the rest of the lap. At the line it shows the real lap time in cyan for 3 s.

### Pit lane

In the pit lane the dash is replaced by the car state: **PIT ENTRY**, **PITS**, **FUELLING** (shown as REFUELING) and **PIT EXIT**. Timing is paused, and a lap that touches the pits never becomes the reference.

### Pit board and flags

- **Messages** (PIT REQUEST, PIT NOW, UPDATE REQ, MORE PACE, LESS PACE, or any text up to 15 characters) show white on blue for 5 s.
- **Flags** stay on screen until the pit wall clears them: **YELLOW FLAG** (black on yellow), **SAFETY CAR** (black on orange), **RED FLAG** (white on red). The driver can't dismiss them.

## 5. A session

1. **Load a circuit** in the web app (section 6). The idle screen shows its name and `S/F:LINE`.
2. **Drive across the start/finish line.** With no stored map, the first lap is a **recon lap**: Agile records the track and finds the braking, cornering and acceleration points. The delta bar is off.
3. **At the line** Agile builds the micro-sectors (up to 32) and keeps them. Lap 2 is timed against the recon lap.
4. **Every faster lap that didn't touch the pits** becomes the new reference.
5. **Next time at the same circuit,** the stored sector map is offered and can be accepted from the web app (or Orb), so no recon lap is needed. After an unplanned restart mid-race near the circuit, the map is reused automatically.

## 6. The web app

Open Agile's IP address in a browser on the same network.

**Live tab:** lap and predicted lap, sector deltas, the delta bar, the micro-sector strip, the pit board (send messages and flags), a live map with the circuit's zones, lap history and the car state.

**Config tab:**

| Panel | What it does |
|---|---|
| Circuits | Draw and store circuits, then **Load to Device** (below) |
| WiFi | Enter the network name and password, then **Save & Reconnect**. **Use Defaults** goes back to the built-in network. If the address changes, reload the page from the new one |
| Display Brightness | 10-100 %, Day / Dusk / Night presets. From board v1.2: automatic from the light sensor, with adjustable minimum and maximum |
| IMU Orientation | **Level Now**, and the unit's orientation |
| Detection Thresholds | Braking, cornering and acceleration levels used to find sector points (Road and Circuit presets) |
| Logs | Download each session's log as CSV |
| Diagnostics | GNSS rate and quality, the armed circuit, the start/finish line |
| Firmware | Firmware update (password protected; only when stationary, in the pits or with no lap running) and restart |
| Reset Learned State | Type `ERASE` to forget the sector map, best lap and traces. Circuits, Wi-Fi and settings are kept |

### Drawing a circuit

1. **+ Add Circuit** and give it a name (no commas).
2. Pick a tool and click the map: 2 points for a line, 3 or more for an area.

| Tool | What it's for |
|---|---|
| **Start / Finish** | The timing line. Lay it **across both the track and the pit lane** |
| Pit Entry Line, Pit Exit Line | Where the pit lane starts and ends |
| Pits Zone | The pit area |
| Pit Lane | The lane from entry to exit. Keep it off the racing line |
| Fuel Zone | The fuel bay |
| Custom | Any area: its name shows on the driver's display while the car is inside |

3. **Save Config**, then **Load to Device**. The circuit is marked **ON DEVICE** and is used from then on, including after a restart. Up to 10 zones per circuit.

## 7. Logs

Agile writes one CSV log per session to its on-board flash. Download them from the Config tab, or:

- **USB drive mode:** hold **UP** while powering on, then connect USB. The logs appear as a read-only drive (`LOG_nnnn.CSV`). On board v1.0, keep the vehicle supply connected: USB alone doesn't power it.

## 8. Buttons

Most control is in the web app and Orb. The buttons are for the bench:

| Input | Action |
|---|---|
| UP held at power-on | USB drive mode for log export |
| DOWN held at power-on | Five diagnostic pages (OK to step through) |
| UP held 10 s, car stopped | Forget the learned sector map, best lap and traces, after a 5 s countdown |
| OK held 10 s or more | Level the unit (car still, on level ground) |

## 9. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `S/F:NONE` on the idle screen | No circuit loaded | Load a circuit from the Config tab |
| No laps counted | Start/finish line missing or not across the track | Check the line in the circuit editor; it must cross both the track and the pit lane |
| Pit states flicker or are missed | Zones don't match the pit lane | Redraw the Pits, Pit Lane or Fuel zone; keep them off the racing line |
| Delta bar shows an amber box | No reference lap yet, or poor GNSS | Complete a clean lap; check the antenna |
| Low satellite count, slow updates | Antenna placement | Give the antenna a clear sky view; check the Diagnostics panel |
| Web page slow or answering "busy" | Too many clients on a slow link | Close extra browser tabs; Agile serves up to 4 live clients |
| "Backlight control not fitted" | Board without the backlight modification | Contact MME |

## 10. Specifications

| Parameter | Value |
|---|---|
| GNSS | u-blox MAX-F10S, multi-band, 10 Hz |
| IMU | ST LSM6DSV16X, 6-axis |
| Display | 284 × 76 colour TFT |
| Controls | OK, UP, DOWN |
| Storage | 512 MB on-board flash, CSV logs |
| Connectivity | Wi-Fi: web app, WebSocket and HTTP API ([INTERFACE.md](INTERFACE.md)); USB drive mode |
| Supply | Vehicle supply; range **TBD** |
| Environmental limits | **TBD** |

## Contact

Mullaloo Motorsport Engineering: [mullaloomotorsport.com](https://mullaloomotorsport.com), info@mullaloomotorsport.com

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.
