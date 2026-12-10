# Puffball Drop

**[Play it in your browser](https://huanghannah123.github.io/STEMportfolio/puffball-drop/)**

I made this game during Girls Who Code. It is also part of my [portfolio](https://huanghannah123.github.io/STEMportfolio/).

A cartoon drop-and-merge physics puzzle I built from scratch in vanilla JavaScript and HTML canvas.
No game engine, no physics library and no image files: the physics engine, the ten characters and all
the gameplay logic are hand-written, organized with object-oriented design.

Drop puffballs into the jar. When two of the same puffball touch, they merge into the next, bigger one.
Work your way up to **Poppy, the caped hero**, without letting the jar overflow past the dashed line.

<p align="center">
  <img src="docs/screenshot.png" alt="Puffball Drop gameplay" width="360" />
  <img src="docs/characters.png" alt="The ten puffball characters" width="100%" />
</p>

### Highlights

- **Custom 2D physics engine** (`PhysicsWorld`): fixed-timestep integration, sub-stepping, circle collision
  with impulse-based restitution and friction, stable stacking.
- **Object-oriented architecture**: 12 focused classes using composition, inheritance and polymorphism,
  the flyweight pattern, encapsulation with private fields, and an observer-style contact hook.
- **Procedural character art**: every character is drawn with canvas paths, gradients and shapes.
- **Game feel**: squash on impact, rolling, blinking, particle bursts, chain bonuses, synthesized
  Web Audio sound effects, high-DPI rendering, mouse, touch and keyboard controls.

## How to run

**Option A, just open it:** double-click `index.html`. It uses classic `<script>` tags (not ES modules),
so it works straight from the file system.

**Option B, VS Code Live Server:** install the *Live Server* extension, right-click `index.html`,
choose **Open with Live Server**. The page reloads every time you save a file.

## Controls

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Aim | move the pointer (or drag) | Left / Right arrows, A / D |
| Drop | click / release | Space, Enter, Down arrow |
| Restart | Restart button, or click after game over | R |
| Sound on/off | Sound button | M |

## The characters

Ten original pastel puffballs, from smallest to biggest. Each has its own color, face and accessory.
Only the first five can be dropped; the rest have to be earned by merging.
**The goal of every run is to make Poppy, the caped hero puffball** (shown as GOAL in the header).

| Tier | Name | Look | Points for making it |
| --- | --- | --- | --- |
| 0 | Pip | pale pink seedling with a sprout | 1 |
| 1 | Bun | peach bunny with round ears | 3 |
| 2 | Chirp | lemon chick with a beak and head tuft | 6 |
| 3 | Hop | mint frog, sleepy eyes | 10 |
| 4 | Skye | sky-blue raindrop sprite, tongue out | 15 |
| 5 | Mystic | lavender wizard with a starry hat | 21 |
| 6 | Coco | caramel baker in a chef's hat | 28 |
| 7 | Melody | orange DJ in headphones | 36 |
| 8 | Nimbus | fluffy sleepy cloud | 45 |
| 9 | **Poppy** | **the hero:** pink, star eyes, teal cape and scarf, heart antenna | 55 |

Making Poppy sets off a fanfare and a "You made Poppy!" celebration. Merging two Poppys sends them off
for a jackpot and frees up space. Merges in quick succession build a chain bonus.

## Architecture

```
index.html            page shell, loads the scripts in dependency order
style.css             page styling
src/
  characters.js       CHARACTER_DATA: the roster as plain data
  CharacterType.js    CharacterType class + accessory painters; builds CHARACTERS
  Ball.js             Ball: one puffball's physics and animation state
  PhysicsWorld.js     PhysicsWorld: custom circle physics engine
  Particles.js        Particle base class, SparkParticle / RingParticle / ScorePopup / HeroBanner, ParticleSystem
  ScoreManager.js     score, best score (localStorage), chain bonus
  PieceQueue.js       current and next piece
  SoundFX.js          synthesized Web Audio sound effects
  InputController.js  mouse / touch / keyboard -> game intents
  Renderer.js         draws the game state, handles high-DPI scaling
  Game.js             Game: state machine and game rules; wires everything together
  main.js             entry point
```

### Object-oriented design

- **Single responsibility.** Each class does one job. `PhysicsWorld` knows nothing about merging or
  scoring, `Renderer` reads game state but never changes it, and `InputController` is the only class that
  touches DOM events.
- **Composition.** `Game` is built out of a `PhysicsWorld`, `PieceQueue`, `ScoreManager`,
  `ParticleSystem`, `SoundFX`, `Renderer` and `InputController`, and coordinates them.
- **Flyweight.** The ten `CharacterType` objects hold everything about how a tier looks and scores.
  Every `Ball` points to one of them, so per-ball memory is only position, velocity and animation state.
- **Inheritance and polymorphism.** `SparkParticle`, `RingParticle`, `ScorePopup` and `HeroBanner` extend `Particle`
  and override `update()` / `draw()`. `ParticleSystem` treats them all as plain `Particle`s.
- **Encapsulation.** `Ball` uses a private static field (`#nextId`) for ids; `ScoreManager` hides how the
  best score is stored.
- **Observer-style hook.** The engine calls a contact listener when two bodies touch. `Game` registers one
  that implements the merge rule, so game rules stay out of the physics code.
- **Dependency injection.** `PieceQueue` accepts a random-number function, which makes it easy to test with
  a fixed sequence.

### The physics engine

`PhysicsWorld.step(dt)` runs at a fixed 60 Hz (the `Game` uses an accumulator), split into 8 sub-steps
for stable stacking. Each sub-step:

1. **Integrate:** apply gravity and light damping, then move each ball (semi-implicit Euler).
2. **Solve contacts** (4 iterations) for every pair of overlapping circles:
   - push the pair apart along the contact normal, weighted by inverse mass (mass = radius squared),
   - apply a restitution impulse if they are moving toward each other (no bounce for slow resting
     contacts, which stops jitter),
   - apply a friction impulse along the tangent, clamped by the normal impulse.
3. **Solve walls and floor** the same way.

Balls also rotate as they roll (`angle += vx / radius * dt`) and squash briefly on hard impacts.

### Game rules (in `Game.js`)

- You hold the current piece at the top; it follows the pointer and is clamped inside the jar.
- Dropping has a 0.5 s cooldown. The next piece is shown in the preview card.
- Same-tier contact queues a merge; merges are resolved after each physics step, spawning the next tier at
  the midpoint with a little hop and particle burst.
- Game over: a ball that has settled above the dashed line for 2.5 s (fresh drops get a grace period).

## Ideas for extending it

- Add a `Leaderboard` class that stores the top 5 scores.
- Add a spatial hash to `PhysicsWorld` so contact checks scale past a few hundred balls.
- Add unit tests for `PieceQueue` and `ScoreManager` with an injected RNG.
