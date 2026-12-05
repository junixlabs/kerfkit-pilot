# kerfkit-pilot

**Plug in your GRBL diode laser, find out what is wrong with its setup, and let an AI assistant help, without
ever letting it fire the laser on its own.**

[![CI](https://github.com/junixlabs/kerfkit-pilot/actions/workflows/ci.yml/badge.svg)](https://github.com/junixlabs/kerfkit-pilot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)

New laser owners lose hours to the same few problems: the port will not open, laser mode is off, the power scale
does not match the software, the job comes out mirrored or in the wrong corner, the focus is off. Most of these can
be read straight from the controller. kerfkit-pilot reads them, explains them in plain words, and tells you the next
step. It works from a terminal, and from Claude Code (or any MCP client) so an assistant can walk you through setup.

First target machine: **Creality Falcon A1 10W** (GRBL 1.1 on an ESP32-S3). Any GRBL 1.1 diode laser should work in
read-only mode.

> Status: early (0.1). Tested against a GRBL simulator; the first session on a real Falcon A1 is still to come.
> Machine profile values come from cited sources or from real machines, never from guesses.

## Safety model, first

1. **Read-only by default, enforced in code, not in a prompt.** An allowlist in
   [`safety/gate.py`](src/kerfkit_pilot/safety/gate.py) lets only `$$`, `$I`, `$#`, `$G`, `$N` and the real-time
   bytes `?` (status), `!` (feed hold) and reset reach the controller. Everything else (laser on, motion, homing,
   unlock, jogging, settings writes) is refused before a single byte is written, and the refusal is logged.
2. **Settings are never written.** When a setting is wrong, kerfkit-pilot prints the command and you type it in your
   laser software's console, after backing up `$$`.
3. **Stopping is always allowed. Starting never happens by itself.** Feed hold and reset pass in every mode.
4. **Running a job is off unless you turn it on**, and even then it needs: a laser-off frame of that exact job a few
   minutes earlier, a power cap, a time cap, and **a confirmation typed by a person on the machine-side console**.
   An MCP client has no tool that can confirm. (The gated job path is the next step; until it lands there is no
   job path at all.)
5. **Every line sent and received is logged** to `~/.kerfkit-pilot/logs/`.
6. kerfkit-pilot is **not a safety function.** Your machine's enclosure, lid and door interlocks, key switch and
   emergency stop are. Never bypass them. Stay with the machine for the whole job; a camera feed does not count.
   An AI agent that also has full shell access on your computer can run any program, including its own serial
   code: the gate protects the paths this project provides, not the whole computer.

## Install

```bash
pip install git+https://github.com/junixlabs/kerfkit-pilot
```

Python 3.10+. Dependencies: pyserial, and [kerfkit](https://github.com/junixlabs/kerfkit) for the test sheets.

## Try it without a machine

```bash
kerfkit-pilot doctor --port sim --profile falcon-a1    # built-in GRBL simulator
kerfkit-pilot explain --port sim                       # every $ setting in plain language
```

## With your machine (read-only)

Close Falcon Design Space, LightBurn, LaserGRBL, Rayforge or any serial monitor first: only one program can hold the
port.

```bash
kerfkit-pilot ports                                       # which port is the laser?
kerfkit-pilot doctor --profile falcon-a1                  # picks the only USB serial port
kerfkit-pilot doctor --port /dev/ttyUSB0 --profile falcon-a1   # or COM3 on Windows
kerfkit-pilot explain --settings-file my-backup.txt       # explain a saved $$ dump, no machine needed
```

The doctor checks, in order: port and USB driver, firmware, alarm state, laser mode (`$32`), power scale
(`$30`/`$31`), homing and soft limits, work area against `$130`/`$131`, whether the lid shows up as a Door state,
then lists what only you can do at the machine: origin and framing, focus, air assist, first-job safety.

## Test grid

```bash
kerfkit-pilot grid --powers 20,30,40,50 --speeds 1000,2000,3000 --s-max 1000 -o grid --kerf-sheet 3
```

Writes `grid.gcode`, `grid.svg` (columns = power % of `$30`, rows = speed mm/min, labelled) and `grid-kerf.svg`
(kerfkit's slot gauge and kerf square for 3 mm sheet). Nothing is sent to a machine. There is no universal starting
power or speed; the grid is how you find yours. Watch it the whole time: test grids can catch fire.

## Connect Claude Code

```bash
claude mcp add kerfkit-pilot -- kerfkit-pilot mcp
```

or, without installing anything permanent, with [uv](https://docs.astral.sh/uv/):

```bash
claude mcp add kerfkit-pilot -- uvx --from git+https://github.com/junixlabs/kerfkit-pilot kerfkit-pilot mcp
```

Then ask: *"My laser is plugged in. Find it, run the doctor and tell me what to fix first."* The server starts
read-only. Any MCP client that runs stdio servers works the same way.

<!-- tools:start (generated by scripts/gen_tool_docs.py) -->
| tool | available | what it does |
|---|---|---|
| `list_ports` | read-only | List the serial ports this computer can see, with the USB chip behind each (CH340, CP210x, ESP32-S3 ...) and the driver it needs. |
| `connect` | read-only | Open the laser's serial port and read its firmware, state and settings. |
| `status` | read-only | Live machine state (Idle, Run, Hold, Alarm, Door ...), position, feed, power and input pins. |
| `read_settings` | read-only | Read every $ setting ($$) and the firmware build info ($I) from the connected machine. |
| `explain_settings` | read-only | Explain each GRBL $ setting in plain language and flag the ones that are wrong for a diode laser (laser mode off, soft limits without homing, work area different from the machine profile ...). |
| `run_doctor` | read-only | Full read-only setup check, in the order a new owner needs it: port and USB driver, firmware, alarm state, laser mode ($32), power scale ($30/$31), homing and soft limits, work area against $130/$131, lid/door reporting, then the steps only a person can do (origin and framing, focus, air assist, first-job safety). |
| `generate_test_grid` | read-only | Write a power x speed test grid as G-code and SVG (columns = power % of $30, rows = speed mm/min, labelled), optionally with kerfkit's slot gauge and kerf square as a second SVG. |
<!-- tools:end -->

Full argument lists: [docs/TOOLS.md](docs/TOOLS.md) (generated from the server's code; CI fails if it drifts).

## Machine profiles

| profile | facts | `$` values |
|---|---|---|
| `falcon-a1` (Creality Falcon A1 10W) | 381 x 305 mm work area, 10 W 455 nm diode, 600 mm/s, manual focus, Class 1 enclosure: each with its source URL in [`profiles/falcon_a1.py`](src/kerfkit_pilot/profiles/falcon_a1.py) | empty until read from a real A1 |
| `generic` | none | none |

Have a `$$` dump from your machine? Open an issue with it: that is how profiles get real values.

## Licence

MIT. Provided "as is", without warranty of any kind: see [LICENSE](LICENSE). Made by MocMakes.
