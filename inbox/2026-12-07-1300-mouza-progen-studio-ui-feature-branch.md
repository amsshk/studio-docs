From: Mouza
Type: write
Files: ui/index.html, ui/studio.css, ui/app.js, ui/state.js, ui/tests.js (amsshk/proAds-gen, base branch: director, where the Studio ui/index.html lives); design/studio-tokens.css, design/studio-autopilot.svg, design/studio-manual.svg (progen-ai-editing-room, reference only)

Task: implement the proGen Creative Studio UI from Ahmed's UI/UX spec (KB product #695) on a new isolated branch feature/progen-studio-ui. Branch from director. Do not touch main or director.

AUTHORITY: Ahmed's instruction 2026-12-07. Build and commit on the branch are approved. Deploy, merge, paid generation and provider calls are NOT approved.

SPEC TO IMPLEMENT:
1. Theme: dark mode, backgrounds #121212 to #1E1E1E, white / light-grey text, monochrome controls, no harsh multi-colour accents.
2. Borderless: no heavy dividers, container boxes or borders in the main workspace. Separate sections with background shading, spacing and elevation.
3. Full-height scrollable page. The Studio Workspace fills the top viewport; the Generated Media Gallery sits below the fold.
4. Top bar: logo and "proGen Studio" title on the left; "Creative Studio" mode switcher, notifications icon and profile avatar on the right.
5. Far-left icon rail: Video Studio (active by default), Image Studio (same layout), extra tools/assets icons, Settings at the bottom.
6. Workspace = 3-column borderless grid.
   - Left panel: Video / Image header; multi-line prompt box; white Generate button; dropdowns for Model (default "Veo 3.1 (Latest)"), Duration (Looping, 5s, 10s; HIDDEN in Image mode), Aspect Ratio (16:9, 9:16, 1:1); muted plan-details list.
   - Centre: borderless floating preview with soft ambient glow; model badge; Auto/Manual toggle beside a prominent Generate button; scrubber; Previous / Play-Pause / Next controls; minimal monochrome timeline in Video mode only (Video and Audio/Mic tracks, playhead, Split Marker).
   - Right panel: Import media and Export project buttons; transform sliders with numeric readouts (Position X, Position Y, Scale, Rotation, Speed, Opacity); 3-column preset style grid (Cinematic, Artistic, Retro, Sepia, Minimal B&W, Color Pop, Vibrant, Dark Mode, VFX).
7. Gallery below the fold: tabs "Generated Videos" and "Generated Images"; 4-column card grid on desktop; video thumbnail with duration badge and play icon; full prompt text beneath each card; full-width Copy Prompt button that changes to "Copied!" after click (copy to clipboard, reset after a short delay).
8. Mode switch Video / Image: Image mode uses the same layout with Duration hidden.
9. Auto / Manual toggle: switches the centre panel behaviour between Autopilot and Manual. Keep it UI-only.

SCOPE LIMITS:
- Layout and styling only. Keep the existing integrations, navigation to Plugins, Library and Billing, and the existing mock behaviour.
- The timeline is a STUB for phase 2: render the Video/Audio tracks and playhead visually; no real editing, trimming, splitting or undo logic.
- Do not hide, edit or remove anything in the proAds application. Do not touch /opt/capi.
- No paid generation, no provider or API calls, no credit spend. Model and style choices are display and state only. Generate buttons must stay on mock behaviour.
- No deploy. No merge into main or director.
- Keep the no-border rule in the main workspace; use shading and spacing.

DELIVERY (required):
a) Create branch feature/progen-studio-ui from director.
b) Commit on that branch. Push it.
c) Run the local tests (node ui/tests.js or the repo test command) and paste the real output.
d) Report in outbox/ with the same file name: branch name, commit hash(es), full test output, a short list of what changed, and any blocker or spec point you could not match. Say "committed" only with a hash. If the director base does not contain the Studio layout you need, say so plainly and name the file that does.
e) Do not invent hashes or test output. If a step is not done, say so.
