# Wavesplan / Otis

A simple Gantt chart planner for 2027–2030. Open `index.html` in a browser, or use the GitHub Pages link of this repository.

![Desktop view](desktop.png)

- Tasks and subtasks with title, estimated resources, hours, start and end dates
- Reorder tasks: drag the ⋮⋮ handle up or down (subtasks move with their parent), Alt + ↑/↓, or Up/Down in the task form
- Teams grouped by department (ENG: Electrical, Mechanical, HID; MFG: Factory; SAT: Satellite Team), one or several per task, with a team filter and hours by team
- Engineering resources per task (ENG teams only; MFG and SAT are not counted): add each person with their team and hours a day (8 h = full time, 4 h = half); hours = working days × hours a day × effective %, summed over people, with a warning and a one-click fix when FTEs and hours do not match; the summary has a table of FTEs and hours by department and task, with totals and peak FTE
- Zoom by year, week or day; add years up to 2030
- Drag bars to reschedule, dependencies with arrows, progress
- Milestones on a date (moved only by changing their date, not by dragging), or pinned to the end of a task (they move with it)
- Start milestones: a task can start at a milestone; it stays on hold (striped, 🔒, progress 0%) until the milestone is marked reached, and shows as blocked once the date passes
- Deadlines drawn as vertical lines across the chart, with a warning for tasks that end later
- Holidays and vacation ranges (from–to), including Spain national holidays 2027–2030, left out of working days
- Effective time %: hours = working days × 8 h × % of the day really spent on the task (per task or for many tasks at once)
- Automatic plan summary (phases, key dates, team hours, hours by quarter, issues), copyable as text
- Download the whole plan as a picture (PNG) or a PowerPoint (title, Gantt chart slides, summary slides)
- Workload by resource, export to JSON/CSV and import JSON

- Several separate plans (My plans): create, open, duplicate and delete
- Share: a link with the plan inside it; anyone can open it read-only on their own computer and save a copy

Plans are saved in the browser you use (localStorage). To move a plan to another computer, use **Export / import → Download JSON** and then **Import JSON file** on the other computer.
