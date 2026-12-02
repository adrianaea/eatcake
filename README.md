# Let Them Eat Cake Interactive Experience

An interactive, room-based experience built with **p5.js** where you receive an invitation to the Queen's Ball, explore the venue, and navigate a high-stakes cake table in a plot of revenge.

## Overview

Move through animated room transitions and click to interact with objects and story elements:

1. **Welcome Room (`welcome`):** Open the royal invitation card to read the Queen's summons, then accept the invite to enter the ball.
2. **Music Room / Venue (`venue`):** Take in the atmosphere and hear a servant's warning about upper-class life, a brewing plot for revenge, and the food on the table.
3. **Cake Table (`cake`):** Inspect 14 cakes with hover comments and bite progress (`3` to `5` bites required per cake). Your goal is to finish every **unpoisoned** cake and leave the **poisoned** ones behind for the upper class—without knocking yourself out.
4. **Medicine Room (`medicine`):** When you take poison bites or lose health, you can head here to search for hidden medicine (`💉`) to restore health and reduce poison impairment.

## Gameplay & Mechanics

- **Poison & Health System:**
  - Each playthrough randomly selects between `3` and `5` poisoned cakes out of the `14` cakes on the table.
  - Biting a poisoned cake reduces **Health** by `20%`, increases `poisonBitesTaken`, and triggers **impaired vision** (a darkening vignette and radial shadow that intensifies with more poison bites).
  - Eating a full poisoned cake increments `poisonedCakesEaten`; finishing **3** poisoned cakes knocks you out (`knockedOut = true`).
  - Reaching `0%` health also knocks you out.
- **Recovery (`medicine`):**
  - Clicking found medicine items restores `+35` health (up to `100%`), reduces `poisonBitesTaken` by `2` (down to `0`), updates vision impairment accordingly, and clears `knockedOut` if `health > 0`.
- **Win & Loss Conditions:**
  - **Victory (`gameWon = true`):** Eat every unpoisoned cake without getting knocked out.
  - **Knocked Out (`knockedOut = true`):** Lose all health or eat 3 full poisoned cakes. Click **Try Again** / **Play Again** to slide back to the welcome screen and reset the game state.
- **Dynamic Audio:**
  - Room music and sound effects switch across rooms and interactions (`enterance.mp3`, `music.m4a`, `music+food.m4a`, and `eating.wav`).

## Required Assets (`assets/`)

Place the following files inside an `assets/` folder relative to your project:

### Images
- `assets/castle1.jpg` — Welcome room background
- `assets/music.jpg` — Music room / venue background
- `assets/caketable.jpg` — Cake table background
- `assets/room.jpg` — Medicine room background
- `assets/cake1.png` through `assets/cake14.png` — Individual cake sprites (14 images)

### Audio
- `assets/enterance.mp3` — Welcome / entrance audio
- `assets/music.m4a` — Music room background track
- `assets/music+food.m4a` — Cake table background track
- `assets/eating.wav` — Sound effect played when taking a bite of a cake




<!--

# p2interactiveexperience

## Getting Started

Open `index.html` in your web browser and start editing `sketch.js`.

## Running Locally

For projects with media files, use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using VS Code Live Server extension
# Right-click index.html -> "Open with Live Server"
```

## Resources

- [p5.js 2.0](https://beta.p5js.org/)
- [p5.js Reference](https://p5js.org/reference/)

-->
