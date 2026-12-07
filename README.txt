TASKFLOW — PROFESSIONAL TASK MANAGEMENT APP

A responsive client-side task manager built with HTML5, CSS3 and vanilla JavaScript.

FEATURES
- Full CRUD: create, view, edit and delete tasks.
- All / Active / Completed filters, search and sorting.
- Automatic localStorage persistence.
- Project organisation, categories and comma-separated labels.
- Drag-and-drop board to move tasks between Active and Completed.
- Optional date/time browser reminders (app must remain open; notification permission required).
- Export task records to CSV.
- Dashboard statistics and visual task/priority/project charts.
- Calendar view with due dates and upcoming deadlines.
- Light/dark theme and responsive mobile navigation.
- Sample projects and tasks included.

RUN LOCALLY
1. Extract the ZIP and open the folder in VS Code.
2. Open index.html with Live Server, or run: py -m http.server 5500
3. Visit http://localhost:5500

DATA & REMINDERS
Tasks and projects are stored in this browser's localStorage. There is no backend.
Browser reminders are opt-in and are checked while the application is open; they
are not background push notifications and may be affected by browser permissions
or power-saving settings. Use a localhost or HTTPS origin for browser notifications.

TECHNOLOGIES
HTML5, CSS3, JavaScript ES6+, DOM manipulation, event delegation, localStorage,
Drag and Drop API, Notifications API, Blob/URL download APIs.
