# ghibli-memory

A responsive memory (concentration) game with a Studio Ghibli–inspired pastoral aesthetic.

[**▶ Live Demo**](https://enfren.github.io/ghibli-memory/)

## Features

- **Responsive grid** — 10×10 on large screens, 8×8 on medium, 4×4 on mobile
- **Top 3 leaderboard** — persisted via `localStorage` (🥇 🥈 🥉)
- **Attempt counter** — tracks pair attempts per game
- **New Game / Reset Scores** buttons
- Pure HTML, CSS, and vanilla JS — no dependencies

## How to Play

1. Click a card to flip it face-up.
2. Click a second card. If they match, they stay open. If not, they flip back after 500 ms.
3. Find all pairs in as few attempts as possible.
4. Your score is saved to the top 3 when you complete the board.

## Run

Open `index.html` in any modern browser. No build step required.

## Tech

- CSS Grid + Flexbox for layout
- `vmin` + `clamp()` for fluid sizing
- `localStorage` for score persistence
- Debounced resize listener for grid re-rendering

## License

CC BY-NC-SA 4.0 — see [LICENSE](LICENSE)

For commercial use, see [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md). 
