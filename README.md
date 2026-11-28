# ExamPilot 🚀
> **AI Exam Preparation Planner**

ExamPilot is a self-contained, browser-based study planner. Enter your subjects, exam dates, difficulty levels and topics once, and it builds a day-by-day timetable, a topic-by-topic revision checklist and a practice quiz. It runs entirely in your browser — no account, database or external API is required.

## What it solves

Planning revision by hand is slow, and a plan that slips by one missed session is usually abandoned. ExamPilot allocates your available study hours automatically, then redistributes missed sessions into free slots so the plan stays realistic without manual recalculation.

## Features

- 📅 **Dynamic study timetable** — allocates hours across subjects based on days remaining until each exam and subject difficulty, splitting work into sessions of at most two hours.
- ⚡ **Automatic rescheduling** — marking a session as missed redistributes those hours into free slots on later days, up to the subject's exam date.
- 📚 **Study materials** — attach PDFs or other files to a subject by clicking or dragging and dropping; preview and download them in the app.
- ✅ **Revision checklist** — three subtasks per topic (review notes, practice problems, summary/revision) with per-subject completion counters and a subject filter.
- 🧠 **Practice questions** — a built-in bank of 120 questions across Mathematics, Physics, Chemistry, Biology, Computer Science, English, History and Economics (easy/medium/hard), plus generated questions for custom subject names. Each quiz draws up to 10 questions and shows a score with explanations.
- 💾 **Local persistence** — plans, progress and uploaded files are saved in browser `localStorage` under the key `examPilot_data`.
- 🚀 **One-click startup** — `start.bat` installs dependencies if needed, starts the local server and opens the browser (Windows).

## Requirements

- **Node.js** (14 or newer) for the bundled local server; the app can also be opened directly as `index.html` in a modern browser.
- A browser with ES2020, `localStorage` and `FileReader` support (Chrome, Edge, Firefox or Safari).
- Internet access is only used to load Google Fonts and Font Awesome icons from CDNs; the planner itself works offline.

## Install and run

One-click on Windows:

```text
Double-click start.bat
```

Or manually:

```bash
npm install
npm start
```

Then open <http://localhost:3000>. There is no build step. `npm install` is optional because `server.js` uses only Node.js built-in modules.

## Usage

1. **Set up** — add at least one subject with its exam date, difficulty (1–3) and comma-separated topics, set daily study hours, then click **Generate Plan**.
2. **Dashboard** — see exam countdowns, overall progress, streak and today's sessions; mark sessions **Done** or **Miss** (missing one triggers automatic rescheduling).
3. **Timetable** — browse weeks with the previous/next buttons; click a session to toggle it between upcoming and completed.
4. **Checklist** — expand a subject and tick off subtasks; filter by subject.
5. **Materials** — select a subject, then click or drop files into the upload area to store them locally; use the eye/download/trash actions to preview, save or remove them.
6. **Practice** — pick a subject and difficulty, generate questions, answer them and submit to see the score and explanations.
7. **Reset** — the sidebar reset button clears all saved data after confirmation.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Markup for all six views (setup, dashboard, timetable, checklist, practice, materials) and dialogs |
| `app.js` | Application state, scheduling/rescheduling logic, question bank and all rendering/event handlers |
| `styles.css` | Responsive layout and theme |
| `server.js` | Dependency-free static file server on port 3000 |
| `package.json` | npm metadata and the `npm start` script |
| `start.bat` | Windows launcher that installs dependencies, starts the server and opens the browser |
| `.gitignore` | Ignores `node_modules/`, logs and OS junk files |

## Data and privacy

Nothing is sent to a server: files are stored as data URLs in browser `localStorage`. Browser storage quotas therefore limit total uploaded file size, and clearing site data permanently removes the plan and all materials.
