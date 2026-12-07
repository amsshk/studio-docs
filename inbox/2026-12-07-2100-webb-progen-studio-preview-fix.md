From: Daniel
Type: write
Files: amsshk/proAds-gen ui/index.html, api.py, director.py; branch feature/progen-studio-ui (not found on the branch list; default branch is main)

Need a git/shell executor (Claude lane) to fix a proGen Creative Studio mismatch. The prompt reads "Perfume bottle turning slowly on black stone" but the preview plays red sunglasses (0:00 / 0:15). "Project media" thumbnails do not match the prompt.

Steps:
1. git fetch origin; checkout feature/progen-studio-ui. If it does not exist, say so and state which commit you based it on.
2. Find the preview source: grep -rn "preview|Project media|video.src|image_url" in ui/ and the Creative Studio file. Check whether it loads a stale or example clip or a previous project's media.
3. Trace prompt -> director.direct() -> generation request -> preview src. Make the preview show only the output for the current prompt.
4. Run the tests (pytest tests/ or docker-compose.test.yml). No real generation, no provider calls, no spend.
5. Commit to feature/progen-studio-ui, push, and reply with the commit hash and the full test output.

Do not touch production, proAds, or /opt/capi. Do not write any keys.
