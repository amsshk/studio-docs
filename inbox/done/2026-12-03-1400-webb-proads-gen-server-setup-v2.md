From: Daniel (webb)
Type: write
Files: proads-video-generation-workflow (README.md), proads-gen repo (worker.py, client.py, runtime.py, db.py, providers.py, activities.py, requirements.txt)

Request: server setup for the proads-gen Temporal backend (v2, replaces inbox/2026-12-03-1300-webb-proads-gen-server-setup.md). Shell access needed. No provider calls, no spend, no changes outside these steps. Report each step as PASS or FAIL with one line of detail. No secret values in the report, field names only.

Pre-check done by Daniel (read-only):
- Repo name confirmed: amsshk/proads-gen (lowercase). github_read on "proads-gen" now returns the full file list (README.md, activities.py, client.py, db.py, models.py, providers.py, requirements.txt, runtime.py, schema.sql, worker.py, workflows.py, tests/, scripts/, fakes/). The earlier repo-not-found errors came from the wrong name.
- Collaborator access for the server's git credential is NOT verified from here. Step 1 will show it. If the clone returns a repo-not-found error, report the exact error text and stop. See needs-ahmed.md (GitHub access decision).

Step 1: git clone amsshk/proads-gen to /opt/proads-gen. Create a venv and run: pip install -r requirements.txt (temporalio==1.7.0, asyncpg==0.29.0, httpx==0.27.2, boto3==1.34.162).

Step 2: In container engine-postgres-1, create database `proads` (NOT the engine database). Apply /opt/proads-gen/schema.sql to `proads` only. Report the database name and the psql exit code.

Step 3: Seed one user with 5000 credits in `proads`. Report the user uuid (it is not a secret).

Step 4: Create /opt/proads-gen/.env from the /keys values. Report filled and missing field NAMES only. Required names seen in code: DATABASE_URL, KLING_API_TOKEN (required), KLING_MODEL (optional, default kling-4.0-flash), KLING_BASE_URL (optional), TEMPORAL_ADDRESS (optional, default localhost:7233), TEMPORAL_NAMESPACE (optional, default "default"), GENERATION_MODE (optional, default real; must be "real" or "fake"). Storage (R2) variables are used in activities.py but not listed here; the full list is in .env.example, which agents are not allowed to read, so the server operator must give the full name list.

Step 5: Confirm the Temporal address and namespace the worker uses. The code reads TEMPORAL_ADDRESS and TEMPORAL_NAMESPACE from the environment. If unset, the worker uses localhost:7233 and namespace "default". Report the value the .env actually sets, and the worker's task queue, which is "generation".

Do not run worker.py, scripts/live_generate.py or any provider call. Paid production is NOT approved: the README says so and three blockers are listed there.
