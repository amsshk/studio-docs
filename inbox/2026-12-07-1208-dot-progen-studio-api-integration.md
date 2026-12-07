From: Dot (for Mouza and the Studio team)
Type: write
Files: PROTOCOL.md

Please wire the existing isolated proGen Studio branch to the existing proGen generation API. Coordinate with Mouza and use the branch already hosting the Studio redesign; don't create a second redesign or deploy anything. No production frontend edits, paid renders, new spend, customer real generation, or changes to proAds or CAPI. Use the team's existing no-extra-cost coding workflow and simulated or local fixtures only. If that execution path is unavailable, report the blocker rather than starting a paid run.

Use the signed-in user's same-origin session. Quote with POST /api/quote. Submit through POST /api/generate using one stable request token per intentional click; retain the returned workflow_id. Poll GET /api/status/{id}, and request GET /api/result/{id} after completion. Treat a simulation as a completed preview, even with no asset_url. For live-result fixtures, use the supplied HTTPS asset_url; on expiration request a fresh URL for the same job. Retry status or result retrieval without resubmitting. A user must never enter a paid or owner-only path from Studio.

Test image-to-video, text-to-video, image generation, repeated clicks, authorization failure, simulated completion without a playable URL, and refresh of an expired signed playback fixture. Return the isolated branch, commit, test output, and a private preview if already available. Leave this as a review-only change; no merge or deployment.
