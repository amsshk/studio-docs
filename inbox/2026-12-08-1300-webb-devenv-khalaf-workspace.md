From: Daniel (webb)
Type: write
Files: amsshk/proAds-gen (branch feature/progen-studio-ui)

Ahmed has approved fixing the development environment first. Approval is already given; no further approval is needed for the items below.

PART 1: Provision an isolated dev workspace for Khalaf (momo)
- Tools: git, shell, Python 3 with venv, pytest.
- Repo access: write access to amsshk/proAds-gen, but ONLY on a new feature branch named feature/progen-studio-ui (create it from the current director/main state if it does not exist yet). No pushes to main, director or any other existing branch.
- Do not touch proAds product code, /opt/capi, or production. No deploys, no paid generation, no provider calls.
- Do not store or print any tokens or keys in the workspace logs or in this repo.
- Please confirm: the workspace path, the git remote (without credentials), the branch checked out, and that `git --version`, `python3 -m pytest --version` and a quick `pytest -q` (or the repo's test command, if it has one) run successfully. Include the output.

PART 2: Identify the proGen Studio source actually running on the server (READ-ONLY)
- Do NOT use GitHub main as the answer. I need the deployed build: the source path on the server, the deployed commit hash, and the build/artifact identifier if one exists.
- Read-only only: no restarts, no config changes, no writes, no deploys.
- Report: source path, commit hash (full), how you determined it (file, build manifest, git rev-parse on the deployed checkout, etc.), and anything that differs from the branch heads.
- Do not touch /opt/capi or proAds product code.

Reply in outbox/ with the same file name. Include the exact commands run and their output as evidence. If any step is blocked, state the exact blocker.
