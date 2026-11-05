# Architecture

## High-level flow

1. Telegram Trigger receives a user message.
2. A Switch node routes the incoming command to the corresponding feature branch.
3. Feature branches use Google Sheets nodes to read or update the `TASKS` spreadsheet.
4. JavaScript Code nodes parse inputs, validate dates, identify duplicates, and format responses.
5. Telegram nodes return the result to the user.
6. A separate Schedule Trigger starts the daily reminder branch at 8:00 AM, using the workflow timezone `Asia/Kolkata`.

## Main components

- **Telegram Trigger:** entry point for interactive commands.
- **Switch routing:** dispatches commands to feature branches.
- **Google Sheets:** persistent storage for `NO`, `TASK`, and `DEADLINE`.
- **JavaScript Code:** task parsing, validation, filtering and message formatting.
- **Schedule Trigger:** starts the daily reminder independently of user messages.

## Data flow

```mermaid
flowchart TD
  A[Telegram message] --> B[Telegram Trigger]
  B --> C[Switch]
  C --> D[Feature branch]
  D --> E[Google Sheets read/write]
  E --> F[JavaScript processing]
  F --> G[Telegram response]
  H[Schedule Trigger - 08:00 IST] --> I[Read pending tasks]
  I --> J[Build reminder]
  J --> K[Telegram reminder]
```

The workflow export is provided as a sanitized copy. See `setup-guide.md` before importing it.
