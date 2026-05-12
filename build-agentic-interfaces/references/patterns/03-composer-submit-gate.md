# Pattern: Composer Submit Gate

## Use When

- The composer needs to decide whether its primary control submits, stops, queues, retries, continues, opens setup, or stays disabled.
- A run is active and the user wants to steer or interrupt it.

## Owned State

- Draft text and editor focus state.
- Attachment upload state.
- Selected workspace/run location snapshot.
- Current conversation run state.
- Pending submission or queue mutation state.
- Last failed submit payload for recovery.

## Inputs

- Draft text, slash command, voice transcript, or structured context.
- Attachments, uploads, image generation states, selected files, and annotations.
- Conversation state: idle, running, streaming, blocked, stopped, failed, complete, reconnecting.
- Pending approvals or user-input requests.
- Workspace status, permission mode, model availability, auth, network, runtime, and setup state.
- User preference for Enter-to-send and follow-up queueing.

## Derived State

- `primaryMode`: submit, stop, queue, retry, continue, setup, or disabled.
- `disabledReason`: empty, uploading, missing workspace, auth, runtime, model, permission, blocked request, or stale route.
- `safeToSend`: true only when draft/context is non-empty, uploads are complete, and required scope is valid.
- `willQueue`: true when a run is active and the product supports queued follow-ups.
- `needsSetup`: true when runtime, auth, permissions, or workspace setup blocks execution.

## Algorithm

1. If a stop-capable run is active and the draft is empty, show Stop.
2. If a run is active and steering is enabled with non-empty draft/context, show Queue or Send after current turn.
3. If a run is active and immediate interrupt is available, expose it as a secondary action with consequence copy.
4. If the last turn failed and the draft is empty, show Retry or Continue according to recoverable state.
5. If setup is required, show a setup CTA instead of a disabled button when the user can fix it.
6. If uploads or context packaging are pending, disable submit with an inline reason.
7. If workspace/run location/permission/model/auth/runtime is invalid, disable submit with the closest visible fix.
8. If draft/context is empty, disable submit unless a slash command or selected action has its own payload.
9. If all gates pass, show Submit.
10. On click, snapshot draft, attachments, workspace, run location, permissions, and model settings into the outgoing payload.
11. Lock only the controls whose mutation is in flight; keep copy, remove, and cancel actions available where safe.
12. On failure, restore the snapshot to the composer or a recoverable failed-send row.

Pseudocode:

```text
if running and canStop and emptyDraft: mode = stop
else if running and hasDraft and queueEnabled: mode = queue
else if recoverableFailure and emptyDraft: mode = retry
else if needsSetup: mode = setup
else if invalidGate: mode = disabled(reason)
else if hasSendablePayload: mode = submit
else mode = disabled(empty)
```

## UI Contract

- The button label and icon must match consequence.
- Disabled state must explain the nearest actionable reason.
- Stop and interrupt need visually different consequence levels.
- Queue mode should show where the message will land and how to edit/cancel it.
- The composer should never clear a draft until the app has durable evidence of receipt.

## Failure Modes

- Submit mutation fails: restore draft and show retry.
- Queue mutation fails: keep queued text editable with error.
- Stop fails: keep run state visible and show retry stop or reconnect.
- Upload fails: mark the item, allow remove/retry, keep text.
- Runtime/auth/setup fails after submit: convert to durable blocked state.

## Accessibility And Keyboard

- Primary action needs an accessible label with mode and disabled reason when disabled.
- Enter-to-send should respect user preference and composition state.
- Escape should stop only when the composer owns focus and no higher layer handles Escape.
- Upload and setup errors should be announced in a polite status region.

## Acceptance Tests

- Empty idle composer is disabled with no layout shift.
- Running empty composer shows Stop.
- Running composer with text shows Queue when queueing is enabled.
- Uploading attachment disables submit and preserves text.
- Missing workspace disables submit and focuses workspace selector from the CTA.
- Failed submit restores text, attachments, and selected run location.
- Retry and Continue do not overwrite a newly typed draft.

## Do Not

- Do not infer "submit" while uploads or workspace resolution are still racing.
- Do not use a generic disabled button without reason text.
- Do not clear drafts optimistically before durable receipt.
- Do not bury setup fixes far from the disabled composer.

