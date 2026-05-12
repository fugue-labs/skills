# Agentic Interface Reference Index

Use this index to load only the reference material needed for the current task. Prefer topic shards for broad HCI coverage and pattern capsules for implementation algorithms.

## Fast Start

- Start with the skill workflow in `../SKILL.md`.
- Search this index for the surface or behavior you are designing.
- Load one or two topic shards or pattern capsules, not the full reference.
- Use `rg -n '<term>' references/topics references/patterns` when unsure where a behavior lives.
- Use `rg -n '^## ' references/topics/<file>.md` to inspect headings before reading long ranges.
- Use `rg -n '^# Pattern:' references/patterns` to list implementation capsules.

## Topic Shards

| File | Use For |
| --- | --- |
| `topics/01-core-principles.md` | Product model, reusable control grammar, tooltips, context menus, overlays, microcopy, localization, routing, telemetry, privacy, consent. |
| `topics/02-conversations-transcript-decisions.md` | Conversation states, stop/resume/retry, new chat, scratchpad, timeline events, progressive disclosure, turn collapse, reasoning, tool calls, MCP/app tools, approvals, request cards. |
| `topics/03-composer-command-input.md` | Composer cockpit, submit gate, draft lifecycle, editor behavior, focus, queued follow-ups, setup banners, starter prompts, NUX, slash commands, prompt library, skill mentions, command menu, thread header actions. |
| `topics/04-work-surfaces.md` | Plans, todos, side panel, artifacts, browser/visual feedback, diff/review/file HCI, background agents, status/resource awareness. |
| `topics/05-accessibility-layout-content.md` | Accessibility, motion, responsive layout, performance, sidebar navigation, task rows, assistant markdown, message actions, attachments, image previews, terminal blocks, generated resources. |
| `topics/06-desktop-shell-feedback-automation.md` | Popout and quick capture, compact windows, settings surfaces, automations, interaction state machines, control taxonomy, toasts, rollback/destructive UX, notifications, attention, loading/errors, capability gating, persistence, native shell, external handoffs, menus, multi-window ownership, copy/export/recoverability. |
| `topics/07-message-search-context.md` | User messages, editing, forking, queued follow-up rows, command menu anatomy, keyboard shortcuts, rate/context indicators, compaction, diff/file viewer micro-HCI, anchored annotations, thread find, transcript virtualization. |
| `topics/08-capabilities-models-memory-run-location.md` | Browser panel details, status menu, permission/safety settings, capability configuration, memory/personalization, model/reasoning/speed/context controls, run location, cloud environment selector. |
| `topics/09-workspace-git-pr-environments.md` | Workspace/worktree/git lifecycle, branch switcher, commits, push/PR workflow, PR board/detail/review/merge helper, worktree recovery, thread handoff between branch/worktree, local environments. |
| `topics/10-marketplace-usage-auth-onboarding-voice-settings.md` | Browser/computer tool governance, plugins, skills, marketplace, usage/credits/billing, profile/account/auth switching, onboarding, workspace selection, appearance/language/input preferences, dictation, realtime voice, settings scope/host selection. |
| `topics/11-integrations-operations.md` | Remote connections, app server, runtime/dependency repair, ambient activity overlay, OS permission setup, import/migration, archived chats, task row badges/resume, artifact/document review, cloud task apply/revert/PR, remote streaming, connected-app OAuth. |
| `topics/12-checklists-acceptance-handoff.md` | Do and do-not guidance, clean-room design rules, component checklist, agentic HCI acceptance tests, handoff prompt, non-copying boundary. |

## Pattern Capsules

