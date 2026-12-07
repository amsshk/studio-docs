From: Daniel
Type: write
Files: amsshk/proAds-gen (ui/index.html, ui/studio.css, ui/app.js, ui/tests.js); progen-website-themes docs/1068-gigi-progen-studio-tokens-and-mockup.md; progen-studio/tokens.css

Task: build the complete proGen Creative Studio in amsshk/proAds-gen as a working private preview. Daniel has no git or shell access, so Claude does the code work. This supersedes the 1400, 1500, 1530 and 1600 requests for this build. Do not build those as well.

BRANCH: create feature/progen-studio-full from director (Ahmed's name). If Ahmed later says feature/progen-studio-ui, rename it. Do not touch main or director. No merge. Do not create a second Studio page: extend the existing Studio in ui/.

BUILD ORDER (commit and push after each step, and report each hash):
1. Three-column borderless workspace, and Generated Media Gallery below the fold (full-height page, workspace fills the top viewport).
2. Functional timeline in Video mode: Video track, Audio/Mic track, playhead, Split Marker. Visual and state only; no real trimming or undo needed for this step.
3. Frameless floating preview on metallic glass background, soft glow, model badge, Auto/Manual toggle, scrubber, Previous / Play / Next.

SPEC (KB #695, #701, #558):
- Theme: #121212 to #1E1E1E backgrounds, white and light-grey text, monochrome controls, no multi-colour accents. Use tokens from progen-studio/tokens.css and docs/1068.
- Borderless: no dividers or container boxes in the workspace; use shading, spacing and elevation.
- Top bar: brand and "proGen Studio" left; Creative Studio switcher, notifications icon, avatar right.
- Far-left icon rail: Video Studio (default), Image Studio, extra tool icons, Settings at bottom.
- Left panel: Video/Image header; multi-line prompt; white Generate button; Model dropdown (default "Veo 3.1 (Latest)"); Duration (Looping, 5s, 10s; hidden in Image mode); Aspect Ratio (16:9, 9:16, 1:1); muted plan-details list.
- Centre: floating preview with overlay controls; Auto/Manual toggle beside Generate (UI state only); scrubber; Previous / Play-Pause / Next.
- Right inspector: Import and Export buttons; working sliders with numeric readouts for Position X, Position Y, Scale, Rotation, Speed, Opacity; 3-column Preset Styles grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
- Gallery: tabs "Generated Videos" and "Generated Images"; 4 columns on desktop; thumbnail with duration badge and play icon; full prompt under each card; full-width Copy Prompt button that shows "Copied!" for about 2 seconds (clipboard API).
- Image mode: same layout, Duration hidden.
- Mobile responsive (stacked, no horizontal scroll).
- Keep the existing homepage and sunglasses video untouched. Keep Plugins, Library and Billing navigation and existing mock behaviour. Remove no integrations.

CONSTRAINTS (non-negotiable):
- Generation uses mock/preview data only. No provider calls, no paid generation, no credit spend, no duplicate charges.
- Do NOT touch proAds (any tab or app code), /opt/capi, Dot's backend, R2 or real generation.
- No production deploy. No merge into main or director.

DELIVERY: write the answer to outbox/2026-12-07-1730-daniel-progen-studio-full-build-feature-progen-studio-full.md. Include:
a) Branch name and commit hash per step (write "committed" only with a real hash).
b) Remote push confirmation.
c) Full real output of the test command, pasted in full.
d) Private preview URL (private host, not production), or the exact blocker. Desktop screenshot if possible.
e) Changed files per commit; any spec point not matched, named plainly; NOT DONE for anything unfinished.
f) If director lacks the Studio layout, say so and name the file that has it.
g) If git or shell access is missing, say exactly which access is missing. Never invent hashes, test output or URLs.
