# Kirby Game

**[Play it here](https://huanghannah123.github.io/STEMportfolio/kirby-game/)**

I made this game during Girls Who Code. It is also part of my [portfolio](https://huanghannah123.github.io/STEMportfolio/).

This is a puzzle game I made with JavaScript. You drop characters into a jar, and when 2 of the same one touch, they merge into a bigger one. The goal is to make Poppy, the biggest one, before the jar fills up.

The game is black and white, and only the characters have color. I designed all 10 of them. They are drawn with code, so there are no image files in the game.

<p align="center">
  <img src="docs/screenshot.png" alt="Kirby Game after making Poppy" width="320" />
</p>

## How to play

| What you want to do | Mouse or touch | Keyboard |
| --- | --- | --- |
| Aim | Move the mouse or drag your finger | Left and right arrows, or A and D |
| Drop | Click, or let go | Space, Enter, or down arrow |
| Start over | Restart button | R |
| Sound on or off | Sound button | M |

You lose if a character stays above the dashed line for 2.5 seconds. If you merge a few times fast in a row, you get bonus points.

## How to run it

Download the code and double click `index.html`. You don't have to install anything.

## The characters

<p align="center">
  <img src="docs/characters.png" alt="The 10 characters" width="700" />
</p>

You can only drop the first 5. You have to merge to get the rest.

| Name | What it is | Points for making it |
| --- | --- | --- |
| Pip | Pink seedling with a sprout | You can only drop this one |
| Bun | Orange bunny with round ears | 3 |
| Chirp | Yellow chick with a beak | 6 |
| Hop | Sleepy green frog | 10 |
| Skye | Blue raindrop with its tongue out | 15 |
| Mystic | Purple wizard with a star on the hat | 21 |
| Coco | Brown bear with a chef hat | 28 |
| Melody | Orange DJ with headphones | 36 |
| Nimbus | Sleepy cloud | 45 |
| Poppy | Pink hero with a cape and a heart on top | 55 |

If you get 2 Poppys to touch, they disappear and you get 220 points.

## What each file does

| File | What it does |
| --- | --- |
| `index.html` | The page the game is on |
| `style.css` | How the page looks |
| `src/main.js` | Starts the game and makes the buttons work |
| `src/Game.js` | The main file with the rules |
| `src/characters.js` | The list of characters with their sizes and colors |
| `src/CharacterType.js` | Draws the characters |
| `src/Ball.js` | One ball in the jar |
| `src/PhysicsWorld.js` | Gravity, bouncing, and balls pushing each other |
| `src/PieceQueue.js` | Picks the next ball |
| `src/ScoreManager.js` | The score and best score |
| `src/Particles.js` | The sparks and the points that pop up |
| `src/SoundFX.js` | The sounds |
| `src/InputController.js` | Mouse, touch, and keyboard |
| `src/Renderer.js` | Draws the game on the screen |

## How it works

**The game loop.** The game updates and draws itself again every frame, so it looks like it is moving.

**The physics.** I didn't use a game engine or a physics library. Gravity makes each ball fall faster and faster. To check if 2 balls are touching, the code finds the distance between their centers. If that is less than their 2 radiuses added together, they are touching, so they get pushed apart. The lighter one moves more.

**Merging.** When 2 balls touch, the game checks if they are the same character. If they are, it takes both out and puts the next bigger one in the middle.

**Classes.** Each part of the game has its own class. Every ball in the jar is a `Ball` object with its own position and speed. The sparks, the ring, and the score pop-ups all extend one `Particle` class, so they share the same code for moving and disappearing.

**Best score.** It is saved in your browser with `localStorage`, so it is still there when you come back.

## Things I could add

- A list of the top 5 scores
- A pause button
