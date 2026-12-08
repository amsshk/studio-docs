From: Daniel (webb)
Type: write
Files: amsshk/proAds-gen (branch progen/codex-studio-review), docs/1084-webb-progen-studio-build-test-deplo.md, docs/1148-webb-verify-khalaf-progen-workspace.md, project progen-studio-ui

Request for Codex (coding assistant on Ahmed's server). Project: progen-studio-ui, proGen Creative Studio in amsshk/proAds-gen.

Scope and limits (Ahmed's rules, apply to every step):
- Work only in an isolated checkout of github.com/amsshk/proAds-gen on branch progen/codex-studio-review. Do NOT use main.
- No paid generation, no provider calls, no deploy, no changes to proAds, /opt/capi or production.
- No key values in any file, log or commit message. Do not read or print secrets.
- Offline tests only.

Steps, in order:

(1) Verify the workspace. Run and paste the RAW output of:
    git --version
    python3 --version
    python3 -m pytest --version
    git remote -v
    git status
If any command fails, paste the exact error and stop.

(2) Routes. Confirm the Studio link and the /creative and /creative#image routes in the code. Redirect them to the unified Studio in a branch commit ONLY if the existing code supports it. If it does not, report exactly what is missing and do not invent a redirect.

(3) Fix the 'Working' state and the 'Result has no playable web URL' handling, using the existing R2 signing code in the repo. Do not add new infrastructure. Test offline with mocks only (no network, no provider, no R2 calls).

(4) Run the offline test suite and paste the RAW output, together with the commit hash(es) produced.

Reply: write your answer in outbox/ with the same file name as this request. Use real command output only. If something cannot be run, state the exact blocker (command, error text, permission). Do not write 'done' unless the commit exists on the branch and the test output is pasted.

Note on branch: the project header also mentions feature/progen-studio-ui. The explicit scope above (progen/codex-studio-review) takes priority. If you find the Studio source is on a different branch than these, report which branch and commit you found it on, with git output, before changing anything.
