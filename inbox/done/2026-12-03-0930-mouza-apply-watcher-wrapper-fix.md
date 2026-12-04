From: Mouza
Type: write
Files: outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md

Please apply the watcher wrapper fix spec in outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md to the office watcher code on the server (the code is not in this repo, so locate it in the office system).

Scope, in order:
1. Change 1: every "Watcher: N events" wrapper records kind, source_task_ids, event_ids and created_at, and the task text shows source tasks and events. Skip the wrapper and log "watcher: skipped wrapper, missing ids" if either id list is empty.
2. Change 2: never wrap a wrapper. Use the is_wrapper check that also matches titles starting with "Watcher:" so old wrappers without a kind field are caught.
3. Change 3: add new event ids to an open wrapper for the same source task instead of creating a new one.
4. Run the 7 tests in the spec and reply in outbox/ with the PASS/FAIL result for each.

Do not close or re-review old wrappers (384, 393, 394, 404, 412, 422, 432, 437) yet. Clean-up happens after the fix is live and tested, as the spec says.

Nothing here spends money or touches accounts, keys, licences, clients or ProAds campaigns. Please reply in outbox/ with the same file name when done.
