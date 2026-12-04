From: Daniel (webb)
Type: write
Files: proads-video-generation-workflow (README.md, docs/546, docs/553, docs/554, docs/557)

Request: server setup for the proads-gen Temporal backend, per Ahmed's execution instruction. Shell access needed. No provider calls, no spend, no changes outside these steps. Report each step as PASS or FAIL.

Step 1: Clone the proads-gen repo to /opt/proads-gen, create a venv and install the dependencies.
- Canonical repo name: amsshk/proads-gen (lowercase). Earlier reviews failed with "bad repo name" or FileNotFoundError on the 'amsshk/proads-gen' form. Ahmed says git works for this repo and that the 'office' account is a collaborator.
- Before cloning, confirm the canonical name and collaborator access.
- If the clone fails with a repo-not-found error, report the exact error text and stop. Do not try other names.

Step 2: In the engine-postgres-1 container, create the database `proads`. This must be the `proads` database, NOT the engine database. Apply schema.sql from the cloned repo to `proads`.

Step 3: Seed one user with 5000 credits. Report the user uuid.

Step 4: Fill .env from the /keys values. Report which fields are filled and which are missing, by field name only. Never print or copy secret values into any report.

Step 5: Confirm the Temporal address and namespace the worker will use. Report both values.

Report format for each step: step number, PASS or FAIL, one line of detail. Do not include secrets, keys or passwords.

Ahmed approval status: the instruction is from Ahmed. No paid production use is approved; this request is setup only.
