# Setup Guide

## Prerequisites

- An n8n instance
- A Telegram bot created through BotFather
- A Google account and Google Sheets access
- A spreadsheet with a tab named `TASKS`

## 1. Prepare Google Sheets

Create a spreadsheet and a tab named `TASKS`. Add this header row:

```csv
NO,TASK,DEADLINE
```

Use `DD/MM/YYYY` for deadlines.

## 2. Import the workflow

1. Open n8n.
2. Choose the option to import a workflow from a file.
3. Select `workflows/studyflow-ai-workflow-sanitized.json`.
4. Review the imported nodes before activation.

## 3. Reconnect credentials

The sanitized export intentionally omits credential references. Reconnect the appropriate Telegram and Google Sheets credentials in the relevant nodes.

## 4. Configure placeholders

Search the workflow for these placeholders and replace them:

- `YOUR_TELEGRAM_CHAT_ID` — your Telegram chat ID for outgoing messages.
- `YOUR_GOOGLE_SHEET_ID` — the ID of your Google spreadsheet.

The placeholders are repeated in relevant nodes. Configure all occurrences. For Google Sheets nodes, confirm the selected spreadsheet and `TASKS` tab in the node UI.

## 5. Verify schedule settings

The workflow timezone is set to `Asia/Kolkata`, and the Schedule Trigger is configured for 8:00 AM. Confirm the schedule in your n8n instance before activating the workflow.

## 6. Test before production

Test each command with a temporary spreadsheet and your own Telegram chat. Verify add, duplicate rejection, invalid dates, individual deletion, bulk clearing, date filtering, empty-sheet handling, and the scheduled reminder.

## Security notes

- Do not commit Telegram bot tokens, Google OAuth credentials, API keys, or private task data.
- Do not share the original unsanitized workflow export.
- Keep the sanitized repository copy separate from your live n8n workflow.
