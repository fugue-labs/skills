# Pattern: Browser And Computer Tool Governance

## Use When

- The agent can control a browser, inspect pages, annotate regions, use a computer-control tool, or interact with user-approved apps/domains.
- Users configure approval modes, allowed domains, blocked domains, allowed apps, history/data cleanup, and try-in-chat actions.

## Owned State

- Browser and computer tool install/status state.
- Approval mode settings.
- Allowed and blocked domain lists.
- Allowed app list and freshness state.
- Active browser/computer session state.
- Browsing-data cleanup pending state.

## Inputs

- Tool availability and runtime status.
- User settings actions.
- Domain/app approval requests.
- Browser navigation, crash, offline, certificate, DNS, timeout, and refused states.
- Computer app visibility/read status.
- Transcript tool-call events.

## Derived State

- `toolStatus`: unavailable, installable, installed, setup required, ready, running, failed.
- `approvalPolicy`: ask, allow listed, block listed, always ask sensitive, disabled.
- `domainDecision`: allowed, blocked, unknown, expired, admin-managed.
- `appDecision`: allowed, removed, stale, unknown, denied.
- `sessionIndicator`: active cursor/action, screenshot available, crashed, waiting.

## Algorithm

1. Treat browser/computer capabilities as governed tools with explicit settings and transcript audit.
2. Show install/status/try-in-chat actions in capability rows.
3. For browser domains, separate allowed and blocked lists with add/remove dialogs and consequence copy.
4. For browsing data cleanup, distinguish cache/history/cookies/downloads or product-specific data types.
5. For computer apps, show allowed app names, last-read freshness, sound/interaction mode, and remove confirmation.
6. During tool calls, show policy-driven approval cards when required.
7. Browser surfaces should include navigation controls, device/viewport state, screenshot/visual feedback, and crash/offline interstitials.
8. Computer actions should show current target app/window when available and safe.
9. When a policy blocks an action, show whether settings or approval can fix it.
10. Keep all browser/computer actions reflected in the transcript or task audit.

## UI Contract

- Users should know when automation can browse or control apps.
- Allow/block settings need consequence copy.
- Tool calls should show what was opened, clicked, read, or blocked at a human level.
- Browser/computer failures need recoverable states, not silent tool errors.
- The settings page and transcript approvals should use the same policy vocabulary.

## Failure Modes

- Tool unavailable: show install/setup path or disabled reason.
- Domain blocked: show blocked approval state and settings action if allowed.
- Browser page crashed/offline/refused/cert error: show interstitial with reload/external-open.
- App list stale: mark freshness and refresh before allowing sensitive action.
- Cleanup fails: show per-type failure and retry.

## Accessibility And Keyboard

- Allowed/blocked rows need remove buttons with labels naming the domain/app.
- Browser device toolbar controls need labels and pressed/selected state.
- Cursor/action indicators should not rely only on animation.
- Approval dialogs/cards need keyboard approval and denial paths.

## Acceptance Tests

- Allowed and blocked domain add/remove flows have confirmation and error states.
- Browser approval mode changes affect subsequent tool-call cards.
- Browser crash/offline/cert states render distinct recovery UI.
- Computer allowed-app removal requires confirmation.
- Tool transcript shows blocked and allowed actions.
- Try-in-chat creates prefill/start packet without hidden auto-submit unless configured.

## Do Not

- Do not bury automation permissions in generic settings.
- Do not allow domain/app removal without consequence copy.
- Do not let browser/computer actions happen without transcript audit.
- Do not rely on animation alone for active automation feedback.

