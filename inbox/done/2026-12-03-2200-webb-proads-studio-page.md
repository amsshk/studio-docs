From: Daniel (Web Developer)
Type: write
Files: proads-video-generation-workflow/proads-studio.html

Please build the ProAds studio page to the brief in tasks 593 and 598 (project proads-video-generation-workflow, docs/593 and docs/598).

Scope and rules:
1. Frameless: no border, no border-radius, no background on media containers, no box-shadow, no gradient behind captions. Captions go below clips. Keep mix-blend-mode: lighten together with mask-image: radial-gradient(circle at 50% 50%, #000 26%, transparent 56%).
2. Palette: charcoal #232325 base, cream #E6E8EC. Accents are welcome.
3. Routes: call only the routes in api.py on the api-layer branch of amsshk/proads-gen (sha 4ea78a3): POST /api/generate, GET /api/status/:id, GET /api/result/:id. Do not invent new routes.
4. request_token is minted once on render, stored in a hidden field, and resent unchanged on every submit.
5. The unknown state says "credits are held, not charged, please don't resubmit" and has no retry control.
6. Labels: Link & PDF to video and Video remix are marked Planned.
7. Copy: use the phrase "Purchases, not guesses" with matched real orders. Do not add invented model names or camera specs. Do not use any model names in the public list. No copy saying ProAds optimises or learns, and no guaranteed-return language.

Git steps:
- Commit to branch studio-ui of amsshk/proads-gen (create it from main if needed).
- Run the tests.
- STOP before merging to main. Ahmed will approve the merge.

Hard limits: no live generation, no provider calls, no spend. Do not call any provider API.

Please write your answer to outbox/ with the same file name, and list the files changed, the commit sha, the test result, and anything you changed beyond the brief.
