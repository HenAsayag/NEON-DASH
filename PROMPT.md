# PROMPT — building NEON DASH (a rhythm platformer for the browser)

> Copy everything from here down to your coding agent (Claude Code / Cursor / Higgsfield), together with the `assets/` folder.

---

Build a complete 2D rhythm platformer called **NEON DASH**, in the style of Geometry Dash but as an independent work: do not use the original game's name, logo, music, level names or graphics. Only the mechanics are the inspiration. Use the assets in the attached `assets/` folder.

## 0. Delivery constraints

- **One file**: an `index.html` containing HTML + CSS + JS. No build step, no npm, no external libraries, no CDN.
- Canvas 2D only (no WebGL, no DOM for game elements).
- Works both when opened directly from disk (`file://`) and from a server. Therefore **level data is embedded as JS objects** inside `index.html` (fetching JSON fails on `file://`). Keep the same JSON schema as `assets/levels/level-schema.json` so levels can be imported and exported.
- Sprites load as `Image` from `assets/`. If loading fails, use a **procedural fallback** that draws the same object on the Canvas (geometric shapes + the colors from `palette.json`). The game must be playable without a single asset file and without audio.
- Target: a stable 60fps on desktop and mobile, with no GC spikes.
- Deliver in one go: a finished, playable game, not a skeleton and not "step 1 of 5".

## 1. Physics — exact constants

Grid unit: `UNIT = 30px`. All values are in pixels per second.

```js
const PHYS = {
  UNIT: 30,
  TIMESTEP: 1/240,          // fixed-step simulation, rendering decoupled from physics
  SPEEDS: { slow: 0.807, normal: 1.0, fast: 1.243, faster: 1.502, fastest: 1.849 },
  BASE_VX: 311.6,           // = 10.386 blocks/second at normal speed
  // cube: jump height of 2 blocks at every speed, jump length ~4.5 blocks at normal speed
  CUBE:  { gravity: 2560, jumpV: 555, maxFall: 600, rotDegPerSec: 415 },
  MINI:  { scale: 0.6, gravityMul: 1.25, jumpVMul: 0.86 },
  SHIP:  { gravity: 1550, thrust: -2350, maxUp: 470, maxDown: 470, tiltMaxDeg: 28 },
  BALL:  { gravity: 2000, maxFall: 470, flipCooldown: 0.08 },
  UFO:   { gravity: 2000, impulse: -430, maxFall: 480 },
  WAVE:  { slopeRatio: 1.0, miniSlopeRatio: 1.6 },  // vy = ±vx * ratio, no acceleration
  ROBOT: { gravity: 2560, jumpV: 555, maxChargeSec: 0.30, maxJumpMul: 1.35 },
};
```

Rules:
- **Constant horizontal speed**: `vx = BASE_VX * speedMultiplier`. The player always stays at the same X on screen (~25% of the canvas width); the world moves.
- Gravity and jumping depend on time, not speed, so a speed change shortens or lengthens the jump's **distance**, not its **height**.
- Reversed gravity = multiply the gravity direction by -1. The sprite flips vertically.
- Mini: scale 0.6 for both sprite and hitbox, stronger gravity and a lower jump.

## 2. Game modes

| Mode | Input | Behavior |
|---|---|---|
| Cube | Press/tap | Jumps only when on the ground. Holding = an immediate jump on every landing. Visual rotation that snaps to 90° on landing. |
| Ship | Hold | Hold = accelerate up, release = fall. Visual tilt follows `vy`. Death on hitting the ceiling/floor hard? No: touching a block from above/below = slide, touching a spike = death. |
| Ball | Press | Each press flips gravity instantly (with a short cooldown). Continues at constant horizontal speed. |
| UFO | Press | Each press gives an upward impulse (a jump in mid-air); gravity always applies. |
| Wave | Hold | Moves diagonally, 45° up while held and 45° down when released. No inertia. Leaves a trail. Mini wave = a steeper slope. |
| Robot | Hold | Variable jump based on hold duration (up to 0.30 seconds → up to ×1.35 the regular jump height). |

Passing through a portal changes the mode instantly and resets `vy` (except gravity/size/speed portals, which keep the state).

## 3. Objects and their behavior

See the full table in `assets/README.md` and implement all of them:
`spike`, `spike-mini`, `spike-triple`, `block`, `block-half`, `slope`, `saw`,
`pad-yellow/pink/blue/red`, `orb-yellow/pink/blue/green/red/dash`, `coin`,
`portal-cube/ship/ball/ufo/wave/robot`, `portal-gravity-up/down`, `portal-mini/big`, `portal-dual`, `portal-mirror`,
`speed-slow/normal/fast/faster`, `finish`.

A critical distinction: **a pad triggers automatically on contact. An orb triggers only if the player presses while touching it** (with a buffer of 6 frames before and after, so a press slightly before the orb still counts).

## 4. Collisions

- All hitboxes are AABBs, except orbs and saws (circles).
- **The player's hitbox is 15% smaller than the sprite** (forgiving).
- **A spike's hitbox = ~40% of the sprite size**, centered at its base. This is essential for the right feel: a visual spike that grazes a corner does not kill.
- Block: landing is allowed only when arriving from above relative to the gravity direction. Touching the side = death.
- Prevent tunneling: a swept-AABB test between the previous and current position on every physics step.
- Culling: objects are sorted by `x`; each frame checks only the window `[playerX - 2, playerX + 40]` in blocks (binary search for the start index).
- Debug mode `H` draws all hitboxes.

## 5. Level format

