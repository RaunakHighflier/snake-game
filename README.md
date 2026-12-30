# Snake Game

A small browser-based Snake game built with plain HTML, CSS, and JavaScript. It has no build step and no dependencies.

## Features

- Classic Snake on a 30 x 30 grid rendered on an HTML canvas
- Speed increases with every piece of food eaten, up to a fixed limit
- Bombs appear at random, flash before they expire, and end the game on contact
- Keyboard controls with arrow keys or WASD

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Page markup: score display, canvas, and help text |
| `style.css` | Layout and colors |
| `game.js` | Game state, game loop, collision checks, rendering, and input handling |

## Prerequisites

- A modern desktop browser (Chrome, Firefox, Edge, or Safari)
- Optional: Python 3 or Node.js, only if you want to serve the folder over HTTP

## Setup and run

1. Clone the repository and enter the folder:

   ```bash
   git clone https://github.com/RaunakHighflier/snake-game.git
   cd snake-game
   ```

2. Start the game in one of these ways:

   - Open `index.html` directly in your browser, or
   - Serve the folder locally:

     ```bash
     python3 -m http.server 8000
     ```

     Then visit http://localhost:8000

     With Node.js instead of Python: `npx serve .`

No environment variables or configuration files are required.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys or W, A, S, D | Move the snake |
| Space | Restart the game |

## Gameplay rules

- Red squares are food. Each one adds 1 to the score and makes the snake longer and faster.
- Purple squares are bombs. They disappear after 4 seconds and flash yellow shortly before they do.
- The game ends when the snake hits a wall, itself, or a bomb.

Tuning values such as speed, bomb lifetime, and bomb frequency are constants at the top of `game.js`.

## Testing

There is no automated test suite. To check a change:

1. Run `node --check game.js` to catch syntax errors.
2. Load the game in a browser and confirm movement, eating food, bomb collisions, and restart all work, with no errors in the browser console.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Changes to `game.js` do not show up | Hard refresh the page (Ctrl+Shift+R, or Cmd+Shift+R on macOS), or bump the `?v=` value on the script tag in `index.html` |
| WASD keys do nothing | Turn off Caps Lock; the letter keys are matched in lowercase |
| Arrow keys scroll the page instead of moving the snake | Click the page once so it has keyboard focus |
| `Address already in use` when starting the server | Use another port, for example `python3 -m http.server 8080` |

## License

This project is free to use for learning and experimentation.
