# Security policy

kerfkit-pilot talks to a laser machine. We treat any way to make it send something it should not as a security
problem, and we fix those first.

## What the software promises

- **Read-only unless the owner says otherwise.** Without start-up flags, the only lines that can reach the controller
  are `$$`, `$I`, `$#`, `$G` and `$N`, plus the real-time bytes `?` (status), `!` (feed hold) and `0x18` (reset). An
  allowlist in `kerfkit_pilot/safety/gate.py` enforces this before any byte reaches the port.
- **Stopping is always allowed; starting never happens by itself.**
- **An MCP client alone cannot fire the laser.** Running a job needs a confirmation typed by a person on the
  machine-side console, and that console is a separate program the MCP client has no tool for.
- **Every line sent and received is logged** in `~/.kerfkit-pilot/logs/`.

## What it does not promise

This software is **not a safety function**. The machine's own interlocks, enclosure, key switch and emergency stop
are. Never bypass them, and never leave a running laser unattended. An AI agent that also has full shell access on
your computer can run any program, including its own serial code; the gate protects the paths this project provides,
not the whole computer. Give agents shell access to a machine-connected computer only if you accept that.

## Supported versions

The latest release receives fixes.

## Reporting a vulnerability

Please report privately through GitHub: **Security > Report a vulnerability** on this repository
(https://github.com/junixlabs/kerfkit-pilot/security/advisories/new). You should get a first answer within 7 days.
Please do not open a public issue for security problems.

Things we treat as security issues, most serious first:

1. any byte other than the allowlist reaching the controller in read-only mode;
2. any way for an MCP client to start a job, confirm one, or raise the power/time caps;
3. a job running without a fresh frame, without a confirmation for that exact job, or above the caps;
4. the watchdog failing to send feed hold and reset on a lost connection, an alarm or a door opening;
5. lines sent without being logged.