| File | Use For |
| --- | --- |
| `patterns/00-pattern-index.md` | Fast lookup across all implementation capsules. |
| `patterns/01-new-chat-start-packet.md` | Normalize sidebar, command menu, hotkey, plugin, file, PR, deep-link, import, and migration starts into one packet. |
| `patterns/02-workspace-run-location-resolution.md` | Resolve cwd, project, worktree, remote host, cloud environment, projectless fallback, and permission implications. |
| `patterns/03-composer-submit-gate.md` | Compute submit, stop, queue, retry, continue, setup, and disabled composer states. |
| `patterns/04-composer-draft-attachment-lifecycle.md` | Preserve drafts, prefills, pasted/dropped files, image uploads, context chips, prompt history, and failed-send recovery. |
| `patterns/05-transcript-event-normalization.md` | Convert raw local/remote/tool/runtime events into typed transcript render groups. |
| `patterns/06-turn-collapse-and-progressive-disclosure.md` | Decide collapse defaults, summaries, expansion persistence, latest-turn preview, and search reveal behavior. |
| `patterns/07-tool-call-accordion.md` | Render tool status, arguments, output previews, raw details, copy actions, errors, and approval-linked tools. |
| `patterns/08-reasoning-thinking-rendering.md` | Display public progress/reasoning summaries without exposing private internals. |
| `patterns/09-approval-decision-cards.md` | Build durable decision cards for commands, files, network, app tools, plans, user input, and retries. |
| `patterns/10-queued-follow-ups-and-steering.md` | Queue, edit, cancel, dispatch, fork, or side-chat user steering during active work. |
| `patterns/11-stop-resume-retry-continue.md` | Handle stop, interrupt, cancel, reconnect, resume, retry, continue, and deduped error recovery. |
| `patterns/12-side-panel-tab-lifecycle.md` | Manage artifacts, browser, file viewer, diff, terminal, preview tabs, persistence, and unavailable states. |
| `patterns/13-diff-review-and-file-actions.md` | Build diff view toggles, file/hunk actions, copy patch, comments, and review recovery. |
| `patterns/14-background-agents-and-terminals.md` | Supervise child agents, side chats, background terminals, cleanup, and stale process states. |
| `patterns/15-command-menu-routing.md` | Implement root/chat/file/project command modes, filtering, prefill-vs-execute behavior, and activation recovery. |
| `patterns/16-native-shell-bridge.md` | Define host/renderer contracts for windows, external opens, shortcuts, notifications, menus, clipboard, and crash recovery. |
| `patterns/17-owner-follower-window-sync.md` | Coordinate mutable owner windows, follower mirrors, forwarded actions, and owner recovery. |
| `patterns/18-toast-recovery-and-durable-feedback.md` | Separate transient receipts from durable errors, undo, rollback, retry, and operation state. |
| `patterns/19-settings-capability-and-permission-pages.md` | Implement scoped settings, permissions, capability rows, model controls, memory, usage, and runtime repair. |
| `patterns/20-workspace-git-pr-worktree-flows.md` | Build branch, commit, push, PR, review, merge helper, worktree setup, and handoff workflows. |
| `patterns/21-automation-inbox-and-scheduled-work.md` | Implement scheduled work creation, automation rows, run-now, previous runs, and inbox behavior. |
| `patterns/22-artifact-preview-and-document-review.md` | Render generated resource cards, previews, document controls, annotations, and unsupported fallback. |
| `patterns/23-browser-computer-tool-governance.md` | Govern browser/computer tools, approval modes, domains, app allowlists, active sessions, and safety states. |
| `patterns/24-auth-onboarding-and-account-switching.md` | Handle login, account switching, usage, onboarding, workspace setup, imports, and migration states. |
| `patterns/25-search-context-compaction-and-virtualization.md` | Implement thread find, context indicators, compaction markers, transcript virtualization, and anchored references. |

## Common Retrieval Recipes

- **Implement new chat/composer flow:** read `patterns/01`, `02`, `03`, `04`, then topic shards `02`, `03`, and workspace sections in `10`.
- **Implement transcript rendering:** read `patterns/05`, `06`, `07`, `08`, then topic shards `02`, `05`, and `07`.
- **Implement approvals:** read `patterns/09`, then topic shards `02`, `06`, `08`, and browser/computer governance in `10`.
- **Implement desktop shell behavior:** read `patterns/16`, `17`, `18`, then topic shard `06`.
- **Implement side surfaces and review:** read `patterns/12`, `13`, `22`, then topic shards `04`, `05`, and `07`.
- **Implement workspace/git/PR flows:** read `patterns/02`, `20`, then topic shard `09`.
- **Implement settings/capabilities:** read `patterns/19`, `23`, `24`, then topic shards `08`, `10`, and `11`.
- **Implement automations:** read `patterns/21`, then automation sections in topic shards `06` and `11`.
- **Implement search/context scaling:** read `patterns/25`, then topic shard `07`.
- **Review an existing agentic interface:** read topic shard `12`, then load the pattern capsule for each failing behavior.

## Public Clean-Room Boundary

This reference is intentionally public-clean. It omits local source evidence, proprietary paths, raw implementation details, and brand-specific ownership claims. Use it to reproduce interaction principles and state contracts in a product's own architecture and design system.
