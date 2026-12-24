# Zip Pop!

A colorful, single-file path-connecting puzzle game inspired by Zip. Built with plain HTML, CSS, and JavaScript (`<canvas>`), with zero external dependencies.

## Slow-Hook Difficulty Progression

Every single level steps up the challenge smoothly so new players get hooked quickly and veterans hit a deep endgame:

| Level | Tier | Board | Checkpoints | Walls | Isolated Rocks | Timer & Hints |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🌱 Easy | 4×4 | 4 | 1 | — | Relaxed intro |
| 2 | 🌱 Easy | 4×4 | 4 | 2 | — | Relaxed |
| 3 | 🌱 Easy | 4×4 | 4 | 2 | — | Backbite paths start |
| 4 | ☀️ Medium | 5×5 | 5 | 2 | — | Hints ON |
| 5 | ☀️ Medium | 5×5 | 5 | 3 | — | Hints ON |
| 6 | ☀️ Medium | 5×5 | 4 | 4 | — | Hints ON |
| 7 | 🔥 Hard | 6×6 | 5 | 4 | — | Hints ON |
| 8 | 🔥 Hard | 6×6 | 4 | 5 | — | Hints ON |
| 9 | 🔥 Hard | 6×6 | 4 | 6 | — | Hints ON |
| 10 | 💎 Expert | 7×7 | 5 | 6 | 3 (new!) | Hints ON |
| 11 | 💎 Expert | 7×7 | 4 | 8 | 3 | Hints ON |
| 12 | 👑 Hardcore | 8×8 | 4 | 9 | 4 | 02:15 countdown |
| 13 | 👑 Hardcore | 8×8 | 4 | 11 | 4 | 02:00 countdown & No Hint |
| 14 | 💀 Nightmare | 9×9 | 4 | 12 | 5 | 02:00 countdown & No Hint |
| 15 | 💀 Nightmare | 9×9 | 4 | 14 | 5 | 01:55 countdown & No Hint |
| 16+ (∞) | ⚡ Godlike | 10×10 | 4 | 16 → 20 | 7 | 02:30 → 01:45 & No Hint |

## Play Locally

Open `index.html` directly in any modern browser (Chrome, Samsung Internet, Safari, Edge, Firefox). No build step or server required.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `zip-pop`).
2. Upload `index.html` (and optionally `README.md`) to the root of the repository.
3. Go to **Settings → Pages → Build and deployment**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. After 1–2 minutes, open `https://<your-username>.github.io/zip-pop/` on your phone and use **Add to Home screen** to play like an app.
