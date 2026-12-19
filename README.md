# T3: State Forms Validation
Project: 26T-M2-AD-P03, AI-Powered Student Productivity App ("Orbit")
Assigned task: Implement state management with forms, validation and dynamic data
Main output: Interactive app module

## What was built
- Central app state with automatic re-rendering when data changes.
- Task form: add, edit, delete and complete tasks, with priority, course, due date and reminder, plus filters.
- Planner forms: study sessions, exam reminders and a timetable builder, each with validation and clear error messages.
- Validation runs in the browser and again on the server.

## Where to find it (`project/` folder)
- `app.js` line 1087 `handleTaskForm`, line 1317 `handleSession`, 1325 `handleExam`, 1334 `handleGenerator`
- `app.js` line 129 `TaskStore` (task state and storage)
- `server-api.js` line 260 `saveTask`, line 140 `validDate` (server-side checks)
- `tests/api.test.js` "tasks are validated and private to their owner" 

## How to run and check it
1. Install Node.js 18 or newer.
2. Open a terminal in the `project` folder and run `npm start`.
3. Open http://localhost:4173 in Chrome. (No install step is needed.)
4. In Tasks, try saving a task with a 1-letter title or an impossible date and read the error.
5. Add, edit, complete and delete a task and watch the dashboard progress change.
6. In Study planner, add a session and an exam, then build a timetable.

## Limits to be aware of
- Planner sessions and exams are saved in the browser only, so they do not sync between devices.
