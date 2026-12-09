# Neon Snake

A fast, neon-styled Snake game built as a single, self-contained HTML file. There are no libraries, no build step and no server. It is also a small data project: every finished game is logged in your browser, and the full log can be exported as a CSV for analysis in Power BI.

## Features

- **Endless gameplay.** Food always respawns on a free cell, so the game has no score cap. Speed rises every 5 points up to a maximum. Filling the entire board counts as a win.
- **Neon danger-zone border.** The play area is framed by a blinking blue neon border. It blinks faster when the snake is on an edge cell, and turns red on impact, with a screen shake and a red flash.
- **Glassmorphism interface.** Frosted-glass panels over a softly animated colour backdrop, in both dark and light themes.
- **Large, responsive board.** The board is square, scales to fit the screen (up to 820 px), and renders sharply on high-resolution displays.
- **Smooth movement.** The snake glides between cells instead of jumping. A lag spike never makes it skip ahead.
- **Reliable controls.** Quick turns are queued, so a fast "up, then left" registers both moves, and reversing into yourself is blocked.
- **Built-in analytics.** Every game is saved locally with an end reason and exported with one click.

## Run locally

1. Download the game file and name it `index.html`.
2. Double-click it, or drag it into any modern browser.

It works on desktop (keyboard) and on phones (swipe or on-screen pad).

## Host for free on GitHub Pages

1. Create a public repository and upload `index.html`. The file must be named exactly `index.html`.
2. Open **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.
3. After one to two minutes the game is live at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.

## How to play

| Action | Keys / Gesture |
| --- | --- |
| Move | Arrow keys or `W` `A` `S` `D` (any case, any keyboard layout) |
| Move (phone) | Swipe on the board, or use the on-screen direction pad |
| Pause / resume | `Space`, `P`, or the Pause button |
| Start / play again | `Space`, `Enter`, or the on-screen button |

**Goal:** eat the red apples. Each apple is 1 point, and every 5 points the snake speeds up one level.

**Game over:** the snake touches the border or its own body. The blue neon border turns red on impact.

**Other behaviour**

- The game pauses automatically when you switch tabs.
- Dark/Light theme is toggled from the header, and your choice is remembered.
- Enter your name on the start screen so the leaderboard and CSV log know who played.
- A "New High Score" badge appears on the game-over screen when you beat your best.

## Data and CSV export

Every finished game is saved in the browser's `localStorage` (up to the 2,000 most recent games). Click **Export CSV** in the header to download `snake-game-log.csv`. **Clear Data** removes all saved games and resets the leaderboard.

### CSV columns

| Column | Description |
| --- | --- |
| `timestamp` | Moment the game ended (ISO 8601, UTC) |
| `date` | Local date of the game (`YYYY-MM-DD`) |
| `hour_of_day` | Local hour the game ended (0-23) |
| `player` | Name entered on the start screen |
| `score` | Apples eaten in that game |
| `duration_seconds` | Play time, excluding paused time |
| `snake_length` | Longest length reached in that game |
| `max_speed_level` | Highest speed level reached |
| `end_reason` | `wall` (hit the border), `self` (hit own body) or `win` (board filled) |

### Power BI ideas

- **Score by hour of day:** column chart of average `score` by `hour_of_day`, to see when you play best.
- **Score trend:** line chart of `score` by `date`, to track improvement.
- **Endurance:** scatter plot of `duration_seconds` against `score`.
- **Speed survival:** average `duration_seconds` by `max_speed_level`.
- **Failure analysis:** share of games ending in `wall` versus `self`, to see whether you lose to the border or to your own tail.
- **Fatigue check:** compare average score in your usual tired hours against the rest of the day.

## Technical notes

- Single-file vanilla JavaScript, HTML and CSS.
- Canvas 2D rendering with a `requestAnimationFrame` loop and fixed-timestep game logic, so speed does not depend on screen refresh rate.
- Game state machine: idle, running, paused, dying, over.
- Keyboard, touch and pointer input with a direction queue.
- Browser storage access is wrapped in error handling, so the game still runs if storage is blocked.
- A good portfolio piece: import the CSV into Power BI, build a small dashboard, and place a screenshot of it next to the game in your repository.

## Changelog

- **Danger-zone border:** blinking blue neon frame that turns red on collision, with a shake and flash.
- **Endless mode:** food placement now chooses from free cells, so apples keep appearing indefinitely.
- **Apple rendering:** fixed-size apple with ring, leaf, highlight and a pop-in animation, drawn inside its cell so it is never clipped.
- **Larger board** that scales to the screen, with a visible grid and checkerboard tint.
- **Glassmorphism redesign** for dark and light themes.
- **Gameplay fixes:** smooth movement, queued turns, accurate timer across pauses, auto-pause on tab switch, and protection against lag spikes.
- **Data:** new `end_reason` CSV column, leaderboard tie-break by faster time, and a storage cap.
