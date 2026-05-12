# Pattern: Settings, Capability, And Permission Pages

## Use When

- Users configure permissions, models, reasoning, memory, browser/computer tools, usage, runtime dependencies, host scope, shortcuts, notifications, or experimental capabilities.

## Owned State

- App-scoped settings.
- Host-scoped settings.
- Draft and server values per section.
- Save pending/error state.
- Capability availability and gating state.
- Permission policy state.

## Inputs

- Account/auth state.
- Local/remote host status.
- Runtime diagnostics.
- Feature flags and platform capability.
- Usage/rate-limit data.
- User field edits, toggles, dropdowns, dialogs, and install/repair actions.

## Derived State

- `scope`: app, host, workspace, account, or conversation.
- `rowStatus`: loading, ready, saving, saved, error, stale, unavailable, disabled.
- `effectiveValue`: merged default, config, host override, and user override.
- `disabledReason`: unsupported, managed, auth, missing runtime, remote offline, policy.
- `repairAction`: install, update, restart, reconnect, login, open settings, retry.

## Algorithm

1. Separate app-scoped settings from host-scoped settings in navigation and storage.
2. Show host selector for host-specific sections and remount content when host changes.
3. Load draft and server values separately; compare to show unsaved changes.
4. Save small toggles optimistically only when rollback is clear.
5. For text/numeric fields, validate on blur/Enter and reset invalid values visibly.
6. For capability rows, show install/status/try/settings actions in the same row.
7. For permission modes, show scope and consequence before applying.
8. For model/reasoning/speed/context controls, expose availability and fallback behavior.
9. For memory/personalization, treat consent, retention, reset, and inspection as first-class controls.
10. For runtime/dependency repair, show diagnostics, progress, output, restart-required, and retry.
11. For usage/billing, handle loading, stale, unavailable, unlimited, reset times, and purchase/payment failures.

## UI Contract

- Settings should explain scope before mutation.
- Rows need inline pending/error/retry, not page-level mystery spinners.
- Disabled settings should explain whether the cause is account, host, platform, policy, or runtime.
- Feature gates should guide setup without exposing dead controls.
- Settings pages should be searchable or clearly grouped in larger apps.

## Failure Modes

- Save fails: rollback or mark row dirty with retry.
- Host goes offline: preserve draft and show reconnect.
- Runtime repair fails: show output and next step.
- Auth expires: prompt login and preserve setting draft.
- Managed policy blocks change: show managed state and hide mutation.

## Accessibility And Keyboard

- Toggles, radios, segmented controls, sliders, and selects must use native or equivalent semantics.
- Disabled rows need descriptions.
- Search/filter should preserve keyboard focus.
- Host dropdown and section nav need accessible current-state labels.

## Acceptance Tests

- App and host settings persist independently.
- Host switch remounts host-scoped rows without leaking drafts.
- Failed save preserves user edits and shows retry.
- Permission mode change updates composer/approval behavior.
- Runtime repair has progress, success, failure, and restart-required states.
- Usage stale data is visibly stale and retryable.

## Do Not

- Do not mix global and host-specific values without labels.
- Do not hide unsupported features as if they never existed when setup can fix them.
- Do not use toasts as the only save failure.
- Do not let settings mutate running tasks without visible consequence.

