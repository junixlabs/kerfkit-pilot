# Changelog

## Unreleased

- Read-only GRBL 1.1 core: status / `$$` / `$I` / `$#` / `$G` / `$N` parsing, alarm and error explanations, serial
  transport, simulator, read-only safety gate with an allowlist, JSON-lines audit log.
- `$` settings explainer and the Creality Falcon A1 10W profile (sourced facts only).
- Setup doctor (`kerfkit-pilot doctor`): port and driver, firmware, alarm, `$32`, `$30`/`$31`, homing and soft
  limits, work area against `$130`/`$131`, door reporting, then origin/framing, focus, air assist and first-job
  guidance.
- Power x speed test grid as G-code and SVG, with kerfkit's slot gauge and kerf square (`kerfkit-pilot grid`).
- Read-only MCP server: `list_ports`, `connect`, `status`, `read_settings`, `explain_settings`, `run_doctor`,
  `generate_test_grid`. Tool docs are generated from the server code and checked in CI.
