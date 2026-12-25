# Fruit Ninja

A browser slicing game built with JavaScript and the p5.js / p5.play libraries.

> Early work from 2021, when I was learning to code. Kept as part of my learning history — it does not reflect my current level.

## How to play

- Move the **mouse** — the knife follows it
- Slice fruit as it flies across the screen: **+1 point** per fruit, with a swoosh sound
- Avoid the **monsters**: touching one ends the game
- Fruit and monsters speed up as your score grows

## Tech

- JavaScript, HTML, CSS
- p5.js, p5.play, p5.sound (bundled in this repo)
- Sprite groups, collision detection, game states (PLAY / END), sound effects

## How to run

Open `index.html` in a browser, or serve the folder with any static server (for example `python3 -m http.server`) and open the page. A local server is recommended so sounds load correctly.

## What it demonstrates

Game loop and state management, spawning objects on a timer, randomisation, collision handling between sprite groups, score tracking, and difficulty scaling with score.