```json
{
  "meta": { "id":"level-01", "name":"First Light", "difficulty":"easy", "bpm":128,
            "music":"assets/audio/level-01.mp3", "musicOffsetMs":0,
            "startMode":"cube", "startSpeed":1, "lengthBlocks":240 },
  "objects": [ { "t":"spike", "x":14, "y":0 }, { "t":"block", "x":33, "y":0, "rot":0 } ]
}
```

`x` = blocks from the start of the level, `y` = blocks above the floor line (`y:0` = sitting on the floor).
`assets/levels/level-01.json` is a valid demo level. Use it as the first level and build two more in the same format.

## 6. Music sync

- Load the track with the Web Audio API. Play it and tie game time to `audioContext.currentTime` (not `Date.now()`).
- Beat grid: blocks per beat = `(BASE_VX * speed) / UNIT * (60 / bpm)`. When creating levels, snap obstacles to this grid.
- An `AnalyserNode` for the background pulse: the background, grid lines and object glow pulse with the bass. Subtle, not seizure-inducing.
- If there is no music file, the game runs on an internal clock without errors.

## 7. Game loop and player experience

This is the part that decides whether the game feels right:

- **Instant death** on impact: particle explosion (`assets/sprites/fx/`), short screen shake (~120ms), a sound, and the attempt counter goes up.
- **Retry in under 150ms**: R or a press. Reset the state; do not reload anything.
- An `Attempt N` counter pops up near the player at the start of each attempt.
- **Progress bar** at the top with the current percentage + a marker for the personal best.
- **Practice mode**: the P key. The player places checkpoints with Z and deletes them with X; death returns to the last checkpoint. Practice progress is saved separately and does not count as completing the level.
- 3 hidden coins per level, saved permanently.
- An end screen with percentage, attempts and coins collected.

## 8. Screens and interface

1. **Main menu**: logo (`assets/ui/logo.svg`), a live pulsing background, and Play / Levels / Settings buttons.
2. **Level select**: 3 levels with difficulty, best percentage and coins collected.
3. **Game**: a minimal HUD with progress bar, attempt counter and percentage.
4. **Pause** (ESC): resume, new attempt, practice mode, volume, exit.
5. **Settings**: music/effects, particle intensity, show hitboxes, key mapping, high contrast.

Controls: Space / Up arrow / W / left click / touch = jump-hold (all equivalent). ESC pause, R retry, P practice, Z/X checkpoints, H debug.
Mobile: the whole screen is the touch area, multi-touch support, no zoom/scroll, locked to landscape.

## 9. Visual design

Palette from `assets/palette.json`: `#140B2E` background, `#241148` solids, `#2DE2E6` cyan, `#FF3864` danger, `#F9C80E` gold, `#9D4EDD` purple.

- Background: two parallax layers (`bg-sunset.svg` slow, `bg-grid.svg` faster) + a hue that changes by level section.
- Glow: `shadowBlur` only on prominent objects (orbs, portals, the player), not on everything; that kills performance.
- A particle trail behind the player, colored by mode.
- Portal transition: a short flash + a background hue change.
- No harsh flashing; respect `prefers-reduced-motion` (reduces shake and flashes, not the game).

## 10. Code architecture

One file, but divided into clear, commented modules:

```
CONFIG / PHYS          constants
Assets                 sprite loading + procedural fallback
Input                  keyboard, mouse, touch, press buffer
Physics                pure step(state, dt): no drawing, no DOM
Collision              swept AABB + circles
Player                 state machine for the game modes
Level                  parsing, sorting, culling, spatial index
Renderer               layers: background → world → player → particles → HUD
Audio                  Web Audio, analyser, SFX
Save                   localStorage with try/catch and an in-memory fallback
Scenes                 menu / select / play / pause / end
Game                   loop: fixed-step accumulator + decoupled render
```

Physics must be deterministic: the same input on the same frames = always the same result.

## 11. Saving

`localStorage` under the key `neon-dash-save-v1`: best percentage per level, completions, coins, settings, total attempts.
Wrap it in try/catch: in environments that block storage, work from memory without breaking the game.

## 12. Three levels

| Level | Difficulty | BPM | Teaches |
|---|---|---|---|
| 1 — First Light | Easy | 128 | Jumps, spikes, blocks, yellow pad and orb, a short ship section |
| 2 — Static Bloom | Medium | 140 | Ball, UFO, gravity portals, saws, speed changes |
| 3 — Overdrive | Hard | 160 | Wave, mini, a short dual, orb chains, tight transitions |

Each level: 45–75 seconds, synced to the beat, gradually harder, 3 coins, and always beatable. Check that every jump is possible under the physics constants (maximum jump distance ≈ 4.5 blocks at normal speed, height 2 blocks).

## 13. Acceptance criteria — go through the list before you finish

- [ ] `index.html` opens directly in a browser and plays, even without `assets/` and without audio.
- [ ] Stable 60fps; no memory leak after 100 deaths.
- [ ] All 6 game modes are implemented and switch through portals.
- [ ] Pads trigger on contact, orbs only on press, with a buffer.
- [ ] Forgiving spike hitbox: a jump from the right distance never dies by mistake.
- [ ] Instant retry, attempt counter, progress bar, and best percentage saved.
- [ ] Practice mode with checkpoints works.
- [ ] 3 full levels, each beatable from start to finish.
- [ ] Works with touch on mobile, in landscape, without scrolling.
- [ ] No asset, name or music from Geometry Dash.

## 14. Optional (only after everything above works)

A built-in level editor: snap grid, object palette, drag, delete, instant test, JSON export/import in the same schema, saving to localStorage.
