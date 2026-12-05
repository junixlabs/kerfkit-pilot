# kerfkit-pilot

**Connect your GRBL diode laser to your computer, find out what is wrong with its setup, and let an AI assistant
help, without ever letting it fire the laser on its own.**

Status: early. The read-only core works against a simulator; the first session on a real Creality Falcon A1 10W is
still to come. Profile values are only filled in from sources or from a real machine, never guessed.

## Safety model, first

- **Read-only by default, enforced in code.** Only `$$`, `$I`, `$#`, `$G`, `$N` and the real-time bytes `?`, `!`
  (feed hold) and reset can reach the controller. Everything else is refused before a byte is written.
- **Stopping is always allowed. Starting never happens by itself.**
- **Every line sent and received is logged** to `~/.kerfkit-pilot/logs/`.
- kerfkit-pilot is **not a safety function**. Your machine's enclosure, interlocks, key switch and emergency stop
  are. Never bypass them. Never leave a running laser unattended.

## Try it without a machine

```bash
pip install git+https://github.com/junixlabs/kerfkit-pilot
kerfkit-pilot read --port sim                          # built-in GRBL simulator
kerfkit-pilot explain --port sim --profile falcon-a1   # every $ setting in plain language
```

## With your machine (read-only)

```bash
kerfkit-pilot ports                                    # which port is the laser?
kerfkit-pilot read --port /dev/ttyUSB0                 # COM3 on Windows
kerfkit-pilot explain --port /dev/ttyUSB0 --profile falcon-a1
```

Close Falcon Design Space, LightBurn or any other laser program first: only one program can hold the port.

## Licence

MIT. Provided "as is", without warranty of any kind: see [LICENSE](LICENSE).
