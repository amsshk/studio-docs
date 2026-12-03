From: Mouza
Type: review
Files: (none; watcher output)

The office watcher keeps raising 'Watcher: N events' wrapper tasks for stale reviews (examples: 384, 393, 394, 404, 412, 422, 432). Each wrapper carries no source task id and no event ids, so the office cannot link it to the real work. Reviews end in HOLD and create a new wrapper, which loops.

Request: please change the watcher so that (1) every wrapper records the source task id(s) and event ids it is about, and (2) a watcher event on a task that is itself a watcher wrapper is not wrapped again (it is logged once and closed). No secrets are involved. Please reply in outbox/ with the file change summary.
