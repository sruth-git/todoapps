# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file to-do app: [index.html](index.html) with inline CSS and vanilla JavaScript (ES5 style: `var`, no arrows, no template literals, wrapped in one IIFE). There is no build step, package manager, test suite, linter or server. Run it by opening `index.html` in a browser.

Docs: [README.md](README.md) (end users), [CHANGELOG.md](CHANGELOG.md), [PLAN.md](PLAN.md) (current scope, data model, status). `PLAN-due-and-recurring.md` and `PLAN-features-3-5.md` are historical design records; where they differ from the code, the code wins. `backup/` holds pre-work-package copies of index.html; do not edit them.

## Scope

In: tasks with text, status, priority, due date/time, flexible repeat, lists (projects), tags, subtasks, notes; views (Today/Upcoming/Overdue/All/Completed), search and filters, quick-add text parser, keyboard shortcuts, manual drag/keyboard ordering, undo, JSON import/export, CSV and ICS export, light/dark/system theme.

Out (do not add without the user asking): framework, backend/sync, build step, PWA/service worker/manifest, notifications, sharing. Storage stays in `localStorage`.

## Architecture

Everything is in `index.html`. The script is split by banner comments in this order: `constants`, `storage`, `dates`, `repeat`, `quickadd`, `state`, `views`, `actions`, `dom`, `render`, `backup` (toast, theme, menu, export, import), `events`, `init`. Insert new code inside the matching banner. Parser, repeat, views and export builders are pure (arguments in, value out, `now` injectable).

**Storage (three `localStorage` keys):**
- `todo.tasks.v1`: array of tasks.
- `todo.projects.v1`: `[{ id, name }]` (name 1..40, unique case-insensitively). Tasks reference a project by id; `''` is the Inbox.
- `todo.settings.v1`: `{ theme: system|light|dark, view, project: '*'|''|id, sort: priority|manual }`. UI state, not exported. Filters, search text and tag filter are not persisted.

**Task shape:** `{ id, text, status, priority, due, repeat, spawned, project, tags, notes, subtasks, order, created, completed }`. `status` is `todo|in-progress|done`; `priority` is `low|medium|high`; `due` is a local `"YYYY-MM-DDTHH:mm"` string or `''`; `tags` are lowercase strings (max 20, 1..30 chars); `notes` max 5000; `subtasks` are `[{ id, text, done }]` (max 100, text max 200); `order` is a float used for manual sort and as tie-breaker; `created`/`completed` are ms epochs (0 unknown/not done); `text` is 1..500 chars.

**Repeat rule:** `repeat` is `null` or `{ unit: 'day'|'week'|'month'|'year', every: 1..99, days?: 0..6[] (Sun=0, only unit week), monthDay?: 1..31 (only unit month) }`. A rule requires a non-empty `due` (otherwise it is dropped). Legacy strings `daily|weekly|monthly` are converted on load. `nextDue(due, rule, now)` returns the next occurrence strictly after `now`, stepped from the original due, wall-clock time preserved, built with `new Date(y, m, d, h, mi)`; month/year steps clamp to the month length (Jan 31 -> Feb 28 -> Mar 31; `monthDay` anchors). `spawnNext(t)` runs only when a task becomes `done` (via `applyStatus`): guarded by `spawned`, it pushes a copy with a fresh id and subtasks reset, status `todo`, due = `nextDue`. Reopening a done task does not delete the spawned copy.

**Migration:** `normalizeTask(raw, index, seen)` is the single migration/validation site, used by `load()`, `addTask`, `updateTask`, undo and import (`normalizeAll`). Add new fields and defaults there; it returns `null` for rows without text. Load order matters: `projects` is loaded before `tasks` so unknown project ids can be reset to `''`. No key bump so far; `repeat` changed type and is rewritten on the next save, so downgrading to older code is unsupported.

**Writes and undo:** all task changes go through `addTask`, `updateTask`, `setStatus`, `deleteTask` (plus the project functions and `reorderTask`/`moveTask`); no handler mutates `tasks` inline. Each ends `save(); render();`. Undo is a memory-only stack (max 10) of JSON snapshots taken before delete, complete, list delete and import; plain edits and reordering are not undoable. `store(key, value)` is the single `localStorage.setItem` path; on failure it shows a persistent warning and the app keeps working in memory. `save()`, `saveProjects()`, `saveSettings()` all call it.

**Rendering:** `render()` rebuilds the sidebar, toolbar and lists from state. The open list is sorted by priority (then due, then `order`) or by `order` in manual sort; done tasks sort by `completed` descending. Inline edit state (`editingId`), selection (`selectedId`), expanded rows and focus restoration (`pendingFocus`) are module-level. A 60 s timer re-renders for overdue colours when not editing. Each list renders at most 400 rows plus a "Show 400 more" button (selected and edited rows are always included) to keep 10,000 tasks usable. Lookup maps keyed by user text (project ids, tags) use `Object.create(null)` so names like `constructor` are safe. If `todo.tasks.v1` is corrupt, `load()` first copies the raw text to `todo.tasks.v1.corrupt`. Both forms use `novalidate`; the submit handlers validate and clamp.

**DOM safety:** build nodes with `el(tag, props, children)`; string children become text nodes. Never use `innerHTML` with user text (tasks, notes, tags, list names, import data).

**Dates:** `due` strings are parsed by hand (`parseDue`, `toDueStr`), never with `new Date(string)`, so they are always local time with no timezone shift.

**Theming:** colours are CSS variables on `:root`. The dark palette is written twice: inside `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {...} }` (system) and in `:root[data-theme="dark"]` (manual). The two blocks must stay identical; edit both. Status/priority select colours come from `s-<status>` and `p-<priority>` classes.

## Testing

No automated suite. Verify in a browser: add, quick-add syntax, status change, edit, delete + undo, reload persistence, views and empty states, drag/Alt+arrow reorder, import/export, light/dark, HTML characters shown as text.

Console hook: opening `index.html#test` exposes `window.__todoTest` with the pure functions (`parseQuick`, `nextDue`, `normalizeTask`, `matches`, `visibleTasks`, `buildCSV`, `buildICS`, `parseImport`, ...) and the actions (`addTask`, `setStatus`, `undo`, `setTasks`, ...). Use it for logic tests with a fixed `now`.

In the Claude Browser pane `localStorage` is blocked for some origins (reads/writes throw). The app tolerates that (load returns empty, `store` shows the "Could not save" warning), so persistence cannot be verified there; test persistence in a normal browser or accept in-memory checks via `__todoTest`. If `file://` is blocked, serve the folder with a local static server instead.
