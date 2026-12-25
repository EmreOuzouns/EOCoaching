# EOCoaching

Personal fitness, nutrition, and daily routine tracking app using the Google Gemini API. I built it to keep workout logs (with RIR-based progressive overload), calorie/macro tracking, meal photo estimation, sleep/recovery check-ins, and an AI chat helper in one place.

Runs as a local Python + SQLite web app, an installable PWA, or a standalone offline file.

Live instance: [https://eocoaching-production.up.railway.app](https://eocoaching-production.up.railway.app)

## API key handling

Users supply their own Google Gemini API key during setup.

- When running the Python server locally, the key is stored only in `data/aicoaching.db` on your machine.
- In the standalone `.exe` or portable `.html` version, it stays in browser `localStorage`.
- Gemini requests go directly from the client to `generativelanguage.googleapis.com`. No developer-owned backend sits in the middle.

## Screenshots

### Dashboard
Daily calorie ring, water intake, workout completion, sleep duration, weight trend chart, and macro breakdown.

![Dashboard](screenshots/dashboard.png)

### Daily routine
Chronological task list. Tasks can be added manually, loaded from defaults, or generated from a plain-text description of your day.

![Daily Routine](screenshots/routine.png)

### Workout and progressive overload
Logs exercises, sets, reps, weights, and RIR. The overload panel compares past sessions to suggest target weights and reps. Includes a live workout mode with rest timers.

![Workout Tracker](screenshots/workout.png)

### Nutrition and hydration
Supports natural-language meal parsing (for example "100g oats, 3 eggs"), meal photo estimation with Gemini Vision, manual entry, favorites, and copying yesterday's meals.

![Nutrition Logger](screenshots/nutrition.png)

### Recovery and DOMS
Records sleep hours, rest quality, focus, and muscle soreness by group.

![Daily Recovery](screenshots/recovery.png)

### AI coach chat
Replies using your current profile, targets, calories, sleep, and workout state. Includes casual/formal tone switching and a 7-day summary generator.

![AI Coach Chat](screenshots/ai-coach.png)

## Project structure

- `server.py`: FastAPI/Uvicorn backend with stdlib `ThreadingHTTPServer` fallback and SQLite persistence.
- `app.js`: Client logic, Gemini API calls, chart rendering, and `localStorage` fallback for offline use.
- `index.html`, `style.css`: Main single-page UI.
- `download.html`: Download page served at `/indir`.
- `sw.js`, `manifest.json`: PWA service worker and manifest.
- `downloads/`: Packaged Windows executable and platform archives.
- `screenshots/`: UI previews.

## Running locally

### Standalone
Download `EOcoachingWindows.exe` (or the `.zip` archive for your OS) from `downloads/` or `/indir` and open it directly. Data is saved locally in browser/app storage.

### Local Python server
```bash
git clone https://github.com/EmreOuzouns/EOCoaching.git
cd EOCoaching
python server.py
```

Open `http://localhost:8090` (or `http://localhost:8090/indir` for downloads). Optional dependencies are listed in `requirements.txt`.

## License

MIT License. See [LICENSE](LICENSE).
