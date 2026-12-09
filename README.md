# TaskFlow — Complete Advanced Task Management App

Built with plain HTML, CSS and JavaScript. No React, frameworks, build process or backend required.

## Run
Open `index.html` in a modern browser. For best browser-notification support, use the deployed HTTPS GitHub Pages URL or localhost.

## GitHub Pages deployment
1. Create a GitHub repository.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open repository **Settings → Pages**.
4. Select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
5. Wait for the published URL to appear in the Pages section.

## Included functionality
- Add, edit, delete, complete and reopen tasks.
- Title, description, category, priority, due date, reminder, start and end time.
- Search and filter by status, category and priority.
- Completion/deletion history, timestamps, deleted-task restore, clear completed history.
- Monthly calendar with date selection and add-task action.
- Weekly planner.
- Dashboard counts, overdue and today's tasks, completion percentage and weekly progress.
- Custom reminder date/time, in-app deadline alerts and browser notifications.
- Per-task start/stop time tracking and daily/weekly/total summaries.
- Focus countdown presets, pause/resume, reset and stopwatch mode.
- Light/dark mode and JSON backup export.
- Responsive desktop and mobile layout.
- LocalStorage persistence.

## Important limitations
- Data is stored locally in the browser on that device. It does not automatically sync to other devices or users.
- Browser notifications require permission and this page to remain open for reminder polling. Notifications after the browser is fully closed require a service worker plus push server.
- Daily/weekly time summaries group tracked time by the task's creation date; per-task elapsed time is accumulated by its Start timer / Stop timer controls.
