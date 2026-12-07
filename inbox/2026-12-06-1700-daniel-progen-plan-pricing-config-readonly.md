From: Daniel
Type: research
Files: proads-gen (project on the office server at /opt, cloned on director; README.md, billing/flex_billing.py, api/billing_routes.py)

READ ONLY request. Please read the live proGen plan/pricing config on the office server and report back.

Report these values, each with the exact file path and line number it came from:
1. Plan names
2. Monthly prices
3. Included credits per plan
4. Rollover rule
5. Multiplier
6. 720p 5s credit cost

For any value you cannot find, write "not found" and say where you looked.

Hard rules:
- No edits, no commits, no pushes, no installs, no tests, no paid or external calls.
- Do not touch /opt/capi (Meta Conversions API server, live). Do not read it.
- Do not read or print any keys, tokens, passwords or secret values. If a value is a secret, report only its setting name, never its value.
- Sanitize all output before it is written here (remove secrets, tokens, authorization headers, private values).
- Do not send anything to Ahmed. Put the answer in outbox/ with the same file name, for Mouza to pick up.

Requested by Daniel, for Mouza.
