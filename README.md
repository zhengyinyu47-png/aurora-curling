# AURORA CURLING — House of Light

A complete curling match in **one offline HTML file**. No build step, no assets,
no network: open `index.html` in any desktop browser and play.

![Aiming a takeout](screenshots/aim.png)

## The game

You (red) vs an AI rival (yellow) under the aurora. **3 ends, 4 stones each.**
Closest stone to the button scores; every stone of yours closer than the
rival's best adds a point — real curling scoring, hammer included.

Real mechanics, not a reskin:

- **Curl** — rotation bends the stone's path, and the bend grows as the stone
  slows down (A/D chooses direction). Handles visibly spin.
- **Sweeping** — hold SPACE while your stone slides: it runs farther and
  straighter, with two sweepers scrubbing ahead of it.
- **Takeouts, guards, draws** — elastic stone collisions make all three real
  shots; the AI reads the house and picks between them.
- **Hog-line rule** — a stone thrown too light that touches nothing is removed.
- **Aim preview** — dotted trajectory with a ghost stone at the predicted stop.

## Controls

| Input | Action |
|---|---|
| Mouse move | Aim |
| A / D | Curl direction (bends up / down) |
| Hold mouse or SPACE, release | Charge power, throw |
| Hold SPACE while sliding | Sweep |
| M | Mute · R restart |

Synthesised audio (slide noise, stone clack, crowd) — no audio files.

## Screenshots

| | |
|---|---|
| ![Menu](screenshots/menu.png) | ![Sweeping](screenshots/action.png) |
| ![Scoring](screenshots/score.png) | ![Aiming](screenshots/aim.png) |

## Tech

Single-file vanilla JS + Canvas 2D (~32 KB). Fixed-timestep physics:
friction, speed-dependent curl, equal-mass elastic collisions.
`index.html?autotest=1` runs headless physics assertions
(draw weight, curl bend, hog rule, takeout, scoring).
`index.html?shot=menu|aim|action|score` renders deterministic scenes
used for the screenshots above.

Built with AI assistance for the make.fun "Make the best curling game" bounty.
MIT licensed.
