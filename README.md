# To-Do

A personal to-do list in a single file. No install, no account, no server.

## Open it
Double-click `index.html` (or drag it into a browser). It works offline.

## Tour

**Views** (sidebar, or keys 1-5): Today, Upcoming, Overdue, All, Completed. Counts update live. A task due earlier today appears in both Today and Overdue. Tasks without a date appear only in All. Open tasks are sorted by priority, then soonest due; completed tasks are listed separately, newest first.

**Search and filters:** search box (press `/`) matches text, notes, tags and subtasks. Filters for priority, status and due (No date, Today, Next 7 days, Overdue). Click a tag or list in the sidebar to filter by it. "Clear filters" resets them.

**Quick-add:** type a sentence in the add box; a preview shows what was understood. Examples:
- `Call mum tomorrow 5pm #family`
- `Pay rent every month on the 1st high priority`
- `Gym every mon, wed, fri 7am`
- `Water plants every 3 days`
- `Dentist on 14 jan 10:30 !high @Health` (the list must already exist)
- `Review report in 2 hours`

Understood: `today`, `tomorrow`, `next week` (next Monday), weekday names (`fri`, `next fri`), `in N minutes/hours/days/weeks`, `2026-12-14`, `14 dec`, `dec 14` (optional year), times like `5pm`, `5:30pm`, `17:00`, `noon`; repeats `daily/weekly/monthly/yearly`, `every day/week/month/year`, `every 3 days`, `every other week`, `every mon, wed`, `every weekday`, `every weekend`, `every 2 weeks on tue`, and `on the 15th` for monthly; priority `!high !medium !low` (or `!h !m !l`) and `high priority`; `#tag`; `@list`. A date without a time becomes 09:00. Not understood: "next month", "end of month", numeric dates like 12/01, a bare `at 5`. Start the text with `\` to turn parsing off. Use the Options button for priority, due, repeat, list, tags and notes fields.

**Tasks:** each row has a checkbox, status and priority dropdowns, Edit and Delete. Expand a row (arrow) to see notes and tick subtasks. Edit lets you change everything, including a full repeat rule (every N days/weeks/months/years, chosen weekdays, day of month). Repeat needs a due date. When you complete a repeating task, the next one is created automatically.

**Lists, tags, subtasks, notes:** create lists with "+ New list" (rename or delete on the active list; deleting a list moves its tasks to Inbox). Tags are free labels (`#home`); subtasks are a checklist per task; notes are free text.

**Reordering:** set Sort to Manual, then drag a row by its handle, or press Alt+Up / Alt+Down on a selected row.

**Undo:** after delete, complete, list delete or import, press Undo in the toast (shown for about 6 seconds) or Ctrl+Z (outside text fields). The last 10 actions are kept until you reload the page. Plain edits and reordering are not undoable.

**Import / export** (menu button at top right): export JSON (full backup), CSV (spreadsheet, not re-importable), calendar `.ics` (open tasks that have a due date; repeats included). Import JSON asks whether to merge into or replace your current data (replace is undoable); files over 5 MB are refused.

**Dark mode:** theme button cycles System, Light, Dark.

**Keyboard shortcuts** (when not typing in a field; press `?` for the list):

| Key | Action |
|---|---|
| n | New task (focus quick-add) |
| / | Search |
| 1 - 5 | Today, Upcoming, Overdue, All, Completed |
| j / k (or arrows) | Next / previous task |
| x | Complete or reopen selected task |
| e | Edit selected task |
| Delete | Delete selected task |
| Esc | Clear search / cancel edit |
| Alt + Up / Down | Move task (Manual sort) |
| Ctrl + Z | Undo |
| ? | Help |

## Your data
Stored in your browser's `localStorage` (keys `todo.tasks.v1`, `todo.projects.v1`, `todo.settings.v1`) for this file's location. Nothing is sent anywhere; the app makes no network requests.
- It is per browser, per device, and per address: opening the file from a different folder or in another browser shows an empty list.
- Clearing site data, or a private/incognito window, erases or hides it. If saving fails the app shows a "Could not save" warning.
- **Back up / move:** menu > Export JSON; in the other browser open the app, menu > Import JSON, choose Merge or Replace.

## Browser support
Needs a current browser with `<dialog>` support (recent Chrome, Edge, Firefox, Safari). Some browsers restrict `localStorage` for `file://` pages; if your list does not survive a reload, serve the folder from a local web server instead. Drag-and-drop is mouse-oriented; the keyboard alternative is Alt+Up/Down.

## Not built
- Cloud sync or multi-device use (would need a backend; export/import is the workaround).
- Notifications or reminders (the app cannot alert you while closed; use the `.ics` export to get calendar alerts).
- PWA install (would need a manifest, icons, a service worker and an https or localhost origin).
- Sharing or multiple users; re-importing CSV or ICS; natural-language dates beyond those listed above.
