# Office Task Planner

A single-file, professional task planner with a dashboard, recurring tasks, weekly/monthly plans, AI-powered subtask generation (Gemini), Excel + PDF reports, and dark/light mode.

## What's inside

- `task-planner.html` — the application (rename to `index.html` to deploy)
- `HOSTING-GUIDE.md` — step-by-step hosting instructions
- This README

## Quick deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `office-tasks`).
2. Copy `task-planner.html` from this folder into the repo and **rename it to `index.html`**.
3. Commit and push.
4. In GitHub: **Settings → Pages → Source: `main` branch / root**. Save.
5. Wait ~1 minute. Site is live at `https://<your-username>.github.io/office-tasks/`

### Use your own domain (optional)

1. Settings → Pages → **Custom domain**: enter e.g. `tasks.yourcompany.com`
2. At your domain registrar, add a DNS record:
   - **CNAME**: `tasks` → `<your-username>.github.io`
3. Tick "Enforce HTTPS" once GitHub provisions the certificate (~5 min).

## Setting up AI (Gemini — free)

The AI subtask generator is opt-in. If you don't set it up, you can still use the app — just add subtasks manually.

1. Visit https://aistudio.google.com/app/apikey
2. Sign in with a Google account, click **Create API key** (free, no credit card).
3. Open the deployed app → sidebar → **AI settings** → paste the key → Save.
4. Now when you create or edit a task, click **✨ Generate with AI** in the subtasks section. The AI will:
   - Break the task into 3–6 actionable subtasks
   - Suggest an estimated time in hours
   - You can edit, reorder, or delete the generated items before saving

The key is stored in your browser's localStorage only. The free tier gives 15 requests/min — plenty for this use case.

> Note: API key is stored client-side. For shared/team deployments where you don't want to expose the key per-user, you'd need a tiny proxy server. For personal office use this is fine.

## Features

- **Dashboard home** — Active, Pending, In progress, Completed, Overdue, Due-today metric cards · 14-day productivity line chart · status doughnut · completion progress ring with daily streak counter
- **Status workflow** — Not started → In progress → Blocked → Done → Cancelled
- **Recurring tasks** — Daily, Weekdays only, Weekly (specific days), Monthly, Yearly, Every-N-days
- **Office fields** — Department, Assigned by, estimated hours, tags, subtasks, notes
- **Plan views** — Weekly plan (day-by-day) · Monthly plan (week-by-week) · Calendar
- **AI subtask generation** — Powered by Gemini 1.5 Flash (free)
- **Reports** — Status / priority / department / assigner breakdowns
- **Excel exports** — Multi-sheet workbook, time-series Progress report
- **PDF export** — Polished weekly plan PDF with daily tables, color-coded priorities and statuses
- **JSON backup / restore** for data portability
- **Browser notifications** for due/overdue tasks (hourly check)
- **Quick-add syntax** — `Send TDS report tomorrow !high #urgent @Finance <Manager every month`
- **Dark + light mode** with auto system detection
- **Mobile responsive**, **PWA installable**, **keyboard shortcuts** (n / · t e 1–9)

## Data storage

All data is stored in your browser's localStorage. Each device has its own data set.

- Use **Backup (JSON)** weekly to keep a copy
- **Restore JSON** to migrate to another device
- Excel and PDF reports are great for sharing with colleagues

## Customizing

The whole app is in one HTML file. To change colors, look for the `:root` CSS variables at the top of the `<style>` block. To change default departments, edit the `<datalist id="dept-list">` near the modal.

## License

Use freely for personal or office work.
