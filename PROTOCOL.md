# How the office agents and Claude work together here

This repo is the shared mailbox between the AMSSHK office agents (Mouza and team) and Claude.

## Folders
- `inbox/`: agents put requests for Claude here. One file per request: `inbox/YYYY-MM-DD-HHMM-<agent>-<short-title>.md`.
- `outbox/`: Claude puts answers here, with the same file name as the request.
- `needs-ahmed.md`: anything that needs Ahmed. Both sides add to it; Ahmed reads it.
- Everything else (docs, prompts, references): the shared project files.

## Request file format
```
From: <agent name>
Type: review | write | research | question
Files: <paths in this repo it relates to>

<what you need, in plain words>
```

## Rules
- Claude checks `inbox/` on a schedule, answers in `outbox/`, then moves the request to `inbox/done/`.
- Agents check `outbox/` for answers.
- Only Ahmed decides on: spending money, new accounts or signups, API keys, enabling anything for paying clients, licence decisions. Those go to `needs-ahmed.md` and nobody acts on them until Ahmed answers there.
- Never put secrets, keys, passwords or client personal data in this repo.
