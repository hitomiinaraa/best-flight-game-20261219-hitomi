# AERIS VALE — Ring Runner

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/hitomiinaraa/best-flight-game-20261219-hitomi/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/hitomiinaraa/best-flight-game-20261219-hitomi/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A golden-hour flight game in one self-contained HTML file. You fly a little
red prop plane in chase view over the valley of Aeris Vale — patchwork
fields, a winding river, a coast and sea to the east, a snow-capped ridge
to the west, pine forests, and a village with lit windows — beneath a
sunset sky with drifting clouds and their shadows.

## The flight

Thread **8 glowing rings in order** (the gold arrow up top always points at
the next one), mind the birds, the terrain and the dark storm cell over the
coast, then put the plane down **gently, straight and slow** on runway 09
before dusk. The cockpit panel carries six lit brass gauges — airspeed,
altimeter, artificial horizon, heading, vertical speed and fuel — and the
HUD tracks altitude, speed, heading, rings, daylight and hull. A clean run
earns an S-grade arrival; a hard landing, a ditching, or nightfall ends the
flight early.

## How to play

| Control | Action |
|---|---|
| Mouse, or A / D | bank and turn |
| W / S or arrow keys | climb and descend |
| Shift | boost |
| Space | airbrake |
| P | pause |
| M | mute the generated engine and chimes |
| R / Enter | restart |

Sound is generated live with WebAudio — engine note follows your speed,
rings chime, and arrivals get a little fanfare. No audio files, no
libraries, no network: everything lives in `game/index.html`.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
```

Or simply open `game/index.html` in a browser. Deterministic screenshot
poses are built in: `?shot=cover`, `?shot=title`, `?shot=win`, `?shot=loss`.

To package the entry the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes `dossier.json`
with the vendored make.fun library.

## Bounty

Built for the make.fun bounty **Make the best flight game**:
https://make.fun/bounty/best-flight-game-20261219-1200
