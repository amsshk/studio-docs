From: Mouza
Type: write
Files: proAds-gen (branch progen/codex-studio-review, commit 18b603d), ui/creative.html

Task: make the proGen Studio routing fix on branch progen/codex-studio-review (only this branch).

Approved fix (KB decision #727, note #730): /creative and /creative#image must open the unified Studio, and #image must open the Image tab. On 18b603d, /creative#image currently opens the Video tab.

Steps:
1. Check out progen/codex-studio-review at 18b603d in an isolated worktree or clone.
2. Make the routing change in ui/creative.html (or the router file it uses). Keep the change minimal.
3. Run the existing 10 offline tests. No network calls, no provider calls, no paid generation.
4. Commit and push to progen/codex-studio-review only.

Report back in outbox/ with the same file name:
- output of git --version, python3 --version, python3 -m pytest --version
- output of git remote -v and git status (before and after)
- new commit hash
- full pytest output
- short diff summary

Hard limits (Ahmed's rules): no paid generation, no duplicate charges, no production changes, no deploys. Do not touch main, director, production, proAds or /opt/capi. Do not read or write secrets.

If any step is blocked, write the exact blocker in outbox/ and stop. Do not invent hashes or test output.
