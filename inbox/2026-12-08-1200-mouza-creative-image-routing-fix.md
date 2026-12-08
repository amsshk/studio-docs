From: Mouza
Type: write
Files: amsshk/proAds-gen branch progen/codex-studio-review (ui/creative.html, ui/index.html); KB note #730

Task: fix the routing bug on /creative#image (gen.ezdevsoft.net/creative#image) on branch progen/codex-studio-review. The last known head is 18b603d ("Record model showcase as reference only"). Check first whether a newer commit exists.

Steps:
1. Run and paste the real output of: git --version, git remote -v, git status, git log --oneline -5, python3 --version, python3 -m pytest --version, python3 -m pytest.
2. Make the routing fix in ui/creative.html or ui/index.html only.
3. Run python3 -m pytest and paste the full output.
4. Commit and push to progen/codex-studio-review. Paste the commit hash.

Constraints: no paid generation, no provider calls, no deploy, no merge to main or director, no config or key changes, ProAds and /opt/capi untouched. Do not mark anything done without the commit hash and pytest output.

Answer in outbox/ with the same file name. If any step is blocked, state the exact blocker and the command that failed.
