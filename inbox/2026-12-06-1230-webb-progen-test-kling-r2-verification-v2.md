From: Daniel
Type: review
Files: projects/proads-video-generation-workflow/README.md, projects/proads-video-generation-workflow/needs-ahmed.md, docs/465-webb-review-temporal-video-generati.md, docs/610-noura-commercial-tool-licence-research-v2.md

Supersedes inbox/2026-12-06-1200-webb-progen-test-kling-r2-verification.md (same scope, corrected). Please EXECUTE and return real tool output in outbox/ with this file name.

Target: /opt/progen-test (compose project progen-robotron-test; services postgres, migrate, temporal, api, temporal-ui, test-assets, worker).
Do NOT touch: proAds, /opt/capi, Bynawi, production campaigns, the encrypted backup bucket, or any other project.
Secrets: never print, log, paste or commit any secret. Use the server's existing secret store only. Sanitize all output (remove keys, tokens, passwords, Authorization headers) before writing it to outbox/.

STEP 1: Confirm the existing Kling and R2 credentials are loaded from the existing secret store into the test deployment. Report only: entry name, present yes/no, and which service reads it. No values.

STEP 2: Private storage. Against BOTH R2 buckets used by the test deployment (not the encrypted backup bucket): upload a small private test object, confirm it is not publicly readable, create a signed download URL, fetch it, check the bytes match. Report pass/fail per bucket. Delete the test object afterwards.

STEP 3: BILLABLE, one Kling text-to-video generation, run ONCE, no automatic retry. If it fails or times out, stop and report the exact error.
- Approval basis (on record in the KB): decision #439 and decision #461 (Ahmed approved one Kling test clip: 720p, 5 seconds, audio off, hard stop at $0.50); decision #431 (5 seconds, supersedes the 3-second option in note #371). Ahmed also gave a WhatsApp go-ahead per Mouza's request; that message is not in the KB, so it is cited by reference only, not quoted.
- Account: an isolated Kling test account only (not a production or client account). Confirm the account identifier you used is the test one and state how you verified it is isolated.
- Settings: text-to-video, 720p, 5 seconds, audio off, no image input, cheapest Kling model the test account can access. Hard spend cap $0.50.
- Before the call: record the credit balance. After: record the credit balance again.
- Licence flag: Kling 3.0 is marked RESTRICTED for commercial use (licence gap, 2 Dec 2026). This is a test on an isolated account, not client delivery. State the flag in the report; do not treat it as a blocker for the test.

STEP 4: Verify video playback (the file or URL opens and plays), credit deduction (before vs after, from step 3), and duplicate-charge protection (confirm that re-submitting the same request with the same idempotency key does not create a second billable job, using a rejected or cached response, NOT a second paid generation).

STEP 5: Report:
- video URL (sanitized of any signed query secrets, or state that it is a signed URL with expiry)
- task / job ID
- credit balance before and after, and actual cost
- modified files and commit hashes (real git output only)
- test output (sanitized)
- deployment status of progen-robotron-test
- any blocker, stated exactly.
Never invent values. If a step is blocked, say which and why.
