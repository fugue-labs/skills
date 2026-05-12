# Pattern Capsule Index

Use these files when implementing behavior, state machines, and product-independent algorithms. Use `references/topics` when you need broader HCI rationale, visual behavior, or acceptance-test coverage.

## Fast Lookup

| File | Use For |
| --- | --- |
| `01-new-chat-start-packet.md` | Normalize every entry point into one start-work packet. |
| `02-workspace-run-location-resolution.md` | Resolve cwd, project, worktree, remote host, and cloud target. |
| `03-composer-submit-gate.md` | Decide submit, stop, queue, continue, retry, setup, or disabled state. |
| `04-composer-draft-attachment-lifecycle.md` | Persist drafts, prefills, files, images, annotations, and prompt history. |
| `05-transcript-event-normalization.md` | Convert raw run events into typed render groups. |
| `06-turn-collapse-and-progressive-disclosure.md` | Collapse dense work while preserving blockers, errors, and auditability. |
| `07-tool-call-accordion.md` | Render commands, tools, output previews, raw details, and copy actions. |
| `08-reasoning-thinking-rendering.md` | Show progress and reasoning summaries without overexposing internals. |
| `09-approval-decision-cards.md` | Durable human decision cards for risky or blocked work. |
| `10-queued-follow-ups-and-steering.md` | Queue, edit, cancel, and route steering while work is running. |
| `11-stop-resume-retry-continue.md` | Stop, resume, retry, continue, reconnect, and failure recovery. |
| `12-side-panel-tab-lifecycle.md` | Spatial surfaces for browser, diff, files, artifacts, previews, and terminal. |
| `13-diff-review-and-file-actions.md` | Diff view toggles, patch actions, comments, and review toolbar behavior. |
| `14-background-agents-and-terminals.md` | Supervise child agents, side chats, terminals, and cleanup controls. |
| `15-command-menu-routing.md` | Root/chat/file command modes, filtering, prefill vs execute behavior. |
| `16-native-shell-bridge.md` | Host/renderer contracts for windows, shortcuts, notifications, menus, clipboard. |
| `17-owner-follower-window-sync.md` | Multi-window ownership, follower forwarding, and owner recovery. |
| `18-toast-recovery-and-durable-feedback.md` | Toast taxonomy, durable recovery, rollback, and deduped errors. |
| `19-settings-capability-and-permission-pages.md` | Settings scope, permissions, models, memory, usage, runtime repair. |
| `20-workspace-git-pr-worktree-flows.md` | Branch, commit, push, PR, worktree, and environment workflows. |
| `21-automation-inbox-and-scheduled-work.md` | Scheduled work creation, inbox rows, previous runs, and run-now feedback. |
| `22-artifact-preview-and-document-review.md` | Resource cards, previews, page controls, annotations, unsupported files. |
| `23-browser-computer-tool-governance.md` | Browser/computer approval modes, domains, app allowlists, safety boundaries. |
| `24-auth-onboarding-and-account-switching.md` | Login, account switching, usage, onboarding, workspace setup, imports. |
| `25-search-context-compaction-and-virtualization.md` | Find, context indicators, compaction, scroll restoration, virtualization. |

## How To Use

1. Start from `../index.md` to choose topic shards and pattern capsules.
2. Read only the pattern files for the behavior being implemented.
3. Convert each pattern into local architecture, types, actions, and tests.
4. Keep the visible human contract intact even if implementation details differ.
5. Add product-specific names, visuals, and data models only in the target app.

## Pattern Contract

Each capsule describes:

- Owned state.
- Inputs.
- Derived state.
- Algorithm.
- UI contract.
- Failure modes.
- Accessibility and keyboard behavior.
- Acceptance tests.
- Specific anti-patterns to avoid.

