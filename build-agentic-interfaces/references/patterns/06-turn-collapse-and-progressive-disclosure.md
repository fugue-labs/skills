# Pattern: Turn Collapse And Progressive Disclosure

## Use When

- A turn contains dense reasoning, tool calls, command output, plans, generated resources, or repeated status events.
- The interface needs to stay scannable while preserving auditability.

## Owned State

- Per-turn expansion/collapse state.
- Per-group expansion state for tools, reasoning, and resources.
- User overrides of default collapse.
- Latest-turn preview state.
- Search-match forced expansion state.

## Inputs

- Render groups from event normalization.
- Run state: pending, running, blocked, completed, failed, canceled.
- Group kind and importance.
- User expand/collapse actions.
- Search query and matched result IDs.
- View density preference.

## Derived State

- `defaultCollapsed`: true for completed dense work, false for blockers and current running work.
- `summaryLabel`: count and kind summary, such as commands, files changed, tools used, or approvals.
- `mustStayVisible`: approvals, denials, errors, pending user input, irreversible changes, and final answers.
- `expandReason`: user, search, running, error, or default.

## Algorithm

1. Classify each render group by importance and density.
2. Keep user messages, final assistant answer, blockers, errors, denials, and active approvals visible.
3. Collapse completed tool calls, long command output, completed reasoning summaries, and repeated status detail by default.
4. Keep currently running tool calls expanded enough to show status and cancel/inspect actions.
5. Summarize collapsed groups with count, status, labels, duration, and risk when relevant.
6. Persist user expansion choices by conversation, turn, and group ID.
7. When search matches collapsed content, reveal the matching group or provide a "show matches" affordance.
8. When a new event arrives in a collapsed completed turn, reevaluate only the affected group.
9. Use latest-turn preview above the composer for dense recent work when the user is near the bottom but not reading the full turn.
10. Avoid animation that changes scroll position unpredictably.

## UI Contract

- Collapsed work must still communicate what happened and whether it succeeded.
- Expansion controls must be obvious, keyboard reachable, and stateful.
- The user should never lose approvals, denials, errors, or destructive changes inside collapsed detail.
- Search should make hidden matches discoverable.
- Collapse should reduce visual density, not remove audit evidence.

## Failure Modes

- Expansion state store unavailable: default to safe visibility for blockers/errors and collapse dense completed work.
- Search index stale: show a refresh/retry search result rather than silently missing matches.
- New error inside collapsed group: auto-reveal or elevate an error summary.
- Huge output: show bounded preview plus raw detail/open/export action.

## Accessibility And Keyboard

- Collapse buttons need `aria-expanded` and descriptive labels.
- Summary rows should state counts and status, not just "details".
- Focus should stay on the toggle after expand/collapse.
- Reduced-motion users should get instant transitions.

## Acceptance Tests

- Completed command groups collapse with status/count summary.
- Pending approval remains visible even inside dense turns.
- Error in collapsed tool is visible from the collapsed header.
- User expansion survives refresh.
- Search can reveal a match inside collapsed output.
- Collapse does not shift the composer or lose scroll position unexpectedly.

## Do Not

- Do not hide human decisions or failures by default.
- Do not use collapse as data deletion.
- Do not rely on hover-only expansion controls.
- Do not collapse running work so far that the user cannot tell what is happening.

