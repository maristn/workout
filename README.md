# workout

Personal tracker for the completed days of two [Darebee](https://darebee.com) programs:

- [Back and Core](https://darebee.com/programs/back-and-core.html) — 30 days
- [Mobility](https://darebee.com/programs/mobility-program.html) — 28 days

Plain HTML/CSS/JS, no build step. Each program keeps its own progress in the browser's `localStorage`;
use **Export backup** to keep a copy (a single file holding both programs).
Works offline (except the Darebee card images) and can be installed on a phone's home screen when served over HTTPS (GitHub Pages).

Guided timer: open a day and tap **Start guided workout** (or the ▶ next to one exercise). It runs holds, sets and rest periods as countdowns and plays a sound when each one ends; rep-based steps wait for you to tap **Done**. The sound can be muted in the timer.

Direct links: `#backcore` and `#mobility`.

Run locally: `python3 -I -m http.server` in this folder, then open `http://localhost:8000`.
