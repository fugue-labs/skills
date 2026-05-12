# Pattern: Automation Inbox And Scheduled Work

## Use When

- Users create scheduled agent work, run it now, pause/resume it, inspect previous runs, or manage an automation inbox.

## Owned State

- Automation definitions and drafts.
- Schedule, target chat/workspace, model/reasoning, environment, and permission settings.
- Current/paused grouping.
- Selected automation detail.
- Previous-run list and read/unread state.
- Pending mutation state per row.

## Inputs

- Templates.
- User create/edit/delete/pause/run-now actions.
- Schedule picker values.
- Target chat/workspace state.
- Run history, task status, archive/read state, and capability flags.

## Derived State

- `saveGate`: valid name, schedule, target, workspace, model, and permissions.
- `rowStatus`: active, paused, missing detail, loading, running, failed, unread, archived.
- `runNowDisabledReason`: target already running, needs input, missing workspace, unsupported host, permission.
- `detailSections`: status, next run, last ran, host, target, schedule, model, previous runs.

## Algorithm

1. Start from templates or blank draft with explicit target and schedule.
2. Validate save gate continuously and show field-level reasons.
3. Preserve drafts when switching templates, targets, or schedule dialogs.
4. Group automations into current and paused sections.
5. Render row hover/focus actions without layout shift.
6. For run-now, use row-level spinner and disabled state, not global ambiguity.
7. For edit/pause/resume/delete, use optimistic update only with rollback.
8. Keep previous runs visible with status, timestamp, source project, unread/read, and open-thread behavior.
9. Handle missing target chat/workspace as a recoverable row/detail state.
10. For special pinned-chat or heartbeat-style automations, hide irrelevant fields and show eligibility reasons.

## UI Contract

- Users should understand what will run, where, when, and with what permissions.
- Current, paused, failed, and unread states should be glanceable.
- Previous runs should behave like an operational inbox.
- Delete and pause need confirmation or clear undo/recovery according to consequence.
- Run-now should not start when the target is already blocked or running without explanation.

## Failure Modes

- Save fails: keep draft and show retry.
- Run-now fails: keep row visible with error and retry.
- Target missing: show disabled detail with choose-target action.
- Previous run archived: show disabled/open-archive path.
- Partial history load failure: show available rows plus retry for failed section.

## Accessibility And Keyboard

- Schedule picker needs keyboard-operable fields.
- Rows need button semantics and non-hover actions.
- Current/paused groups need headings.
- Delete confirmation should name automation and consequence.

## Acceptance Tests

- Create/edit preserves draft through validation errors.
- Run-now disabled reason changes with target state.
- Pause/resume rolls back on failure.
- Previous-run rows support open and mark read/unread.
- Empty, loading, error, missing-detail states all render.
- Keyboard can operate row actions and schedule picker.

## Do Not

- Do not hide where scheduled work will run.
- Do not let run-now bypass permission or blocked-target checks.
- Do not make hover the only way to manage rows.
- Do not lose previous-run context when automation details fail to load.

