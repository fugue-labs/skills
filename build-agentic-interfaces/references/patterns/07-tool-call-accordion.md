# Pattern: Tool Call Accordion

## Use When

- The transcript renders commands, file operations, browser/computer actions, app tools, searches, generated resources, or structured tool calls.
- Users need to inspect status, arguments, output, errors, and copyable details without drowning the transcript.

## Owned State

- Tool group expansion state.
- Raw output dialog state.
- Copy action pending/success/error state.
- Tool result truncation and search metadata.
- Per-tool status and timing metadata.

## Inputs

- Tool name, label, category, arguments, result, output chunks, error, exit code, duration, cost, and timestamps.
- Approval state and permission mode.
- Running/canceled/completed/failed status.
- Sensitive-output policy.
- User actions: expand, copy, open raw, retry, approve, deny, stop.

## Derived State

- `statusLabel`: pending, running, waiting for approval, succeeded, failed, canceled, skipped, denied.
- `summary`: short human label from command/action and target.
- `preview`: bounded output, arguments, changed files, or result summary.
- `copyTargets`: command, output, combined, path, result, or redacted diagnostics.
- `canRetry`: true when the tool is failed and retry is safe or explicitly confirmed.

## Algorithm

1. Normalize every tool call into a common display contract.
2. Choose a concise title that names the action and target.
3. Show status, duration, and primary result in the header.
4. For running tools, keep status visible and stream bounded preview.
5. For completed tools, collapse by default when the surrounding turn is dense.
6. For failed tools, show error summary in the header and detail in the body.
7. Render arguments as structured fields when available; avoid raw JSON as the first view.
8. Truncate long output in the transcript and provide raw detail/open/export where allowed.
9. Offer copy actions that match the kind: command, output, combined, path, URL, or result.
10. Route approval-required tools through decision-card behavior, not a plain accordion button.
11. Exclude sensitive raw output from copy/search unless policy allows explicit reveal.
12. Keep each tool row keyed by stable call ID across stream updates and refreshes.

## UI Contract

- The human must see what tool ran, whether it succeeded, and what it affected.
- Failed tools must expose enough detail to recover.
- Copy/open actions need feedback that does not replace durable state.
- Tool output should be inspectable without making the transcript unusable.
- Approval state must be visible before and after the decision.

## Failure Modes

- Output too large: show preview, size, and safe open/export option.
- Copy fails: keep menu open or show retryable toast plus no state loss.
- Tool result missing: render diagnostic state with retry/reload if available.
- Streaming disconnect: mark stale/reconnecting and preserve last output.
- Sensitive data detected: redact preview and require explicit reveal if allowed.

## Accessibility And Keyboard

- Accordion headers are buttons with `aria-expanded`.
- Status changes should announce politely for running tools.
- Copy menus and raw dialogs must trap/restore focus appropriately.
- ANSI/terminal output needs readable contrast and selectable text.

## Acceptance Tests

- Running, succeeded, failed, canceled, and approval-pending tools render distinct headers.
- Long output truncates with raw detail available.
- Copy command/output/combined actions show success and failure feedback.
- Failed tool remains discoverable when parent turn is collapsed.
- Search can find eligible tool summary text.
- Keyboard can expand, copy, open raw, and close detail dialogs.

## Do Not

- Do not show raw JSON or minified blobs as the primary tool UI.
- Do not bury failure details behind only a toast.
- Do not expose sensitive output by default.
- Do not make approval-required tools look like ordinary completed tools.

