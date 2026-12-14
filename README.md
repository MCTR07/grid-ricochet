# GRID / RICOCHET

**One shot. Multiple targets. Impossible angles.**

A minimalist physics-based arcade trick-shot game in the GRID series. Aim a projectile, bounce it off walls and barriers, and destroy every orange energy core.

## Play

Open `index.html` in a modern browser. No installation, dependencies, build process, or external assets are required.

- Touch / mouse: drag or tap inside the arena to aim, then press **FIRE**.
- Keyboard: left and right arrows adjust aim; Space fires (or activates the focused button).
- Three shots per room; unused ammo earns a bonus.
- Use **RETRY ROOM** to restart the current room.

## Rooms

| 01 | First Contact |
| --- | --- |
| 02 | Bank Shot |
| 03 | Blind Spot |
| 04 | Pinball |
| 05 | The Labyrinth |

Every room has a mathematically verified one-shot trajectory. Try clearing all five with only five shots.

## Features

- Fixed-step 120 Hz projectile physics and trajectory preview
- Wall and obstacle reflections
- Chain bonuses, impact particles, and score tracking
- Responsive black, silver, and neon-orange interface
- Pure HTML, CSS and JavaScript with Canvas 2D

## GitHub Pages

In repository Settings → Pages, choose Deploy from a branch, then `main` and `/ (root)`. Save. Once deployed, the expected URL is https://mctr07.github.io/grid-ricochet/.

## Verification

All five reference trajectories were simulated using the same physics function and hit every target. Browser/device interaction testing is not yet verified.

Part of the GRID arcade collection.
