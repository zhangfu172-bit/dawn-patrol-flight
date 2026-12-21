# Dawn Patrol — Ring Runner

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/zhangfu172-bit/dawn-patrol-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/zhangfu172-bit/dawn-patrol-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Entered in [Make the best flight game](https://make.fun/bounty/best-flight-game-20261220-1200) on make.fun.

An original arcade flight game: a dawn patrol over a waking archipelago.
Thread twelve glowing rings in order — the next one burns gold — over islands,
sea glints and morning cloud, in chase view or from a lit cockpit.

## Play

Open `game/index.html` in a desktop browser (fully offline), or serve it:

    node serve.ts        # http://localhost:8080

## Controls

- **← → / A D** — roll (bank to turn)
- **↑ ↓** — pitch (climb / descend)
- **W / S** or **Shift / Ctrl** — throttle
- **Mouse drag** — steer
- **C** — cockpit / chase camera
- **P / Esc** — pause · **R** — restart · **M** — mute

The HUD shows a compass tape, airspeed and altitude tapes, throttle, a
course minimap and ring pips; the cockpit adds five lit gauges, an attitude
indicator and warning lamps. Mind the islands — and the sea.

## Entry program

    mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts

writes `game/`, `screenshots/` and `dossier.json` to `out/`. Screenshots are
real renders of the game (`?shot=cover|bank|cockpit|win` stages each frame),
embedded base64 in `screenshots-data.ts` so the repository stays text-only.

MIT licensed. Built for the make.fun flight game bounty.
