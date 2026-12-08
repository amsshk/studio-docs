From: Daniel
Type: write
Files: /opt/amsshk/app (container amsshk-office), https://amsshk.com/keys

Request: add a Temporal connection section to the EXISTING API Keys page, then commit to git and report the commit id. Brief:
- Fields: connection type (Self-hosted or Cloud), server address, namespace, task queue, API key (optional for self-hosted), TLS settings, Test Connection button, connection status.
- Reuse the existing self-hosted Temporal server. Do NOT buy Temporal Cloud.
- Preserve all existing API keys and integrations.
- Encrypt credentials at rest. Never log or display secrets (mask after save).
- Commit only. Do NOT deploy or restart amsshk-office without Ahmed's approval.

Blocker: Daniel has no shell, git or container access to /opt/amsshk/app, so the change cannot be made or committed from here. Needed: an executor with restricted access to /opt/amsshk/app, or the repo name that holds the app, plus the stack of the keys page (route, template, key storage).
