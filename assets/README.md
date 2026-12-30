# NEON DASH — asset library

Every file here is an original SVG created for this kit. The grid unit is **30px** (one block = 30×30).
For a quick look at everything, open `preview.html` in a browser.

## Structure

```
assets/
├── sprites/player/        characters: cube, cube-mini, ship, ball, ufo, wave, robot
├── sprites/obstacles/     spike, spike-mini, spike-triple, block, block-half, slope, saw, ground-tile
├── sprites/interactive/   pads, orbs, coin
├── sprites/portals/       mode, gravity, size and speed portals
├── sprites/fx/            particles, explosion, trail
├── backgrounds/           bg-grid (tileable 300×300), bg-sunset (parallax)
├── ui/                    icons, logo, progress bar
├── audio/README.md        required sound files + free sources
├── levels/                level-01.json (demo level) + level-schema.json
├── palette.json           color palette
└── preview.html           preview of every asset
```

## Level object table

`t` is the identifier used in the level JSON file. `x` and `y` are measured in grid units; `y=0` = sitting on the floor.

| `t` | File | Size (blocks) | Behavior | Hitbox |
|---|---|---|---|---|
| `spike` | obstacles/spike.svg | 1×1 | Deadly | Reduced triangle, ~0.4×0.5, bottom center |
| `spike-mini` | obstacles/spike-mini.svg | 1×0.5 | Deadly | ~0.4×0.25 |
| `spike-triple` | obstacles/spike-triple.svg | 3×1 | Deadly | Three separate hitboxes |
| `block` | obstacles/block.svg | 1×1 | Solid: land from above, die from the side | Full 1×1 |
| `block-half` | obstacles/block-half.svg | 1×0.5 | Solid | 1×0.5 |
| `slope` | obstacles/slope.svg | 1×1 | Sloped: slides upward | Triangle |
| `saw` | obstacles/saw.svg | 1.5×1.5 | Deadly, rotating | Circle, r≈0.55 block |
| `ground` | obstacles/ground-tile.svg | 1×1 | Floor (laid automatically) | — |
| `pad-yellow` | interactive/pad-yellow.svg | 1×0.4 | Automatic jump, ~3.2 blocks high | 1×0.4 |
| `pad-pink` | interactive/pad-pink.svg | 1×0.4 | Small jump, ~1.6 blocks | |
| `pad-blue` | interactive/pad-blue.svg | 1×0.4 | Instant gravity flip | |
| `pad-red` | interactive/pad-red.svg | 1×0.4 | High jump, ~4.5 blocks | |
| `orb-yellow` | interactive/orb-yellow.svg | 1×1 | On press: regular jump (~2 blocks) | Circle, r=0.75 (generous) |
| `orb-pink` | interactive/orb-pink.svg | 1×1 | On press: small jump | |
| `orb-blue` | interactive/orb-blue.svg | 1×1 | On press: gravity flip without changing position | |
| `orb-green` | interactive/orb-green.svg | 1×1 | On press: jump + gravity flip | |
| `orb-red` | interactive/orb-red.svg | 1×1 | On press: high jump | |
| `orb-dash` | interactive/orb-dash.svg | 1×1 | On hold: dash in a straight line until release or impact | |
| `coin` | interactive/coin.svg | 1×1 | Collectible (3 per level), saved in localStorage | Circle, r=0.5 |
| `portal-cube` … `portal-robot` | portals/ | 1×2 | Changes the game mode | 1×2, non-lethal contact |
| `portal-gravity-up` / `-down` | portals/ | 1×2 | Reversed / normal gravity | |
| `portal-mini` / `portal-big` | portals/ | 1×2 | Shrink (0.6) / return to normal size | |
| `portal-dual` | portals/ | 1×2 | Splits into two mirrored players | |
| `portal-mirror` | portals/ | 1×2 | Flips the view horizontally | |
| `speed-slow/normal/fast/faster` | portals/ | 1×1 | Speed change (0.807 / 1 / 1.243 / 1.502) | |
| `finish` | — | — | End of the level | Virtual line |

## Recoloring

Every file uses explicit hex colors from `palette.json`. To change the color scheme, search and replace the hex values,
or load the SVG as text, inject it into the DOM and control `fill` with CSS.

## Licensing

The assets were created specifically for this project and contain no graphics, logos or names from Geometry Dash.
`NEON DASH` is an independent, suggested name.
