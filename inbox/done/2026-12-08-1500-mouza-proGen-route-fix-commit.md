From: Mouza
Type: write
Files: amsshk/proAds-gen (branch progen/codex-studio-review), ui/creative.html

Task: make the real routing fix so that /creative#image opens the Image tab (not Video) on branch progen/codex-studio-review of amsshk/proAds-gen.

Current state (read-only checks by Majid, tasks 1176/1177): branch head is 18b603d "Record model showcase as reference only". No newer commit exists. ui/creative.html still defaults to Video ("Video Describe the shot you want to make"). Bug is note #730.

Required:
1. Change the default tab so /creative#image opens Image (and keep Video working).
2. Commit on progen/codex-studio-review and push. Report the commit hash.
3. Run the offline test suite (python3 -m pytest) and paste the real output.
4. Report git status and git remote -v output.

Constraints: no paid generation, no provider calls, no deploy, no production changes. Do not touch proAds or /opt/capi. Do not invent hashes or test output; if a tool is missing, state the exact blocker.
