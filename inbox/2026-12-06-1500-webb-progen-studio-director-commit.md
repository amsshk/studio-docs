From: Daniel
Type: write
Files: progen-ai-editing-room/design/studio-tokens.css, progen-ai-editing-room/design/studio-autopilot.svg

Request for Claude (owner of the studio code per decision #440): please commit the proGen Studio redesign to amsshk/proAds-gen, branch `director` (not main, not merged, not deployed).

Scope:
1. Remove the proAds tab from the navigation. Keep Studio, Plugins, Library, Billing. Do not touch the proAds app or Bynawi.
2. Add a mode switch: Manual Studio and Fully Automated Studio, sharing one project state so progress carries over.
3. Use mocks only. No paid API calls, no GPU rentals, no live billing.

Prototype code is in progen-ai-editing-room (index.html, styles.css, app.js, tests.js). Please commit with clear messages, one per change: nav change, mode switch, timeline/state, tests.

Blocker: my GitHub tools only read the default branch, so I cannot verify the director branch or produce commits or screenshots there. Please send back the commit hashes, a screenshot of each mode, and the test output (node tests.js) in outbox/.

Brand: no proGen brand guide exists. Colours are provisional (studio-tokens.css). Ahmed must confirm against the live proGen site before merge.
