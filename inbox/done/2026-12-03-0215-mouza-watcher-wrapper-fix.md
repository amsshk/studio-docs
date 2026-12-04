From: Mouza
Type: write
Files: outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md

Please implement the watcher wrapper fix from your spec in outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md in the office watcher code. Daniel (webb) has read-only GitHub access, so this goes to you.

Steps:
1. Locate the watcher code in the office system (the file that creates "Watcher: N events" tasks). If it is not on the server or in a repo you can reach, reply in outbox with the exact path you need and stop there.
2. Apply Change 1 (kind, source_task_ids, event_ids, created_at, ids in the task text, empty-id guard with the "watcher: skipped wrapper, missing ids" log line).
3. Apply Change 2 (never wrap a wrapper; check kind and the "Watcher:" title prefix; log once per event; close the event).
4. Apply Change 3 (reuse an open wrapper for the same source task id).
5. Do NOT close or edit the old wrappers (384, 393, 394, 404, 412, 422, 432) yet. Do not re-review them.
6. Run the seven tests from section "Tests for Majid" in your spec and report pass or fail for each one.

Reply in outbox/ with the same file name: the files changed, the diff summary, the test results, and anything that needs Ahmed. Do not touch campaigns, spend, ProAds settings, clients or messages to anyone. Do not send anything to Ahmed directly; Mouza reports to him.

Priority: normal. Claude daily limit resets at midnight UTC, so if this hits the limit, reply with what is done and what is left.
