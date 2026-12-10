# Plan: Features 3-5 (smart views, organisation, polish)

Status: **implemented (historical record); WP-A, WP-B and WP-C are done, PWA deliberately not built.** The code in index.html is authoritative where it differs from this plan; current docs are PLAN.md and CLAUDE.md. Original text: Extends [PLAN.md](PLAN.md) and [PLAN-due-and-recurring.md](PLAN-due-and-recurring.md). The user knowingly lifts the "no tags / only text, status, priority" limit. WP-A must update the scope lines in PLAN.md and CLAUDE.md first (data model, migration, new keys, "tags/projects/subtasks/notes now allowed").

Hard constraints (unchanged): everything in `index.html`; inline CSS; ES5 vanilla JS in the IIFE (no `let/const`, arrows, template literals, `includes`, `startsWith`, `padStart`, `Object.assign`); no framework/build/server; DOM only via `el()` (strings are text nodes, never `innerHTML` with user text); every mutation is `mutate, save(), render()`; due is a local `"YYYY-MM-DDTHH:mm"` string parsed by hand; tasks stay under `todo.tasks.v1`.

## 1. Data model (final, built once, migrated in WP-A)

### Task
```
{ id, text, status, priority, due, repeat, spawned,      // existing
  project,   // '' = Inbox, else a project id
  tags,      // string[] lowercase, no '#', max 20, each 1..30 chars, unique
  notes,     // string, max 5000
  subtasks,  // [{ id, text, done }], max 100, text max 200
  order,     // number, manual order (float), ascending
  created,   // ms epoch (0 if unknown)
  completed } // ms epoch when status became done, else 0
```
- `text` 1..500 chars after trim. `status`/`priority`/`due` as today.
- **`repeat` changes type**: `null` (none) or `{ unit: 'day'|'week'|'month'|'year', every: 1..99, days?: int[], monthDay?: 1..31 }`.
  `days` = weekdays 0 (Sun) to 6 (Sat), sorted, unique, only with `unit:'week'`. `monthDay` only with `unit:'month'` (anchors to that day number, clamped to short months). Invariant: `repeat` non-null requires a non-empty `due`.
- Presets: Daily `{day,1}`, Weekly `{week,1}`, Monthly `{month,1}`, Yearly `{year,1}`. Custom = anything else.

