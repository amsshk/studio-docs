From: Daniel
Type: write
Files: proAds-gen (default branch): workflows.py, activities.py, client.py, tests/README.md; target branch progen-preview (missing)

# Plan: AI editing, upscale, FPS and export workflows on the proGen Temporal backend (design only, no code)

Status: NOT BUILT. Target branch progen-preview does not exist, and no write access is available. Nothing here is committed or run.

## What was verified (read-only, default branch)
- workflows.py: six invariants are stated in the module docstring and tagged in code (SUBMIT_NO_RETRY, self._unknown, refund gate, _acquire_task, _escalate, DB authorize_attempt + EXCLUDE constraint).
- workflows.py: ProviderCapability per provider (kling REJECTS_DUPLICATE_ID; minimax, seedance, wan QUERY_ONLY; cloudflare NO_RECONCILE).
- activities.py: hold_credits(user_id, amount, idem_key, provider, quoted) inserts generations and credit_holds keyed on idem_key, is replay-safe, and raises InsufficientCredits (non-retryable). settle_hold(hold_id, amount, idem_key) writes credit_ledger keyed on idem_key, so a replay cannot double-debit.
- tests/README.md: test_suite.py (real Postgres, fake provider), test_worker.py (real Temporal, the only test that runs activities.py and workflows.py), CI verify.yml with GENERATION_MODE=fake. The README says activities.py and workflows.py have never executed.
- NOT verified: the full signatures of submit_generation, poll_provider, reconcile_submission, store_output and escalate_unknown. The activities.py read was cut off before them, and the repeated workflows.py read was refused by the tool. I will not guess them.

## Flow per new paid step (AI edit, upscale, FPS boost, export)
Each step is a child workflow pattern copied from GenerateVideoWorkflow, with a different job type:
1. Validate input and quote the price (deterministic, from the same quote table). Price is fixed before the hold.
2. hold_credits with idem_key derived from the request_token (see below). InsufficientCredits stops the flow with no provider call.
3. authorize_attempt (DB gate). Must succeed before any provider call. The EXCLUDE constraint stops two billable attempts for one job.
4. submit (submit_generation, maximum_attempts=1, never auto-retried). Persist the provider's external id before anything else.
5. Outcome:
   - Definitive success: store_output, then settle_hold.
   - Definitive failure (provider final answer, nothing charged): refund_hold.
   - Uncertain (timeout, transport error): mark UNKNOWN. Do NOT refund. Use reconcile_submission per the provider's ProviderCapability. If acceptance cannot be proven, escalate_unknown. Held credits stay held while UNKNOWN.
6. Export and FPS steps consume the output of a prior step. They never call a provider without their own hold.
Editing and upscale providers are only the approved ones. Until their API is verified, each one is capability NO_RECONCILE or unknown, which means escalation on any uncertain result, never a blind retry.

## request_token workflow-ID rule
- Workflow id = hash(customer_id + job_type + raw request payload + request_token). The request_token comes from the client, once per user action (sent again only on retry of the same action).
- Never uuid4 per call (this is the double-charge bug in client.py noted in #323).
- LLM rewrite steps (prompt enhancement, AI editing instructions) key on the RAW input, not on the rewritten text. A double click then maps to the same workflow id, and the second call returns the existing run.
- The same key is the idem_key for hold_credits and the ledger, so one click equals one charge.

## authorize_attempt gate
- Every new job type goes through authorize_attempt before submit. No new job type may call a provider directly. A direct provider call is a bypass and fails review.
- EXCLUDE constraint is unchanged. Its scope must include the new job types.

## Shared Manual Studio and Fully Automated Studio set
- One workflow set, one activity set, one money path. Mode affects only the input layer: Manual Studio sends the user's chosen settings; Fully Automated Studio (DeerFlow planner) generates the same request payload and calls the same workflows.
- The automated planner cannot start a paid step itself. It submits through the same request_token path, so its retries are idempotent too.

## Mocks only in this phase
- Flex billing, Stripe, and the Library: fake adapters in tests. Stripe stays off until Ahmed approves live billing (#517).
- Approved providers: fakes only (fake_provider.py pattern). No paid test, no live Kling, MiniMax, Wan or Cloudflare call.
- Kling providers.py still uses the legacy shape. Any Kling 4.0 path is blocked until KlingClient.submit and .status are rewritten and re-verified.

## Tests required before any merge (all fake, zero spend)
- Replay: same request_token twice returns one hold, one ledger row, one job.
- Double click with a rewritten prompt: one workflow id.
- Timeout after acceptance: UNKNOWN, no refund, reconcile path taken.
- Definitive rejection: refund once, replay does not refund again.
- InsufficientCredits: no provider call.
- authorize_attempt second attempt for the same job is refused.
- Manual and Automated inputs produce identical workflow behaviour.
Run through docker-compose.test.yml and the existing suites, with the real Temporal test in test_worker.py.

## Blockers
1. progen-preview branch missing (404). Khalaf or Ahmed must create it and grant write access.
2. Full signatures of submit_generation, poll_provider, reconcile_submission, store_output, escalate_unknown: not yet readable by me. Needed before code.
3. Kling providers.py legacy shape; MiniMax unverified.
4. README says blocker 1 and 2 Kling tests spent money. Ahmed to confirm.

APPROVAL NEEDED: creating or granting access to progen-preview, and any paid or live test. Nothing is built until then.
