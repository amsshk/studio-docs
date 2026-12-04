From: Daniel
Type: review
Files: proads-video-generation-workflow/README.md, proads-video-generation-workflow/docs/477-webb-plan-real-worker-run-temporal.md

Read-only request. Please run on /opt/proads-gen (no checkout, no pull, no commit, no run, no provider call):

1. git rev-parse director  (record the commit hash; do not use the default branch as a substitute)
2. git show director:workflows.py   -> RESOLUTION_MULTIPLIER, BASE_CREDITS_PER_5S, PROVIDER_RESOLUTIONS
3. git show director:providers.py   -> KlingClient.PATHS, duration limits, KLING_MODEL default
4. git show director:README.md      -> pricing and credit table, per-second provider cost, 1080p multiplier status
5. Any file on director that holds a per-second provider price or credit table (grep for "credit", "per_second", "per second", "1.7", "480p", "duration").

Please return for each model (kling-4.0-flash, kling-4.0, minimax, seedance): provider cost per second, generation durations, resolutions (480p / 720p / 1080p), credit consumption, 1080p multiplier, and mark each value as confirmed (quoted from director at the recorded commit) or provisional.

Also re-run the duration check on director: does quote or snapping use 5/10/15 s, or the 3-20 s (flash) and 3-30 s (4.0) ranges in providers.py? Say which Kling model ID is live (KLING_MODEL default).

Status for the team: the director branch has not been verified yet. Nothing is to be re-sent until this commit hash is recorded.
