# Agile - Pit Wall Interface

Agile firmware v1.2.0. This document gives what a pit wall client needs to read Agile and send it pit-board messages and flags. Orb uses this interface.

Agile is the server. Clients connect to `ws://<ip>/ws` (port 80) and poll HTTP on the same host. On the MME car network Agile is at `192.168.0.41`.

## WebSocket, device to client

| `t` | When | Fields |
|---|---|---|
| `hello` | on connect | `fw`, `up`, `session_id` |
| `live` | 10 Hz while connected | `lap` lap number, `el` lap elapsed ms, `d` live delta ms, `v` delta valid, `tl` timing live (false in the pits or stationary), `sec` current sector, `spd` km/h, `cs` car state, `pit` lap touched the pits, `pl` predicted lap ms, `pf` true while the completed lap is held after the line, `ax`, `ay` acceleration in g (forward +, left +) |
| `flagstate` | on change, and in reply to `pitstate` | `yellow`, `sc`, `red` (bool) |
| `pitshown` | when a pit message is shown | `id` |

Car states (`cs`): `RUNNING`, `PIT ENTRY`, `PITS`, `PIT EXIT`, `FUELLING`.

At most 4 WebSocket clients. A 5th is closed with code 1013: use HTTP polling instead. A client that can't keep up skips `live` frames rather than building a backlog.

## WebSocket, client to device

| `t` | Fields | Effect |
|---|---|---|
| `pitmsg` | `text`, `pri` (0 or 1) | Shown on the driver's display for 5 s. Up to 15 characters. A message with the same text replaces the old one |
| `pitflag` | `name`, `on` (bool) | Latched flag, cleared only by `on:false`. Names: `YELLOW FLAG` (black on yellow), `SAFETY CAR` (black on orange), `RED FLAG` (white on red) |
| `pitstate` | – | Agile replies with `flagstate` |

To change flags without the display passing through "no flag", switch the new flag on before switching the old one off.

## HTTP

| Endpoint | Returns |
|---|---|
| `GET /` | The web app |
| `GET /data` | Full state (below) |
| `GET /refpath` | `[{lat,lon},…]` reference lap outline; `[]` before a reference exists |
| `GET /geozones` | `{zones:[{type,label,colour,vertices:[{lat,lon}]}]}` active zones |
| `GET /sf/get` | `{valid,lat,lon}` start/finish position |
| `GET /pitstate` | `{"t":"flagstate",yellow,sc,red}` |
| `GET /logs` | Session log list |
| `GET /log?id=N` | Session log as CSV |

When the unit is under heavy load, `GET` requests may answer `503` with an empty body and `Retry-After: 2`. Treat that as "try again in 2 s", not as an error.

### `GET /data`

| Group | Fields |
|---|---|
| Lap | `lap_number`, `lap_elapsed_ms`, `best_lap_ms`, `predicted_lap_ms`, `ref_lap_ms`, `lap_pitted`, `timing_live` |
| Completed lap (latched at the line) | `last_lap{n,ms,delta,promoted}`, `last_sectors[]{t,d}` |
| Delta | `live_delta_ms`, `live_delta_valid`, `cumulative_delta_ms` |
| Sectors | `sector_count`, `current_sector`, `sectors[]{completed,delta_ms,cur_time_ms,colour}` |
| Position | `lat`, `lon`, `speed_kph`, `car_state` |
| GNSS | `gnss_sats`, `gnss_pdop` |
| Circuit | `geo_active` |
| Session | `fw`, `up_s`, `utc_s`, `session_id`, `race_lap` |

Sector colour: 0 grey (within ±10 ms or not measured), 1 green (faster), 2 red (slower), 3 purple (best).

The completed lap time is not in the `live` frame. Fetch `/data` when the lap number changes and read `last_lap`.

Other fields in the reply are diagnostics. They may change between firmware versions without notice: don't rely on them.

Copyright (c) 2026 Pietro Gambarin, Mullaloo Motorsport Engineering. All rights reserved, licence to be confirmed.
