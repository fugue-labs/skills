# Pattern: Stop, Resume, Retry, And Continue

## Use When

- A conversation can be interrupted, canceled, resumed after disconnect, retried after failure, or continued after completion.
- Local, remote, cloud, and background work need consistent recovery semantics.

## Owned State

- Run lifecycle state.
- Last durable turn snapshot.
- Stop/interrupt mutation state.
- Resume token or reconnect target.
- Retry payload and failure cause.
- Error dedupe registry.

## Inputs

- User stop, interrupt, retry, continue, resume, or reconnect action.
- Runtime stream events.
- Network, host, or renderer readiness.
- Pending approvals, queued follow-ups, background processes, and child tasks.
- Failure class: user canceled, runtime error, auth, network, tool failure, stale owner.

## Derived State

- `canStop`, `canInterrupt`, `canResume`, `canRetry`, `canContinue`.
- `recoveryAction`: retry turn, continue from state, reconnect stream, reopen owner, or inspect error.
- `terminalState`: completed, canceled, failed, stopped, blocked, abandoned.
- `visibleStatus`: human-readable state for header, sidebar, row, and transcript.

## Algorithm

1. Distinguish stop from cancel: stop asks active work to halt; cancel abandons a pending setup or mutation.
2. Distinguish interrupt from queued steering: interrupt changes current execution; queue waits safely.
3. When stopping, show pending stop state and keep the run visible until confirmed.
4. If stream reconnects, resume display from the last durable event and suppress duplicate events.
5. On retry, reuse the failed turn payload unless the user edits it.
6. On continue, create a new user-visible continuation turn tied to prior state.
7. Dedupe repeated error toasts; keep durable error rows.
8. If pending approvals exist, stop/retry actions should explain how those requests are handled.
9. Background terminals and child agents need their own stop state and aggregate Stop all when supported.
10. Owner/follower windows route mutations through the owner or claim ownership explicitly.

## UI Contract

- The user must know whether work is running, stopping, stopped, failed, or resumable.
- Retry and continue should not erase the failed evidence.
- Stop should be immediate to request but honest about confirmation.
- Recovery actions should live near the failure and in task/sidebar rows.
- Reconnect should preserve scroll and expansion state where possible.

## Failure Modes

- Stop fails: show retry stop or force close when available.
- Resume fails: keep last durable transcript and show reconnect/retry.
- Retry fails before send: preserve original payload and reason.
- Continue conflicts with active run: queue or block with explanation.
- Owner lost: allow claim/open owner or render read-only until recovered.

## Accessibility And Keyboard

- Stop and retry buttons need consequence-specific labels.
- Status changes should be announced without stealing focus.
- Escape-to-stop should only apply when no modal/menu/card owns Escape.
- Recovery buttons must be reachable from the error row and task row.

## Acceptance Tests

- Stop transitions through pending to stopped or failed-stop.
- Retry preserves failed turn evidence and payload.
- Continue creates a distinct continuation path.
- Reconnect suppresses duplicate stream events.
- Pending queued follow-ups survive resume.
- Sidebar/task row status matches transcript state.

## Do Not

- Do not overload one button to mean stop, cancel, retry, and continue.
- Do not delete failed turns when retrying.
- Do not claim a stream is resumed until events or durable status confirm it.
- Do not show repeated identical error toasts without durable context.

