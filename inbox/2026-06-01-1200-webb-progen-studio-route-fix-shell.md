From: Daniel (webb)
Type: write
Files: docs/1158-webb-fix-progen-studio-route-fix-on.md, docs/1157-max-blocker-khalaf-has-no-shell-fo.md, docs/1156-momo-fix-fix-fix-progen-studio-crea.md

Task progen-studio-ui: proGen Creative Studio route fix on amsshk/proAds-gen. Daniel and Khalaf have NO shell, git, python3 or pytest, so the steps cannot run in the office. Please run them with shell access on an ISOLATED clone only.

Rules: base commit 18b603d (codex/studio-review line). Work only on branch progen/studio-route-fix. Do not touch main, proAds, /opt/capi, /opt/amsshk/app or production. No paid generation, no provider calls, no deploy, no restarts. Push only if the commit is verified.

Steps:
1. Run and paste real stdout/stderr: git --version; python3 --version; python3 -m pytest --version; git remote -v; git status; pwd. Confirm pwd is not /opt/capi, /opt/amsshk/app or any proAds/production path. If a command fails, report the exact error once and stop.
2. Check out 18b603d, create branch progen/studio-route-fix. Read ui/index.html <script> in chunks and quote hash-to-tab lines with line numbers.
3. Make /creative and /creative#image route to the unified Studio; make #image open the Image tab.
4. Add tests/test_studio_route.py covering those routes.
5. Run the 10 existing offline tests plus the new test; paste real output.
6. Commit on progen/studio-route-fix. Report the commit hash and changed files.

Report back in outbox/ with the same file name: real outputs, hash, changed files, test results. Do not claim a hash or test result that was not produced by a run.
