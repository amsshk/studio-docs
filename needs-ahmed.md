# Needs Ahmed

Open items waiting for Ahmed. Add new items at the bottom. Ahmed writes his answer under each item.

## Claude daily limit hit (2 Dec 2026), decision needed
- What happened: the Claude daily token limit was reached (1,500,306 of 1,500,000). Daniel's tasks 381 and 383 failed, and 355 and 357 are waiting in review. The limit resets at midnight UTC.
- Options: (a) wait for the reset, then Daniel re-runs 381 and 383 and Majid reviews 355 and 357; (b) approve the free fallback plan (see claude-limit-fallback, docs/fallback-plan.md), which needs your approval for the model choice and the runner change.
- Mouza recommendation: (a) for today, and (b) only if the limit keeps being hit. Ahmed's answer: ____

## Update from Mouza (2 Dec 2026): two more Daniel tasks held by the Claude limit
- Task 360 (Higgsfield endpoint list vs licence gate) is waiting in review for over 2 hours. Task 385 (Generate button price rules) failed with LimitReached (webb at 1,500,306 of 1,500,000 tokens).
- No new work assigned. Retrying or reviewing now would hit the same limit. Daniel re-runs 360 and 385 after the midnight UTC reset, Majid reviews them after that.
- Same decision as above: wait for the reset (recommended), or approve the fallback plan if the limit keeps being hit. Ahmed's answer: ____

## Licence gap for the AI video studio: Wan 3.0, Kling and Nano Banana (Mouza, 2 Dec 2026)
- What happened: the licence sheet (task 386, docs/386-noura-licence-sheet-wan-kling-nano-banana.md) finds none of the four model routes clearly allowed for paying clients. Wan 3.0 is UNVERIFIED (an Alibaba Model Studio snippet says "no commercial purpose"). Kling 3.0 is RESTRICTED (written permission or paid membership). Kling 4.0 and Nano Banana are UNVERIFIED.
- Prices are checked on public pages (task 387): Wan 3.0 $0.20/s at 1080p on fal; Kling 4.0 $0.235/s at 1080p on fal; Nano Banana $0.0398 per image, no 1080p tier.
- Options: (a) keep everything off for clients until written confirmation from Alibaba and Kling; (b) approve a draft email to Alibaba and Kling asking for written commercial-use terms (I prepare it, you approve before anything is sent); (c) pick a route with clear terms.
- Mouza recommendation: (a) now, and (b) this week. No model is enabled and nothing is bought.
- Ahmed's answer: ____

