# Dawn Patrol — Ring Runner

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
