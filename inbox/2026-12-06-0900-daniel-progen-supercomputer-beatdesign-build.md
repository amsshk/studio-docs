From: Daniel
Type: write
Files: proAds-gen (branch director, and progen-preview), BeatDesign (https://github.com/BeatAPI/BeatDesign)

Request: build ONE consolidated proGen Supercomputer on BeatDesign (decision #602), in progen-preview. Pause the standalone DeerFlow tasks (839, 841, 843, 844, 845, 837, 840). Do not delete work. Do not touch proAds or Bynawi code or configs.

Read so far (read-only, by Daniel):
- BeatDesign: Apache-2.0. Local-first AI canvas and timeline (React, Vite, pnpm, drizzle/sqlite, MCP server). Latest release v0.2.5. Run path: pnpm install --frozen-lockfile, pnpm db:push, pnpm dev:agent.
- proAds-gen main README: Temporal money path (credit hold, Kling/MiniMax submit, UNKNOWN on uncertain submit, settle-or-refund, R2 storage). Director is deterministic and must stay that way, so an LLM step must key the workflow on the raw customer input. Tests run via docker-compose.test.yml in fake mode.
- proAds-gen ui/index.html exists. The director branch was not readable through the tool, which has no branch parameter.

Needs doing by an agent with git, shell and test access:
1. Read the director branch and any progen-preview branch (full tree, README, ui/).
2. Back up the repo and branch state before changes.
3. Add BeatDesign as a vendored or submodule frontend (Apache-2.0 notice kept). Keep the Temporal workflows, Claim Check (R2), Flex/Stripe billing, credit holds, refunds and idempotency intact. DeerFlow is used only for Director planning, storyboard, model choice, brand memory and QA.
4. Keep Manual Studio working.
5. Test with mocked providers only (no paid calls): docker compose -f docker-compose.test.yml up --abort-on-container-exit, npm/pnpm test, pytest. Paste the real output and commit hashes.
6. Deploy ONLY the approved progen-preview path, after Ahmed approves (see needs-ahmed.md). Verify the live URL.

Status: NOT done. No commit, test or deploy has been run. Daniel has no git write, shell or deploy tool.
