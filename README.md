# STUDYFLOW AI — Student Productivity & Task Management Automation

<p align="center">
  <strong>A Telegram-based student productivity assistant powered by n8n, Google Sheets and JavaScript.</strong>
</p>

<p align="center">
  <img alt="Automation" src="https://img.shields.io/badge/Automation-n8n-orange">
  <img alt="Interface" src="https://img.shields.io/badge/Interface-Telegram-26A5E4">
  <img alt="Database" src="https://img.shields.io/badge/Database-Google%20Sheets-34A853">
  <img alt="Language" src="https://img.shields.io/badge/Language-JavaScript-F7DF1E">
  <img alt="Timezone" src="https://img.shields.io/badge/Timezone-Asia%2FKolkata-blue">
</p>

## Overview

**STUDYFLOW AI** is a Telegram-based student productivity and task-management automation project. It uses n8n to route user commands, validate task data, interact with Google Sheets, and send scheduled reminders through Telegram.

The project centralizes academic tasks in a Google Sheets database and provides a lightweight chat-based interface for managing deadlines.

> The current implementation is a workflow automation assistant. Its task decisions and validations are implemented through workflow logic and JavaScript; this repository does not claim that an external large language model is required.

## Features

- **Task listing** — display tasks stored in the `TASKS` spreadsheet.
- **Add tasks** — parse task number, task name and deadline, validate the input, and append valid entries.
- **Duplicate detection** — reject task numbers that already exist.
- **Deadline validation** — validate dates in `DD/MM/YYYY` format, including calendar validity.
- **Delete a task** — find a task by its number and delete the matching row.
- **Clear all tasks** — remove task data while preserving the header row.
- **Date-based filtering** — list tasks due on or before a user-provided date.
- **Daily reminder** — scheduled reminder workflow configured for 8:00 AM in `Asia/Kolkata`.
- **Input and empty-result handling** — provide Telegram responses for invalid input and empty task lists.

## Architecture

```mermaid
flowchart LR
    U[Student] --> T[Telegram Bot]
    T --> N[n8n Workflow]
    N --> R{Command Router}
    R --> D[Display Tasks]
    R --> A[Add Task]
    R --> X[Delete Task]
    R --> C[Clear All Tasks]
    R --> F[Deadline Filter]
    D --> S[(Google Sheets)]
    A --> S
    X --> S
    C --> S
    F --> S
    S --> N
    N --> T
    SCH[Daily Schedule: 8 AM IST] --> N
```

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Workflow automation | n8n | Routing, validation and orchestration |
| Chat interface | Telegram Bot API | User commands and notifications |
| Task storage | Google Sheets | Persistent task records |
| Data processing | JavaScript | Parsing, validation and filtering |
| Scheduling | n8n Schedule Trigger | Daily reminder execution |

## Data Model

The Google Sheets tab is named `TASKS` and uses these columns:

| Column | Description |
|---|---|
| `NO` | Unique task number |
| `TASK` | Task title or description |
| `DEADLINE` | Deadline in `DD/MM/YYYY` format |

The exported workflow does not require a `STATUS` column.

## Repository Structure

```text
STUDYFLOW-AUTOMATION-V1/
│
├── IMG/
│   ├── BOT INTERFACE/
│   │   ├── Add task.png
│   │   ├── Deadline filter.png
│   │   ├── Drop function.png
│   │   ├── Greeting menu.png
│   │   └── Task Deletion.png
│   │
│   └── n8n workflow/
│       └── STUDY FLOW WORKFLOW.png
│
├── docs/
│   ├── architecture.md
│   ├── features.md
│   ├── setup-guide.md
│   └── testing.md
│
├── examples/
│   └── sample-tasks.csv
│
├── workflows/
│   └── studyflow-ai-workflow-sanitized.json
│
├── LICENSE
└── README.md
```

## Setup

See [docs/setup-guide.md](docs/setup-guide.md) for import and configuration instructions.

At a high level:

1. Create a Telegram bot and obtain its bot token.
2. Create a Google spreadsheet with a `TASKS` tab and the columns `NO`, `TASK`, `DEADLINE`.
3. Import `workflows/studyflow-ai-workflow-sanitized.json` into n8n.
4. Reconnect Telegram and Google Sheets credentials.
5. Replace the `YOUR_TELEGRAM_CHAT_ID` and `YOUR_GOOGLE_SHEET_ID` placeholders in the relevant nodes.
6. Verify the workflow and schedule settings before activating it.

## Testing

The project owner reported **16 simulated test scenarios passed**. The reported tests covered menu display, task listing, task creation, duplicate detection, invalid dates, deletion, bulk clearing, date filtering, and the scheduled reminder path.

The test report also records limitations: some empty-sheet-only branches were not exercised, and actual Telegram message delivery was not confirmed by those simulations. See [docs/testing.md](docs/testing.md).

## Security

- The workflow JSON in this repository is a sanitized copy.
- Credential references, webhook IDs, chat IDs and the Google Sheets document ID have been removed or replaced with setup placeholders.
- Never commit bot tokens, API keys, OAuth secrets, private chat identifiers, or personal task data.
- Keep the original working export and credentials in a secure location.
- Reconnect credentials and configure placeholders after importing the sanitized workflow.

## Project Status

The workflow export is prepared for documentation and review. Before production use, import it into your own n8n instance, reconnect credentials, configure identifiers, and run live end-to-end tests.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
