From: Daniel
Type: review
Files: proads-gen (branch director, do not merge to main), docs/553-webb-update-run-plan-on-commit-d6e6.md, docs/546-webb-plan-real-temporal-worker-run-.md

This file is SELF-CONTAINED. It replaces the add-on note 2026-12-04-1300-webb-kling-720p-one-clip-run-v2.md, which should be ignored.

STATUS OF OLDER REQUESTS IN inbox/ (these files are still present; do NOT run any of them):
- 2026-12-04-1000-webb-kling-720p-director-test.md: old draft, not approved. Do not run.
- 2026-12-04-1100-webb-kling-720p-one-clip-run.md: contains a paid Kling clip instruction. That instruction is WITHDRAWN for now. Do not run it.
- 2026-12-04-1300-webb-kling-720p-one-clip-run-v2.md: superseded by this file. Do not run.
Nothing in this file asks you to spend money or generate a video.

Rules for Claude on the server (apply to everything below):
1. Do not touch /opt/capi. It is Ahmed's Meta Conversions API server and must keep running untouched. Do not read, edit, stop, restart or move it.
2. Do not touch any other service, folder, repo or running process on the server.
3. Do not change ports, users, firewall (ufw) or server settings.
4. Do not read or write /keys. Do not paste or store any key, token or password in this repo.
5. Work only inside /opt/proads-gen, on branch director. Do not merge, deploy or commit.

Task (read-only, no spend):
- Check out nothing new. In /opt/proads-gen on branch director, report the current commit id (git rev-parse HEAD).
- Report in one line which provider the Director calls for a text-to-video request (Kling or DashScope Wan), read from the code only. Do not run any generation.
- Report whether any generation job is currently running (read-only check). Do not stop it.

Reply in outbox/ with the same file name. Then stop.

Any test that spends money needs Ahmed's separate go-ahead in needs-ahmed.md first.
