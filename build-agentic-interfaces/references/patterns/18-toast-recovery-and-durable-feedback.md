# Pattern: Toast, Recovery, And Durable Feedback

## Use When

- The product reports copy/open/save/archive/update/auth/runtime actions, destructive operations, rollbacks, or recoverable failures.
- Users need receipts without losing durable state.

## Owned State

- Operation record with target, status, and retry payload.
- Toast queue for short-lived receipts.
- Durable row/card/transcript state for meaningful outcomes.
- Undo or rollback window.
- Error dedupe registry.

## Inputs

- User operations: copy, open, save, archive, delete, install, update, auth, apply, revert, commit, push, create PR.
- Runtime failures and retryable errors.
- Mutation success/failure responses.
- User actions: undo, retry, inspect, dismiss.

## Derived State

- `feedbackKind`: receipt, warning, blocking error, destructive confirmation, undoable success, durable failure.
- `toastAllowed`: true for non-blocking receipts only.
- `durableSurface`: transcript row, task row, settings row, decision card, dialog, or side-panel status.
- `retryTarget`: same mutation, safer fallback, settings, reconnect, or inspect logs.

## Algorithm

1. Classify the operation by consequence and recoverability.
2. For simple receipts, show short toast and keep underlying state updated.
3. For failures, write durable state near the affected object before showing any toast.
4. For destructive actions, confirm before mutation and offer undo/restore when possible.
5. For rollback/apply/revert operations, show progress, result, and inspectable output.
6. Dedupe repeated identical errors within a short window while preserving the first durable error.
7. Make retry payload explicit and keep it until success, discard, or replacement.
8. Keep toasts actionable only when the action is safe from a transient surface.
9. Do not rely on a toast for audit, recovery, or blocked state.
10. Refresh affected queries/state after success and reconcile optimistic updates.

## UI Contract

- Toasts are receipts; durable surfaces are the source of truth.
- Users should be able to retry or inspect failures where they happened.
- Undo and rollback must explain what is restored.
- Destructive confirmations should name the object and consequence.
- Success feedback should not obscure the next required action.

## Failure Modes

- Toast delivery fails: durable state still shows outcome.
- Retry fails: update same error row with attempt count or latest cause.
- Undo expires: mark expired and point to manual recovery when available.
- Optimistic update conflicts: rollback and show conflict details.
- External open/copy fails: show retry and copy fallback if possible.

## Accessibility And Keyboard

- Toasts need polite announcements and keyboard-reachable actions when interactive.
- Durable errors need focusable retry/inspect controls.
- Confirm dialogs must trap focus and return to invoker.
- Undo expiration should not require reading a disappearing toast.

## Acceptance Tests

- Copy success uses toast; copy failure has retry or fallback.
- Archive success offers undo and durable archived state.
- Destructive delete requires confirmation.
- Apply/revert failure shows output and retry.
- Repeated identical runtime errors dedupe to one durable error plus updated count.
- Refresh after success updates related rows.

## Do Not

- Do not put the only error explanation in a disappearing toast.
- Do not show success before state has actually committed or been reconciled.
- Do not offer undo for irreversible operations.
- Do not hide command output needed for recovery.

