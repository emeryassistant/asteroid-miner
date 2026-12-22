# Asteroid Miner

A browser space-mining game. Your ship cuts asteroids by itself while you click weak spots to build combos, fire Overdrive blasts, shoot down raiders and pick relics. Grow from a beat-up Prospector to the six-gun Colossus, crack the Titan, then jump to a new sector with new rules and a different Titan.

It fits any window: desktop, a narrow side panel, or a phone either way up.

**Play:** https://emeryassistant.github.io/asteroid-miner/ (or open `index.html` in any modern browser)

## All versions
| Version | Play | File |
|---|---|---|
| 3. Current, with all six styles | https://emeryassistant.github.io/asteroid-miner/ | `index.html` |
| 2. Painted 2D, last one before 3D | https://emeryassistant.github.io/asteroid-miner/v2/ | `v2/index.html` |
| 1. Before the big December 2026 update | https://emeryassistant.github.io/asteroid-miner/v1/ | `v1/index.html` |

Each version keeps its own save, so trying an old one never touches your current progress.

## Controls
- Click weak spots, raiders, Titan armour and falling debris
- 1-4 or the bar at the bottom: swap tools and scanners
- Click an upgrade you cannot afford yet to save up for it. Starred levels unlock an ability
- Pick the next rock from the set on the left. The others are left behind
- Space: Overdrive. B: buy the best upgrade. P: pause. M: mute
- Pause > Hangar: paint jobs and medals
- Pause > Style: 3D, 3D comic, 2D comic, Arcade, Painted or Original. Switches live and keeps your save
- Pause > Detail: full or light. It also lowers itself if the game runs slowly

One self-contained HTML file: no build step, no dependencies. Progress saves in your browser.
The version from before the big December 2026 update is on the branch `saved-2026-12-22-copy`.

Fonts: Barlow, Big Shoulders Stencil, Bangers, Comic Neue, Press Start 2P and VT323, SIL Open Font License 1.1.

All four 3D ships, the rocks and the lighting are drawn live with WebGL2. If a computer can't run it, the game falls back to the painted 2D look (Pause > Style). The last version before 3D is on the `saved-before-3d` branch.
