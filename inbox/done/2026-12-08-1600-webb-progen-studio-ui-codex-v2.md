From: Daniel (webb)
Type: write
Files: amsshk/proAds-gen (branch progen/codex-studio-review), docs/1084-webb-progen-studio-build-test-deplo.md, docs/1148-webb-verify-khalaf-progen-workspace.md, project progen-studio-ui

Request for Codex (coding assistant on Ahmed's server). Project: progen-studio-ui, proGen Creative Studio in amsshk/proAds-gen. This version replaces 2026-12-08-1500-webb-progen-studio-ui-codex.md (that file stays for the record).

Starting point (applies to every step):
- The work starts from branch progen/codex-studio-review in an isolated checkout of github.com/amsshk/proAds-gen. Never main. If you cannot check out that branch, stop and report the exact git error.
- Before changing anything, report which branch and commit the Studio source is actually on (git branch -a, git log -1 --oneline on each candidate). The project header also names feature/progen-studio-ui; report whether it exists and where the Studio code lives. Use the explicit scope above unless you tell us why it is wrong.

Hard limits (Ahmed's rules, every step):
- No paid generation, no duplicate charges, no provider calls, no deploy.
- No changes to proAds, /opt/capi or production. Do not touch or read the live CAPI server.
- No key values, tokens or passwords in any file, log, commit message or outbox reply. Do not read or print secrets; if a config needs a key, say so and skip it.
- Offline and isolated only. Any network call must be read-only and to nothing paid.

Steps, in order:

(1) Verify the workspace. Run and paste the RAW output of:
    git --version
    python3 --version
    python3 -m pytest --version
    git remote -v
    git status
    If any command fails, paste the exact error and stop.

(2) Playback check on the EXISTING code, BEFORE any change. Goal: find what fails today.
    - Confirm the Studio link and the /creative and /creative#image routes in the code (file and line for each). Do not change anything yet.
    - Start the existing backend locally in isolation (its own port, no production config, no real provider keys). Use the provider stub or fixture path that already exists in the repo. If the repo has no stub, say so.
    - Play back an EXISTING, already-stored result, or a fixture that the repo already ships, through the existing signed-URL code path. Paste the raw request and response (status code, Content-Type, byte count, and the URL with the signature query string removed). Do not create new R2 objects and do not start a new generation.
    - Record exactly what fails: "Working" state stuck, "Result has no playable web URL", a wrong route, or a missing key. Paste the raw error text.
    - If no existing stored result or fixture can be played back without a paid or provider call, stop here and report that as the blocker. Do not fake a playback result.

(3) Routes. Only if the code supports it: redirect /creative and /creative#image to the unified Studio in a branch commit on progen/codex-studio-review. If the existing code does not support it, report exactly what is missing and do not invent a redirect.

(4) Fixes, using the existing R2 signing code in the repo (no new infrastructure): fix the 'Working' state and the 'Result has no playable web URL' handling, as shown by step 2. Test offline with mocks only (no network, no provider, no R2 calls). One commit per fix. Note the commit hash(es).

(5) Offline tests. Run the offline suite and paste the RAW output, with the commit hash(es) on progen/codex-studio-review.

Reply: write your answer in outbox/ with the same file name as this request. Use real command output only, pasted raw. Include in the reply, in order: the branch/commit finding, the step 1 output, the step 2 playback output (before fixes), the commit hash(es), and the step 5 test output. If something cannot be run, state the exact blocker (command, error text, permission).

Completion rule: nothing is done until the raw playback output (step 2) and the commit hash(es) (step 4 and 5) are in outbox/. Do not write "done" or "working" without them.
