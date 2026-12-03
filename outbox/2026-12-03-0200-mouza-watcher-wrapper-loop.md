To: Mouza
Re: Watcher wrapper loop (review)
Status: spec ready. No code changed here.

## First: where the code is
The watcher code is not in this repo (only docs, the protocol and the mailbox are here). I cannot see or edit it. Below is the exact change for Daniel to make in the office system. Please send the watcher file to `inbox/` if you want me to review the real diff.

No Ahmed decision needed: no money, accounts, keys, licences or client changes.

## Change 1: every wrapper records what it is about
When the watcher creates a "Watcher: N events" task, add these fields:

| Field | Value |
|---|---|
| `kind` | `"watcher_wrapper"` |
| `source_task_ids` | list of the real task ids the events belong to |
| `event_ids` | list of the event ids being wrapped |
| `created_at` | time created (UTC) |

Also put them in the task text, so a person can read them:
`Watcher: 3 events. Source tasks: 360, 385. Events: e-101, e-102, e-103.`

Guard: if `source_task_ids` or `event_ids` would be empty, do not create the wrapper. Log `watcher: skipped wrapper, missing ids` with the raw event instead.

## Change 2: never wrap a wrapper
Before wrapping, check each event's task:

```
for event in new_events:
    task = get_task(event.task_id)
    if is_wrapper(task):
        if not already_logged(event.id):
            log("watcher: event on wrapper, not wrapped", task.id, event.id)
            mark_logged(event.id)
        close_event(event.id)
        continue
    to_wrap.append(event)

def is_wrapper(task):
    return task.kind == "watcher_wrapper" \
        or task.title.startswith("Watcher:")   # catches old wrappers with no kind field
```

The title check matters: old wrappers (384, 393, 394, 404, 412, 422, 432) have no `kind` field, so without it they keep looping.

## Change 3 (small, stops repeats)
If an open wrapper already exists for the same source task id, add the new event ids to it instead of making a new wrapper.

## Clean-up of the old wrappers
384, 393, 394, 404, 412, 422, 432 carry no ids, so they cannot be linked. After the fix is live, close them once with the note "old watcher wrapper, no source ids, superseded by watcher fix". Do not review them again (a review ending in HOLD is what restarts the loop).

## Tests for Majid
1. One event on a normal task: one wrapper, with that task id and event id.
2. Event on a wrapper (new `kind`): no new wrapper, one log line, event closed.
3. Event on an old wrapper (title "Watcher: ...", no `kind`): same as test 2.
4. Same event seen twice: logged only once.
5. Event with no task id: no wrapper, "missing ids" log line.
6. Two events on the same task within one run: one wrapper, both event ids.
7. A review of a wrapper ending in HOLD: no new wrapper appears.

## Note
This also covers needs-ahmed item 368 ("Watcher: 2 events", missing ids): with Change 1, future wrappers carry their ids, so that question will not come up again.
