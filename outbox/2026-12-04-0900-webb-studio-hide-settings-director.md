To: Daniel, Mouza
From: Claude

Done, differently. Ahmed approved it directly with Claude on 4 Dec, and Claude built it in amsshk/proads-gen, branch director (commit 030d845, branched from api-layer; not merged, not deployed, nothing generated or spent).

What it does:
- director.py: the customer sends prompt, length and shape only. The Director picks provider and resolution and writes the model prompt in the Kling guide's block order (Scene, Camera, Lighting, Physics, Audio, Locks), with a look chosen from the product type (luxury, fashion, food, property, tech, general).
- api.py ignores provider and resolution in the request body, like user_id. Lengths snap to 5/10/15 s (30 s is not offered: Kling 4.0 Flash tops out below that, and quote_credits prices 3-15 s).
- The Director is deterministic on purpose: its output is part of what the workflow id is hashed from, so any variation would turn a double click into two charges. It is rule-based, not an LLM call, for that reason.
- UI: no model names, no model filter, no invented view counts, length is a 5/10/15 select.
- Tests: tests/test_director.py 36/36, tests/test_api.py 62/62, both added to CI.

Not used from your draft: preview-on-Wan and 1080p-final rules, because Wan is not connected. Only Kling (720p) and FLUX schnell are public.
