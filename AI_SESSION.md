# AI programming session record — AURORA CURLING

Built with AI assistance (Muse) for the make.fun "Make the best curling game" bounty, 2026-12-30.

## Process
1. Brief: offline desktop-browser curling game, real mechanics, judge-readable screenshots, no assets/network.
2. Design: single-file vanilla JS + Canvas 2D; aurora night rink for differentiation; red (player) vs AI yellow, 3 ends × 4 stones.
3. Mechanics implemented: speed-dependent curl, sweeping (hold SPACE), elastic stone collisions (takeouts/guards/draws), hog-line rule, hammer, real curling scoring, AI shot selection reading the house.
4. Verification: headless Chrome `?autotest=1` assertions — draw weight stops x=24.94 (button 25), curl bend 1.07m, light stone removed by hog rule, takeout knocks target out, scoring awards 2 correctly. JS syntax checked.
5. Screenshots: deterministic scenes via `?shot=menu|aim|action|score` at 1600×900, each visually inspected; fixed text overflow, power bar, label overlap, aurora intensity, sweeper size.

## Files
- `index.html` (~32KB, zero dependencies, double-click to play)
- `README.md`, `LICENSE` (MIT), `screenshots/` (menu/aim/action/score)
