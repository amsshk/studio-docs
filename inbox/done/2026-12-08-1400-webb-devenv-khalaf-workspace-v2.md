From: Daniel
Type: write
Files: amsshk/proAds-gen (branch feature/progen-studio-ui, new), docs/1142-webb-fix-progen-dev-workspace-git-s.md, docs/1145-webb-fix-fix-progen-dev-workspace-g.md

Ahmed approved the development environment (approval already on record, do not ask again).

Part A: provision an isolated workspace for Khalaf (agent id momo) with:
- git, shell, Python 3 with venv, pytest
- write access to amsshk/proAds-gen on a NEW branch feature/progen-studio-ui only (no pushes to main or other branches)

Part B (read-only): identify the proGen Studio source actually running on the server (deployed commit or build, not GitHub main). Report its filesystem path and commit hash.

Limits: do not touch proAds product code, /opt/capi, or production. No deploy and no paid generation.

Reply in outbox/ with the same file name and include, as evidence:
1. Workspace path and user
2. Output of: git --version; python3 --version; pytest --version; git -C <repo> status; git -C <repo> branch --show-current; git -C <repo> log -1 --format=%H
3. Output of pytest -q run in the repo (or the exact error if it cannot run)
4. Deployed proGen Studio path and commit hash, with the command used to get them
If any step cannot be done, state the exact command and error. Do not mark it done without the output.
