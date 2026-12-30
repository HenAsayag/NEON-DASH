# NEON DASH

A rhythm platformer for the browser: one HTML file, Canvas 2D, no dependencies.

**Play it:** https://henasayag.github.io/NEON-DASH/

## Features

- Six player modes (cube, ship, ball, UFO, wave and robot), switched by portals
- Pads, orbs, gravity flips, size and speed changes, and collectible coins
- Obstacles placed on the beat of each level's track
- Practice mode with checkpoints
- A built-in level editor with JSON import and export
- A leaderboard that works locally, or online through Cloud Firestore

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Rebuilding

```bash
node tools/genlevels.js                 # generate the levels
node tools/build.js index.html          # combine src/*.part into index.html
node tools/verify.js index.html 400     # check that every level can be beaten
```

## Documentation

| File | Contents |
|---|---|
| [BUILD.md](BUILD.md) | Toolchain and build notes |
| [FIREBASE.md](FIREBASE.md) | Leaderboard setup |
| [PROMPT.md](PROMPT.md) | The original build specification |
| [assets/README.md](assets/README.md) | Asset library and level object reference |

An independent project. It contains no graphics, logos, names or music from Geometry Dash.
