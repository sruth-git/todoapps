# To-Do App: Solution and Plan

Status: **v3 delivered** (basic list, due + repeat, then views/lists/tags/subtasks/notes/undo/import-export/dark mode). See [CHANGELOG.md](CHANGELOG.md). Historical design records: [PLAN-due-and-recurring.md](PLAN-due-and-recurring.md), [PLAN-features-3-5.md](PLAN-features-3-5.md). Code conventions: [CLAUDE.md](CLAUDE.md). End-user docs: [README.md](README.md).

## Scope (confirmed)
Per task: text, status, priority, optional due date/time, optional flexible repeat, list (project), tags, notes and subtasks. Views: Today, Upcoming, Overdue, All, Completed. Search, filters, quick-add text parser, keyboard shortcuts, manual ordering, undo, JSON import/export, CSV and ICS export, light/dark/system theme.
Completed tasks are kept in a separate "Completed" section. Open tasks sort by priority then due date (or by manual order).

**Not built:** cloud sync or backend, notifications/reminders, PWA install, sharing, framework or build step.

## Recommendation
A single `index.html` with inline CSS and vanilla JavaScript, data in browser `localStorage`. No framework, build step, server or install. Double-click to open. Works offline.

## Trade-offs
- Data lives in one browser on one device. Clearing site data erases it; JSON export/import is the backup and transfer path.
- Cross-device sync would need a backend (the data model carries over; export format is versioned).
- PWA install would need a manifest, icons, a service worker and an https or localhost origin. Not planned.

## Features
- Add via quick-add box (natural-language parser: dates, times, repeats, `!priority`, `#tags`, `@list`) with live preview, plus an Options row (priority, due, repeat, list, tags, notes)
- Status To do / In progress / Done (dropdown or checkbox); priority Low / Medium / High
- Due date/time with overdue and due-soon highlighting; repeats every N days/weeks/months/years, weekday sets, month day; completing a repeating task creates the next one
- Lists, tags (derived from tasks), subtasks, notes; expandable rows
- Edit panel, delete, undo (delete, complete, list delete, import)
- Search, filters (priority, status, due), sort Priority or Manual (drag handle or Alt+Up/Down)
- Keyboard shortcuts and `?` help dialog
- Export JSON/CSV/ICS, import JSON (merge or replace)
- Theme System/Light/Dark; responsive layout; auto-save on every change

## Data model
Task: `{ id, text, status, priority, due, repeat, spawned, project, tags, notes, subtasks, order, created, completed }`. Field rules and the repeat rule shape are in [CLAUDE.md](CLAUDE.md).
Keys: `todo.tasks.v1` (tasks), `todo.projects.v1` (`[{ id, name }]`), `todo.settings.v1` (theme, view, list, sort). `normalizeTask` is the single migration site; older saved data loads with defaults (including legacy string repeats).

## Plan status
1. ~~Confirm scope~~ Done.
2. ~~Skeleton, logic, styling, browser test~~ Done (v1).
3. ~~Due date/time and recurring tasks~~ Done (v2), see PLAN-due-and-recurring.md.
4. ~~WP-A: data model, views, search, filters, quick-add, shortcuts~~ Done.
5. ~~WP-B: lists, tags, subtasks, notes, drag/manual order, flexible repeat editor~~ Done.
6. ~~WP-C: undo, toasts, import/export, theme, accessibility polish~~ Done.
7. PWA install: deliberately not built.
8. Ongoing: manual browser testing after each change (checklists in PLAN-features-3-5.md section 5; `index.html#test` for logic checks).
