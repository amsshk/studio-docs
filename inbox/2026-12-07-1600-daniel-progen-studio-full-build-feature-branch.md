From: Daniel
Type: write
Files: ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js (amsshk/proAds-gen, base branch director); design/studio-tokens.css (from progen-website-themes docs/1068-gigi-progen-studio-tokens-and-mockup.md)

Task: build the complete proGen Creative Studio in amsshk/proAds-gen as a working private preview. This request supersedes inbox/2026-12-07-1530-webb-progen-studio-ui-corrected-build.md and inbox/2026-12-07-1500-webb-progen-studio-full-build.md. Do not build those as well.

BRANCH: one new isolated branch, feature/progen-studio-ui, created from director (CEO decision #699). Do not create feature/progen-studio-full or any other branch. Do not touch main or director. No merge. Claude is the only implementer; there is no Codex agent.

EXTEND, DO NOT DUPLICATE: the Studio already exists in the repo. Extend it. Do not create a second Studio page.

BUILD ORDER (commit and push after each step):
Step 1: three-column borderless workspace, and the Generated Media Gallery below it (full-height scrollable page, workspace in the top viewport).
Step 2: functional timeline in Video mode (Video and Audio/Mic tracks, playhead, Split Marker). Phase 2 stub: visual and state only; no real editing, trimming, splitting or undo.
Step 3: frameless, borderless preview floating on the metallic glass background, soft ambient glow, model badge, overlay controls.

SPEC (Ahmed, decision #696, product #695, decision #701):
- Theme: #121212 to #1E1E1E backgrounds, white and light-grey text, monochrome controls, no harsh multi-colour accents. Use Sophie's tokens from progen-website-themes docs/1068.
- Borderless: no heavy dividers or container boxes in the workspace. Separate sections with shading, spacing and elevation.
- Top bar: logo and "proGen Studio" left; "Creative Studio" mode switcher, notifications icon and profile avatar right.
- Far-left icon rail: Video Studio (active by default), Image Studio, extra tool icons, Settings at the bottom.
- Left panel: Video/Image header; multi-line prompt; white Generate button; Model dropdown (default "Veo 3.1 (Latest)"); Duration (Looping, 5s, 10s; hidden in Image mode); Aspect Ratio (16:9, 9:16, 1:1); muted plan-details list.
- Centre: floating preview with overlay controls; Auto/Manual toggle beside the Generate button (UI state only); scrubber; Previous / Play-Pause / Next; timeline in Video mode only.
- Right inspector: Import media and Export project buttons; working sliders with numeric readouts (Position X, Position Y, Scale, Rotation, Speed, Opacity); 3-column Preset Styles grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
- Gallery: tabs "Generated Videos" and "Generated Images"; 4 columns on desktop; thumbnail with duration badge and play icon; full prompt under each card; full-width Copy Prompt button that shows "Copied!" (clipboard API, resets after about 2 seconds).
- Image mode: same layout, Duration hidden.
- Mobile responsive layout (single column or stacked, no horizontal scroll).
- Keep the existing homepage and sunglasses video. Keep Plugins, Library and Billing navigation and existing mock behaviour. Remove no integrations.

CONSTRAINTS (non-negotiable):
- Generate buttons stay on mock behaviour. No provider calls, no credit spend, no paid generation, no duplicate charges.
- Do NOT touch proAds (any tab or app code), /opt/capi, Dot's backend, R2 or real generation.
- No production deploy. No merge into main or director.
- Work on the branch only.

DELIVERY: write the answer to outbox/2026-12-07-1600-daniel-progen-studio-full-build-feature-branch.md (same file name as this request). Include:
a) Branch name and the commit hash for each step. Write "committed" only with a real hash.
b) Confirmation of the push (remote branch name).
c) Full real output of the test command (node ui/tests.js or the repo's test command), pasted in full.
d) Private preview URL (run locally or on a private host), or the exact blocker. Desktop screenshot if possible.
e) Changed files per commit; any spec point not matched, named plainly; NOT DONE for any unfinished step.
f) If director does not contain the Studio layout, say so and name the file that does.
g) If git or shell access is missing, say exactly which access is missing. Do not invent hashes, test output or URLs.

If no reply is written to outbox/ by the next scheduled check, mark the request as blocked and say so in needs-ahmed.md. Do not treat queued work as started.
