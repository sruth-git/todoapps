# Plan: Due date/time and recurring tasks

Status: **implemented (historical record).** Superseded in part by PLAN-features-3-5.md: `repeat` is now a rule object, not `none|daily|weekly|monthly`; the "no due dates" scope line was lifted. The current spec is PLAN.md and CLAUDE.md. Original text: This extends [PLAN.md](PLAN.md), whose confirmed scope says "no due dates". Approving this plan means updating that line (and the matching line in CLAUDE.md) as part of the work.

## Feature 1: End date/time with a calendar picker

**What the user sees**
- The add form gets a "Due" field using `<input type="datetime-local">`, which gives the browser's native calendar and time picker. No library needed. It is optional.
- Each task row shows the due date/time as a small label (e.g. "Due 14 Dec, 17:00") and can be changed or cleared when editing.
- Overdue open tasks (due < now, status not Done) get a red label. Tasks due within 24 hours get an amber label.

**Data model**
- Add `due`: a local-time string `"YYYY-MM-DDTHH:mm"`, or `""` for none. Stored exactly as the input produces it, so there is no timezone conversion bug.
- Migration in `load()`: missing or invalid `due` becomes `""`. No storage key bump needed.

**Code changes (index.html)**
1. Add the `due` input to `#add-form`; include it in the submit handler; reset it after adding.
2. `renderTask`: show a due label; the inline edit row gets a `datetime-local` input; `commit` saves text and due together.
3. Helper `parseDue(str)` returns a `Date` (manual split into parts, so it is always local time). Helper `formatDue(str)` uses `toLocaleString`.
4. CSS: `.due`, `.due.overdue`, `.due.soon`.
5. Sorting: keep High to Low priority, then soonest due first within each priority (tasks with no due go last). Done list stays unsorted.
6. Task text and the due label are built with `el()` as text nodes (no `innerHTML`).

**Open question:** date + time, or date only? Default here is date + time as you asked ("end datetime"). Switching to `type="date"` later is a one-line change.

## Feature 2: Recurring tasks

**What the user sees**
- A "Repeat" dropdown next to Due: **Never / Daily / Weekly / Monthly** (Yearly optional).
- Repeat needs a due date, so the dropdown is disabled until one is set.
- Recurring tasks show a small "repeats weekly" badge.

**Behaviour (recommended: spawn the next one)**
- When a recurring task is marked **Done**, it moves to Completed as normal and a **new** task is created with the same text, priority and repeat, status To do, and the due date advanced by one interval.
- Why spawn rather than reset in place: Completed keeps a true history, and each occurrence has its own due date.

**Edge cases to handle**
- Monthly on the 29th to 31st: clamp to the last day of the shorter month (Jan 31 to Feb 28), then return to the original day number where possible.
- Completed late: advance from the old due date repeatedly until the next due is in the future, so one finished-late task does not spawn a pile of overdue ones.
- Double spawn: moving Done back to To do and to Done again must not create a second copy. Set `spawned: true` on the completed task (or reuse a `nextId`) and skip if already set. Un-doing a Done does not delete the spawned copy (documented, simple).
- Deleting a recurring task deletes only that occurrence. Stopping the series = set Repeat to Never before completing.

**Data model**
- Add `repeat`: `none` | `daily` | `weekly` | `monthly`, default `none`.
- Add `spawned`: boolean, default `false`.
- Migration in `load()`: invalid `repeat` becomes `none`; missing `spawned` becomes `false`.
- Final shape: `{ id, text, status, priority, due, repeat, spawned }`.

**Code changes**
1. `REPEATS` constant and Repeat `<select>` in the add form and edit row (disable when no due).
2. `nextDue(due, repeat)` helper with the clamping and catch-up rules above.
3. In the status-change handler: on a change to `done`, if `repeat !== 'none' && due && !spawned`, push the new task, set `spawned = true`, then `save(); render();` as usual.
4. Badge styling.

## Suggested extras (not in scope unless you say so)

Recommended, small, and closely tied to these two features:
1. **Quick-pick buttons** next to the due field: Today, Tomorrow, Next week.
2. **Overdue/soon highlighting and due-date sorting** (already included above).
3. **"Repeat until" end date** so a series can stop on its own. Without it, a series runs until you stop it by hand.
4. **Export/import JSON backup.** Due dates and recurring series raise the cost of losing `localStorage`, and PLAN.md already lists that as the main trade-off.

Worth considering later:
5. Custom intervals ("every 2 weeks") and weekday picks ("Mon, Wed, Fri").
6. A "Skip this occurrence" button on recurring tasks.
7. A filter or toggle: All / Overdue / Due today.
8. Browser notifications for due tasks. They only fire while the page is open, so the value is limited without a backend.
9. Undo for delete (a toast with Undo for a few seconds).
10. "Add to calendar" `.ics` download for a task with a due date.

## Implementation order
1. Update PLAN.md and CLAUDE.md scope and data model text.
2. Feature 1: data model + migration, add form, row label, edit row, sorting, styles.
3. Feature 2: data model + migration, Repeat select, `nextDue`, spawn on Done, badge.
4. Manual browser tests (below).

## Test checklist (manual, in the browser)
- Add a task with and without a due date; reload; values persist.
- Edit and clear the due date; the label updates.
- Past due shows red, due within 24 hours shows amber, Done tasks show no warning.
- Sorting: same priority, sooner due appears first; no due goes last.
- Old saved data (tasks without `due`/`repeat`) loads with no errors.
- Daily, weekly and monthly repeat: mark Done, a new task appears with the right next due date.
- Monthly Jan 31, then Feb 28/29, then Mar 31.
- Complete a task that is several intervals overdue: one new task, due in the future.
- Done, back to To do, Done again: no duplicate spawn.
- Repeat is disabled with no due date; clearing the due date resets Repeat to Never.
- Task text containing `<b>` and `&` still renders as plain text.
