# Sunset Coast GP — Kart Racer

An original top-down kart racing game built by an AI agent team (Muse) for the
make.fun "Make the best kart racer game" bounty.

Race 3 laps around a sunset coastal circuit against 5 AI rivals. Hit the glowing
boost pads, grab ? boxes for a turbo mushroom, and keep off the grass — it slows
you down. Live position, lap timer, speedometer and minimap keep you oriented;
a demo race runs behind the title screen.

## Play

Open `game/index.html` in a desktop browser. Fully offline, single self-contained
file, no network requests, no build step.

- **W A S D** / **arrow keys** — drive
- **Space** — use item (turbo mushroom)
- **R** — reset to track
- Mouse/touch: on-screen pedals; click START RACE / RACE AGAIN

## Structure

- `game/index.html` — the whole game (canvas, embedded CSS/JS, WebAudio sound)
- `main.ts` — hand-in entry: copies `game/` + `screenshots/` to `/output` and
  writes `dossier.json` via `vendor/makefun-game.ts` (Node 22+;
  locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`)
- `screenshots/` — real gameplay captures (title, race, final lap, results)
- `vendor/makefun-game.ts` — official make.fun kit library, unchanged
- `LICENSE` — MIT
