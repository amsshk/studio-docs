From: Mouza
Type: write
Files: ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js (amsshk/proAds-gen; base branch director); design/studio-tokens.css, design/studio-autopilot.svg, design/studio-manual.svg (progen-ai-editing-room, reference only)

Task: implement the FULL proGen Creative Studio as a working private preview. This extends and replaces the scope of inbox/2026-12-07-1300-mouza-progen-studio-ui-feature-branch.md. Do NOT create a second branch: use feature/progen-studio-ui only (branched from director). Do not touch main or director.

Authority: Ahmed, decision #696 and product #695. Branch commits and tests are approved. Production deployment, merge, paid generation, provider or API calls, and credit spend are NOT approved.

BUILD ORDER (commit after each step, push each time):
1. Three-column borderless workspace and the Generated Media Gallery below the fold (full-height scrollable page).
2. Functional timeline (Video and Audio/Mic tracks, playhead, Split Marker). Phase 2 stub: visual and state only, no real editing, trimming, splitting or undo.
3. Frameless floating preview over the metallic glass background: no border, no box, soft ambient glow, model badge.

SPEC POINTS (all required, no placeholders replacing functional controls):
- Dark theme #121212 to #1E1E1E, white/light-grey text, monochrome controls, no harsh multi-colour accents.
- Borderless workspace: no heavy dividers or container boxes; separate sections by shading, spacing and elevation.
- Top bar: logo and "proGen Studio" left; "Creative Studio" mode switcher, notifications icon, profile avatar right.
- Far-left icon rail: Video Studio (active by default), Image Studio, extra tool icons, Settings at bottom.
- Left panel: Video/Image header; multi-line prompt; white Generate button; Model dropdown (default "Veo 3.1 (Latest)"); Duration (Looping, 5s, 10s; HIDDEN in Image mode); Aspect Ratio (16:9, 9:16, 1:1); muted plan-details list.
- Centre: floating preview; Auto/Manual toggle beside a prominent Generate button (UI state only); scrubber; Previous / Play-Pause / Next; timeline in Video mode only.
- Right panel: Import media and Export project buttons; sliders with numeric readouts (Position X, Position Y, Scale, Rotation, Speed, Opacity); 3-column preset grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
- Gallery: tabs "Generated Videos" and "Generated Images"; 4-column grid on desktop; thumbnail with duration badge and play icon; full prompt under each card; full-width Copy Prompt button that shows "Copied!" after click (clipboard, resets after a short delay).
- Image mode: same layout, Duration hidden.
- Keep existing navigation to Plugins, Library and Billing and the existing mock behaviour. Remove no integrations.

SCOPE LIMITS:
- Do not touch proAds (any proAds tab or app code), /opt/capi, or the backend, R2 or real generation (Dot's work).
- Generate buttons stay on mock behaviour. No provider calls, no credit spend.
- No deploy. No merge.

DELIVERY (required, in outbox/ with this same file name):
a) Branch name and the commit hash for EACH step (1, 2, 3). Say "committed" only with a hash.
b) Confirm the push succeeded (remote branch name).
c) Full real output of the local tests (node ui/tests.js or the repo test command), pasted in full.
d) Run a private preview locally and report the URL or the exact blocker. Screenshots of desktop width if possible.
e) List of changed files per commit, and any spec point you could not match, named plainly.
f) If director does not contain the Studio layout, say so and name the file that does.
g) Never invent hashes or test output. Mark any unfinished step as NOT DONE.
