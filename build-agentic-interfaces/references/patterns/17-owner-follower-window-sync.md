# Pattern: Owner/Follower Multi-Window Sync

## Use When

- Multiple windows or panels can show the same conversation, task, browser surface, or compact capture.
- Only one surface should own mutable running work.

## Owned State

- Owner window ID per conversation/task.
- Follower window list.
- Forwarded action queue.
- Claim-owner state.
- Mirrored view state: scroll, selected tab, queued follow-ups, browser sidebars, compact requests.

## Inputs

- Window focus/open/close events.
- User actions from owner or follower.
- Running task state.
- Host readiness and route changes.
- Owner heartbeat.

## Derived State

- `role`: owner, follower, unclaimed, stale-owner.
- `canMutateHere`: true only for owner or explicitly claimable idle state.
- `forwardTarget`: owner window or safe fallback.
- `suppressedControls`: stop, submit, approve, browser action, queue mutation, settings mutation.
- `claimReason`: owner closed, owner stale, task idle, or user requested.

## Algorithm

1. Assign one owner for each mutable running task.
2. Render follower windows as inspectable mirrors with safe actions.
3. Forward follower actions that are safe to route through the owner.
4. Suppress or disable actions that cannot be safely forwarded.
5. Mirror passive state such as transcript updates, queued row status, browser sidebar, and side-panel tabs.
6. If owner closes or heartbeat expires, mark stale-owner and offer claim/open-owner depending on task state.
7. When a follower claims ownership, persist role change and notify other windows.
8. Avoid echo loops by tagging forwarded actions with source window and mutation ID.
9. Keep route and focus updates scoped; do not steal focus from active editing windows.

## UI Contract

- Users should know when they are viewing a follower window and what actions are limited.
- Owner-only controls need clear disabled reasons or forwarding feedback.
- Claiming ownership should be explicit when it may affect running work.
- Multiple views should stay visually coherent without pretending every window can mutate.

## Failure Modes

- Owner unavailable: show stale-owner state, open-owner, or claim.
- Forwarded action fails: show error in follower and preserve action context.
- Duplicate action from owner/follower: dedupe by mutation ID.
- Role conflict: prefer last confirmed owner heartbeat and require explicit claim.
- Follower route missing data: show read-only recoverable state.

## Accessibility And Keyboard

- Role indicator needs accessible label.
- Disabled owner-only controls need descriptions.
- Claim-owner dialog should trap focus and explain consequence.
- Forwarded action pending states should announce completion or failure.

## Acceptance Tests

- Opening a second window marks it follower.
- Follower cannot directly stop or approve without owner routing.
- Forwarded queued follow-up reaches owner once.
- Owner close produces claim/open-owner state.
- Claim ownership updates all windows.
- Mirrored state updates do not steal editor focus.

## Do Not

- Do not allow conflicting submits from two windows.
- Do not hide follower limitations until after an action fails.
- Do not globally sync every scroll/focus event.
- Do not delete owner state when a follower closes.

