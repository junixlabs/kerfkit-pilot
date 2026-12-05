# Contributing to kerfkit-pilot

Thanks for helping. This project moves real machines with real lasers, so the bar is a little higher than usual.

## Most useful right now

1. **A `$$` / `$I` dump and a status line from your machine** (open an issue, say which machine and firmware). Real
   dumps are how machine profiles get filled in; we never guess a controller value.
2. **A transcript of something the doctor got wrong**, with what you expected.
3. **A fix with a test.**

## Setup

```bash
git clone https://github.com/junixlabs/kerfkit-pilot && cd kerfkit-pilot
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
pytest -q
```

Tests use the built-in GRBL simulator (`kerfkit_pilot/transport/fake.py`). They need no hardware, no browser and no
network. Please keep it that way.

## Safety rules for changes

- Anything that can make the controller move or fire goes through `safety/gate.py`, and every new path comes with a
  test showing it is refused when it should be.
- Never add an MCP tool, argument or environment variable that confirms a job, unlocks run mode or raises the caps.
  Those belong to the person at the machine.
- Machine profile values need a source URL in a comment, or a `$$` dump from a real machine. No guessed numbers.
- Never write code or docs that bypass or disable a machine's interlock.

## AI-assisted contributions

Welcome, on the same terms as any other code: you must understand what you submit, have read it, be able to explain
it, and say how you tested it. Unreviewed generated code will be closed.

## Pull requests

Small, focused PRs are easiest to review. CI (tests on Python 3.10 and 3.13, docs freshness) must pass. By
contributing you agree that your contribution is licensed under the MIT licence of this project.
