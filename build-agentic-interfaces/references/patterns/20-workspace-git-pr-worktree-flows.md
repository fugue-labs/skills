# Pattern: Workspace, Git, PR, And Worktree Flows

## Use When

- The agent app manages branches, commits, pushes, PRs, code review, merge help, worktrees, local environments, or thread handoff between code states.

## Owned State

- Repository/workspace metadata.
- Branch and worktree state.
- Commit/PR drafts and generated suggestions.
- Pending git operation state.
- PR board/detail/review state.
- Worktree setup and cleanup inventory.

## Inputs

- Git status, branches, remotes, upstreams, changes, checks, reviewers, comments, and PR metadata.
- User actions: switch branch, create commit, push, create PR, review, merge, handoff, retry setup, delete worktree.
- Agent-generated commit/PR text and review suggestions.
- Environment and permission status.

## Derived State

- `gitActionDisabledReason`: no repo, no changes, branch mismatch, auth, no upstream, conflict, protected branch, missing tool.
- `operationPhase`: idle, validating, running, waiting, success, failed, rollback, retryable.
- `reviewReadiness`: checks passing, reviewers pending, conflicts, draft, mergeable, blocked.
- `worktreeStatus`: queued, creating, ready, setup failed, chat-start failed, stale, missing.

## Algorithm

1. Treat git and PR actions as guided workflows with drafts, validation, progress, and output.
2. Show branch, change summary, file counts, additions/deletions, and upstream before commit/push/PR.
3. Preserve commit and PR text drafts by repository/host/cwd key.
4. Generate commit/PR text without overwriting user edits unless explicitly accepted.
5. For push failures, distinguish no-upstream, auth, remote updated, remote rejected, and force-push retry.
6. For PR detail, separate overview, checks/activity, code review, comments, and author actions.
7. For merge help, show start/resume/open task states and CI/review/conflict progress summaries.
8. For worktree setup, show setup logs, phase-specific actions, retry setup, retry chat start, and work-locally fallback.
9. For branch/worktree handoff, use confirmation, exact disabled reasons, operation progress, retry, and success copy.
10. Refresh repository and PR queries after every mutation and reconcile optimistic state.

## UI Contract

- Users should never wonder which branch/worktree/remote will be mutated.
- Generated messages are drafts, not hidden commits.
- Git failures need command output or provider detail where safe.
- PR review should be a cockpit: checks, comments, diff, actions, and related chats.
- Worktree cleanup must avoid presenting active ordinary projects as disposable.

## Failure Modes

- Branch mismatch: block or require explicit handoff.
- Commit generation exceeds context: allow manual draft and explain limitation.
- Push rejected: show retry/fetch/force-with-lease path according to policy.
- PR create fails: preserve title/body and output.
- Worktree missing: offer restore, remove from inventory, or continue elsewhere.
- Merge blocked: show checks/conflicts/reviewer state and safe next action.

## Accessibility And Keyboard

- Multi-step workflows need step labels and current-state semantics.
- Segmented action choices need `aria-pressed` or radio semantics.
- PR diff comments need keyboard submit and cancel.
- Worktree inventory rows need stable labels and non-hover action access.

## Acceptance Tests

- Commit/push/PR drafts survive route changes and failures.
- Generated text never overwrites typed text silently.
- Push failure classes show different recovery paths.
- PR detail refreshes after comment/check/action mutation.
- Worktree setup failure shows logs and retry.
- Branch/worktree handoff success names the target state.

## Do Not

- Do not run git mutations from hidden defaults.
- Do not show one generic "git failed" state.
- Do not make worktree deletion too easy for active projects.
- Do not require leaving the app for basic PR review.

