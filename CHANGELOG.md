# Changelog

The app has no version number in the code; these labels name the three delivery stages.

## v3: Smart views, organisation, polish (features 3-5)
- Views: Today, Upcoming, Overdue, All, Completed, with counts; search and filters (priority, status, due, tag, list).
- Quick-add text parser with live preview (dates, times, repeats, priority, tags, lists).
- Keyboard shortcuts and a help dialog.
- Lists, tags, subtasks, notes; expandable rows; full edit panel.
- Flexible repeat: every N days/weeks/months/years, weekday sets, day of month.
- Manual sort with drag handle and Alt+Up/Down.
- Undo (delete, complete, list delete, import) with toast.
- Export JSON, CSV, ICS; import JSON (merge or replace).
- Light, dark and system theme; responsive layout; accessibility work (focus restoration, live announcements, dialogs).
- New storage keys `todo.projects.v1` and `todo.settings.v1`; all task data migrates on load (legacy string repeats converted). Downgrading to v1/v2 code is not supported.

## v2: Due date and recurring tasks
- Optional due date/time (native picker), overdue and due-soon highlighting, soonest-first within a priority.
- Repeat Daily/Weekly/Monthly: completing a task spawns the next occurrence (month-end clamping, catch-up past overdue dates, no double spawn).

## v1: Basic to-do
- Add, edit, delete tasks; status To do / In progress / Done; priority Low/Medium/High.
- Completed tasks in a separate list; open tasks sorted by priority.
- Saved in `localStorage`; text rendered safely (no HTML injection).
