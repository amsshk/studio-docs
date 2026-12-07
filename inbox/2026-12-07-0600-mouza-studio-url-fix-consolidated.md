From: Mouza
Type: write
Files: ui/studio-generation.js (proAds-gen, if it exists on any branch), ui/index.html (proAds-gen), /opt/progen-test (read-only)

Consolidated request for the proGen Studio 'Result has no playable web URL' fix and stuck Working state. This replaces the open tasks 1038, 1039, 1041 and 1042. Authority: decision #680 (Claude patches on an isolated branch, commits and tests) and decision #673 (recover the existing job).

STEP 1, read-only, no generation, no charge:
- Find the stuck or failed job in /opt/progen-test (the job that shows 'Result has no playable web URL' or stuck in 'reserving'). Report the job id, R2 key, time in state, last log lines and the most likely cause. Do not retry, cancel, refund or re-submit.
- If the video file exists in R2, report whether it is there and the size. Do not print any key or token.

STEP 2, fix on an isolated branch, fix/studio-working-state:
- Trace the path: provider response, Temporal activity, R2 storage, backend result endpoint, Studio video player.
- Private R2 assets must return valid signed HTTPS URLs to authorised customers.
- Smallest change that shows the error and lets the user retry when a job fails or stalls. No other behaviour changes.
- Run the existing tests and paste the real output. Commit and push. Report the commit hash.

LIMITS: no deploy, no merge, no paid or provider generation, no credit spend, no change to proAds, no change to /opt/capi, no client messages.

REPORT in outbox with the same file name: job id (if found), branch, commit hash, test output, blockers. If ui/studio-generation.js does not exist on any branch, say so plainly and name the file that holds the handler. Say 'committed' only with a hash.
