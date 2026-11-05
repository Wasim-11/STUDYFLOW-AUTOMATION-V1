# Testing Report

## Reported test results

The project owner reported 16 simulated scenarios passing without errors. The scenarios were run against the real `TASKS` sheet for reads, while add/delete/clear operations and Telegram messages were simulated. The report states that the spreadsheet and Telegram chat were not changed by those simulations.

| Area | Reported scenario | Result |
|---|---|---|
| Menu | `hi` | Menu shown |
| Display | `1` | Lists three tasks with deadlines |
| Add prompt | `2` | Requests task details |
| Add valid task | Valid task details | Simulated add passed |
| Duplicate prevention | Existing task number | Duplicate warning |
| Deadline validation | Invalid calendar date | Invalid deadline warning |
| Input validation | Malformed task details | Invalid format warning |
| Delete prompt | Delete option | Shows task numbers |
| Delete existing task | Existing number | Matching row identified for deletion |
| Delete missing task | Unknown number | Task-not-found response |
| Clear all | Clear option | Simulated clear and confirmation |
| End | `end` | Goodbye response |
| Date-filter prompt | Date-filter option | Requests date |
| Date filter valid | Valid date | Matching tasks displayed |
| Date filter invalid | Invalid date | Invalid-date warning |
| Daily reminder | Scheduled execution | Reminder text generated |

## Not yet verified

The original test report identified these untested cases:

- Empty-sheet response for the display branch.
- Empty-sheet response for the clear-all branch.
- Empty-sheet version of the daily reminder.
- Actual Telegram delivery to the live chat.

## Interpretation

These are owner-reported simulation results, not an independently reproduced test run. Complete live end-to-end testing after reconnecting credentials and configuring the placeholders.
