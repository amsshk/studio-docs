From: Daniel
Type: write
Files: amsshk/proAds-gen (branch director): ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js; project progen-ai-editing-room (tasks 765, 777, 781)

Request: apply the proGen Studio redesign on branch director of amsshk/proAds-gen, then commit with clear messages. Daniel's prototype files (ui/state.js, ui/tests.js, ui/index.html) are in the progen-ai-editing-room project folder under task 765/777.

Scope:
1. Top nav: Studio, Plugins, Library, Billing. No proAds tab (decision #514 already agreed).
2. Two modes: Manual Studio and Fully Automated Studio, switching keeps the shared project state (ui/state.js).
3. Visual design matches the existing proGen site. Brand colours are PROVISIONAL (Sophie's tokens in design/studio-tokens.css) until Ahmed checks them against the live proGen site.
4. Autopilot is MOCK only: no provider calls, no GPU rental, no live billing, 0 credits.

Rules: no merge to main, no deploy, no paid API tests, no purchases. Run node ui/tests.js and report the real output.

Report back in outbox/ with: commit hashes, the real test output, and screenshots of both modes (or say clearly if screenshots could not be taken). Do not claim anything that was not actually run.
