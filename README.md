# Neon Snake

A fast, neon-styled Snake game built as one self-contained HTML file. No libraries, no build step, no server. It is also a mini data project: every game you finish is logged in your browser, and you can export the full log as a CSV for analysis in Power BI.

## How to run

1. Download `index.html`.
2. Double-click it (or drag it into any browser). That is it.

Works on desktop (keyboard) and phone (swipe or the on-screen pad).

## Host it free on GitHub Pages

1. Create a public repository and upload `index.html` (the file must be named exactly `index.html`).
2. In the repo go to Settings, then Pages. Under Source pick "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
3. After 1 to 2 minutes the game is live at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.

## How to play

- **Move:** Arrow keys or W A S D (any case, any keyboard layout). On phone, swipe on the board or use the direction pad.
- **Pause:** Space, P, or the Pause button.
- **Goal:** Eat the red apples. Each apple is 1 point. Every 5 points the snake speeds up one level.
- **Game over:** Hit a wall or yourself.
- **Theme:** Dark/Light button in the header. Your choice is remembered.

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
| `score` | Apples eaten that game |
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

## Updates

- W A S D (any case, any keyboard layout) now steer the snake, same as the arrow keys.
- The apple is a fixed-size bright red apple with a ring, leaf and highlight. It is drawn identically on every frame and can no longer be clipped at the board edges, so it always shows.
- Dark/Light theme button in the header; your choice is remembered.
