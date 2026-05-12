# Pattern: Diff Review And File Actions

## Use When

- Users inspect generated code changes, file diffs, PR diffs, patch hunks, comments, or review findings.
- The app offers file/hunk actions or external editor/file-manager handoffs.

## Owned State

- Diff source and decoded text.
- View mode: unified, split, rich preview, wrap, word diff.
- Expanded files and hunks.
- Selection and annotation state.
- Pending file/hunk actions.
- Review comments and draft replies.

## Inputs

- Changed files, hunks, additions/deletions, binary/unsupported indicators.
- User toggles and per-view preferences.
- File actions: open, reveal, copy path, apply, revert, comment, copy patch.
- Provider/PR review state.
- Decode/load errors.

## Derived State

- `summaryStats`: files changed, additions, deletions, comments, checks.
- `defaultOpen`: example default may open small diffs and collapse large diffs.
- `fileStatus`: added, modified, deleted, renamed, binary, too large, error.
- `actionDisabledReason`: no cwd, no editor, binary file, stale patch, permission.
- `reviewMode`: inspect, comment, apply, revert, or PR review.

## Algorithm

1. Normalize diff data into files, hunks, lines, and metadata before rendering.
2. Provide unified/split toggle and persist preference.
3. Use example thresholds for default expansion; tune per product and file size.
4. Keep sticky file headers with file path, status, stats, and actions.
5. Treat file and hunk actions as mutations with pending/error/success states.
6. Generate copyable patch/apply commands from current diff source, not visible DOM.
7. Keep rich previews optional and fall back to source diff when preview fails.
8. Support line selection, annotations, and comments as structured context objects.
9. When no diff exists, distinguish no changes from decode failure or unavailable provider.
10. Refresh diff after apply/revert/comment mutations and preserve scroll when possible.

## UI Contract

- Users must see what changed, where, and what actions are safe.
- Review controls should stay near the diff, not only in the transcript.
- File/hunk actions need consequence labels and recoverable errors.
- Comment drafts must survive failed post or route change.
- Large diffs need scannability without hiding errors.

## Failure Modes

- Decode error: show error, raw/open fallback, and retry.
- Patch action fails: show command/output details and preserve selection.
- File missing: show stale file state and refresh.
- External open fails: show retry/copy path.
- Comment post fails: preserve draft and target line range.

## Accessibility And Keyboard

- Diff lines need navigable structure and line numbers available to assistive tech.
- View toggles should be buttons or segmented controls with pressed state.
- Comment composers need Cmd/Ctrl+Enter submit and Escape semantics that preserve draft.
- Color-only additions/deletions need text or semantic indicators.

## Acceptance Tests

- Unified/split preference persists.
- Small and large diffs default-open according to configured threshold.
- Binary, no-diff, and decode-error states differ.
- Copy patch/apply command works without relying on DOM selection.
- Failed hunk action is recoverable.
- Keyboard can navigate files, hunks, comments, and toolbar.

## Do Not

- Do not force users to leave the agent workspace to review code.
- Do not hide failed file actions behind generic toasts.
- Do not assume every diff is text.
- Do not collapse a file containing errors or comments without visible summary.

