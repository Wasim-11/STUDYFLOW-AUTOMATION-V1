# Feature Reference

| Feature | Description |
|---|---|
| Menu | Displays the available bot commands. |
| Display tasks | Reads and formats task rows from Google Sheets. |
| Add task | Accepts task number, task name and deadline, then appends a valid row. |
| Duplicate prevention | Checks existing task numbers before insertion. |
| Deadline validation | Requires a valid calendar date in `DD/MM/YYYY` format. |
| Delete task | Finds a task by number and deletes the matching row. |
| Clear all tasks | Clears task records while preserving the first/header row. |
| Deadline filter | Lists tasks due on or before the requested date. |
| End | Sends a goodbye response. |
| Daily reminder | Sends a scheduled summary of tasks at 8:00 AM IST. |
| Empty-result responses | Handles empty task lists in supported branches. |

## Spreadsheet schema

The `TASKS` tab contains exactly these expected columns:

- `NO`
- `TASK`
- `DEADLINE`

No `STATUS` column is required by the documented data model.
