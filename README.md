# Monsoon Brawl 3D

A 3D street fighting game set in the Indian monsoon. It runs in any modern browser, with no installs and no build step.

- 4 fighters plus a secret boss: **Veda** (Mumbai), **Kaal** (Varanasi), **Zara** (Bengaluru), **Dara** (Punjab), and **Iron Raja**, who unlocks when you clear Arcade
- 4 stages: Mumbai Rooftop in the rain, Goa Beach, Old Train Station, Desert Fort
- Modes: Arcade (3 rivals, then the boss), Versus CPU, 2 Players, Training with combo trials
- Combos, juggles, throws, specials and supers, with music and sound made in code
- Keyboard, gamepad and touch controls. You can install it as an app from the browser menu.

## Put it on GitHub Pages

1. Create a new **public** repository, for example `monsoon-brawl`.
2. Unzip the download first. Then upload **everything inside the folder**, including the `js` folder, to the top level of the repository. `index.html` must sit at the top, not inside another folder.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main** and folder **/(root)**. Click **Save**.
4. Wait 1 to 2 minutes, then open `https://YOUR-USERNAME.github.io/monsoon-brawl/`.

If you see a 404, check that `index.html` is at the top level of the repository and that the repository is public.

## Controls

| | Keyboard (1 player) | Keyboard (2 players) | Gamepad |
|---|---|---|---|
| Move | WASD or arrows | P1: WASD · P2: arrows | Stick or d-pad |
| Punch (P) | J (or Z) | P1: F · P2: J or Numpad 1 | X / □ |
| Kick (K) | K (or X) | P1: G · P2: K or Numpad 2 | A / ✕ |
| Block (B) | L (or C) | P1: H · P2: L or Numpad 3 | B / ○ or RB |
| Throw | P + K together | P + K together | Y / △ |
| Pause | Esc | Esc | Start |

On a phone or tablet, drag on the left side of the screen to move. Use the P, K, B and P+K buttons on the right.

## Moves

The arrows assume you face right. → always means *toward your opponent*.

| Move | Input | Notes |
|---|---|---|
| Uppercut | ↓ + P | Launches them into the air for a juggle |
| Sweep | ↓ + K | Low hit that knocks down. Block it by crouching (↓ + B) |
| Step kick | → + K | Lunges forward |
| Air attacks | P or K while jumping | Overhead. Only a standing block stops it |
| Dash / back-dash | → → / ← ← | |
| Throw | P + K up close | Beats an opponent who keeps blocking |
| **Triple Strike** | P, P, K | Press the next button as each hit lands |
| **Whirlwind** | P, K, K | Ends in a spinning launcher |
| **Double Kick** | K, K | |
| Special | ↓ → P | Each fighter's own move (see below) |
| Special cancel | any hit, then ↓ → P | Hits flow straight into your special |
| Super | ↓ → ↓ → P | Needs a full SUPER bar |

| Fighter | Special (↓ → P) | Super (↓ → ↓ → P) |
|---|---|---|
| Veda | Monsoon Wave: a spinning water orb | Monsoon Fury |
| Kaal | Thunder Uppercut: beats jump-ins | Storm of Kaal |
| Zara | Lightning Dash: a rushing elbow | Neon Rush |
| Dara | Pehlwan Slam: an unblockable grab | Mountain Breaker |
| Iron Raja | Desert Quake: a ground shockwave (block it low) | Iron Decree |

## Files

- `index.html`, `style.css`: the page, menus and HUD
- `js/engine.js`: a small WebGL 3D renderer with lighting, shadows and particles
- `js/fighters.js`: the fighters' 3D models, faces and outfits
- `js/anim.js`: poses, facial expressions and animation
- `js/stages.js`: the four stages
- `js/game.js`: fight rules, combos, throws and supers
- `js/ai.js`: the computer opponent
- `js/audio.js`: sound effects, music and announcer
- `js/main.js`: menus, controls, camera and game loop
- `sw.js`, `manifest.webmanifest`: offline play and install as an app

All characters, stages, music and code are original.
