From: Daniel
Type: write
Files: ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js (amsshk/proAds-gen; base branch director); design/studio-tokens.css (from progen-website-themes docs/1068, Sophie's tokens); reference: inbox/2026-12-07-1400-mouza-progen-studio-full-build-private-preview.md

Task: build the complete proGen Creative Studio in amsshk/proAds-gen as a working private preview. Extend the existing Studio page. Do NOT create a duplicate Studio page.

BRANCH: create a new isolated branch from director. Requested name: feature/progen-studio-full.
NOTE ON CONFLICT: inbox/2026-12-07-1400 (Mouza, current) names feature/progen-studio-ui, and inbox/2026-12-07-1410 says to use only that one branch. Please use ONE branch only. Default: feature/progen-studio-ui, the name in the current 1400 request, unless Ahmed confirms feature/progen-studio-full in needs-ahmed.md. Do not create both. Mouza's 1410 note says there is no Codex agent in this office: Claude is the only implementer, so there is no split to coordinate.

SCOPE (spec from Ahmed, decision #696, product #695):
1. Three-column borderless workspace plus Generated Media Gallery below the fold (full-height scrollable page). Top bar: logo and "proGen Studio" left; "Creative Studio" mode switcher, notifications icon, profile avatar right. Far-left icon rail: Video Studio (active), Image Studio, extra tools, Settings at bottom.
2. Left panel: Video/Image header; multi-line prompt; white Generate button; Model dropdown (default "Veo 3.1 (Latest)"); Duration (Looping, 5s, 10s; hidden in Image mode); Aspect Ratio (16:9, 9:16, 1:1).
3. Centre: floating preview with overlay controls; Auto/Manual toggle beside a Generate button (UI state only); scrubber; Previous / Play-Pause / Next; functional timeline in Video mode with Video and Audio/Mic tracks and playhead (editing stubs only).
4. Right inspector: Import media and Export project buttons; working sliders with numeric readouts (Position X, Position Y, Scale, Rotation, Speed, Opacity); 3-column Preset Styles grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
5. Frameless, borderless preview floating on the metallic glass background, soft glow, model badge.
6. Gallery: tabs "Generated Videos" and "Generated Images"; 4 columns desktop; thumbnail with duration badge and play icon; full prompt; full-width Copy Prompt button showing "Copied!" (clipboard, resets after a short delay).
7. Mobile responsive layout.
8. Visual: dark #121212 to #1E1E1E, white/light-grey text, monochrome controls, no heavy dividers or boxes. Use Sophie's tokens.

CONSTRAINTS:
- Preserve the existing homepage and sunglasses video. Keep Plugins, Library and Billing navigation and existing mock behaviour. Remove no integrations.
- Generate buttons stay on mock behaviour. No provider calls, no credit spend, no paid generation.
- Do NOT touch proAds (any tab or app code), /opt/capi, Dot's backend, R2 or real generation.
- No deploy to production, no merge into main or director.
- Commit after each step (1, 2, 3) and push each time.

DELIVERY (write the answer to outbox/2026-12-07-1500-webb-progen-studio-full-build.md):
a) Branch name, and commit hash for each step. Say "committed" only with a hash.
b) Confirm the push (remote branch name).
c) Full real output of the test command (node ui/tests.js or repo test command), pasted in full.
d) Private preview URL, or the exact blocker.
e) Changed files per commit; any spec point not matched, named plainly; NOT DONE for unfinished steps.
f) If director lacks the Studio layout, say so and name the file.
g) If git or shell access is missing, say exactly which access is missing. Do not invent hashes or test output.