### Single migration site: `normalizeTask(raw, index)`
Used by `load()` AND by import, so both validate identically. Returns a clean task or `null` (drop when `text` is not a non-empty string). Defaults for old data:
- bad `priority` -> `medium`; bad `due` -> `''`; `status` not in list -> `todo`.
- `repeat`: legacy string `daily|weekly|monthly` -> preset object; `none`/invalid/no due -> `null`; object -> field-by-field clamp (drop invalid `days`/`monthDay`).
- `spawned` -> boolean; `project` -> `''` if not a string (unknown project ids are fixed in `load()` after projects load: set to `''`).
- `tags` -> cleaned array; `notes` -> `''`; `subtasks` -> cleaned array (regenerate missing ids).
- `order` missing/non-finite -> `index + 1` (keeps today's insertion order); `created` -> `0`; `completed` -> `0`.
- missing/duplicate `id` -> `newId()` (duplicates: later one regenerated).
No key bump: all changes are additive except `repeat`, which is converted on load and written back in the new shape on the next `save()`. Downgrade to older code is not supported (note in risks).

### Storage keys (separate keys, deliberate)
| Key | Content | Why separate |
|---|---|---|
| `todo.tasks.v1` | tasks array (unchanged key) | stays a plain array, old backups still valid |
| `todo.projects.v1` | `[{ id, name }]`, name 1..40 chars, unique case-insensitively | tasks reference ids; renaming never touches tasks |
| `todo.settings.v1` | `{ theme:'system'|'light'|'dark', view:'today'|'upcoming'|'overdue'|'all'|'completed', project:'*'|''|id, sort:'priority'|'manual' }` | UI state, excluded from export |

`loadSettings()`/`saveSettings()` and `loadProjects()`/`saveProjects()` never throw and fall back to defaults (`system`, `all`, `*`, `priority`, `[]`). Defaults for a first run: view `all` so existing users see their list unchanged. Tags are derived from tasks (no registry). Filters/search text are NOT persisted.
`save()` writes tasks only; `saveProjects()`/`saveSettings()` write their own keys. WP-C: if `setItem` throws (quota/private mode) show a persistent warning toast "Could not save. Export a backup."

### UI state (module level, not persisted unless noted)
`ui = { view, project, tag:'', q:'', fPriority:'', fStatus:'', fDue:'', sort }` (view/project/sort mirrored to settings), `editingId`, `selectedId`, `expanded` (map id->true), `undoStack`.

## 2. UI layout (precise)

Page is a two-column grid `.app` (`grid-template-columns: 220px 1fr`, max-width 1000px, centred); below 720px it is one column.

**Header** `<header>`: `<h1>`, search `<input type="search" id="search" aria-label="Search tasks" placeholder="Search ( / )">`, theme button (WP-C), menu button `⋯` (WP-C, `aria-haspopup`, `aria-expanded`).

**Sidebar** `<nav aria-label="Views and lists">`: (WP-A) section "Views": 5 `<button>` items Today, Upcoming, Overdue, All, Completed, each with a count `<span class="count">`; the active one has `aria-current="page"` and class `active`. (WP-B adds) section "Lists": "All lists", "Inbox", user projects (each button + count), a "+ New list" button that swaps to an inline input; per-list rename/delete icon buttons appear on the active list; section "Tags": chips derived from tasks with counts (click = tag filter, click again clears). Below 720px the nav becomes a horizontal scroll strip with `overflow-x:auto` (WP-C polishes).

**Main column**, top to bottom:
1. **Quick-add form** `#add-form`: one text input `#new-task` (placeholder `Add a task… try "call mum every fri 6pm #family"`), Add button, an "Options" `<button aria-expanded>` that toggles a `#add-options` row containing the existing priority select, Due `datetime-local`, Repeat control, and (WP-B) List select, Tags text input, Notes textarea. Below the input, `#add-preview` (`aria-live="polite"`, small chips) shows how the parser read the text ("Due Tue 15 Dec 17:00", "Repeats every month on day 1", "High", "#home"); hidden when nothing parsed.
2. **Toolbar** `#toolbar`: Priority filter select (Any/High/Medium/Low), Status filter (Any/To do/In progress), Due filter (Any/No date/Today/Next 7 days/Overdue), Sort select (Priority / Manual order, WP-B), "Clear filters" button (shown when any filter, search, or tag is active). A `#result-note` line "Showing 5 of 23 tasks".
3. **Open list** `<section id="open-section">` with `<h2 id="open-title">` (text = view name) and `<ul id="list">`; **Completed section** `<h2>Completed</h2><ul id="done-list">`. Section visibility by view: All shows both; Completed shows only the done section; the other views show only the open section.

**Task row** `<li data-id>` (flex, wraps): `[drag handle button ⋮⋮ (WP-B, manual sort only)] [complete checkbox] [main: title span; meta line: due label, repeat badge, project chip, tag chips, "2/5" subtask badge, 📝 notes marker] [expand ▸ button, aria-expanded (WP-B)] [status select] [priority select] [Edit] [Delete]`. Checkbox toggles `todo`/`in-progress` -> `done` and `done` -> `todo`. When expanded, a `.details` block under the row shows notes (pre-wrap text node) and a checklist with checkboxes that mutate+save+render.

**Edit panel** (replaces the row when `editingId === t.id`; a `<form>` inside the `li`): text, notes textarea, due, repeat editor, project select, tags input ("home, errands"), subtask editor (list with checkbox + text input + remove button, "Add item" input; Enter adds), priority, status, Save/Cancel. Enter in a single-line field saves; Esc cancels. Repeat editor (full, WP-B): select Never/Daily/Weekly/Monthly/Yearly/Custom; Custom reveals "Every [N] [days|weeks|months|years]", weekday checkboxes Su..Sa (only when unit is weeks), and "on day [1-31]" (only when months). Disabled when due is empty (same wiring as `wireRepeat`).

**Toast** (WP-C) `#toast` fixed bottom-centre, `role="status"`: message, `Undo` button, close `×`; auto-hides after 6 s, pauses while hovered/focused; one at a time (a new toast replaces the visible one but older snapshots stay on `undoStack`).

**Menu** (WP-C) popover under the `⋯` button: Theme (System/Light/Dark radio buttons), Export JSON, Import JSON (hidden `<input type=file accept=".json,application/json">`), Export CSV, Download calendar (.ics), Keyboard shortcuts. Esc/outside click closes and returns focus to the button.

**Dialogs** use `<dialog>` + `showModal()` (built-in focus trap, Esc): shortcuts help (WP-A, `?`), import choice (WP-C), confirm delete list (WP-B).

**Shortcuts** (global `keydown`, ignored when focus is in input/textarea/select/contenteditable, or Ctrl/Meta/Alt held, except where noted):
`n` focus quick-add; `/` focus search; `1`..`5` switch view (Today, Upcoming, Overdue, All, Completed); `j`/`k` or ArrowDown/ArrowUp move row selection; `x` toggle complete on selected; `e` edit selected; `Delete` delete selected (WP-C: undoable); `?` shortcuts dialog; `Esc` in search clears it, in edit cancels; `Ctrl+Z` undo (WP-C, also works outside inputs only); `Alt+ArrowUp/Down` on a row or its handle reorders in manual mode (WP-B).

## 3. Function-level design

### Code layout (WP-A creates these banners; later packages insert inside them)
`// ===== constants =====`, `storage` (load/save/normalizeTask/settings/projects), `dates` (parseDue, toDueStr, formatDue, pad), `repeat` (rule helpers, nextDue), `quickadd` (pure parser), `views` (predicates, sort, visibleTasks), `actions` (addTask, updateTask, setStatus, deleteTask, spawnNext; WP-B reorderTask, project ops), `dom` (el), `render` (render, renderNav, renderTask, renderEdit), `events`, `init`. Keep parser, repeat, views and CSV/ICS builders **pure** (arguments in, value out, `now` injectable) so they can be tested from the console: expose `window.__todoTest = {...}` only when `location.hash === '#test'`.

### Quick-add parser: `parseQuick(text, now, projects)`
Returns `{ text, due, repeat, priority, tags, project, found }` (`due` `""`, `repeat` null, `priority`/`project` null when not found; `found` = list of labels for the preview). Case-insensitive, word-bounded. Each match is removed from a working string; the remainder, whitespace-collapsed and trimmed of leading/trailing `,;:-`, becomes the title. If the title would be empty, return the original text unparsed. A leading `\` disables parsing (backslash removed). Extraction order (matters, because repeat words contain weekday and day words):
1. **Repeat**: `every day|daily`; `every week|weekly`; `every month|monthly`; `every year|yearly|annually`; `every N days|weeks|months|years`; `every other day|week|month|year` (N=2); `every <weekday list>` (`mon|monday`, `tue|tues`, `wed`, `thu|thur|thurs`, `fri`, `sat`, `sun`, joined by `,` `/` `and` `&`) -> weekly with `days`; `every weekday` -> days 1..5; `every weekend` -> 0,6; `every N weeks on <weekday list>`. `on the Nth` (`1st 2nd 3rd 4th..31st`) sets `monthDay` **only when the unit is month** (otherwise left in the title).
2. **Priority**: `high|medium|med|low priority`, `priority high|...`, `!high|!medium|!low` (also `!h !m !l`).
3. **Project**: `@name` or `@"two words"` matched case-insensitively against `projects`; unknown names stay in the title (never auto-create). WP-A passes `[]`, WP-B passes the real list.
4. **Tags**: `#word` (letters, digits, `_`, `-`), lowercased, deduped.
5. **Time**: `5pm`, `5:30pm`, `at 5 pm`, `17:00`, `noon`. Bare `at 5` is NOT parsed.
6. **Date**: `today`, `tomorrow|tmrw|tmr`, `next week` (next Monday), `[next|this|on] <weekday>` (next such day strictly after today), `in N minutes|hours|days|weeks`, ISO `2026-12-14`, `14 dec [2027]`, `dec 14 [2027]` (year omitted: current year, or next if already past).
Filler words immediately before a date/time phrase (`on at by due from`) are consumed with it.
**Resolution**: date without time -> 09:00 (`DEFAULT_TIME`); time without date -> today if still in the future else tomorrow; `in N minutes/hours` ignores default time. Repeat without a date: weekday list -> next matching day; `monthDay` -> next such day strictly after now; otherwise today at the time (default 09:00) if in the future, else tomorrow. An explicit date always wins as the first due (`monthDay` still governs later occurrences). Repeat is dropped if no due can be produced (cannot happen after the rules above).
Examples:
- `Pay rent every month on the 1st, high priority tomorrow 5pm #home` -> text `Pay rent`, repeat `{month,1,monthDay:1}`, priority high, due tomorrow 17:00, tags `[home]`.
- `Gym every mon, wed, fri 7am` -> `{week,1,days:[1,3,5]}`, due next Mon/Wed/Fri 07:00.
- `Water plants every 3 days` -> `{day,3}`, due today 09:00 or tomorrow.
- `Dentist on 14 jan 10:30 !high @health` -> due 14 Jan 10:30, high, project Health if it exists.
- `Review report in 2 hours` -> due now+2h.
**Not supported**: "next month", "end of month", "the day after tomorrow", "every 2nd tuesday", ranges, "until/for N weeks", numeric dates like 12/01, times without am/pm/colon, other languages, durations, multiple dates (first match wins, others stay in the title).
The Options fields apply where the parser found nothing; parsed values win where it did. Preview updates on `input`.

### Views and filters (pure; `now` string `nowStr = toDueStr(now)`, `todayStr = nowStr.slice(0,10)`)
- `isOpen(t)`: `status !== 'done'`.
- today: open and `t.due.slice(0,10) === todayStr`. overdue: open, `t.due` non-empty and `t.due < nowStr`. upcoming: open and `t.due.slice(0,10) > todayStr`. all: open (done tasks go to the Completed section). completed: `status === 'done'`.
- A task due earlier today after its time appears in both Today and Overdue (intended). Undated tasks appear only in All.
- Filters (AND): project (`'*'` any), tag, priority, status (`todo`/`in-progress`), due (`none`, `today`, `next7`: due date within today..today+7, `overdue`).
- Search: lower-cased query split on spaces, every token must be a substring of `text + notes + tags + subtask texts`.
- `matches(t, ui, now)` = view && project && tag && priority && status && due && search. Nav counts use only the view predicate (ignore search/filters/project) so they stay stable.
- Sort of the open list: `priority` mode: priority rank, then due ascending (empty last), then `order`. `manual` mode: `order` only. Done list: `completed` descending, then `order`.
- A 60 s `setInterval` re-renders (counts and overdue colours) only when `editingId` is null and focus is not in an input/textarea/select.

### Flexible repeat: `nextDue(due, rule)` (replaces `nextDue(due, repeat)`)
Keeps the existing contract: next occurrence **strictly after now**, stepped from the original due, time of day preserved, built with `new Date(y, m, d, h, mi)` (DST-safe).
- `unit day`: `base + i*every` days. `unit week` without `days`: `base + 7*every*i` days.
- `unit week` with `days`: walk day by day from base+1; accept a date when its weekday is in `days` and `floor((weekStart(date) - weekStart(base)) / 7 days) % every === 0`, where `weekStart` is Sunday of that week computed with `Date.UTC(y,m,d)` arithmetic (avoids DST); stop at the first accepted date `> now`; cap at 20000 steps (then fall back to `base + 7*every` days).
- `unit month`: for i = 1..: month = baseMonth + i*every; day = `min(rule.monthDay || base.getDate(), daysInMonth)` (the existing clamp, Jan 31 -> Feb 28 -> Mar 31); first candidate `> now` wins. `unit year`: months = `12*every*i` with the same clamp (Feb 29 -> Feb 28).
- Iteration cap 5000 per branch, as today. `repeatLabel(rule)` -> "Daily", "Every 2 weeks", "Mon, Wed, Fri", "Monthly on day 1", "Every 3 months" for badge, preview, CSV.
- `spawnNext(t)` keeps the guard `if (!t.repeat || !t.due || t.spawned) return; t.spawned = true;` then pushes a copy: new id, same text/priority/project/tags/notes, cloned `repeat`, subtasks copied with `done:false` and new ids, status `todo`, `due: nextDue(...)`, `spawned:false`, `order: maxOrder+1`, `created: Date.now()`, `completed: 0`. Called only from `setStatus` when the new status is `done`. Un-doing does not delete the spawn (as today).

### Actions (WP-A creates them; all call sites go through them so WP-C adds undo in one place)
`addTask(fields)`, `updateTask(t, patch)` (re-normalises), `setStatus(t, status)` (sets/clears `completed`, calls `spawnNext`), `deleteTask(id)`. Each ends with `save(); render();`. No inline duplicates of this logic in event handlers. After `render()`, restore focus: before rebuilding, record `data-id` plus control kind (`check|status|prio|edit|del|handle`) of `document.activeElement`, afterwards focus the equivalent element if it still exists (else the next row, else the list container).

### Drag-and-drop and manual order (WP-B)
- Manual order only applies when `ui.sort === 'manual'`; in `priority` mode handles are hidden and a hint says "Switch Sort to Manual to reorder". Rationale: priority sort and hand-ordering cannot both define one list; `order` is still kept for all tasks, so switching modes loses nothing and `order` is the tie-breaker in priority mode.
- Mechanics: HTML5 DnD on the open list. The handle's `mousedown`/`touchstart` sets `li.draggable = true`; `dragstart` stores the id in `dataTransfer` (`setData('text/plain', id)`, `effectAllowed='move'`) and adds `.dragging`; `dragover` on rows calls `preventDefault`, picks before/after by `clientY` vs row midpoint, toggles `.drop-before/.drop-after`; `drop` calls `reorderTask(id, targetId, after)`; `dragend` clears classes and `draggable`. Only rows in `#list` are drop targets.
- `reorderTask(id, targetId, after)`: take the currently visible sorted ids, remove the moved id, find neighbours at the drop slot (`prev`, `next`); new `order` = midpoint of their orders, `prev+1` at the end, `next-1` at the start. If the gap `< 1e-6`, renormalise all tasks (sort by `order`, assign 1..n) and redo. Filters do not matter: the neighbours are in the visible list, hidden tasks keep their relative positions approximately.
- Keyboard alternative (also the touch fallback): the handle is a real `<button aria-label="Reorder <title>. Use Up and Down arrow keys">`; ArrowUp/ArrowDown (or Alt+Up/Down anywhere on the row) calls `reorderTask` with the adjacent visible row, then `render()` + focus restore, and announces "Moved <title> to position 3 of 8" in `#sr-status`. Under `@media (pointer: coarse)` also show explicit ▲ ▼ buttons.

### Undo (WP-C)
Snapshot approach: `pushUndo(label)` stores `JSON.stringify({ tasks, projects })` plus label on `undoStack` (max 10, drop oldest) **before** the mutation. Called in `deleteTask`, `setStatus` when new status is `done` (so the spawned copy is also reverted), project delete, import Replace/Merge, "clear filters" is not undoable. `undo()` pops, parses, re-normalises tasks, saves both keys, renders, announces "Undone: <label>", shows no new toast. Toast text: "Task deleted", "Task completed", etc. Ctrl+Z calls `undo()`. Snapshots are in memory only (lost on reload).

### Import (WP-C)
- File must be `<= 5 MB` and parse as JSON, else error toast and no change. Accepted: a bare array (legacy backup, tasks only) or `{ app:'todo', version:1, tasks:[], projects:[] }`. Unknown `version > 1` is rejected with a message.
- Every task runs through `normalizeTask`; invalid ones are dropped and counted. If the file had entries but none valid, abort. Projects validated (name trimmed/clamped, id string); a task whose project id is unknown is set to `''`.
- A `<dialog>` shows "Found 12 tasks, 3 lists (2 skipped as invalid)" with **Merge**, **Replace everything**, **Cancel**. Replace swaps tasks and projects. Merge: skip a task whose `id` already exists (existing wins), add the rest with `order` = maxOrder+n; merge projects by id, else by case-insensitive name (remap imported tasks' `project`). Toast reports "Imported 10, skipped 2" with Undo. Settings are never imported.
- Export JSON: `{ app:'todo', version:1, exportedAt:ISO, tasks, projects }`, pretty-printed (2 spaces), file `todo-YYYYMMDD.json`, via `Blob` + `URL.createObjectURL` + temporary `<a download>` appended, clicked, removed, URL revoked after 1 s (works on `file://`).

### CSV (WP-C, export only, not re-importable)
Columns: `id,text,status,priority,due,repeat,project,tags,notes,subtasks,created,completed`. `repeat` = `repeatLabel`, `project` = name, `tags` joined by `;`, `subtasks` as `[x] a | [ ] b`, `created/completed` ISO local or empty. `csvCell(v)`: convert to string; if it starts with `=`, `+`, `-`, `@`, tab or CR prefix `'` (spreadsheet formula injection); wrap in `"` and double inner `"` if it contains `,` `"` CR or LF. Rows joined with `\r\n`, file starts with a UTF-8 BOM (`﻿`) so Excel reads accents, MIME `text/csv;charset=utf-8`. Exports all tasks (not just the current view).

### ICS (WP-C)
One `VEVENT` per **open** task with a due date, inside `BEGIN:VCALENDAR / VERSION:2.0 / PRODID:-//ToDo//EN / CALSCALE:GREGORIAN`; lines end `\r\n`.
- `UID:<task.id>@todo.local` (stable, so re-import updates instead of duplicating). `DTSTAMP` = now in UTC `YYYYMMDDTHHMMSSZ`.
- `DTSTART:YYYYMMDDTHHMMSS` **floating local time** (no `Z`, no `TZID`; the event appears at the same wall-clock time in any zone). `DTEND` = start + 30 minutes.
- `SUMMARY`, `DESCRIPTION` (notes, then subtasks as `- [ ] x`), `CATEGORIES` (tags + project name): escape each value `\` -> `\\`, `;` -> `\;`, `,` -> `\,`, newline -> `\n`; `CATEGORIES` escapes each item then joins with `,`. `PRIORITY:1|5|9`. `STATUS:CONFIRMED`.
- `RRULE` from repeat: `FREQ=DAILY|WEEKLY|MONTHLY|YEARLY;INTERVAL=N`, plus `BYDAY=MO,WE,FR` for weekday rules and `BYMONTHDAY=d` for `monthDay`. Known difference: calendars skip months lacking day 29-31, the app clamps; documented in the menu item help text.
- Fold lines longer than 70 characters (conservative for the 75-octet limit with UTF-8) as `CRLF + space`, never splitting a surrogate pair. MIME `text/calendar;charset=utf-8`, file `todo-YYYYMMDD.ics`. If no task qualifies show a toast instead of an empty file.

### Theme, responsive, accessibility (WP-C, but groundwork in WP-A)
- **WP-A must write all colours as CSS custom properties** from the start (`--bg, --surface, --text, --muted, --border, --accent, --danger, --warn, --s-todo, --s-progress, --s-done, --p-high, --p-med, --p-low, --chip-bg ...`) in `:root`, and set `<meta name="color-scheme" content="light dark">`. No hard-coded colours in rules after WP-A.
- WP-C adds the dark palette twice: `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { ... } }` and `:root[data-theme="dark"] { ... }`; `applyTheme()` sets or removes `document.documentElement.dataset.theme`; the setting follows system by default and reacts live to the media query.
- Contrast: body text and chips >= 4.5:1 in both themes (check due red/amber, muted text, select backgrounds); focus ring 2px, 3:1 against adjacent colours.
- Accessibility: one visually hidden `#sr-status` (`aria-live="polite"`) for announcements; **remove `aria-live` from the two `<ul>`s** (full rebuilds are noisy) in WP-A. Landmarks `header/nav/main`; every control labelled; `aria-pressed`/`aria-expanded`/`aria-current` as above; selected row uses roving `tabindex`; dialogs return focus; `@media (prefers-reduced-motion: reduce)` disables transitions; touch targets >= 44px under `(pointer: coarse)`.
- Responsive: single column <720px, nav strip, toolbar wraps, row controls wrap under the title, inputs `font-size >= 16px` (prevents iOS zoom), toast clears the safe area.

## 4. Work packages (sequential, same file, separate agents)

Every package starts by reading CLAUDE.md, this file and the current index.html, and ends by updating CLAUDE.md (architecture notes) and ticking its checklist. Never rewrite working code from an earlier package; extend it.

### WP-A: Feature 3 (views, search, filters, quick-add, shortcuts) + whole data model
Do:
1. Update PLAN.md/CLAUDE.md scope. Restructure CSS to variables (light palette only), add `.app` grid/header/sidebar markup and the code banners listed in section 3.
2. Implement the **full** data model: `normalizeTask`, new `load()`, projects/settings load+save (projects stay empty and the Lists/Tags UI is absent), `repeat` object conversion, `created/completed/order` fields, new `nextDue`/`spawnNext`/`repeatLabel` with all rule shapes, and `addTask/updateTask/setStatus/deleteTask`. Repeat UI in WP-A: select with Never/Daily/Weekly/Monthly/Yearly plus a read-only "Custom: <label>" option shown only when the rule is custom (selecting it keeps the rule untouched), so quick-add can create custom rules before the full editor exists.
3. Views nav with counts, view persisted in settings, search box, filter toolbar (priority/status/due), result note, section visibility per view, `visibleTasks()`, comparator including `order`, empty-state messages per view.
4. Quick-add input + options row + preview chips + `parseQuick` (project/@ support coded but fed `[]`; tags parsed and stored, shown as chips).
5. Complete checkbox in the row, `selectedId` + roving tabindex, shortcuts `n / 1-5 j k x e Delete ?` and the shortcuts dialog, `#sr-status`, focus restoration after render, `#test` hook.
Leave for the next packages: `data-id` on every `li`, a `renderEdit(t)` function split out of `renderTask`, row built from small helper functions (`rowMeta`, `rowControls`) so WP-B can add chips/handle without touching the rest, an empty `<div id="sidebar-lists">` and `<div id="sidebar-tags">` in the nav, an empty `#toast` container, `#sr-status`, `pushUndo` NOT yet present (WP-C adds it inside the four actions).
Avoid: hard-coded colours, inline duplicates of status/delete logic, `innerHTML`, putting parser code that touches the DOM, relying on array position for ordering.

### WP-B: Feature 4 (projects, tags UI, subtasks, notes, drag-and-drop, flexible repeat editor)
Do: `todo.projects.v1` CRUD with sidebar Lists section, project select in add options/edit panel, `ui.project` filter and counts, rename and delete (delete moves tasks to Inbox after `confirm`/dialog); Tags sidebar section and chip click filter, tag input in add options and edit panel, `clear filters` includes tag; notes textarea and expandable `.details`; subtasks editor + checklist + progress badge; spawn copies subtasks unticked (already coded); full repeat editor in add options and edit panel (Custom N/unit/weekday/monthDay) replacing the WP-A stopgap; Sort select (`priority`/`manual`), handles, HTML5 DnD, keyboard reorder, `reorderTask`, `order` assignment for new tasks (`maxOrder+1`) and renormalisation; feed real `projects` to `parseQuick`.
Leave for WP-C: all deletes still via `deleteTask`/`deleteProject` functions, all state changes via actions, no new hard-coded colours (use variables, add new variables to `:root`), edit panel and details built from helper functions, toast container and `#sr-status` used for reorder announcements.
Avoid: changing task field shapes (only use what WP-A migrates), per-row listeners that capture stale tasks after re-render (look the task up by id), nested forms, altering `parseQuick` signature.

### WP-C: Feature 5 (polish)
Do: dark palette + theme toggle and setting; responsive pass (breakpoints, touch targets, nav strip); accessibility audit and fixes (contrast, labels, aria, focus order, reduced motion, dialog focus return); toast + `pushUndo/undo` wired into `deleteTask`, `setStatus(done)`, `deleteProject`, import, plus Ctrl+Z; header menu; JSON export/import with dialog; CSV export; ICS download; storage-failure warning; final cleanup (remove dead code, confirm section banners, update CLAUDE.md and PLAN.md with the final architecture and the PWA note below).
Avoid: new data fields, changing storage keys, touching `parseQuick`/`nextDue` behaviour (bug fixes only, with a test), adding network calls or external assets.

### PWA: not built (explicit)
A service worker must be a separate JS file served over `http(s)://` (or `localhost`); it cannot be inlined, and it does not run from `file://`. A web app manifest and install prompt likewise need a served `manifest.json` (a `data:` URL manifest is unreliable) and 192/512 px PNG icons. Later work would need: a static host (e.g. GitHub Pages, Netlify, any HTTPS server), `manifest.json`, icons, `sw.js` with a versioned cache and update flow (precache `index.html`, cache-first, bump version on each release), `<link rel="manifest">`, a theme-colour meta tag, and testing on a real http origin. Starting local servers is blocked in this environment, so it cannot be verified here. The offline-first design (localStorage, no network calls) means the app code needs no change for it.

## 5. Test checklists (manual in the browser, plus console logic tests at `index.html#test`)

### WP-A
- Load a pre-seeded old-format `todo.tasks.v1` (no `order/tags/...`, `repeat:'weekly'`): loads, no console errors, `repeat` becomes `{week,1}`, order follows array order, nothing lost.
- Corrupt data (`"x"`, `[1,null,{}]`) -> empty list, no crash. Non-string `text` dropped.
- Views: set tasks due yesterday, today earlier/later, tomorrow, none, done; check Today/Upcoming/Overdue/All/Completed contents and counts; a task due earlier today is in both Today and Overdue. Reload remembers the view.
- Search: matches text, tags; case-insensitive; multi-word AND; Esc clears; `/` focuses.
- Filters combine (priority + status + due); Clear filters resets; result note counts correct; empty-state text per view.
- `parseQuick` console tests with a fixed `now` (a Wednesday): every example in section 3; `every other week`; `every weekday`; `every 2 weeks on mon`; `on the 31st` with monthly; unknown `@x` stays in title; `\`-prefix disables; title-only-parse falls back to the original text; `5` without am/pm ignored; 12am/12pm edge; past ISO date accepted as overdue.
- Preview chips match what is saved; Options fields apply when nothing parsed; HTML text `<b>&` still plain text.
- `nextDue` console tests: daily; every 3 days; every 2 weeks; Mon/Wed/Fri skipping to next valid day and across week boundary with `every:2`; monthly Jan 31 -> Feb 28/29 -> Mar 31; `monthDay:1` from tomorrow; yearly Feb 29; several intervals overdue yields one future date; DST change weeks keep the same wall-clock time.
- Complete via checkbox, status select and `x`: spawns exactly one next task; done -> todo -> done does not spawn again; non-repeating spawns nothing.
- Shortcuts do nothing while typing in inputs; `?` opens/closes dialog; focus stays on the same control after status change.

### WP-B
- Create/rename/delete list; deleting moves tasks to Inbox; names unique case-insensitively; Inbox/All lists counts; list + view + tag + search combine; reload keeps selected list; task with dangling project id loads into Inbox.
- Tags: add/edit with `#Home, home` -> one tag `home`; chip click filters; sidebar counts; removal updates.
- Notes: multi-line preserved, rendered as text (`<script>` stays text), expand/collapse with aria-expanded.
- Subtasks: add/tick/remove, progress badge, Enter adds, limit 100; completing a recurring task copies subtasks unticked.
- Repeat editor: every 2 weeks, Mon/Wed/Fri, monthly on day 31, clear due disables and resets repeat; editing an existing custom rule round-trips; quick-add custom rule shows the same in the editor.
- Drag and drop: reorder in manual mode, drop first/last, drop onto itself no-op, order survives reload, hidden/filtered rows ignored, switching to Priority mode ignores order but returns to it intact; handles hidden in priority mode; cannot drag done items.
- Keyboard reorder via handle arrows and Alt+Up/Down with `#sr-status` announcement; repeated moves trigger renormalisation without visible jumps.
- `@project` and `#tag` in quick-add land in the right place.

### WP-C
- Theme: System follows OS change live; manual Light/Dark persists; no flash of wrong theme worse than a frame; contrast spot-checks (due red/amber, muted text, chips, selects, focus ring) in both themes.
- Responsive at 360, 600, 768, 1024 px: no horizontal scroll, nav strip works, controls reachable, touch targets 44px, toast visible.
- Accessibility: complete flow with keyboard only; screen-reader labels for every control; dialogs trap/return focus; `#sr-status` announces completion, delete, reorder, filter counts; reduced motion respected; zoom 200% usable.
- Undo: delete, complete (spawn also reverted), delete list, import Replace; toast timer pauses on hover; Ctrl+Z multiple levels; stack cap 10; reload clears undo.
- JSON: export then Replace-import on an empty profile gives identical tasks/projects; Merge skips existing ids and remaps project by name; invalid JSON, wrong shape, huge file, `version: 2` rejected with no change; legacy bare array imports.
- CSV: open in Excel/LibreOffice: accents correct, commas/quotes/newlines in text and notes intact, `=cmd` cell neutralised; headers right.
- ICS: import into Outlook/Google/Apple: correct local time, repeat shown, special characters (`, ; \` and newline) preserved, long lines folded, re-import does not duplicate (UID), done and undated tasks omitted.
- localStorage full/blocked: warning toast, app still usable in memory.
- Full regression of WP-A and WP-B lists.

## 6. Risks and out-of-scope

Risks:
- Single-file growth (likely 2000+ lines): mitigate with banners, pure functions, helper-based rendering; each agent re-reads the whole file first.
- Full re-render on every change drops focus/scroll/IME input: mitigated by focus restore, no render while typing in search (search re-renders only the lists, not the form), and no render on the 60 s tick during editing.
- `repeat` type change breaks downgrade and any external reader of the old format; documented. Import of old backups works via `normalizeTask`.
- Parser ambiguity and surprise (e.g. "Monday" in a title becomes a date): mitigated by the live preview, `\` escape, and the Options fields; keep grammar small.
- Floating-point `order` drift: renormalise at gap < 1e-6.
- HTML5 DnD is unsupported on most touch browsers: keyboard/button fallback.
- `<dialog>` needs a modern browser (acceptable); localStorage ~5 MB limit (notes and 100 subtasks per task could grow data; limits above, quota warning in WP-C).
- Timezone/DST: all due logic is wall-clock local; ICS is floating, so a device traveling across zones moves meaning; accepted.
- Undo snapshots store whole datasets in memory (10 levels, small data: acceptable).
- Month clamp differs from ICS RRULE semantics (noted).
- No automated tests exist: the `#test` hook and the console checklists are the safety net; the browser testing tools may be limited (no local servers; open the file directly).

Out of scope: PWA/service worker/offline install (see above), cloud sync/accounts, notifications/reminders, natural-language beyond the grammar, auto-creating projects from quick-add, nested projects or subtask nesting, subtask drag ordering, per-subtask due dates, attachments, sharing/collaboration, CSV import, `.ics` import, "skip this occurrence", "repeat until", localisation/i18n, drag-and-drop between lists, bulk select/edit, undo of edits (only delete, complete, list delete, import), persistent undo, printing, themes beyond light/dark.
