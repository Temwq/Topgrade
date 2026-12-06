# Topgrade

Topgrade is a student and business management workspace for tasks, planning, deadlines, and integrations.

## Productivity dashboard (MVP)

This repository includes a responsive, browser-based dashboard for bringing academic and business work together:

- **Overview:** open-task, planned-focus-time, budget, and completion snapshots; a schedule preview; smart priority queue; and contextual planning nudge.
- **Calendar:** month view with task deadlines grouped by Academic, Business, and Personal categories.
- **Tasks:** create and complete tasks, filter by area, track due dates and estimated duration, and optionally suggest focus blocks.
- **Smart priority scheduler:** ranks open work using deadline proximity, user-set importance, and an academic-deadline weighting. Scheduling suggestions remain inside Topgrade; they are not external calendar invites.
- **Budget & goals:** log expenses, set a monthly spending target, and track illustrative business revenue and study-hour goals.
- **AI workflows:** local, transparent study-session breakdowns, client follow-up checklists and message drafts, workload balance suggestions, and priority refresh. These helpers use browser-side heuristics; no external AI service is configured, and no messages are sent.
- **Persistence:** tasks, expenses, budget, and goals are stored in the browser's `localStorage`.

## Run locally

No build step or package install is required. Serve the repository root with any static HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You can also open `index.html` directly in a modern browser. Google Fonts are loaded from Google Fonts when online; the app otherwise uses system fallbacks.

## Current limitations

This MVP is a standalone front-end and does not include sign-in, cloud synchronization, real Google/Outlook calendar integrations, external AI API calls, email sending, or bank connections. Data is local to the browser profile. Budget information is for planning and is not financial advice.
