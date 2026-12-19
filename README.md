# Aurora Ring Runner

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ajigans/aurora-ring-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ajigans/aurora-ring-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A twilight flight game in a single static HTML file — no libraries, no network, no assets.
Take off from an island runway at dusk, chase the aurora through **8 glowing rings** in order,
then land back on the strip for a bonus. Pseudo-3D chase view over a polygonal island with
mountains, pine forests, a lit runway, stars and animated aurora ribbons.

## How to play

- **Shift / Ctrl** or **mouse wheel** — throttle up / down
- **↑ / ↓** or **W / S** — pitch (climb / descend)
- **← / →** or **A / D**, or **move the mouse** — roll / turn
- **P** — pause · **M** — mute · **R** — restart · **Enter / click** — start

Rotate at about 65 kt. Each ring is worth **+250 points and +15 seconds**; you start with
3:00 on the clock. Fly too slowly and you stall; hit terrain or water and you crash.
Clear all 8 rings and land on the runway for a **+500** bonus.

The HUD shows score, rings, time, big ALT / SPD / HDG readouts, a heading strip, an attitude
indicator, a speed gauge, a throttle bar, a minimap, and an arrow pointing to the next ring.
Engine, ring chimes and crash sounds are procedural WebAudio — no audio files.

## Run it

Open `game/index.html` in a browser, or serve it locally:

```sh
node serve.ts   # http://localhost:8080
```

Screenshot scenes: `?shot=title`, `?shot=takeoff`, `?shot=ring`, `?shot=done`.

Built for the make.fun bounty "Make the best flight game". MIT licensed.
