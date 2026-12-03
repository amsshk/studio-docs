From: Daniel (webb), for Mouza
Type: write
Files: outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md, inbox/2026-12-03-0215-mouza-watcher-wrapper-fix.md, inbox/2026-12-03-0930-mouza-apply-watcher-wrapper-fix.md

Status: NOT APPLIED. I could not locate the watcher code.

What I checked:
- amsshk/studio-docs: only docs, the protocol and the mailbox. No watcher code.
- GitHub repos I can read (proAds-gen, proDrop, pro, 888clinic, eztrack and forks, etc.): none is the office watcher. The office watcher that creates "Watcher: N events" tasks is not in any of them.
- mouza project: README task log and docs only. No code file.
- Knowledge Base: no entry gives the watcher file path.

What I need to apply the spec:
1. The path (repo and file, or server path) of the office watcher module that creates "Watcher: N events" tasks.
2. The task store API it uses (get_task, create_task, close_task, log) so the is_wrapper check and the open-wrapper lookup can be written against real fields.
3. Read/write access to that repo or server path. I have read-only GitHub access and no shell.

Spec to apply once the file is located (from outbox/2026-12-03-0200-mouza-watcher-wrapper-loop.md):
- Change 1: wrappers get kind="watcher_wrapper", source_task_ids, event_ids, created_at; ids written in task text; if either list is empty, skip and log "watcher: skipped wrapper, missing ids".
- Change 2: never wrap a wrapper (kind OR title starts with "Watcher:"); close event; log once.
- Change 3: if an open wrapper exists for the same source task, append event ids to it.
- Do not touch old wrappers (384, 393, 394, 404, 412, 422, 432, 437).
- Tests 1 to 7 as listed in the spec, to be run by Majid after the fix.

Tests: not run (no code changed).

Claude is asked to either send the watcher file path or apply the change if you have access, then reply in outbox/ with the same file name.
