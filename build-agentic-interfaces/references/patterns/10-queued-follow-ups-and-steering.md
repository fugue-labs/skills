# Pattern: Queued Follow-Ups And Steering

## Use When

- A user wants to add instructions while the agent is still running.
- The product supports queueing, steering, side chats, or forked follow-up work.

## Owned State

- Queue items with text, context refs, target turn, source surface, and status.
- Draft state for the currently edited queue item.
- Queue preference: queue by default, steer immediately, or ask.
- Owner/follower routing metadata.

## Inputs

- Composer draft during an active run.
- Direct comment, annotation, file selection, or PR reply.
- Running conversation state.
- Current owner window.
- Queue capability and permission mode.
- User actions: enqueue, edit, delete, reorder, send now, fork, side chat.

## Derived State

- `canQueue`: true when the current run can accept follow-up after completion.
- `canSteerNow`: true when immediate steering is supported and safe.
- `queuePosition`: order and dependency.
- `targetState`: running, paused, waiting for approval, reconnecting, or complete.
- `blockedReason`: no owner, inactive run, stale context, unsupported mode.

## Algorithm

1. When a run is active and the user submits text, route through queue/steer policy instead of starting a conflicting turn.
2. Package the follow-up with full context refs, not just text.
3. Dedupe repeated submissions by draft snapshot and pending mutation ID.
4. Add an optimistic queue row with editable text and status.
5. If the target run is paused or disconnected, resume before dispatching queued follow-ups when safe.
6. Allow edit/cancel/reorder while the item has not been consumed.
7. When the active run completes, dispatch queue items in stable order.
8. If a follow-up is better as parallel work, offer side chat or fork with copied context.
9. In follower windows, forward queue mutations to the owner or show read-only blocked state.
10. Preserve annotations and selected context through queue, edit, retry, and side-chat paths.

## UI Contract

- Show queued follow-ups above the composer or near the active run.
- Make queued text editable and cancelable until consumed.
- Show whether the message will wait, steer now, fork, or open a side task.
- Keep failure visible on the queue row.
- Do not require users to understand internal run states to steer safely.

## Failure Modes

- Queue mutation fails: keep row with error and retry/delete actions.
- Owner window unavailable: show reconnect/claim-owner or disable mutation.
- Target run completes before enqueue returns: dispatch or convert to normal follow-up deterministically.
- Stale annotation: keep text and mark invalid context removable.
- Resume-before-follow-up fails: keep queue item blocked with retry.

## Accessibility And Keyboard

- Queue rows should be list items with status text.
- Edit fields need clear save/cancel keyboard behavior.
- Reorder controls need keyboard alternatives.
- Sending from follower windows needs an accessible explanation when disabled.

## Acceptance Tests

- Submitting during a run queues instead of creating an overlapping turn.
- Duplicate rapid submit creates one queue item.
- Edit and delete work before consumption.
- Queue item preserves selected files/annotations.
- Owner/follower routing prevents conflicting sends.
- Failed queue mutation remains recoverable.

## Do Not

- Do not drop steering text because a run is busy.
- Do not silently interrupt running work when queueing was expected.
- Do not make queued items invisible until they execute.
- Do not lose structured context during queue edits.

