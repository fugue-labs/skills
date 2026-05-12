# Pattern: Background Agents And Terminals

## Use When

- The product runs child agents, side chats, shell sessions, background commands, or long-lived terminal processes.
- Work continues while the main conversation remains usable.

## Owned State

- Background item list.
- Per-item status, owner, output summary, diff stats, and stop support.
- Expanded/collapsed panel state.
- Cleanup and stale-process state.
- Side-chat target metadata.

## Inputs

- Child agent lifecycle events.
- Terminal start/output/exit events.
- User actions: open, stop, stop all, cleanup, tag, side-chat, fork.
- Workspace/run location and permission state.
- Parent conversation status.

## Derived State

- `visibleCount`: active, waiting, failed, completed, stale.
- `aggregateStatus`: running, needs input, failed, done, cleanup-needed.
- `canStopAll`: true only when at least one stoppable item exists.
- `attentionReason`: failure, needs input, generated diff, unread result, stale process.
- `taggableAgents`: child agents that can receive directed follow-up.

## Algorithm

1. Represent background work as rows, not invisible side effects.
2. Place active blockers and cleanup controls near the composer or task row.
3. Collapse the panel by default when it is not blocking; show count and attention state.
4. Show per-item label, role/kind, status sentence, changed files or output summary, and open action.
5. Stream bounded terminal summaries; keep full output in terminal/detail surface.
6. Provide Stop all only when supported and only for stoppable items.
7. When a side chat launches, preserve source conversation, cwd, host, permissions, and context.
8. If a child agent can be tagged, update composer hint and validation.
9. Mark stale processes and offer cleanup/reconnect/open terminal actions.
10. Keep completed useful outputs discoverable until dismissed or archived.

## UI Contract

- Users should know background work exists and whether it needs attention.
- Main-thread transcript remains authoritative; background rows are supervision controls.
- Stop and cleanup consequences need confirmation when data/process loss is possible.
- Side chats must not mutate the main thread invisibly.

## Failure Modes

- Child launch fails: show failed row with retry/open details.
- Terminal exits nonzero: keep output summary and retry/open.
- Stop fails: mark failed-stop and keep item visible.
- Stale process: show last heartbeat and cleanup/reconnect.
- Side-chat unavailable: preserve draft/context and explain blocked reason.

## Accessibility And Keyboard

- Background panel needs expand/collapse button with count and status.
- Rows need buttons with labels naming the item and action.
- Terminal output should be selectable and readable in high contrast.
- Status updates should be announced only when attention changes.

## Acceptance Tests

- Starting a child agent adds a visible row.
- Stop all appears only when supported.
- Terminal output streams without pushing composer layout.
- Failed background item remains recoverable.
- Side chat preserves source context.
- Dismissing completed row does not delete transcript evidence.

## Do Not

- Do not hide long-running work outside the user's field of view.
- Do not make Stop all kill unstoppably without confirmation.
- Do not render full terminal logs in a compact row.
- Do not let background rows resize unpredictably on hover.

