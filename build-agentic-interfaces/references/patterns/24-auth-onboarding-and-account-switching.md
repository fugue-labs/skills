# Pattern: Auth, Onboarding, Account Switching, And Usage

## Use When

- Users log in, choose an account/provider, switch profiles, manage usage/billing, set up workspace roots, import external-agent data, or complete first-run onboarding.

## Owned State

- Auth bootstrap state.
- Account/profile selection.
- Login/provider choice.
- Usage and billing data.
- Onboarding step state.
- Workspace setup selections.
- Import/migration operation state.

## Inputs

- Auth session, timeout, provider preference, login result, logout action.
- Account list, profile metadata, rate/usage data, payment actions.
- Onboarding intent, role, work mode, personalization choice, connected-app consent.
- Workspace folders, recent roots, remote project options, importable items.

## Derived State

- `authStatus`: loading, logged out, logged in, expired, switching, error.
- `accountStatus`: active, unavailable, needs upgrade, rate limited, payment issue.
- `onboardingGate`: login, intent, personalization, workspace, import, done, skipped.
- `workspaceSelectionStatus`: empty, partial, invalid, ready, pending, failed.
- `importStatus`: idle, importing, success, partial, failed, duplicate-blocked.

## Algorithm

1. Keep auth bootstrap explicit with loading, timeout, logged-out, and error states.
2. Offer login choices with provider identity and fallback paths.
3. Profile/account switcher should show active account, settings/upgrade links, rate/usage summary, and logout confirmation.
4. Usage pages should handle loading, stale data, unavailable data, unlimited plans, reset times, purchases, payment failures, and retries.
5. Onboarding should gather intent and work mode without trapping users; every choice should be changeable later.
6. Workspace setup must explain that selected folders grant read/edit/command capability.
7. Merge persisted, recent, picked, remote, and new-project workspace options with dedupe and path validation.
8. Folder drops and open-project requests should use the same root-import contract.
9. Import flows should let users select item groups, customize sanitized paths, retry/skip failures, and persist completion state.
10. After onboarding, route to composer/home and focus the next useful control.

## UI Contract

- Users should understand account, capability, workspace, and usage state before work starts.
- Workspace selection is a safety grant, not just preference.
- Import/migration should be durable and recoverable after page unmount.
- Logout and account switch need confirmation when they affect active work.
- Usage limits should appear near affected composer/model controls, not only in settings.

## Failure Modes

- Auth timeout: show retry and alternate provider.
- Account switch fails: keep current account and show error.
- Payment/purchase fails: show action link and retry.
- Workspace path invalid: block continue for that item and allow remove.
- Import fails: show item-level errors, retry, or skip.
- Duplicate import: block or merge intentionally with explanation.

## Accessibility And Keyboard

- Login choices and onboarding options need radio/checkbox semantics.
- Workspace multi-select needs indeterminate select-all state.
- Profile switcher needs menu semantics and active checkmark.
- Import progress should be announced without trapping focus.

## Acceptance Tests

- Logged-out, loading, timeout, and logged-in states render distinctly.
- Account switch does not clear active drafts.
- Usage stale/unavailable states are visible and retryable.
- Workspace setup explains permission implication.
- Folder drop dedupes roots and focuses composer after completion.
- Import success/failure survives route change.

## Do Not

- Do not hide workspace capability grants in small print.
- Do not require onboarding completion to recover imported data.
- Do not auto-switch accounts without preserving drafts/running work.
- Do not show usage only after a failed submit.

