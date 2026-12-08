# Neon-Snake
A game for BI project 

A fast, neon-styled Snake game built as one self-contained HTML file. No libraries, no build step, no server. It is also a mini data project: every game you finish is logged in your browser, and you can export the full log as a CSV for analysis in Power BI.

## How to run

1. Download `index_snake.html`.
2. Double-click it (or drag it into any browser). That is it.

Works on desktop (keyboard) and phone (swipe or the on-screen pad).

## How to play

- **Move:** Arrow keys or WASD. On phone, swipe on the board or use the direction pad.
- **Pause:** Space, P, or the Pause button.
- **Goal:** Eat the glowing orbs. Each orb is 1 point. Every 5 points the snake speeds up one level.
- **Game over:** Hit a wall or yourself.

Enter your name on the start screen so the leaderboard and CSV log know who played.

## The data part

Every finished game is saved in the browser's localStorage. Click **Export CSV** (top right) to download `snake-game-log.csv`.

### CSV columns

| Column | Meaning |
|---|---|
| `timestamp` | Exact moment the game ended (ISO 8601, UTC) |
| `date` | Local date of the game (YYYY-MM-DD) |
| `hour_of_day` | Local hour the game ended (0-23) |
| `player` | Name entered on the start screen |
| `score` | Orbs eaten that game |
| `duration_seconds` | How long the game lasted |
| `snake_length` | Longest the snake grew that game |
| `max_speed_level` | Highest speed level reached |

## Ideas for Power BI

- **Score by hour of day:** column chart of average `score` by `hour_of_day`. See when your reflexes are sharpest and when you get sleepy.
- **Score trend over time:** line chart of `score` by `date`. Are you improving?
- **Reaction endurance:** scatter of `duration_seconds` vs `score`.
- **Speed survival:** average `duration_seconds` by `max_speed_level`. How long do you last once it gets fast?
- **Sleepy-brain detector:** compare average score in your usual sleepy hours vs the rest of the day.

## For your portfolio

Single-file vanilla JavaScript: canvas rendering, keyboard + touch input, game loop with `requestAnimationFrame`, and browser storage. Import the CSV into Power BI, build a small dashboard, and screenshot it next to the game in your repo.