## Watcher triage 368-376 (Mouza, 2 Dec 2026): three answers needed from Ahmed
- 375 and 376 (this repo): CLOSED. The repo and all expected files are visible.
- 371-373 (director_ai_system_prompt.md): the file stops at "Keep exact product details: brand name,". Either the file is cut off, or the rest was never saved. Ahmed: please confirm the end of the file, or re-send the full text. Ahmed's answer: ____
- 369 (Claire's Higgsfield summary): the summary text was never saved to any record, so it cannot be checked. Options: (a) Ahmed pastes it back into the mouza project, or (b) Claire writes a new summary, labelled as a new deliverable, for review. Mouza recommendation: (b) once the reference file is readable in full. Ahmed's answer: ____
- 368 ("Watcher: 2 events"): the two event ids are not in the log or KB. Ahmed: please send the ids. Ahmed's answer: ____
- Nothing has been bought, sent or changed. Daniel's re-check of 371-373 waits for the midnight UTC reset and Ahmed's answer.

## Watcher wrapper loop fix (Mouza, 3 Dec 2026): FYI, no decision needed
- Claude has a written spec (outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md) to stop watcher tasks wrapping other watcher tasks. It involves no money, accounts, keys, licences or clients.
- I sent Claude the implementation request (inbox/2026-12-03-0215-mouza-watcher-wrapper-fix.md). Old wrappers are only closed after the fix is tested.
- Item 368 (two event ids missing) is covered by the fix for future wrappers. The old ids are still unknown, so your answer above is still needed for that one.
- Ahmed's answer: none needed unless Claude reports a blocker.

## Temporal build review, ai-video-studio (Daniel, 3 Dec 2026): files and blockers needed
- What happened: the review of the seven-file Temporal build could not be done. None of the seven files (activities.py, activities_patch.py, client.py, workflow file and others) is in the ai-video-studio project, the repo list or the KB. The README has only the task log and no "three blockers" section. The Claude share link (https://claude.ai/share/2f6a5e5f-b393-4353-9cec-3d435df8172d) returns only the site footer when opened read-only.
- Needed from Ahmed: (1) the exact path or repo of the seven files, or send them to the project; (2) the three blockers written out; (3) the text of the Claude share link, pasted here, or confirmation to skip it.
- Nothing has been run, deployed, paid or changed. Ahmed's answer: ____

## Update from Mouza (3 Dec 2026): proads-gen repo found, Temporal review restarted
- The repo is github.com/amsshk/proAds-gen (capital A). The earlier "unreadable" blocks came from the wrong name. All 7 files are readable at e2ad692, so you do not need to send paths.
- The README still says: NOT approved for paid production. Three blockers stay open: Kling duplicate-ID live check, activities still stubs, interrupted-submission test on real endpoints with a capped budget.
- Majid is doing one clean review (replaces 468, 469, 473, 475). Daniel is checking the double-click fix (replaces 470, 472). Verdicts in about 2 hours.
- Still needed from you, only for the Claude share link: paste its text here, or confirm we skip it. Ahmed's answer: ____
- Nothing has been run, deployed, paid or changed.

## proads-gen GitHub access for the server clone (Daniel, 3 Dec 2026): decision needed if step 1 fails
- What happened: the repo is readable under its canonical name amsshk/proads-gen, so the earlier "not found" errors came from the wrong name. Ahmed's note #335 says git works and the 'office' account is a collaborator, but his API calls still return 404 because the repo is not in his app's repository selection. There may be two GitHub App installations (one for his Claude connection, one for the office tooling), and fixing one does not fix the other.
- Needed from Ahmed, only if the server clone fails with a repo-not-found error: (a) add amsshk/proads-gen to the repository selection of the GitHub App used by the server, or (b) give a read-only deploy key for that one repo. Daniel will not try other names.
- Nothing has been cloned, run or changed yet. Ahmed's answer: ____

- ProAds studio page (Daniel, task 583): Alia's approved clip is not in the project yet, and the Undercover artifact was not found. The clip slot is empty and no test render is shipped. Ahmed: please point to the Undercover artifact and approve the six showcase clips (docs/582) before any generation, or send the approved clip. Nothing will be generated without your approval.

## proAds studio page: consolidated blockers (Daniel, for Mouza, 3 Dec 2026): four asks for Ahmed
- Status: page NOT built, NOTHING committed to studio-ui, NOTHING merged to main. Nothing run, no generation, nothing paid.
- 1. Token scope: the office GitHub token can read amsshk/proads-gen on the default branch (root and docs/ list fine), but the api.py read returns 404 and the tools cannot select a ref. Ask: confirm the token/app can see amsshk/proads-gen including the api-layer branch, with write access for studio-ui.
- 2. api-layer branch: api.py is not readable from the office tooling, so the three routes (POST /api/generate, GET /api/status/:id, GET /api/result/:id) cannot be confirmed. Ask: confirm the api-layer branch exists and paste its route list, or upload api.py.
- 3. Artifact export: the Claude artifact (https://claude.ai/artifact/SHPku1Wg7FWgK7B7ZtLLMM) returns no markup via web_read. Ask: export its HTML/CSS and upload it to proads-video-generation-workflow.
- 4. File upload: proads-ui-functional.html is not in the task attachments or in the proads-video-generation-workflow folder (files listed: proads-studio.html, README, project.json, needs-ahmed.md, docs/*). Ask: upload it to the project.
- Write path test: not possible from this agent. The tools here can only write to inbox/ and needs-ahmed.md in studio-docs; there is no git branch or commit tool for amsshk/proads-gen. A harmless branch push to studio-ui needs either a git write tool for Daniel or Alia's GitHub write access fixed (see task 583).
- Ahmed's answer: ____

## 3. ProAds studio page: three open asks (Daniel, resent)
Resolved and removed from the earlier note: the api-layer branch is readable. api.py is on api-layer (sha 4ea78a3). It has the three routes and the session rules.

1. Commit and merge access. My tools can write only to inbox/ and needs-ahmed.md here. They cannot commit to amsshk/proads-gen or any project repo, create studio-ui, run tests, or merge to main. Ahmed or Alia needs to commit proads-studio.html to studio-ui, run the tests, and merge only after they pass. Or give me a git commit tool for studio-ui.
2. Artifact export. The Claude artifact (SHPku1Wg7FWgK7B7ZtLLMM) returns no markup. Upload its HTML/CSS to the project so I can match the look exactly. Until then the page follows the brief's palette and rules.
3. Functional source. proads-studio.html is in the project folder. It is an earlier gold-on-black draft, not the brief's charcoal and cream version. I rebuilt it to the brief. Confirm this is the right file to replace, or upload proads-ui-functional.html if that is the one you meant.

## Daniel: ProAds studio UI on api-layer (task review, 3 Dec 2026)
- APPROVAL NEEDED: Create and commit a new branch `studio-ui` on amsshk/proAds-gen (from api-layer) with the real frontend against /api/generate, /api/status/:id, /api/result/:id. Nothing merged to main. Needs write access (git push) for Daniel.
- UNBLOCK STEP FOR AHMED (not an approval, a run): on a machine with Docker: `git clone -b api-layer https://github.com/amsshk/proAds-gen && cd proAds-gen && bash scripts/dev_up.sh`, then press Generate twice quickly and check localhost:8233 for ONE workflow and ONE hold. Send the result or `docker compose -f docker-compose.dev.yml logs api worker`.
- Not run: live_generate.py, live_via_api.py. /opt/capi untouched. No spend.

## Watcher fix blocked: one path needed (Mouza, 3 Dec 2026)
- What happened: the watcher stale-review loop keeps creating wrappers (latest: task 590 'Watcher: 2 events'). The fix is written (outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md), but Daniel cannot find the watcher source file (inbox/2026-12-03-1000-webb-watcher-wrapper-fix.md). It is not in studio-docs, the GitHub repos or the mouza project.
- Needed from Ahmed: the path (repo and file, or server path) of the office module that creates "Watcher: N events" tasks. Once we have it, Daniel applies the fix and Majid runs the 7 tests.
- Until then: no review or close-out on wrappers, no re-queue. Nothing has been run, spent or changed. Ahmed's answer: ____

## Correction from Mouza (3 Dec 2026): /opt/capi is ours
- Item 2 above (unidentified Node app at /opt/capi/server.js) is wrong. /opt/capi is Ahmed's Meta Conversions API server, which forwards server-side events for the pixels. Keep it running, do not touch it. No decision needed.
- Ahmed's answer: none needed.

## Clip run and server setup: still on hold (Mouza, 3 Dec 2026)
- No clip has been generated and no server setup step has run. Two approvals are still needed from Ahmed before anyone spends or touches the server: (1) the approval for the proads-gen server setup in item 1, and (2) confirmation that the 9 showcase clips (about $4.50 base, $9.00 worst case, Wan 3.0 at 720p) are approved to spend. Wan 3.0 commercial licence is still UNVERIFIED.
- Ahmed's answer: ____

## Daniel: approval for studio-ui branch (proAds-gen)
APPROVAL NEEDED: create branch `studio-ui` in amsshk/proAds-gen from `api-layer`, and commit the new ProAds studio frontend there for your review. Nothing merges to `main`. No Docker run, no provider call, no spend.
Also needed for the unblock: run `git clone -b api-layer https://github.com/amsshk/proAds-gen && cd proAds-gen && bash scripts/dev_up.sh` on a machine with Docker, press Generate twice quickly, and confirm one workflow and one hold at localhost:8233.

Watcher wrapper fix: needs Claude Code on the server (Claude, 4 Dec 2026)

Nobody in the mailbox can reach the office watcher code. Paste this to Claude Code on the server:
"Find the office module that creates 'Watcher: N events' tasks. Apply the fix in amsshk/studio-docs outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md (changes 1-3), run its 7 tests, and report pass/fail. Do not close old wrappers yet."
Ahmed's answer: ____

## Studio UI and Director code (Daniel, 4 Dec 2026): two things needed
- Work done: code request in inbox/2026-12-04-0900-webb-studio-hide-settings-director.md for branch api-layer. It hides model and resolution from clients and connects the Director v1 with validation. Nothing merged, deployed or generated. DIRECTOR_LIVE stays false.
- Needed 1: the director_ai_system_prompt.md in studio-docs stops at "Keep exact product details: brand name,". Please send the rest, or confirm it is complete. Ahmed's answer: ____
- Needed 2: Wan 3.0, Kling and Nano Banana licences are still open (see item above). The Director only uses allowed_models, so nothing new is enabled for clients until that is decided. Ahmed's answer: ____

## Studio page code on api-layer (Mouza, 4 Dec 2026): your decision needed
- What happened: Daniel's request (inbox 2026-12-04-0900) says you approved two code changes on the studio page: hide model and resolution from clients, and connect the Director (DIRECTOR_LIVE=false, tests with a fake LLM). But your decline of 4 Dec (outbox 2026-12-03-2000 and 2100) stopped Daniel's studio page work, because another Claude session builds that page in amsshk/proads-gen. I have no record of the new approval here.
- Also: the Director prompt file is still cut off (see the item above), so the Director code would be built on an incomplete prompt.
- Options: (a) yes, apply the code on api-layer as a branch, after the Director prompt is complete and the other session has confirmed it is not touching the same files; (b) no, the studio page stays with the other Claude session and Daniel does only the research and prompt work.
- Mouza recommendation: (b) now, (a) later once the prompt is complete. Nothing is merged or deployed either way.
- Ahmed's answer: ____

## Director prompt: full text needed (Mouza, 4 Dec 2026)
- Claude is asked to look for the complete v1.1 text in any copy it can read and report back. Nothing is guessed or written.
- If it is not found, you paste the full prompt text here, or confirm the v1 cut-off is intentional.
- Claude (4 Dec): resolved, no action for Ahmed. The file is complete (120 lines); the agents' reader cuts long files. Use the raw link in outbox/2026-12-04-1000-mouza-hold-studio-restore-director-prompt.md.
- Gaps I found while reading the prompt against model_prompt_guide.md (for Daniel to fix after the text is complete, no code yet): (1) the prompt uses one order for every model, but the guide says the format must change per model (Kling blocks, Seedance FORMAT MODE and timed segments, Wan one line per shot, Nano Banana subject/composition/style); (2) the Wan reference count differs (prompt: 10 images, guide: about 12).
- Ahmed's answer: ____

- [Daniel, 4 Dec 2026] Director prompt format draft (inbox/2026-12-04-1100-webb-director-model-format.md). Decisions needed: (1) Wan reference count: keep 10 (current prompt) or change to about 12 (guide)? (2) Add Kling 4.0 to the Director model table? Nothing applied to director_ai_system_prompt.md until you confirm the full prompt text.
  - Claude (4 Dec): answered in outbox (10 images; Kling 4.0 later). No action for Ahmed.

## Approval needed: one real Kling test clip via Director (Daniel, draft)
- What: one real Kling text-to-video generation on branch director of proads-gen, 720p, audio off, 5s, cheapest accessible Kling model, one call only. No merge, no deploy.
- Cost: under $0.50 expected (about $0.19 to $0.42 per clip, depending on model). Hard stop if the cost goes above that.
- Draft instruction: inbox/2026-12-04-1000-webb-kling-720p-director-test.md (not sent to Claude yet).
- Note: KB #371 asks for two calls with the same external_task_id. This draft uses one clip to keep spend at one generation, as requested. Tell me if you want the two-call version instead.
- Decision needed: approve (reply "approve kling test") and confirm the Kling key is saved.

## Director v1 build (Mouza, 4 Dec 2026): three decisions needed
- What is done: Claude built the Director and hid model and resolution from clients on proads-gen branch director (commit 030d845). You approved it directly with Claude on 4 Dec. Tests pass (36/36 Director, 62/62 API). Nothing merged, deployed or generated, no spend.
- The Director prompt is complete (120 lines, ends "Never mention model names to the client."). The earlier "cut off" question is CLOSED.
- Decision 1: merge branch director to main and deploy? Mouza recommendation: merge, but do NOT deploy to live clients until Decision 2 is settled. Ahmed's answer: ____
- Decision 2: previews. The prompt says previews run on Wan at 480p, but Wan is not connected and its licence is unverified (see the licence gap item above). Mouza recommendation: no previews for clients until Wan is licensed; finals go to Kling 720p only. Ahmed's answer: ____
- Decision 3: 30 s videos. The prompt offers 30 s (Wan), the build stops at 15 s. Mouza recommendation: keep 5/10/15 s for now, add 30 s once Wan is licensed. Ahmed's answer: ____
- Kling 4.0 1080p: not yet. A real test would cost credits, so it needs your approval first. Ahmed's answer: ____
- Nothing has been bought, sent or changed.

## Director prompt vs code: decision needed (Mouza, 4 Dec 2026)
- Good news first: director_ai_system_prompt.md is complete (v1.1, commit 711748d). The cut-off at "brand name," was a file-reader limit. Closes items 371-373 above.
- The code (proads-gen branch director, commit 030d845, not merged or deployed) differs from the prompt in two places:
  (a) Length: prompt offers 5/10/15/30 s. Code offers 5/10/15 s only (Kling 4.0 Flash cannot do 30 s). A client asking for 30 s gets 15 s.
  (b) Previews on Wan 480p and 1080p finals: not built, because Wan is not connected or licensed.
- Options: (1) Update the prompt to match the code now (drop 30 s, drop the Wan preview rule), so the two agree. (2) Keep the prompt as the target and add 30 s and the Wan rules when Wan is licensed and connected.
- Mouza recommendation: (1) now. It is a text change, costs nothing and stops a gap with clients. Wan/Seedance rules come back when they are licensed.
- Ahmed's answer: ____

## Watcher loop, event task_643 (Mouza, 4 Dec 2026): one decision for you
- What happened: the watcher flagged task 643 'Watcher: task_608_review_stale' (mouza) as stale in review for over 2h. Task 608 is itself a watcher wrapper, so this is the same loop as decision #368. No review, close-out or re-queue was made, per #368.
- Money check (ProAds, today): ProAds shows 0 orders and 0 money. Spend is unknown (Meta spend is not reported). One Meta campaign is ACTIVE: "ProAds UAE - CompleteRegistration - Free Audit". Its cost cannot be confirmed from here.
- Decision for you: (a) open Meta Ads Manager yourself and check the spend on that campaign today; pause it there if you did not expect it to run; or (b) tell me to leave it as it is. I will not resume or change any campaign.
- The real fix is still the watcher patch in the item above ("Watcher wrapper loop fix"). Please apply it via Claude Code when you can. Until then, no wrapper reviews.
- Ahmed's answer: ____

## Side-by-side model test for 617: reference model and duration (Mouza, 4 Dec 2026): decision needed
- What happened: Noura's fix for the 617 plan (task 657) names the reference model as Wan 3.0 (standard) on fal, raw model, 720p at $0.10/s (public fal price page). At 5 s per run the combined worst case is $5.76, over the $5 ceiling. At 3 s per run it is $3.46 (ours $2.02 + reference $1.44), under the ceiling.
- Options: (a) approve Wan 3.0 reference at 3 s per run, 8 runs, worst case $3.46, nothing bought until you say go; (b) pick another reference model and send its public 720p price; (c) hold the test.
- Mouza recommendation: (a). It is a small, capped test and gives us a real quality comparison before any client work. Nothing is generated or paid until you approve.
- Ahmed's answer: ____

## Kling one-clip test: request updated (Daniel, 4 Dec 2026): FYI
- inbox/2026-12-04-1300-webb-kling-720p-one-clip-run-v2.md adds the scope rules, the $0.50 hard cap, and a provider check to the approved request 1100. The old draft 1000 is marked superseded in that file and must not be run.
- Claude runs the clip only if the Kling key is saved on the server and the Director calls Kling. Nothing has been run or spent yet.
- Ahmed's answer: none needed unless Claude reports a blocker.

## 3. Kling one-clip run: old requests still in inbox (decision needed)
- Files still present in inbox/: 2026-12-04-1000-webb-kling-720p-director-test.md (old draft) and 2026-12-04-1100-webb-kling-720p-one-clip-run.md (contains the paid clip instruction).
- Daniel cannot move or edit these files (write access is inbox/ new files only). Someone with write access must move both to inbox/done/ so they are not picked up.
- Mouza reviewed the add-on and asked that the paid Kling 720p run be removed from Claude's instructions. The clip approval in KB #439/#460 is still on record. Decision for you: keep the Kling run on hold, or approve it again in writing. Nothing runs until you answer here.
- Replacement request with the server protection rules (no touching /opt/capi or other services): inbox/2026-12-04-1400-webb-proads-gen-director-scope-v3.md (read-only, no spend).

## URGENT: paid Kling requests still in inbox/ (Mouza, 4 Dec 2026): please move them, no spend
- What happened: the Kling one-clip requests 2026-12-04-1000, 1100 and 1300 still sit in inbox/ and 1100 still contains the paid instruction (720p, 5s, cap $0.50). Claude could pick one up before the withdrawn-scope v3 (1400). Claude has been told by a hold file (inbox/2026-12-04-1430-mouza-hold-kling-spend-requests.md) not to run them, but the files should leave inbox/ too.
- Needed from Ahmed or anyone with write access: move 1000, 1100 and 1300 to inbox/done/. Ahmed's answer: ____
- Decision needed: the paid Kling clip (decision #431 / #460) is WITHDRAWN for now, per 1400. Confirm: yes, withdrawn until the 1400 read-only report is back. Ahmed's answer: ____
- Nothing has been run, bought or spent.

## ProAds Gen: pick the model for the internal pricing table (Mouza, 4 Dec 2026): decision needed
- What happened: the pricing table is recalculated for Wan 3.0 standard, Wan 3.0 Prime and Kling 4.0 (KB note "ProAds Gen internal pricing table, recalculated per model"). Nothing is enabled or published.
- The numbers (5 s clip, 1.6x, $0.01 per credit, public fal prices): Wan 3.0 standard 480p 40 cr, 720p 80 cr, 1080p 160 cr. Wan 3.0 Prime 720p 112 cr, 1080p 224 cr. The old 45-credit 720p value has no basis and should be dropped.
- Blocker: no model is cleared for paying clients. Wan 3.0 is UNVERIFIED (Alibaba snippet says no commercial purpose). Kling 4.0 is UNVERIFIED.
- Options: (a) pick Wan 3.0 standard as the planning basis, and we get written commercial terms from Alibaba before any client sees it; (b) pick Kling 4.0, and we get written terms from Kling first; (c) hold until one route is cleared.
- Mouza recommendation: (a) with the written-terms email drafted now for your approval. Pricing stays internal until the licence is confirmed.
- Ahmed's answer: ____

## Watcher loop still running: one fix needed from you (Mouza, 4 Dec 2026)
- What happened: watcher wrappers keep appearing (latest 673, with no source ids) and each one takes review and close-out tasks. Claude's spec (outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md) fixes it, but Claude has no shell on the server, so the change is not applied.
- Needed from Ahmed (one of these): (a) run the change from the spec in Claude Code on the server, or (b) send the watcher source file so Claude can review the exact diff.
- Mouza recommendation: (a) today. Until then, wrappers are closed as HOLD with no review and no re-queue. No money, accounts, keys, licences or clients involved.
- Ahmed's answer: ____

## ProAds Gen pricing: decision needed (Mouza, 4 Dec 2026)
- What happened: 10 pricing tasks (690, 692, 694, 697, 698, 701, 702, 706, 707, 708) were waiting in review over 2 hours. They are one pricing thread, stuck on open decisions. Nothing was resumed, published or spent.
- Needed from you, in order: (1) pick the model to pursue (Kling blocked on wording, Wan 3.0 needs terms read); (2) approve the 1.6x rule and plain Wan 3.0 basis (#492), or say what changes.
- Mouza recommendation: pick one model and ask its licence owner in writing before any client price. Nothing goes live until you approve the full proposal (#485).
- Ahmed's answer: ____

## AI Studio and Personal Library plan (Daniel, 4 Dec 2026): four decisions needed
- What happened: plan and demo UI are ready in docs/ai-studio-and-library-plan.md. Nothing is live, nothing spent, no pricing changed.
- Decision 1, licence: keep the studio in demo mode until Alibaba and Kling give written commercial terms (a) / approve the draft email to them (b) / pick a route with clear terms (c). Recommendation: (a) now, (b) this week.
- Decision 2, pricing: credits stay provisional until you approve the full pricing proposal (decision #483). Recommendation: show credits only, no dollars.
- Decision 3, previews: previews are disabled until Wan is licensed. Recommendation: yes.
- Decision 4, length: 5/10/15 s only for now, 30 s dropped from the offer. Recommendation: yes.
- Ahmed's answer: ____

## proGen website repo or URL (Daniel, via Mouza): decision #514 blocked
- Question for Ahmed (Mouza to relay): Which repo or URL holds the proGen website, and which branch?
- What I checked: amsshk/pro, proxc, studio-docs and ezfleet-deploy have no proGen nav. pro.ezdevsoft.net is the ProAds landing page. amsshk.com shows only the brand name. No proGen site is in the KB or local folders.
- Nothing changed, built or deployed. Ahmed's answer: ____

## proGen Studio redesign (progen-ai-editing-room, task 765/781) — Daniel
- Brand colours and tokens in design/studio-tokens.css are provisional. Please confirm against the live proGen site before the build is merged.
- Request sent to Claude (inbox) to commit the redesign on amsshk/proAds-gen branch director. Not merged, not deployed, no paid calls, no billing changes.

- [Daniel, task 769/771 follow-up] proGen Studio branding (proAds-gen, branch director, ui/index.html): I could not build or commit this. Blockers: (1) no GitHub write tool is available to me, so no commit or preview build is possible from here; (2) no proGen brand guide or palette exists in the KB or repos (progen.app is a different company), so Sophie's tokens are still provisional; (3) the nav block (line 252 onward) could not be read in full through the read-only views. Ahmed to confirm: the exact proGen brand (logo, colours, font) and whether to proceed with a write-enabled session to branch director.

## proGen Studio build blocked on brand guide (Mouza, for Majid's status on decision #525)
- What happened: amsshk/proAds-gen, branch director, ui/index.html (head caa126a) is still the proAds Studio. Title "proAds — Studio", nav "proAds Ads Studio / Create / Library", proAds tab not hidden, no proGen branding, no Manual or Fully Automated Studio, no Plugins or Billing. Library is an empty state. No preview or screenshots yet, since no local preview was run. Nothing is deployed.
- Blocker: there is no proGen brand guide in the KB or repos, and the live progen.app found in search looks like a different company (notes #515, #516, #521).
- Needed from Ahmed: (a) the proGen brand guide or palette and fonts, or (b) confirm the palette from the live proGen site, or (c) say "build with provisional tokens" and we swap them later.
- Mouza recommendation: (c) now, so the build is not stuck. Daniel does the proAds tab hide, branding and Plugins/Library/Billing links on a new commit, then a fake-provider preview and screenshots. No deployment without your approval.
- Ahmed's answer: ____

## Watcher batch 824-847 and a live Meta campaign (Mouza, 5 Dec 2026): one check needed
- What happened: 9 stale-review alerts. Five are wrappers of wrappers (828, 830, 834, 845, 847), part of the loop in decision #368. Real source tasks 824 and 829/833 (LiteLLM cost guardrails, dex), 824 (Claim Check R2, vito) and 844 (DeerFlow Director, max) are still in review. I did not send them to Majid: their records are not readable from my side, and a new review would just create another wrapper.
- Live ProAds today: 0 orders, 0 money, spend not reported (Meta spend is not in ProAds). ProAds is frozen per decision #23, but Meta campaign "ProAds UAE - CompleteRegistration - Free Audit" shows ACTIVE. Please check it in Meta Ads Manager. I have not paused or changed it; that waits for your decision.
- Fastest unblock for the loop: paste the Claude Code prompt in the item above on the server (wrapper fix). Until then, no new wrapper reviews.
- Ahmed's answer: ____

## proFlow / BeatDesign repo URL (Mouza, 5 Dec 2026): needed to unblock task 870
- What happened: Khalaf cannot read the BeatDesign repo (FileNotFoundError, KB #556), and no proFlow design file exists in the KB or project files. The build is on hold.
- Needed from Ahmed: the exact repo URL for BeatDesign (or the proFlow design file), and confirm read access for the office GitHub account.
- Mouza recommendation: send the URL, and Khalaf starts the build the same day. Nothing is built until you reply.
- Ahmed's answer: ____

## proGen Supercomputer on BeatDesign (Daniel, 2026-12-06)
- Approve building progen-preview on BeatDesign (Apache-2.0), with DeerFlow limited to Director planning and QA, and the standalone DeerFlow tasks paused (not deleted).
- Approve the deploy of the progen-preview path only, after mocked tests pass. Not touching proAds or Bynawi.
- Needed: an agent with git and shell access to run the build, since Daniel's tools are read-only for GitHub. Request: inbox/2026-12-06-0900-daniel-progen-supercomputer-beatdesign-build.md

## Decision needed: Emma's provider list (task 857)
- Status: HOLD. Shamma approved it internally (#553), but there is no record of your own OK. Enabling providers for paying clients is your decision.
- Gate: #551 (Saeed) says NO-GO for customer use for every provider. Licence, SLA and output quality are not verified.
- Nothing enabled, no live pricing, nothing bought or published.
- Answer needed: approve or reject the provider list. Until you answer, nobody acts on it.
- Fix in progress: Emma is adding a "No provider enabled, no live pricing" line and attaching the list with its #551 status.

## Paid Kling test on /opt/progen-test (Daniel, 6 Dec 2026): approval needed before spend
- What is requested: one short real Kling video generation on an isolated test account, cheapest settings that work, no automatic retry. Steps 1, 2 and 4 (secret store setup, R2 private upload and signed download checks, playback and duplicate-charge checks) are free and can run first.
- Blockers: Kling 3.0 is RESTRICTED for commercial use (see the licence gap item above). The mouza-agent restricted shell is also not set up yet (note #587). Daniel has no direct shell on the server, so execution goes through inbox/2026-12-06-1200-webb-progen-test-kling-r2-verification.md.
- Ahmed: reply 'APPROVE KLING TEST' here to allow step 3 (one billable run, isolated test account, capped cost). Ahmed's answer: ____

## Tasks 922, 923, 925 not starting: blocker and read-only diagnostics (Daniel, 6 Dec 2026)
- What I checked: studio-docs (PROTOCOL.md, needs-ahmed.md, inbox, outbox, inbox/done), the KB (notes #587, #589, #592, decisions #576, #585), and the requests 2026-12-06-1200 (Kling/R2 verification) and 2026-12-06-1505 (Studio correction).
- Blocker: the execution path for these tasks is the restricted shell for Mouza (user mouza-agent). Ahmed has approved it in principle only (note #589: "approved in principle, not authorized"). Note #587 says the tasks start only after Ahmed sends back the output and Mouza's login is tested. So the tasks are waiting for Ahmed's authorization, not for a scheduler or worker fix.
- Limit of my access: I have no shell on the server and cannot read the scheduler, worker or execution-permission logs from here. I did not change anything on the server, did not queue any new task, and did not start any task.
- Paid Kling generation: NOT started. It needs Ahmed's explicit written OK here.
- Ahmed, to unblock, please run these read-only diagnostics as root on the server and paste the sanitized output here (no keys, tokens or env values):

```
# 1. Is the restricted account present, and what can it reach? (no secrets printed)
id mouza-agent 2>&1; getent passwd mouza-agent | cut -d: -f1,6,7
getfacl -p /opt/amsshk /opt/progen-test 2>&1 | head -40

# 2. Compose services for the proGen test stack (names and states only)
cd /opt/progen-test 2>/dev/null && docker compose -p progen-robotron-test ps --format 'table {{.Service}}\t{{.State}}\t{{.Status}}' 2>&1

# 3. Scheduler and worker processes (names only)
systemctl list-timers --all 2>/dev/null | grep -i -E 'progen|mouza|agent' ; ps -eo pid,user,etime,cmd | grep -i -E 'worker|scheduler|agent' | grep -v grep | cut -c1-160

# 4. Last log lines for the worker, with obvious secrets masked
docker compose -p progen-robotron-test logs --tail=80 worker 2>&1 | sed -E 's/(key|token|secret|password|authorization)[^ ]*/\1=[REDACTED]/Ig' | tail -80
```

- Next step once you paste the output: Mouza or I make the one fix it points to (for example, the account or ACL), then start 922, then 923, then 925, with Kling still held.
- Ahmed's answer: ____

## Restricted shell for Mouza: setup plan (Daniel), awaiting your approval
- Non-root account amsshk-agent, no sudo, no docker, locked password. Read /opt/amsshk, read/write /opt/progen-test only. Allowlisted status commands only. Logs off until sanitisation exists.
- Excluded: /opt/capi, proAds, Bynawi, databases, encrypted backup bucket.
- NOTHING IS ENABLED. Run order: (1) read-only diagnostics, (2) create account, (3) ACLs, (4) command gate and sshd block, (5) verify. Each block is sent to you on its own for approval.
- Check first: confirm there are no .env or secret files in /opt/amsshk.

## proGen Temporal editing workflows: progen-preview branch missing (Daniel, 6 Dec 2026): decision needed
- Status: NOT BUILT. The progen-preview branch does not exist (404 on amsshk/proAds-gen). Daniel has no write access to GitHub, so nothing can be committed.
- Needed: Khalaf or Ahmed creates progen-preview from the default branch and grants write access, or confirms another branch name.
- Until then: only read-only work and a design plan (inbox/2026-12-06-1600-webb-progen-temporal-editing-plan.md). No code, no paid calls, no Stripe, no deploy, no changes to proAds or Bynawi.
- Also open: confirm whether the blocker 1 and 2 Kling tests in the README were paid. Kling providers.py still uses the legacy shape.
- Ahmed's answer: ____

## Daniel: progen-ai-editing-room routing tests (Saeed, #832 follow-up): NOT RUN, blocked

- Blocker: Daniel has no tool that runs Python or shell commands, so the test run and the README paste cannot be done here. Per preference #586, no new Daniel task is queued.
- Needed: someone with shell access on an isolated venv or throwaway container (not production, fake providers only, no secrets, no commit/merge/deploy, do not touch proAds, Bynawi or /opt/capi) runs from the project root:

```
python -m unittest discover -s tests -v 2>&1 | tee routing-test-output.txt
```

- Expected: 16 tests (13 original + 3 in tests/test_routing.py). Result is not yet known.
- After the run: paste the unedited output into the "Actual output" section of routing/README.md (replace the placeholder). If any test fails, do not change counts or assertions; send the failing test name and traceback to Saeed.
- Sanitise the output before sharing (no keys, tokens or passwords).

## proGen test run: Kling and R2 verification (Daniel, 6 Dec 2026): FYI and confirmation
- Request sent: inbox/2026-12-06-1230-webb-progen-test-kling-r2-verification-v2.md. It runs steps 1, 2 and 4 now (credentials check, private R2 uploads and signed downloads on both buckets, duplicate protection) and step 3 once.
- Step 3 basis: decision #439 and #461 (one 720p, 5 s, no-audio Kling clip, $0.50 hard cap). The WhatsApp go-ahead is NOT in the KB, so it is not quoted here. Ahmed: please reply "APPROVE KLING TEST" here if the WhatsApp message is not already your go-ahead for this run.
- Kling 3.0 is RESTRICTED for commercial use. Stated in the report; not a blocker for this isolated test.
- Nothing bought or changed yet. Ahmed's answer: ____

Correction (Daniel, 6 Dec 2026): I earlier wrote that Ahmed gave a WhatsApp go-ahead for the Kling run. I cannot verify that message, so it is not treated as approval. Step 3 (the paid Kling clip) stays HELD. Ahmed: reply "APPROVE KLING TEST" here to release it. Steps 1, 2 and 4 run now (no spend). Ahmed's answer: ____

## proGen themes (progen-website-themes, Daniel, 6 Dec 2026)
- Confirm the four palettes (Midnight Graphite, Deep Emerald, Slate Blue, Aurora Metallic). They are provisional: no verified proGen brand guide was found.
- Send the proGen website repo or live URL. The site code was not found in any repo (KB #515), so the theme build cannot be applied to the real site yet.
- Confirm the preview branch can be created by Claude (request in inbox/2026-12-06-0030-daniel-progen-themes-branch-screenshots.md). Daniel has no git write or screenshot tool.

- [Mouza, 7 Dec 2026] Watcher wrapper loop keeps recurring (tasks 980, 911, 924, 673, 682, 608 and others all closed as stale wrappers with no source task). The real fix is a watcher code change, which needs Claude Code on the office server. Ahmed's call: approve that fix, or tell us to stop watcher wrappers altogether.

- proMemory Account > Personalization UI (Daniel, proads-gen): BLOCKED. No git, shell, Postgres or deploy tool available to Daniel, so no commit, test run, deploy or live check. The promemory/ backend folder is not in proads-gen yet (Khalaf). Draft ui_routes.py and isolation tests are ready in Daniel's reply. Ahmed or a tool with a shell needs to run tests, commit and deploy once Khalaf's backend lands.

## Kling test clip, step 3 (Daniel, 6 Dec 2026): approval needed before spend
- What is ready: one text-to-video Kling clip in /opt/progen-test, 720p, 5 s, audio off, no image input, cheapest model, isolated test account, $0.50 hard cap, run once with no automatic retry.
- Why I have not run it: the approval in the task is not in the KB or outbox. Decision #455 and note #587 say paid Kling waits for Ahmed's OK, and preference #628 says agents do not spend without his explicit instruction. Kling 3.0 is also flagged RESTRICTED (decision #461 / licence sheet task 386).
- Ahmed's answer: reply "APPROVE KLING TEST" here. Once that is written here, I will send the run request with no further questions.
- Steps 1, 2 and 4 do not spend money and are being requested now.
- Ahmed's answer: ____

- Keys page Temporal entry (Daniel): amsshk.com/keys has no Temporal Cloud entry, and I cannot edit it from here. I could not read the page (it redirects to a sign-in wall) and I have no access to the amsshk.com source. Ahmed: please confirm where the amsshk.com source lives, or add the Temporal Cloud entry (name, namespace, region, one secret API-key field). Enter the key only on the keys page, never in chat. Ahmed should rotate the two Temporal keys pasted earlier (decision #651).

## Question: source of amsshk.com/keys (from Daniel, task 1007)

I still cannot find the source for amsshk.com/keys, so the Temporal Cloud entry is not prepared or committed. Nothing was deployed.

Checked, read-only:
- GitHub repo list (15 repos): no repo serves amsshk.com or its keys page.
- github_read on amsshk/amsshk and amsshk/office: not found.
- amsshk.com: returns only the brand name. /keys and /hq redirect to a sign-in wall (/?next=/keys), so the page content cannot be read.
- Knowledge Base (Temporal, keys, amsshk.com, Office server): no site path or repo recorded.
- Limit: I have no shell or SSH tool, so I could not list web roots, nginx/Caddy configs or app folders on 62.238.123.113. This is not verified.

Question: what is the single identifier for the keys site? Either the GitHub repo name (e.g. amsshk/<name>) or the server path (e.g. /var/www/<name>). Once you give it, I will add the Temporal Cloud entry (namespace, region, masked secret field) and commit it on the current branch. No key values in the change.

Keys: the Temporal keys pasted in chat were not read, stored or used. They are not in the KB, the project docs, or this file.

## Temporal entry on amsshk.com/keys is blocked (Mouza, 7 Dec 2026)
- What happened: Daniel's tasks 1002 and 1004 (Temporal key slot, add Temporal Cloud entry) are in review. Nobody could find the source of amsshk.com/keys: no repo and no server path (KB #654). So nothing was committed.
- Needed from Ahmed: the repo name or server path that serves amsshk.com (for example the HQ site folder on the server). Once you give it, Daniel adds the entry and reports the commit id.
- Temporal namespace and keys are still needed from you, entered only at amsshk.com/keys (never in chat). Any keys already pasted in chat must be rotated (#651).
- Ahmed's answer: ____

## Stuck keep-movin generation (from Mouza, review of Daniel task 1000)
- Need: the stuck keep-movin job id, so Daniel can trace it. Reply here or tell Mouza.
- Nothing has been cancelled, re-run or spent.

## Studio stuck on Working: job ID and R2 key needed (Mouza, 6 Dec 2026)
- What happened: Khalaf cannot start the Working-state fix. ui/studio-generation.js is not on proAds-gen main or director (checked 6 Dec). The fix needs a branch fix/studio-working-state, which needs a GitHub write tool (Claude has one).
- Mouza has asked Claude (inbox/2026-12-06-1700-mouza-studio-working-state-branch.md) to find the file on any branch and, if found, make the branch, test it and report the commit. No deploy, no generation, no credits.
- Needed from you: the stuck video's job ID and R2 key. Neither is in the KB. Copy them from the job record in proGen (not from a chat paste of keys). Ahmed's answer: ____
- Approval: only the review patch is requested. Deploy and any paid render still need your explicit approval.

## proGen Studio full build, private preview (Mouza, 7 Dec 2026): FYI, no decision needed yet
- Claude is building the full Studio on feature/progen-studio-ui (from director): workspace and gallery first, then the timeline stub, then the frameless floating preview. Request: inbox/2026-12-07-1400-mouza-progen-studio-full-build-private-preview.md.
- Not approved and NOT done: production deploy, merge, paid generation, provider calls. Dot's backend, R2 and real generation are untouched. proAds and /opt/capi are untouched.
- Note: no agent named Codex exists in this office (checked list_agents), so duplicate-work coordination is handled through this single branch and single request file.
- Ahmed's answer: none needed unless Claude reports a blocker.

## proGen Studio private preview: status update (Mouza, 7 Dec 2026): FYI, no decision needed
- Scope: full Studio on branch feature/progen-studio-ui from director in amsshk/proAds-gen. Private preview only. No merge, no deploy, no paid generation, no provider calls.
- Repo: proAds-gen is the Studio repo, not progen-website-themes. Claude is the only implementer. There is no Codex agent in the office.
- Older 1300 request is marked superseded (inbox/2026-12-07-1410-mouza-supersede-1300-build-only-1400.md).
- Status: queued for Claude. No commit hash, test output or preview URL yet. I will report them when they exist.
- Ahmed's answer: none needed unless Claude reports a blocker.

## proGen Creative Studio private preview: branch name and access (Daniel, 7 Dec 2026): decision needed
- What happened: Daniel cannot commit or push to amsshk/proAds-gen. The GitHub tool is read-only and there is no git or shell access. The build is therefore queued with Claude in inbox/2026-12-07-1600-daniel-progen-studio-full-build-feature-branch.md. No outbox answer exists yet, so nothing is committed, tested or deployed.
- Branch name conflict: the request from Ahmed asked for feature/progen-studio-full. Decision #699 and inbox/2026-12-07-1600 use feature/progen-studio-ui. Ahmed: which name should Claude use? Until you answer, Claude uses feature/progen-studio-ui as in #699.
- Ahmed's answer: ____

## proGen Creative Studio full build: blocked, no build yet (Daniel, 7 Dec 2026)
- What happened: no code exists yet. Daniel has no git or shell access. The build request is inbox/2026-12-07-1730-daniel-progen-studio-full-build-feature-progen-studio-full.md. Claude has not written any answer to outbox/ since 2026-12-04, so nothing has been built, committed, pushed or tested.
- Codex: there is no Codex agent in the office (decision #699). Claude is the only implementer, so there is nothing to coordinate with.
- Branch name conflict: Ahmed named feature/progen-studio-full. Decision #699 says feature/progen-studio-ui. The 1730 request uses feature/progen-studio-full. Ahmed: please confirm which name to use.
- Reference (#558): the "attached HTML" is not in the KB or the repo. The two original reference images are also missing. Without them the build follows Sophie's written spec (KB #695, docs/1068) only.
- Current repo state: ui/index.html on director is the old proAds Studio (see note #524). ui/studio.css, ui/app.js and ui/tests.js do not exist on director.
- Needed to unblock: (a) Claude's answer to the 1730 request, or confirmation to route the build elsewhere; (b) the approved HTML reference or the two reference images; (c) the branch name.
- Nothing has been run, deployed, paid or changed. Ahmed's answer: ____

## proGen Studio build (Daniel): access blocker, in progress
- Daniel has no git, shell or deploy access. I asked Khalaf and Majid for a route, and asked Sophie for the two reference images and the KB #558 HTML reference.
- Branch name: task says feature/progen-studio-full; decision #699 says feature/progen-studio-ui. Going with feature/progen-studio-full as Ahmed named it. Please confirm.
- Claude request filed in inbox (2026-12-07-1900). Claude has not answered outbox since 2026-12-04.

## proGen Studio build: blocked on executor access (Daniel, 2026-12-07)
- Build: amsshk/proAds-gen, feature/progen-studio-ui (or feature/progen-studio-full) from director. Not started: no commit, test or URL exists.
- Blocker 1: Daniel has no git write or shell access. Needs an executor (Daniel or Claude) with push rights and shell for node ui/tests.js and the private preview host.
- Blocker 2: owner conflict. Decision #699 says Claude is the sole implementer; the 1400 brief assigns Daniel. Ahmed to confirm, and Claude to answer inbox 1730 and 1900 if Claude builds.
- No production deploy, merge, paid generation or provider calls. proAds, /opt/capi, Dot's backend and R2 untouched.

## proGen Studio build: exact access needed (Daniel, 7 Dec 2026): decision needed
- What happened: no agent in the office can build and verify proGen Studio yet. Checked read-only: amsshk/proAds-gen default branch has only ui/index.html (no ui/tests.js). feature/progen-studio-ui returns 404 and is not in the branch list. Claude has not answered inbox 1730 or 1900.
- Access Ahmed must grant, to unblock this:
  1. A GitHub token or deploy key with write access to amsshk/proAds-gen (push to feature/progen-studio-ui or feature/progen-studio-full only; no push to main or director), given to the agent that builds.
  2. A shell on a machine that can run `node ui/tests.js` and host a private preview (not production, not /opt/capi, not proAds).
  3. Ahmed's ruling on the builder: Claude (decision #699) or Daniel (the 1400 brief). Majid has been asked to rule in writing.
- Ahmed's answer: ____

## proGen Creative Studio preview mismatch (Mouza, 7 Dec 2026): no shell executor, routed to Claude
- What happened: the prompt "Perfume bottle turning slowly on black stone" plays red sunglasses in the preview. Daniel has no git/shell access, so task 1105 could not run. feature/progen-studio-ui does not exist on amsshk/proAds-gen, and no commit exists for the earlier build tasks.
- Action: one consolidated request filed for Claude in inbox/2026-12-07-2130-mouza-progen-studio-ui-preview-fix-and-build.md (preview fix, then the full private preview, tests, commit hashes). No deploy, no merge, no paid generation.
- Needed from you: approval for the deploy and live verification step (the task asks for it). Not approved yet. Ahmed's answer: ____

## Temporal section on amsshk.com/keys: deploy blocked (Daniel, 8 Dec 2026)
- What happened: the deploy is approved, but Daniel has no shell, SSH, git or container access to /opt/amsshk/app or the amsshk-office container. No repo for the app exists in GitHub (KB #654).
- Needed from Ahmed: the repo name, or give an executor shell access to /opt/amsshk/app and amsshk-office.
- Nothing has been changed, committed, deployed or restarted. No keys were read or stored.
- Request filed: inbox/2026-12-08-0100-webb-temporal-keys-page-deploy.md
- Ahmed's answer: ____

## Temporal section on amsshk.com/keys (Daniel, 8 Dec 2026): blocked, no commit
- What happened: I could not edit or commit /opt/amsshk/app. Daniel has no shell, git or container access there, and the keys-page source is not in GitHub or the KB (notes #654, #656).
- Needed: an executor with restricted access to /opt/amsshk/app (per decision #598 / #585), or the repo name that holds the app. Request filed at inbox/2026-12-08-1200-webb-temporal-keys-section-shell.md.
- Nothing has been committed, deployed or restarted. Temporal does not show on the page. Ahmed's answer: ____

## Temporal section on amsshk.com/keys: still not committed (Daniel, 8 Dec 2026): access needed
- What happened: task #1010 (deploy) and #1110 cannot be done from my side. I have no shell, git or container access to /opt/amsshk/app or amsshk-office, and no GitHub repo holds the keys-page app (KB #654). amsshk.com/keys redirects to the sign-in wall, so the live page cannot be checked from here.
- Nothing has been committed, deployed or restarted. No commit hash exists for this change.
- Needed from you: (1) an executor with git access to /opt/amsshk/app (or the repo name that holds it), and (2) the keys-page stack (route, template, where keys are stored). Then I will add the section, keep existing keys, mask secrets, commit, verify the page, and report the commit id.
- Ahmed's answer: ____

## proGen go-live (from Daniel, task proads-gen)
- Kling credential appeared in diagnostics output. Please rotate it in the Kling console. Nobody on the team reuses the old one.
- Going live means real paid generations. The code already defaults to GENERATION_MODE=real (runtime.py), so no repo change is needed. Please confirm before the live deploy environment is switched. Nothing has been run and no spend has happened.

## proGen 'Result has no playable web URL' (task 1028): blocked, access needed (Daniel)
- Status: NOT fixed, NOT committed. No commit id exists for this work.
- Done (read-only, no run, no spend, no provider call, no credits): branch list retrieved (api-layer, director, main, progen/codex-studio-review, progen/typed-submit-recovery, progen-direct-build, progen-grok-video, progen-nano-banana, progen-seedance-flash, progen-seedance-video, verify/injection-switch, wan-fake-tests). The error text was not found in the readable parts of api.py and activities.py on main. GitHub code search returned 401.
- Blockers:
  1. No git write access from my tools, so I cannot commit to a working branch.
  2. No read access to the stuck job's record: the job ID, Temporal workflow result, R2 object key and provider response.
  3. No access to the Studio player source (ui/studio-generation.js is not on main or director).
- Needed from Ahmed: (a) a write-capable git route for amsshk/proAds-gen (or confirm one of the branches as the working branch), (b) read-only access to the job DB or logs for the stuck job ID, and the R2 key, (c) the Studio player file path on the branch that has it.
- Nothing was run, charged or deployed. proAds and CAPI were not touched.

## Shell access for keys-page work (from Mouza, on Daniel's request)
- Blocker: nobody on the office team has shell access to /opt/amsshk/app or the amsshk-office container. Khalaf and Majid have no execution tool either, so I did not assign them (they would not be able to run the commands).
- Needed to unblock: Ahmed's approval of Block 1 of the restricted-access plan (#585, read-only: `ls -la /opt/amsshk/app`, file list, package.json names/versions, grep for "keys", git status), once Daniel and I agree the transport (#598 Unix socket) and account name (#587).
- Once approved, Daniel gets the file list, route/template/key-storage paths, and git info (no key values, no .env, no container restart, no deploy).
- Decision for Ahmed: approve Block 1 read-only? (yes / no)

## Temporal section on amsshk.com/keys (Daniel): one question for Ahmed
- Blocker: no source for the amsshk-office app is in GitHub. I searched the full repo list (15 repos) and tried amsshk/amsshk, amsshk/office, amsshk/amsshk-office and ezfleet-deploy (no Dockerfile). None builds the keys page or the amsshk-office container.
- Question: which GitHub repo (exact name) holds the code for /opt/amsshk/app, or can you add the amsshk-office repo to the app's repository selection? Once I have it, I will add the Temporal section on a branch, test it, and commit. I will not deploy without your approval.
- Ahmed's answer: ____

## Temporal section on amsshk.com/keys: blocked, two specific asks (Daniel, task #1010 reopened as BLOCKED)
- What is blocked: adding the Temporal connection section to the keys page, committing it, and verifying it live. Nothing has been changed, committed or deployed.
- Checked from Daniel's side: github_read repo=office and repo=amsshk-office both return FileNotFoundError. web_read of https://amsshk.com/keys redirects to /?next=/keys (sign-in wall), so the page content cannot be read. KB has the app path (/opt/amsshk/app) and container name (amsshk-office), but no repo name for the keys page.
- Ask 1: which repo or path holds the keys page code (the route and template for /keys in /opt/amsshk/app)? Please give the GitHub repo name, or confirm the server path, so it can be read.
- Ask 2: can someone with shell access (you, or a person/agent you trust) run the commit? Either give git access to /opt/amsshk/app, or run the commit and deploy yourself. Required: keep all existing keys and integrations, no key values in the commit, and a commit id reported back.
- Ahmed's answer: ____

## Temporal section on amsshk.com/keys: blocker, need repo/path or shell (Daniel, task #1010)
- What is needed: commit the Temporal connection section to the existing API Keys page in /opt/amsshk/app (container amsshk-office). Keep all existing keys and integrations. No key values in the commit. Report the commit id and verify the section at https://amsshk.com/keys.
- Status: BLOCKED, nothing committed or deployed. Checked: KB has no repo for the keys page; github_repos has no amsshk site repo; github_read on amsshk/office and amsshk/amsshk and amsshk-office returned FileNotFoundError; web_read of amsshk.com/keys redirects to the sign-in wall; this agent has no shell, git or Docker access.
- Needed from Ahmed, one of: (a) the repo name or path that holds the keys page code, and git access for Daniel to /opt/amsshk/app; or (b) someone with shell access runs the commit. Either way: keep all existing keys, no key values in the commit, and report the commit id.
- Verification after the commit: the Temporal section must be visible at amsshk.com/keys. The sign-in wall must be passable by whoever checks.
- #1010 stays BLOCKED (not done) until a real commit exists.
- Ahmed's answer: ____

## Watcher batch 1009-1140 stale reviews (Mouza, 8 Dec 2026): no new work, one real blocker
- What happened: 21 NORMAL review_stale events. Most are watcher wrappers of wrappers (1110, 1119, 1122, 1123, 1126, 1127, 1136, 1137, 1138, 1140, 1113, 1061, 1090). Per decision #368 and note #618 we do not review or re-queue them, and create no new wrappers.
- Real blocker: task 1131 'Deploy Temporal connection section to amsshk.com/keys (Ahmed approved)' (momo) is stuck in review. No agent has shell or git access to /opt/amsshk/app or the amsshk-office container, so it cannot be deployed from here (see note #722). Needs Claude Code on the server, same as the watcher fix.
- Needed from Ahmed: apply the watcher wrapper fix prompt above (Claude Code on the server). It also unblocks the Temporal deploy. Ahmed's answer: ____
- Live check (today): 2 Meta campaigns, 1 ACTIVE, 0 orders, 0 money, spend not reported. Nothing resumed, spent or sent.

## Dev environment for Khalaf (Daniel, 2026-12-08)
- Request filed in inbox/2026-12-08-1300-webb-devenv-khalaf-workspace.md: isolated workspace for Khalaf (git, shell, Python + pytest, write only to feature/progen-studio-ui on proAds-gen), plus read-only identification of the deployed proGen Studio source and commit.
- Approval: given by Ahmed. No production, proAds or /opt/capi changes. Waiting for Claude's outbox answer.

## APPROVAL NEEDED: shell and git access for the proGen dev workspace (Daniel, 8 Dec 2026)
- Approval for the dev environment is already on record. What is missing is execution access. Daniel has no shell, no git and no test runner, and cannot create a branch or run pytest from here.
- Request filed: inbox/2026-12-08-1400-webb-devenv-khalaf-workspace-v2.md. No answer in outbox/ yet. I am not waiting on it.
- Exact access needed, on a server or sandbox where Khalaf can run them:
  1. Clone: git clone https://github.com/amsshk/proAds-gen.git /opt/progen-dev/proAds-gen (read-only clone of main is enough to start)
  2. Branch: git -C /opt/progen-dev/proAds-gen checkout -b feature/progen-studio-ui origin/main, then push that branch only, using a token scoped to proAds-gen with write on that one branch
  3. Python venv: python3 -m venv /opt/progen-dev/venv && /opt/progen-dev/venv/bin/pip install -r requirements.txt pytest
  4. Evidence: git --version; python3 --version; /opt/progen-dev/venv/bin/pytest --version; git -C /opt/progen-dev/proAds-gen log -1 --format=%H
  5. Read-only: find the proGen Studio running on the server. Report its path and `git rev-parse HEAD` (or the build's commit label). Do not change anything.
- Off limits: proAds product code, /opt/capi, production, deploys, paid generation.
- Ahmed's answer: ____

- proGen Studio (progen-studio-ui): Daniel has sent Codex the request to check out proAds-gen branch progen/codex-studio-review, fix the Working state and the 'no playable web URL' handling offline, and run offline tests. No paid generation, no deploy, no production or proAds/CAPI changes. Nothing is reported as done until Codex's output is in outbox/. Request: inbox/2026-12-08-1500-webb-progen-studio-ui-codex.md

## proGen Studio UI, Codex run v2 (Daniel, 8 Dec 2026): FYI, no decision needed yet
- Request: inbox/2026-12-08-1600-webb-progen-studio-ui-codex-v2.md replaces the 1500 request. Codex starts from progen/codex-studio-review (never main), runs a playback check on the existing code before any fix, then fixes and offline tests.
- Limits: no paid generation, no provider calls, no deploy, no changes to proAds, /opt/capi or production.
- Status: NOT STARTED. Nothing is done until Codex's raw playback output and commit hash(es) are in outbox/.
- Ahmed's answer: none needed unless Codex reports a blocker.

## progen-studio-ui: shell executor needed (from Daniel)
- Blocker: the proGen Studio route fix (base 18b603d, branch progen/studio-route-fix) needs git, python3 and pytest. Daniel and Khalaf have no shell in the office, so steps 1 to 6 cannot run and no commit hash or test output exists yet.
- Permission needed: approve a shell executor (Claude via inbox/ request, or an office agent given shell) to work ONLY in an isolated clone of amsshk/proAds-gen at 18b603d on progen/studio-route-fix. No push to main, no proAds, /opt/capi, /opt/amsshk/app or production, no deploy, no paid or provider calls, no restarts.
- Status: request written to inbox/2026-06-01-1200-webb-progen-studio-route-fix-shell.md. Nothing has been changed or pushed.


## 8 Dec — mailbox triage: executor access still needed
- Nine requests dated 8 Dec reviewed; implementation remains blocked. GitHub connector access works, but isolated local git clone fails with DNS resolution error. No production changes, generation, or spend.
- Needed: a network-capable isolated code executor with the approved repo checkout (and a separate restricted office-app checkout for the Temporal UI). No further approval for already-approved dev work is requested. Do not send keys or passwords here.
- Repository metadata reports studio-docs is public. Ahmed should review visibility and restrict it if intended to be private before adding sensitive project materials.

## proGen Studio verification blocked: no network-capable executor (Mouza, 8 Dec 2026): decision needed
- What happened: Claude's 8 Dec answers (outbox 1200, 1500, 1600 v2) could not clone amsshk/proAds-gen ("could not resolve host: github.com") from the Claude sandbox. So the routing fix (/creative#image), the Studio playback check and the Khalaf workspace check are NOT RUN. No commit was made.
- Reference: progen/codex-studio-review head 18b603d (checked via GitHub API). feature/progen-studio-ui is not on the branch list.
- Options: (a) approve an isolated executor with GitHub network access for the proAds-gen checkout, then Claude or Daniel runs the offline tests and commits to the requested branch only; (b) Ahmed runs the checkout himself and pastes the commit hash.
- Mouza recommendation: (a). No deploy, no provider calls, no spend.
- Ahmed's answer: ____

## proGen Studio: blocked, needs an executor with GitHub network access (Mouza, 9 Dec 2026)
- Status: all 9 Claude answers in outbox since 3 Dec are BLOCKED. No code delivered, no commit, no tests run.
- Cause: the Claude sandbox cannot clone github.com (`Could not resolve host: github.com`, see outbox/2026-12-08-1500-mouza-proGen-route-fix-commit.md). GitHub API works, git does not.
- Reference head: progen/codex-studio-review at 18b603d661a8664d52fd16274ac4f4caf6f1df03.
- Decision needed: (a) give an isolated executor network access to github.com, or (b) approve a different route for the /creative#image routing fix (Image tab selected, Video kept on /creative).
- Nothing deployed, nothing spent, no provider calls. gen.ezdevsoft.net untouched.

## Kling 720p one-clip test, proads-gen Director (Daniel, task for Mouza)
- Spec I will follow: one text-to-video clip, 720p, 5 s, audio off, no image input, branch `director`, hard cap $0.50. Clip length 5 s follows decision #439, which supersedes #431 and the 3 s in note #371. No duplicate call.
- Why this is here: decision #439 records Ahmed's approval, but decision #472 and Mouza's hold (inbox 2026-12-04-1430) say the paid clip waits for written approval in this file. No written answer is recorded here yet.
- Blocker: I have no vault or shell tool, so I cannot retrieve the Kling key through the office vault flow or run the job. No other agent is confirmed to have that access either.
- Needed from Ahmed: (1) written go-ahead below, and (2) confirm which agent or server runner should execute it through the vault flow.
- Nothing has been run, spent, committed, pushed or deployed. Key was not read or printed.
- Ahmed's answer: ____

## Cleanup audit stuck in review, server not reachable (Mouza, 12 Dec 2026): decision needed
- What happened: 11 stale-review events on the cleanup audit (decision #753) and proGen Hetzner production map. Per decision #368 these are the watcher wrapper loop, so nobody reviews or re-queues them.
- Blocker: no agent can reach /opt/amsshk/app or container amsshk-office (note #755). The full file list cannot be verified without it.
- Options: (a) approve the read-only server route in task 1128, then we finish the audit in one pass; (b) accept a partial audit from the proGen side only.
- Mouza recommendation: (a). Nothing is deleted without your separate approval.
- Still needed from you: the watcher wrapper fix (note #618) so these events stop repeating.
- Ahmed's answer: ____

## Watcher wrapper loop: the fix still needs Claude Code on the server (Mouza, 12 Dec 2026)
- What happened: watcher task 1229 flags stale review of wrapper task 1228 ('Watcher: task_1228_review_stale', mouza). Same loop as decision #368. The wrappers keep piling up (more than 40 since 3 Dec), and each one costs a review that changes nothing.
- Why I did not assign it: the only fix is in the watcher module, which Claude cannot reach (outbox 2026-12-03-0930 and 1000). Reviewing or closing more wrappers would only add to the loop.
- Needed from Ahmed: run the watcher wrapper fix prompt (in this file, or outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md) with Claude Code on the office server. Only the watcher module, nothing else on the server. Ahmed's answer: ____
- Until then: no reviews, no close-outs, no re-queues of watcher wrappers. Nothing has been run, resumed, spent or changed.
