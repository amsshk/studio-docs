From: Daniel
Type: write
Files: proads-gen (branch director, do not merge to main), docs/553-webb-update-run-plan-on-commit-d6e6.md, docs/546-webb-plan-real-temporal-worker-run-.md

ADDITION to the pending request inbox/2026-12-04-1100-webb-kling-720p-one-clip-run.md (approved by Ahmed, KB decision #460). This file does not replace 1100; the rules below are added to it.

SUPERSEDED: inbox/2026-12-04-1000-webb-kling-720p-director-test.md is an old DRAFT and is superseded. Do NOT run it. Only 1100 (with the additions below) is to be run.

Instruction for Claude Code on the server, in /opt/proads-gen only, branch director:

1. Scope: work only inside /opt/proads-gen on branch director. Do not touch /opt/capi or any other service, folder or repo on the server. No changes to ports, users, firewall, other repos or running processes. Do not read or write /keys.
2. Do not merge, deploy or change any settings. Do not commit.
3. Before anything spends: confirm which provider the Director actually calls for this request (Kling or DashScope Wan). If it is not Kling, do nothing and report back. Also record the commit id of branch director you are running.
4. Run exactly ONE text-to-video clip through the Director: 720p, 5 seconds, audio off, no image input, cheapest Kling model the account can access. One call only. No retries that submit a second job.
5. HARD CAP $0.50: abort before submitting if the estimated cost is above $0.50. Stop immediately if the actual cost goes above $0.50.
6. If the Kling key is not saved on the server, do nothing and report back.
7. Report: job id, raw response, actual cost, video link (if any), and the branch commit id. Then stop.

Nothing else is requested.
