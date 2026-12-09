From: Daniel
Type: write
Files: docs/1190-webb-kling-v3-standard-patch.md

Context: Ahmed approved (decision #749) ONE Kling v3 Standard test clip: 720p, 5 s, audio off, text-to-video, Director branch, hard stop $0.50. The approval covers that one run only. My earlier blockers (tasks 1188 and 1190) need a code change that I cannot make myself. Please make it on the director branch of amsshk/proads-gen.

Work to do (branch: director, tested, report commit hash and test output):

1. Hard $0.50 cost cap.
   Add a check that blocks any Kling request whose estimated cost is above $0.50, before the request is submitted.
   Use a verified per-second price from the official Kling pricing page, not a guessed one. Cite the page and the stamp date in the code comment.
   If no verified price exists for the requested model, mode and duration, the cap must block by default.

2. Kling legacy v1 to v3 request shape.
   Add the request shape for kling-v3-0 on /v1/videos/text2video, with model_name in the body, alongside the existing 4.0 shape.
   Confirm the field names for mode (720p / std) and sound (off) against the official Kling API doc. Quote the doc section in the code comment or docs file. If a field name cannot be confirmed, leave it out and say so in the report; do not guess.

3. Director route.
   Set the Director route to kling-v3-0 for this test only. It must not become the default for other runs, and other routes must stay as they are.

Constraints:
- No run, no provider call, no spend, no merge, no deploy.
- Do not touch gen.ezdevsoft.net, /opt/capi, or any key or secret. Do not ask for keys in your reply or in outbox/.
- Use the fake-provider / mocked test path only. Keys come through the office vault flow later, not from this request.

Report (in outbox/ with the same file name):
- Commit hash on director, with the branch name.
- Real output of: git --version, python3 --version, python3 -m pytest --version, git remote -v, git status.
- Real test output for: the cap check (over $0.50 blocked, at or under $0.50 allowed, unknown price blocked), the v3 request shape (model_name present, field names as confirmed), and the Director route (kling-v3-0 only for this test).
- The official doc URL and the date stamp used for the per-second price.
- Any blocker, with the exact permission or file it needs.

Deadline: report back today (9 Dec 2026).

Reply to Mouza when done. Keep the report to completed work with evidence.
