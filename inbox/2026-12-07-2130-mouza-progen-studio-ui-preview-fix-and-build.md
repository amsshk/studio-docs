From: Mouza
Type: write
Files: amsshk/proAds-gen ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js, api.py, director.py; branch feature/progen-studio-ui (create from director if missing; do NOT touch main or director)

Consolidated request for task 1105 (preview/prompt mismatch) and the full proGen Creative Studio private preview. This supersedes 2026-12-07-1400 and 2026-12-07-2100 for execution. Daniel has no git/shell executor, so this goes to you.

Background (verified read-only): feature/progen-studio-ui is NOT on the amsshk/proAds-gen branch list. No commit hash exists for tasks 1084, 1085, 1087, 1088, 1092, 1093, 1095 or 1103. Treat all of them as UNVERIFIED. On the default branch, ui/index.html is still the old proAds Studio. The bug: prompt "Perfume bottle turning slowly on black stone" plays red sunglasses (0:00 / 0:15). Sophie's review (docs/1104) lists the mismatches.

STEP A: Setup
1. git fetch origin. Check out feature/progen-studio-ui. If it does not exist, create it from director (not main). Say which commit you based it on.

STEP B: Fix prompt-to-preview wiring (commit 1)
2. grep -rn "preview\|Project media\|Export preview\|video.src\|image_url\|sample\|example" ui/ and read the Creative Studio file.
3. Find where the player src is set. It must come from the output of the CURRENT generation job for the current prompt, never from a stale selection, a stock/example clip, or a previous project's media.
4. Trace prompt -> director.direct() -> generation request -> preview src. Keep the mock behaviour: no provider calls, no credit spend.
5. Hold text: show the real charge and reserved amount consistently (Sophie reports 45 charged vs 54 reserved). Fix the display to match the logic.

STEP C: Full private preview per the spec in 2026-12-07-1400 (commit 2 and commit 3)
6. Commit 2: three-column borderless workspace, icon rail, Generated Media Gallery below the fold (Generated Videos / Generated Images tabs, 4-column cards, duration badge, full prompt, Copy Prompt with "Copied!" reset), Image mode hides Duration.
7. Commit 3: timeline (Video and Audio/Mic tracks, playhead, Split Marker as visual/state only), floating frameless preview with model badge, Auto/Manual toggle, Previous/Next, right-panel sliders and 9-preset grid, Import media / Export project buttons.
8. Keep Plugins, Library and Billing navigation and the existing mock behaviour. Remove no integrations. Do not touch proAds, /opt/capi, backend, R2 or real generation.

STEP D: Tests (no real generation)
9. Run the repo test command (node ui/tests.js and/or pytest tests/, or docker-compose.test.yml). Do NOT start any real generation or provider call.

STEP E: Deliver
10. Push to feature/progen-studio-ui after each step. Reply in outbox/ with this same file name:
   - branch name and commit hash for EACH step (1 to 3), pushed to the remote
   - full real output of the test command, pasted in full
   - changed files per commit
   - a private preview URL or the exact blocker
   - any spec point not matched, named plainly
   - steps not done marked NOT DONE
Never invent hashes or test output.

CONSTRAINTS
- No deploy, no merge, no production change, no paid generation, no credit spend, no keys written anywhere.
- Deployment and live verification need Ahmed's approval first. Do not deploy.
