# kerfkit-pilot MCP tools (0.1.0)

Generated from `kerfkit_pilot/mcp_server.py` by `scripts/gen_tool_docs.py`. Do not edit by hand.

## `list_ports`

Available: **read-only** and above

List the serial ports this computer can see, with the USB chip behind each (CH340, CP210x, ESP32-S3 ...) and the driver it needs. Use this first to find the laser. Read-only; touches no port.

## `connect`

Available: **read-only** and above

Open the laser's serial port and read its firmware, state and settings. Read-only: the safety gate lets only $$, $I, $#, $G, $N and status queries through. Only one program can hold a port, so ask the person to close Falcon Design Space, LightBurn or other laser software first. Port 'sim' is a built-in simulator.

| argument | type | required | description |
|---|---|---|---|
| `port` | string | yes | Serial port (e.g. /dev/ttyUSB0, COM3) or 'sim'. |
| `profile` | string |  | Machine profile: creality-falcon-a1-10w, generic-grbl-diode (aliases: falcon-a1, generic). Default generic. |
| `baud` | integer |  | Baud rate; GRBL default is 115200. |

## `status`

Available: **read-only** and above

Live machine state (Idle, Run, Hold, Alarm, Door ...), position, feed, power and input pins. In Alarm, explains the alarm code and the next step.

## `read_settings`

Available: **read-only** and above

Read every $ setting ($$) and the firmware build info ($I) from the connected machine. Read-only.

## `explain_settings`

Available: **read-only** and above

Explain each GRBL $ setting in plain language and flag the ones that are wrong for a diode laser (laser mode off, soft limits without homing, work area different from the machine profile ...). Reads the connected machine, or explains a pasted $$ dump. Never changes a setting: suggested fixes are commands for the person to type.

| argument | type | required | description |
|---|---|---|---|
| `settings_text` | string |  | A pasted $$ dump (one $n=value per line). If omitted, reads the connected machine. |
| `profile` | string |  | Machine profile: creality-falcon-a1-10w, generic-grbl-diode (aliases: falcon-a1, generic). Default generic. |
| `only` | array of string |  | Only these settings, e.g. ["$32", "$30"]. |

## `run_doctor`

Available: **read-only** and above

Full read-only setup check, in the order a new owner needs it: port and USB driver, firmware, alarm state, laser mode ($32), power scale ($30/$31), homing and soft limits, work area against $130/$131, lid/door reporting, then the steps only a person can do (origin and framing, focus, air assist, first-job safety). Each finding says what to do next.

| argument | type | required | description |
|---|---|---|---|
| `port` | string |  | Port to check. If omitted, uses the open connection, or the only USB serial port. |
| `profile` | string |  | Machine profile: creality-falcon-a1-10w, generic-grbl-diode (aliases: falcon-a1, generic). Default generic. |

## `generate_test_grid`

Available: **read-only** and above

Write a power x speed test grid as G-code and SVG (columns = power % of $30, rows = speed mm/min, labelled), optionally with kerfkit's slot gauge and kerf square as a second SVG. Writes files only; sends nothing to the machine. Choose powers and speeds with the person; there is no universal starting value.

| argument | type | required | description |
|---|---|---|---|
| `powers_percent` | array of number | yes | Column powers, percent of $30, each in (0, 100]. |
| `speeds_mm_min` | array of number | yes | Row speeds in mm/min (not mm/s). |
| `s_max` | number |  | The machine's $30. Read from the connected machine if omitted. |
| `mode` | string |  | fill (scan lines, for engraving) or outline (for cutting). |
| `cell_mm` | number |  | Cell size, default 10. |
| `gap_mm` | number |  | Gap between cells, default 3. |
| `line_interval_mm` | number |  | Scan line spacing for fill mode, default 0.2. |
| `passes` | integer |  | Passes per cell, default 1. |
| `origin_mm` | array of number |  | Lower-left corner [x, y] in work coordinates, default [0, 0]. |
| `kerf_sheet_thickness_mm` | number |  | Also write kerfkit's slot gauge + kerf square for this sheet thickness. |
| `output_dir` | string |  | Directory for the files (default: the server's working directory). |
| `output_basename` | string |  | File name without extension, default test-grid. |
