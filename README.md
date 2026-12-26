# Workout Tracker

A single-page **4-day leg & chest hypertrophy** tracker. Log sets, weight, and reps; see volume and completion; use a built-in rest timer; and keep history in your browser.

## Features

- **4-day split** — Lower A, Upper A, Lower B, Upper B (Mon / Tue / Thu / Fri layout in the app)
- **Per-set logging** — Weight (lbs) and reps with check-off completion
- **Live metrics** — Session volume and completion % for the active day
- **Rest timer** — Presets (60s–180s), start/pause/reset, and a beep when time’s up
- **Workout history** — Snapshots when you complete & log a session
- **Week reset** — Clears checkboxes and keeps last week’s numbers as placeholders
- **Backup** — Export / import JSON from the History panel
- **Auto-save** — Progress stored in `localStorage` (no account or server)

## Getting started

No install or build step. Open the app in a browser:

```bash
open index.html
```

Or serve the folder with any static file server if you prefer (e.g. `python3 -m http.server` and visit `http://localhost:8000`).

Works well on mobile; layout is tuned for gym use.

## Project structure

| File        | Purpose                          |
| ----------- | -------------------------------- |
| `index.html` | App UI, workout split, and logic |
| `.gitignore` | Ignores `.DS_Store` and similar  |

## Data & privacy

All data stays on your device. Back up via **History → Export JSON** before clearing site data or switching browsers.

## License

Use and modify for personal training; no warranty implied.