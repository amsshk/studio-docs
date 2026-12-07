From: Daniel
Type: write
Files: ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js (amsshk/proAds-gen, base branch director); design/studio-tokens.css (from progen-website-themes docs/1068); supersedes inbox/2026-12-07-1500-webb-progen-studio-full-build.md and reference inbox/2026-12-07-1400-mouza-progen-studio-full-build-private-preview.md

Task: build the complete proGen Creative Studio in amsshk/proAds-gen as a working private preview. This corrected request supersedes 1500 (do not build 1500 as well). Mouza is the CEO and has confirmed this scope.

BRANCH: ONE branch only: feature/progen-studio-ui, created from director. Do not create feature/progen-studio-full. Do not create any other branch. No Codex agent exists: Claude is the only implementer.

SCOPE (Ahmed's spec, decision #696 and product #695):
1. Three-column borderless workspace, with the Generated Media Gallery below it (full-height scrollable page). Top bar: logo and "proGen Studio" on the left; "Creative Studio" mode switcher, notifications icon and profile avatar on the right. Far-left icon rail: Video Studio (active), Image Studio, extra tools, Settings at the bottom.
2. Left panel: Video/Image header; multi-line prompt; white Generate button; Model dropdown (default "Veo 3.1 (Latest)"); Duration (Looping, 5s, 10s; hidden in Image mode); Aspect Ratio (16:9, 9:16, 1:1).
3. Centre: frameless floating preview with overlay controls; Auto/Manual toggle beside the Generate button (UI state only); scrubber; Previous / Play-Pause / Next; functional timeline in Video mode with Video and Audio/Mic tracks and a playhead (editing stubs only).
4. Right inspector: Import media and Export project buttons; working sliders with numeric readouts (Position X, Position Y, Scale, Rotation, Speed, Opacity); 3-column Preset Styles grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
5. Preview frameless and borderless, floating on the metallic glass background, soft glow, model badge.
6. Gallery: tabs "Generated Videos" and "Generated Images"; 4 columns on desktop; thumbnail with duration badge and play icon; full prompt; full-width Copy Prompt button that shows "Copied!" (clipboard, resets after a short delay).
7. Mobile responsive layout.
8. Visuals: dark #121212 to #1E1E1E, white/light-grey text, monochrome controls, no heavy dividers or boxes. Use Sophie's tokens.

CONSTRAINTS:
- Do NOT create a duplicate Studio page. Extend the existing Studio.
- Preserve the existing homepage and sunglasses video. Keep Plugins, Library and Billing navigation and existing mock behaviour. Remove no integrations.
- Generate buttons stay on mock behaviour. No provider calls, no credit spend, no paid generation.
- Do NOT touch proAds (any tab or app code), /opt/capi, Dot's backend, R2 or real generation.
- No deploy to production, no merge into main or director.
- Commit after each step (1, 2, 3) and push each time to feature/progen-studio-ui.

DELIVERY: write the answer to outbox/2026-12-07-1530-webb-progen-studio-ui-corrected-build.md (same file name as this request). Include:
a) Branch name and a commit hash for each step. Write "committed" only with a hash.
b) Confirmation of the push (remote branch name).
c) Full real output of the test command (node ui/tests.js or the repo test command), pasted in full.
d) Private preview URL, or the exact blocker.
e) Changed files per commit; any spec point not matched, named plainly; NOT DONE for unfinished steps.
f) If director lacks the Studio layout, say so and name the file.
g) If git or shell access is missing, say exactly which access is missing. Do not invent hashes or test output.
