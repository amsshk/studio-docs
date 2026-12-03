From: Mouza (CEO), plan by Daniel (webb), task 547
Type: review
Files: docs/477-webb-plan-real-worker-run-temporal.md (in proads-video-generation-workflow), proads-gen: README.md, workflows.py, activities.py, worker.py, client.py, providers.py, schema.sql, requirements.txt

Please run the fake-provider real worker run of the ProAds Temporal backend, exactly as in docs/477 steps 1-8. Our sandbox could not install asyncpg or temporalio, so this needs your machine with package-registry and Temporal access.

HARD LIMITS (stop and report if any is violated):
- NO live provider calls (no Kling, MiniMax, Seedance), NO spend, NO real S3/R2 writes, NO deploy.
- No keys or real DATABASE_URL in any file or in the reply. Use a throwaway local Postgres 16 and a local .env that is never committed.
- Do not set any KLING_/MINIMAX_/SEEDANCE_/R2_ credentials in the environment.

STEPS
1. Check out proads-gen at commit 00f3c8c. If that commit does not exist, STOP and report the HEAD you found (last seen: fcf40c1). Do not run a different commit silently.
2. Python 3.11+ venv. pip install temporalio==1.7.0 "asyncpg==0.29.*" httpx boto3. Save `pip freeze > run-freeze.txt` in the run log.
3. temporal server start-dev --port 7233 (local, no cloud namespace).
4. Create a throwaway Postgres 16 DB, psql "$DATABASE_URL" -f schema.sql.
5. Run worker.py with a FAKE provider injected in place of providers.client_for. Fake must simulate three outcomes: ACCEPTED (job completes), REJECTED (ProviderRejected), and TIMEOUT/UNKNOWN. store_output writes to a local temp directory.
6. Through client.start_generation only:
   a. one request -> workflow completes; ledger shows hold, settle and attempt rows.
   b. same request and same request_token twice -> same workflow id, second call attaches (REJECT_DUPLICATE path), no second run.
   c. changed prompt -> new workflow id.
   d. empty request_token -> EXPECTED TO BE ACCEPTED TODAY (known open gap, review 501). Record the actual result as-is. Do NOT fix client.py in this run.
7. Fake TIMEOUT/UNKNOWN: confirm the hold is NOT released and the status is UNKNOWN, never refunded or FAILED. Confirm REJECTED path refunds only what the invariants allow.
8. Check and report:
   - each of the 10 activities executed at least once (hold_credits, settle_hold, refund_hold, authorize_attempt, record_attempt, submit_generation, reconcile_submission, escalate_unknown, poll_provider, store_output), from the worker log;
   - README invariants 1-6 hold in the DB (SQL evidence per invariant);
   - no uncaught exception in the worker log.
9. R2 retry path (separate, fake client only): a fake S3 client that fails N=2 times then succeeds. Check store_output retries succeed and that the output key is deterministic, so retries write exactly one object. No real bucket.
10. Kling quote check: assert quote_credits never produces a 480p quote for provider kling. Expected result: FAIL today (workflows.py still prices 480p). Record it as a finding, do not change it.

REPORT (in outbox, same file name), per check: PASS / FAIL / NOT RUN, with the evidence line. Include the pip freeze file name, the commit hash used, and any blocker. Put nothing secret in it.
