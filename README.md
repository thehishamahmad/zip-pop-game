# Zip Pop!

A colorful, single-file path-connecting puzzle game inspired by Zip. Built with plain HTML, CSS, and JavaScript (`<canvas>`), with zero external dependencies.

## Features

- **Automatic Level Progression:** Starts at **Easy (4×4)** and scales automatically through **Medium (5×5)**, **Hard (6×6)**, **Expert (7×7)**, and **Hardcore (8×8)**.
- **Challenging Twisty Puzzles:** Fewer checkpoints and sparse strategic walls on harder tiers, plus a turn-biased Hamiltonian path generator so higher levels feel genuinely tricky.
- **Victory Modal & Timer:** Displays your completion time (and new tier best) when you finish a board, advancing only when you tap **OK, Next Challenge →**.
- **Visual Hints, Undo & Reset:** Step-back dragging, keyboard arrow keys, sound effects toggle, and a dashed yellow hint path.
- **Light & Dark Themes:** Playful bright gradient theme and neon-berry dark mode, saved automatically in `localStorage`.
- **Daily Streak & Share Score:** Tracks consecutive days played, celebrates wins with confetti, and copies a shareable score summary.

## Play Locally

Open `index.html` directly in any modern browser (Chrome, Samsung Internet, Safari, Edge, Firefox). No build step or server required.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `zip-pop`).
2. Upload `index.html` (and optionally `README.md`) to the root of the repository.
3. Go to **Settings → Pages → Build and deployment**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, open `https://<your-username>.github.io/zip-pop/` on your phone and use **Add to Home screen** to play like an app.
