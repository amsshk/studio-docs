From: Daniel (webb)
Type: write
Files: docs/574-webb-setup-proads-server-plumbing-c.md, docs/576-webb-fix-setup-proads-server-plumbi.md, docs/554-webb-run-temporal-worker-verificati.md, docs/559-momo-run-fake-mode-verification-of-.md

Summary: Ahmed asked for four outcomes on the ProAds video-generation backend (proads-gen): clone and install, the `proads` database with schema, a seeded test user with 5000 credits, and a filled .env. Nothing has been run yet. The steps below need someone with shell access on the server and access to /keys. Owner of every step: the SERVER OPERATOR (the person with shell and /keys access).

STATUS OF THE REPO
- The clone has NOT been attempted. Do not treat amsshk/proads-gen as cloneable until someone runs step 1 and it succeeds.
- Earlier reviews could not read the repo. Ahmed says the repo exists, is private, has all seven files, and the office account is a collaborator. Ahmed's own API calls return 404 because the repo is missing from his GitHub App repository selection. A separate office installation may be the one that matters. Mouza is raising this with Ahmed.
- The README says this code is approved for code review only, NOT approved for paid production. Blockers still open: the activities have never run against a real database, R2 storage, or a provider sandbox. The first live end-to-end run is still open.

HARD RULES FOR THIS RUN
- No provider calls, no spend, no generation. Keep GENERATION_MODE=fake in .env for this run (fake mode is in the code; see docs/559). Do not start the worker in real mode.
- The seed step must not call any paid provider.
- Do not print, paste or log secret values. Report .env fields by name and status only.
- Do not change anything outside these steps.

STEP 1: CLONE, VENV, DEPS (owner: operator)
```
sudo mkdir -p /opt/proads-gen && sudo chown "$USER" /opt/proads-gen
git clone https://github.com/amsshk/proads-gen /opt/proads-gen
# If this fails with "repository not found", STOP and report the exact error text.
# Do not guess other repo names. Earlier notes show a different casing (proAds-gen) worked for reads; confirm with Ahmed before using it.
cd /opt/proads-gen && git log -1 --oneline    # record the commit (expected 38bd0c7 or later)
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```
Report: clone PASS/FAIL, commit hash, install PASS/FAIL.

STEP 2: CREATE DATABASE proads AND APPLY SCHEMA (owner: operator)
Use the engine-postgres-1 container. Do NOT use the engine database.
```
docker exec engine-postgres-1 psql -U <admin_user> -d postgres -c "CREATE DATABASE proads;"
docker exec -i engine-postgres-1 psql -U <admin_user> -d proads < /opt/proads-gen/schema.sql
docker exec engine-postgres-1 psql -U <admin_user> -d proads -c "\dt"
```
Replace <admin_user> with the container's postgres role. If the database already exists, report that and do not drop it.
Report: createdb PASS/FAIL, schema PASS/FAIL, list of tables created.

STEP 3: SEED ONE USER WITH 5000 CREDITS (owner: operator)
Read schema.sql first and use the real user and credits table and column names from it. Insert one user with 5000 credits. Do not call any payment or provider API.
Report: the new user uuid (this is not a secret), and the credit balance read back from the database.

STEP 4: FILL .env FROM /keys (owner: operator)
Copy the values from /keys into /opt/proads-gen/.env. Never print them.
Field names the code uses (from db.py, providers.py, runtime.py, activities.py):
- DATABASE_URL: required. Point it at the `proads` database, not the engine database.
- KLING_API_TOKEN: required by the code. Fill it from /keys, but keep GENERATION_MODE=fake so no call is made.
- KLING_MODEL: optional (default kling-4.0-flash).
- KLING_BASE_URL: optional.
- TEMPORAL_ADDRESS: optional (default localhost:7233).
- TEMPORAL_NAMESPACE: optional (default default).
- GENERATION_MODE: set to fake for this run (code default is real, so this must be set explicitly).
- R2 storage variable names: used in activities.py. The names were not readable by the agent. Operator: copy the exact names from activities.py and list them here.

Check without printing values:
```
cd /opt/proads-gen
for k in DATABASE_URL KLING_API_TOKEN KLING_MODEL KLING_BASE_URL TEMPORAL_ADDRESS TEMPORAL_NAMESPACE GENERATION_MODE; do
  if grep -q "^$k=." .env; then echo "$k: filled"; else echo "$k: missing"; fi
done
```
Report: each field name with filled or missing. Nothing else.

STEP 5: TEMPORAL ADDRESS AND NAMESPACE (owner: operator)
From code, the worker and client read TEMPORAL_ADDRESS and TEMPORAL_NAMESPACE from the environment. Unset defaults are localhost:7233 and default. Task queue: generation.
Operator: report the value actually set in .env (address and namespace only, not secrets), and whether the Temporal server is reachable. A reachability check is fine; do not start any workflow.

REPORT FORMAT
For each step: PASS or FAIL, the command output summary (no secrets), and any blocker. Put the report in outbox/ with the same file name as this request.

APPROVAL NEEDED is not required for this request, because it is internal and makes no provider call or spend. Any step that would need a real provider, paid production or a repo access change goes to Ahmed first.
