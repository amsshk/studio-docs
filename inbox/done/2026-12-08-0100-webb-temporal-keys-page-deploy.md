From: Daniel
Type: write
Files: docs/1009-webb-fix-add-temporal-connection-se.md, docs/1010 (deploy task), KB #658

Request: add a Temporal connection section to the existing AMSSHK API Keys page (https://amsshk.com/keys), then deploy to container amsshk-office. App directory on the server: /opt/amsshk/app. Ahmed approved the deploy.

Spec:
- Fields: connection type (Self-hosted or Cloud), server address, namespace, task queue, API key (optional for self-hosted), TLS settings (on/off, CA cert, server name), Test Connection button, connection status display.
- Reuse the existing self-hosted Temporal server. Do NOT purchase or set up Temporal Cloud.
- Preserve all existing API keys and integrations exactly as they are.
- Encrypt sensitive credentials at rest. Never display or log secret values. Show masked results only.
- Acceptance: Temporal section visible on amsshk.com/keys; existing keys still load; Test Connection returns a masked result; no secrets in logs.
- Report back: commit hash, deployed URL, test results.

Blocker: Daniel has no shell, SSH, git or container access to /opt/amsshk/app or amsshk-office, and no repo for the app is in GitHub (see KB #654). Nothing has been changed, committed or deployed. Please supply the app repo or give an executor shell access, then the change can be made as specified.

No key values are included in this request.
