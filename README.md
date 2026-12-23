# gearworks-7742

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/muhammadaldy198/gearworks-7742/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/muhammadaldy198/gearworks-7742/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

ROBOT FACTORY GP: eight karts, three laps through the assembly line. Assemble or scrap: drift and boost charge the gear rows, the conveyor shortcut runs faster as gears mesh. Item boxes depend on position: leader defends with oil slicks and plate shields, back gets wrenches, triple battery and the leader-striking EMP blast. Slipstream, boost pads, hits spin exactly once. Keyboard and mouse, offline, no network, art and sound in code.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# then serve game/ with any static server and open index.html
```

Controls: ↑ drive, ← → steer, SPACE drift (release for boost), E item, ↓ brake, P pause, R restart, M mute. Mouse: hold the left or right side to steer, click the item box to fire.

## Structure

- `game/src/config.js` — tuning, racers, item catalogue
- `game/src/track.js` — Saltline Circuit segments, landmarks, item rows, shortcut
- `game/src/race.js` — grid, countdown, drift physics, rival AI, laps, finish
- `game/src/items.js` — position-weighted items, projectiles, spin-once hits
- `game/src/render.js` — pseudo-3D chase camera, karts, HUD, minimap, standings
- `game/src/input.js` — keyboard and mouse
- `game/src/audio.js` — WebAudio engine and effects, no audio files
- `game/src/shots.js` — screenshot scenes posed from the real race state
- `game/src/main.js` — fixed-step loop, pause, restart

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
