# Pattern: Workspace And Run-Location Resolution

## Use When

- A task needs a local cwd, project, worktree, remote host, cloud environment, or projectless mode.
- The composer, start packet, settings, command menu, PR flow, or automation flow needs to decide where work will happen.

## Owned State

- Selected project or workspace root.
- Selected run location: local, remote host, cloud environment, worktree, or projectless.
- Last valid workspace per conversation and per entry surface.
- Missing or stale workspace recovery state.

## Inputs

- Explicit cwd from an entry point.
- Active conversation workspace.
- Selected project row.
- Active workspace root.
- Worktree metadata.
- Remote host status.
- Cloud environment status.
- User defaults and recent projects.
- Filesystem existence checks or provider availability checks.

## Derived State

- `workspaceStatus`: ready, missing, unavailable, remote-disconnected, setup-required, unsupported, or projectless.
- `mutationScope`: read-only, project, worktree, remote host, cloud sandbox, or unknown.
- `permissionImplication`: what the selected scope lets the agent read, edit, and execute.
- `visibleRunLabel`: compact human label for cwd plus host/environment.
- `handoffRequired`: true when current branch/worktree/host cannot satisfy requested work.

## Algorithm

1. Prefer an explicit cwd or workspace supplied by the current user action.
2. Otherwise use the conversation's current workspace if it is still valid.
3. Otherwise use the selected project or active workspace root.
4. Otherwise use a remembered default only if it is still accessible.
5. Otherwise fall back to projectless mode with visible limitations.
6. Validate existence or availability before enabling mutation.
7. If a local path is missing, show restore, choose different folder, or continue projectless options.
8. If a remote host is disconnected, show reconnect/settings actions instead of dead controls.
9. If a cloud environment is selected, show environment label, sync/setup state, and local-only feature suppression.
10. If a worktree is selected, show source project, branch, setup phase, and linked conversation state.
11. Treat workspace selection as a capability grant; update permission copy and risk previews.
12. Persist the resolved workspace with the draft or task, not just global UI state.
13. When switching branch/worktree/run location mid-thread, add a timeline marker or visible configuration change.

Priority example:

```text
explicit action cwd
conversation workspace
selected project row
active workspace root
remembered valid default
projectless fallback
```

## UI Contract

- The composer must show the resolved workspace or projectless state before submit.
- Remote/cloud targets need status, retry, and settings affordances near the selector.
- Missing directories need recovery actions, not silent fallback.
- Branch/worktree handoff must read like a transaction with progress and success/error states.
- Project selection should communicate edit and command capability.

## Failure Modes

- Path does not exist: block mutation, preserve draft, show restore/change/projectless choices.
- Remote host offline: keep draft and show reconnect or settings.
- Cloud setup failed: show environment details, retry setup, or choose another environment.
- Worktree start failed: show setup logs, retry setup, retry conversation start, or work locally.
- Permission mode incompatible with scope: disable submit and explain the mismatch.

## Accessibility And Keyboard

- Workspace selectors need searchable listbox or menu semantics.
- The selected run location needs an accessible name containing host/environment and status.
- Disabled items need tooltips or descriptions that explain the reason.
- Focus should return to the composer after workspace selection, unless setup remains blocked.

## Acceptance Tests

- Explicit cwd beats active root and defaults.
- Missing cwd blocks submit and preserves draft.
- Projectless chat can start only with limitations visible.
- Remote disconnected state suppresses local-only commands and shows reconnect.
- Cloud environment switch updates visible label and submit gate.
- Branch/worktree handoff produces progress, success, failure, and retry states.

## Do Not

- Do not silently switch cwd after the user typed a prompt.
- Do not expose local-only actions for remote/cloud contexts.
- Do not treat a project name as sufficient when the mutation scope is a different path or host.
- Do not make workspace selection decorative; it is a safety boundary.

