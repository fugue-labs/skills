# Pattern: New Chat Start Packet

## Use When

- Any entry point starts a new agent task, chat, thread, side task, or compact-window capture.
- Entry points include sidebar buttons, project rows, command menu actions, hotkeys, plugin or skill actions, file/diff/PR handoffs, external links, import flows, and migration flows.

## Owned State

- A short-lived start packet.
- A durable draft until the composer accepts or rejects the packet.
- Source entry-point metadata for analytics, audit labels, and recovery.
- A route target and optional focus request.

## Inputs

- Prompt text, prefill text, or empty draft.
- Explicit cwd, project ID, workspace root, worktree, remote host, or cloud environment.
- Attachments, selected files, annotations, artifacts, PRs, prior context, or imported items.
- Model, reasoning, speed, permission mode, run location, and feature flags.
- Entry-point intent: prefill only, open composer, start immediately, continue, fork, or side task.

## Derived State

- `canAutoSubmit`: true only for entry points with an explicit submit contract.
- `resolvedWorkspace`: the workspace candidate selected by the resolution pattern.
- `visibleContextSummary`: human-readable summary of cwd, files, run location, and permissions.
- `needsConfirmation`: true for hidden mutation risk, missing workspace, remote/cloud ambiguity, or destructive setup.
- `focusTarget`: composer, workspace selector, setup CTA, or blocked-state card.

## Algorithm

1. Normalize every entry point into a single packet shape before routing.
2. Preserve raw user-authored text separately from generated helper text.
3. Resolve workspace and run location using `02-workspace-run-location-resolution.md`.
4. Attach context objects as typed references, not as pasted blobs, whenever the target app can dereference them later.
5. Apply explicit model, reasoning, and permission overrides only when the entry point provided them intentionally.
6. Reset transient permission overrides that should not leak from the previous chat.
7. Set `canAutoSubmit` only for trusted actions whose label clearly says work will start.
8. If the entry point is a deep link, plugin action, file action, or migration handoff, default to prefill-only.
9. Persist the packet before route transition so a renderer reload or route failure does not drop user intent.
10. Route to the target chat or composer surface.
11. After route commit, consume the packet once, populate the composer, and mark the packet consumed.
12. Focus the composer only after required setup and workspace confirmation are satisfied.
13. If route commit fails, keep the packet recoverable and show a retry entry point.
14. If auto-submit is allowed, submit only after the UI has rendered the visible context summary at least once or after the entry point has an equivalent explicit confirmation.

Example packet:

```text
startPacket = {
  promptDraft,
  contextRefs,
  workspaceCandidate,
  runLocationCandidate,
  modelSettings,
  permissionMode,
  sourceEntryPoint,
  submitContract,
  focusAfterRoute
}
```

## UI Contract

- Show where the agent will run before mutation begins.
- Show attached files, artifacts, annotations, or imports as removable context.
- Distinguish "open in chat" from "start work now".
- Preserve the user's draft if any step fails.
- Leave an audit marker when a start packet came from an external handoff or import.

## Failure Modes

- Missing workspace: route to composer with disabled submit and workspace CTA.
- Invalid attachment: keep draft, mark only the bad item, and allow removal.
- Unknown entry point: treat as prefill-only.
- Expired import or plugin context: show a stale-context warning and remove the invalid refs.
- Route failure: keep packet in recoverable pending state and offer retry or discard.

## Accessibility And Keyboard

- Focus must land on the composer, first invalid context item, or required setup CTA.
- The source entry point should have an accessible label that matches its consequence.
- Context pills need remove buttons with stable labels.
- Auto-submit entry points need keyboard activation semantics equivalent to clicking the visible action.

## Acceptance Tests

- Sidebar, command menu, hotkey, plugin, file, PR, and import entry points all produce the same packet shape.
- Prefill-only entries do not start a run.
- Auto-submit entries start only when explicitly configured.
- Draft, cwd, attachments, and model settings survive route refresh.
- Invalid cwd disables submit without losing text.
- Consuming a packet twice does not duplicate messages or attachments.

## Do Not

- Do not let each entry point build its own bespoke start logic.
- Do not hide cwd, permissions, or run location behind an implicit default.
- Do not auto-submit a deep link, plugin prefill, or file action by default.
- Do not paste large artifacts into the prompt when a typed reference can be used.

