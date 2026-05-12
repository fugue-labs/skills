# Pattern: Transcript Event Normalization

## Use When

- Raw model, runtime, tool, host, and user events need to become a readable timeline.
- Local, remote, live-streamed, and stored events must share one visual grammar.

## Owned State

- Canonical event list per turn.
- Render groups derived from canonical events.
- Stable keys for messages, tools, approvals, markers, and artifacts.
- Stream merge state for live deltas.
- Search index units.

## Inputs

- User messages.
- Assistant deltas and final messages.
- Reasoning summaries or progress markers.
- Tool calls and tool results.
- Shell command input/output.
- Browser/computer actions.
- MCP/app tool requests and resources.
- Approval requests, denials, user-input requests, and decision responses.
- Plans, todos, generated artifacts, diffs, images, timeline markers, errors, and status changes.

## Derived State

- `eventKind`: user, assistant, reasoning, tool, shell, browser, app-tool, approval, plan, artifact, marker, error, status.
- `turnBoundary`: which user request or task attempt owns the event.
- `renderGroup`: visible unit in the transcript.
- `importance`: blocker, running, completed, informational, diagnostic, or hidden.
- `searchText`: text eligible for thread find.

## Algorithm

1. Ingest raw events into a canonical event schema before rendering.
2. Assign each event a stable ID, turn ID, timestamp/order, source, and kind.
3. Merge streaming deltas into existing canonical events by ID and sequence.
4. Suppress duplicate events by stable ID, not by display text.
5. Group adjacent low-level events into human-meaningful render groups.
6. Keep user messages, assistant answers, blockers, approvals, denials, errors, and generated resources as first-class groups.
7. Convert model/config/personality/run-location changes into timeline markers.
8. Convert tool commands and output into tool groups with expandable detail.
9. Convert plans and todos into structured lists with status, not plain paragraphs.
10. Convert remote task attempts into sibling turns or attempt tabs while preserving shared grammar.
11. Build search units from visible text plus selected collapsed metadata, excluding sensitive raw output by policy.
12. Keep raw diagnostic output available behind explicit detail controls where appropriate.

## UI Contract

- The transcript should read like a work log, not a raw event dump.
- Every mutation, approval, denial, error, and generated artifact needs an inspectable audit trail.
- Running work must show current status without requiring scrollback spelunking.
- Identical event kinds should look and behave consistently across local, remote, and cloud runs.

## Failure Modes

- Unknown event kind: render as a safe diagnostic row with copyable JSON only in debug/admin contexts.
- Out-of-order stream: merge by sequence and show stale/reconnecting status if ordering cannot be repaired.
- Missing turn ID: attach to nearest active turn and flag as orphaned diagnostic if unsafe.
- Duplicate result: suppress duplicate display while preserving diagnostics.

## Accessibility And Keyboard

- Render groups need semantic headings or labels for screen-reader navigation.
- Running and blocked groups should announce status changes politely.
- Expandable groups need `aria-expanded`.
- Keyboard users must reach actions for copy, expand, retry, approve, and open.

## Acceptance Tests

- Mixed raw events produce stable groups after refresh.
- Streaming deltas merge without duplicate assistant text.
- Unknown events do not crash the transcript.
- Approvals and denials remain visible after collapse.
- Thread find can locate visible assistant text and eligible collapsed tool summaries.
- Remote and local events render with the same grammar.

## Do Not

- Do not render raw event logs as the main transcript.
- Do not drop errors or denials during grouping.
- Do not key render rows by array index.
- Do not make search depend only on currently mounted DOM nodes.

