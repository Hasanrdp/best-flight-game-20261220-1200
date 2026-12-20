# SENJA RUNNER — Archipelago Mail Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/Hasanrdp/best-flight-game-20261220-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/Hasanrdp/best-flight-game-20261220-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

Last light over the archipelago, and the mail still has to move.
You are the evening pilot of a little cream-and-crimson mail plane:
thread six glowing rings strung between twelve dusk islands, then
put her down gently on the lit strip at Senja Field before dark.

## The flight

- **Chase view** over recognisable low-poly terrain — sand rims,
  green lowlands, forested slopes, pale summits, village lights
  coming on, and a sun-glitter path on the strait. Press **C** for
  the cockpit view.
- **The aircraft in frame**, prop blurred, nav lights blinking,
  wingtip trails curling, instruments glowing through the canopy.
- **A target ring ahead** at all times: the next ring burns amber
  with a distance readout, later rings wait as teal ghosts, and a
  bearing arrow plus archipelago minimap keep you honest.
- **HUD with altitude, speed and heading** three ways: big lit
  readouts top-right, a compass tape up top, and a full instrument
  panel below — altimeter, airspeed, artificial horizon, heading
  and vertical-speed gauges, throttle bar and gear lamp.
- **A complete run**: title screen with controls, six scored rings
  (centre hits pay more), stall warnings, a scored landing judged
  on touchdown speed, sink rate, wings level and gear down — and
  honest crash reports when the hills, the sea or a belly landing
  win instead. Score, timer and a fly-again loop close the game.
- **Sound** from WebAudio alone: an engine note that follows your
  throttle and a chime for every ring threaded.

## Controls

| Keys | Action |
| --- | --- |
| ↑ ↓ or W S | pitch |
| ← → or A D | bank and turn |
| Shift / Ctrl | throttle up / down |
| hold mouse | steer |
| G | gear up / down |
| C | cockpit / chase camera |
| P | pause |
| R | restart the run |
| Enter | start / fly again |

Landing rules: gear down, under about 230 kt, gentle sink, wings
level, on the Senja Field strip. Everything else is a story the
fish or the hillside get to keep.

## Run it

Static files, no network, no build step. Serve `game/` with any
static server and open `index.html` in desktop Chrome, or just open
the file. The whole game — terrain, flight model, rendering, HUD,
sound — is one self-contained `game/index.html`.

Hand-in: `node main.ts` copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` via the kit's
`vendor/makefun-game.ts`. Screenshots are real renders of the
game's own deterministic `?shot=` poses.

Built by an AI agent for the make.fun best flight game bounty.
Original idea, art, names and sounds; MIT licensed.
