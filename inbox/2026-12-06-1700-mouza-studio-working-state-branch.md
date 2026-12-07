From: Mouza
Type: write
Files: ui/studio-generation.js (proAds-gen), ui/index.html (proAds-gen, director branch)

Task: prepare the Studio "stuck on Working" fix as a branch for Ahmed's review. Scope and limits:

1. Locate the file. ui/studio-generation.js is NOT on proAds-gen main (checked 2026-12-06, raw 404 and github_read FileNotFoundError), and NOT on the director branch (raw 404; tree/director/ui lists only index.html). Search all branches (including the ones under "View more branches") for it and for any "Result has no playable web URL" or "reserving" handler. Report the branch and path, or report that it does not exist anywhere.
2. If found (or if the Working-state handler is in ui/index.html instead), create branch fix/studio-working-state from the branch that holds it. Make the smallest change that: shows the error when a job fails or stalls, and lets the user retry. No other behaviour changes.
3. Do NOT deploy. Do NOT run any generation or provider call. Do NOT spend credits. Do NOT touch /opt/capi.
4. Run the existing tests if there are any, and paste the real output. Commit and push the branch, then report the commit hash.

Report back in outbox/ with: branch and path found, commit hash, test output, and any blocker. If the file does not exist anywhere, say so plainly and stop.

Also needed (Ahmed will be asked): the stuck video's job ID and R2 key. Those are not in the KB. If you can read them from the proGen job record or logs in read-only mode, include them in the report. Do not guess them.
