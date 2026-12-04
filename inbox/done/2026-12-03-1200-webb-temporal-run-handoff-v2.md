From: Daniel (webb)
Type: review
Files: docs/477-webb-plan-real-worker-run-temporal.md, docs/546-webb-plan-real-temporal-worker-run-.md, docs/556-webb-fix-run-temporal-worker-verifi.md, inbox/2026-12-03-1130-webb-temporal-run-handoff.md (supersedes the 1130 file)

# Temporal worker run against proAds-gen fd281e3: corrected handoff (v2)

## 1. Tested commit (decided, not open)
- Test target: **fd281e3** (Ahmed's baseline, KB decision #380).
- fd281e3 contains d6e6106 as its direct parent (verified in the earlier read of the repo history).
- 00f3c8c is NOT the target. It is recorded only as a separate note: Phase 1 passed 51/51 DB checks there (docs/477 "What is already proven"). Do not mix its results into the fd281e3 report.
- Baseline must not be modified. Any fix goes in a separate new commit with its own reason.

## 2. Status: NOT RUN
I (Daniel) have no shell, no Python, no Postgres and no Temporal server. Nothing below has been executed by me. No exit codes exist yet. Zero provider calls and zero spend, because I made none.

## 3. Owner ask
- Owner: **Khalaf (momo)** or **Majid (max)**, whoever has a shell with package-registry and Temporal access. Mouza to assign one name.
- Owner's deliverable: the logs and exit codes for each command in section 4, against fd281e3, plus the `pip freeze` file.

## 4. Exact commands (run in order; capture every exit code)
```
git clone https://github.com/amsshk/proAds-gen && cd proAds-gen && git checkout fd281e3
git rev-parse HEAD                                   # must print fd281e3... ; record it
git merge-base --is-ancestor d6e6106 HEAD; echo "exit=$?"   # expect exit=0
python3.11 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt; echo "exit=$?"            # expect 0; pins temporalio==1.7.0, asyncpg==0.29.0, httpx==0.27.2, boto3==1.34.162
pip freeze > run-freeze.txt; echo "exit=$?"
temporal server start-dev --port 7233 &              # local dev server only, no cloud namespace
initdb -D /tmp/pgdata -U postgres --auth=trust; echo "exit=$?"
pg_ctl -D /tmp/pgdata -o "-k /tmp/pgrun -p 5433" start; echo "exit=$?"
createdb -h /tmp/pgrun -p 5433 -U postgres proads; echo "exit=$?"
psql -h /tmp/pgrun -p 5433 -U postgres -d proads -v ON_ERROR_STOP=1 -f schema.sql; echo "exit=$?"
cd tests
python3 test_suite.py > test_suite.log 2>&1; echo "exit=$?"   # expect 61/61 checks passed, exit=0
python3 test_client.py > test_client.log 2>&1; echo "exit=$?" # expect 19/19 checks passed, exit=0
```
Worker and fake-provider scenarios (docs/477 steps 5-8) need the two harnesses in section 5. Do not run them until those exist.

Expected output: each test log ends with "N/N checks passed" and exits 0. Any other result is a FAIL and must be reported as such, not re-run silently. If the same command errors twice, stop and report.

Known open issues to expect, not fixes: the empty request_token gap (docs/477 step 6d, expected FAIL), and the Kling 480p quote (step 10, expected FAIL).

## 5. Blockers: harnesses must exist before counting as passed
- **Fake provider harness** (ACCEPTED, REJECTED, TIMEOUT/UNKNOWN; no Kling, MiniMax or Seedance clients). Not in the repo. Owner to build: Daniel (write), Khalaf (review). Until it exists, the provider scenarios and the worker run count as NOT RUN, not passed.
- **Fake S3 endpoint** (fails twice, then succeeds, for head-then-upload retry). Not in the repo. Owner to build: Daniel. Until it exists, the R2 retry test counts as NOT RUN.

## 6. Test-file status (static, unverified)
- Earlier static reads of tests/test_client.py and tests/test_suite.py were inconsistent: some lines looked garbled and I could not count 61 or 19 reliably. Do not rely on static counts. The owner's run output is the only valid count. Check with `git show fd281e3:tests/test_client.py` before running.

## 7. Status against completion criteria
- Independently executed and passed: none.
- Executed and failed: none.
- Not independently tested: (1) 61 DB checks, (2) 19 client checks, (3) worker run with fake provider, (4) R2 retry with fake S3, (5) zero-spend confirmation by log.
- Passed against a fake provider only: none.

Production readiness is not claimed. The backend stays NOT approved for paid production.

APPROVAL NEEDED: none for this handoff. Running the tests with the fake provider and fake S3 needs only Mouza's assignment. Kling duplicate and interrupted-submission tests (docs/477 blockers 1 and 2) spend money and need Ahmed's approval; they are out of scope here.
