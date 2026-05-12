---
name: build-agentic-interfaces
description: Design, implement, or review high-quality agentic human-computer interfaces for coding agents, desktop agents, AI workbenches, chat/task runners, tool-call transcripts, approval flows, project/workspace pickers, automation inboxes, and agent settings. Use when asked to build an agent UI, create HCI specs for agent products, improve agent workflow UX, review an agent interface, define acceptance tests, or translate mature agent-app interaction patterns into clean-room product guidance.
---

# Build Agentic Interfaces

## Core Rule

Build agentic interfaces as operational workbenches, not chat skins. Every visible surface should answer:

- What is the agent doing now?
- Where will it run?
- What can it mutate?
- What is waiting on the human?
- What can be inspected, stopped, resumed, reverted, retried, or opened elsewhere?

Use the bundled references for detailed patterns:

- `references/index.md`: public-clean retrieval map. Read this first for any substantial task.
- `references/topics/*.md`: topic shards optimized for coding-agent retrieval.
- `references/patterns/*.md`: implementation-ready state machines and clean-room algorithms.

Do not load broad reference material by default. Use the index, search topic shards and pattern capsules, then load only relevant excerpts.

## Reference Search

Start by listing nearby headings:

```bash
sed -n '1,220p' references/index.md
rg -n '^## ' references/topics
rg -n '^# Pattern:' references/patterns
```

Then search targeted terms:

```bash
rg -n 'composer|new chat|tool call|collapse|approval|permission|workspace|project|toast|dialog|settings|notification|native|hotkey|automation|diff|PR|browser' references/topics references/patterns
```

Read focused ranges with `sed -n 'START,ENDp'`.

Use topic shards for HCI rationale, surface inventory, visual behavior, and broad acceptance coverage. Use pattern capsules when implementing algorithms, state ownership, routing, gates, render grouping, native bridges, recovery, and tests.

Useful search clusters:

- **New chat and composer:** `New Chat`, `Start Packet`, `Composer As Cockpit`, `Composer Submit Gate`, `Project selector`, `shared prefill`.
- **Transcript and tool calls:** `Transcript`, `Event Normalization`, `collapse`, `Tool Call Accordion`, `thinking`, `reasoning`, `request cards`.
- **Human decisions:** `Permission`, `Decision Card`, `Approval`, `User input`, `Implement-plan`, `High-risk retry`.
- **Workspace and run location:** `Workspace`, `Run Location`, `Worktree`, `Cloud`, `Remote`, `environment`, `handoff`.
- **Desktop shell:** `Native Shell`, `Native Shell Bridge`, `Popout`, `Hotkey`, `Compact`, `Notifications`, `Menu`, `Tray`, `Context Menu`.
- **Feedback and recovery:** `Toast`, `Rollback`, `Destructive`, `Error`, `Recovery`, `Crash`, `Persistence`.
- **Settings:** `Settings Scope`, `Host Selection`, `Capability`, `Keyboard Shortcut`, `Usage`, `Auth`.
- **Side surfaces:** `Side Panel`, `Artifacts`, `Diff`, `Browser`, `PR`, `Automation`, `Ambient Activity`.

## Workflow

1. Define the agent workflow before designing components.
   - Identify whether the surface starts work, supervises running work, asks for a decision, shows audit history, configures capabilities, or recovers from failure.
   - Name the owner of state: composer draft, conversation, task row, side panel, modal, native shell, or external system.

2. Build a state model first.
   - Include idle, loading, streaming, blocked, pending, success, warning, failure, canceled, stale, unavailable, and recovery states where applicable.
   - Keep human-authored drafts, selected project/workspace, attachments, run location, permissions, and model settings recoverable across route changes and failed mutations.

3. Choose controls by consequence.
   - Use primary buttons for submit, stop, approve, save, run, and open generated artifacts.
   - Use icon/ghost buttons for copy, collapse, fork, rate, reveal, dismiss, and toolbar actions.
   - Use cards for blocking human-agent decisions.
   - Use dialogs for destructive, setup-heavy, or external handoff flows.
   - Use toasts only as non-blocking receipts, never as the durable record.

4. Make the composer a cockpit.
   - Keep prompt text, attachments, cwd/project, run location, model/reasoning, permissions, queued follow-ups, submit gate, and stop state visually connected.
   - Treat project selection as a capability grant, not decoration.
   - Never auto-submit hidden work from a deep link, plugin action, file action, or prefill unless the product contract explicitly says so.

5. Make the transcript auditable.
   - Collapse completed tool calls and reasoning summaries by default when density demands it, but keep counts, status, labels, and expansion controls.
   - Keep blocking requests, errors, approvals, denials, and irreversible changes visible in the audit trail.
   - Distinguish thinking, running commands, web/browser/computer actions, generated artifacts, side tasks, and final answers.

6. Keep layer ownership explicit.
   - Define which layer owns Escape, Enter, focus, outside click, keyboard shortcuts, and scroll restoration.
   - Close tooltips, popovers, menus, command panels, modals, and native overlays in a predictable topmost-first order.
   - Prevent outside click/Escape from dismissing pending setup, install, OAuth, OS-permission, or destructive flows unless a visible cancel path owns that consequence.

7. Design desktop and native boundaries honestly.
   - Label external browser, editor, file manager, System Settings, OAuth, provider web, and native app handoffs.
   - Dispatch native window, hotkey, notification, menu, and context-menu actions through explicit host messages.
   - Preserve return paths, retry paths, and safe logging boundaries for every external open.

8. Add accessibility and keyboard behavior as product behavior.
   - Give icon buttons tooltip text and `aria-label`.
   - Give collapsible controls `aria-expanded`.
   - Keep dialog titles/descriptions real even when visually compact.
   - Preserve focus return to the invoker or composer.
   - Make hover-only controls visible on keyboard focus.

9. Verify with acceptance tests.
   - Exercise empty, loading, running, blocked, error, success, canceled, and stale states.
   - Test mouse, keyboard, screen-reader naming, reduced motion, narrow widths, long paths, long command output, and simultaneous background work.
   - Test recovery: failed submit, failed copy, failed open, failed auth, failed setting save, failed archive, and route refresh during a run.

## Design Spec Output

When producing a spec, include:

- Surfaces and entry points.
- State machine.
- Data ownership and persistence.
- Pattern capsules used.
- Control taxonomy.
- Layer and keyboard ownership.
- Transcript/audit behavior.
- Composer/new-chat behavior.
- Project/workspace/run-location behavior.
- Error, recovery, rollback, and toast behavior.
- Accessibility requirements.
- Acceptance tests.

## Implementation Output

When implementing UI:

- Prefer existing design-system primitives and local state/query helpers.
- Read the relevant `references/patterns/*.md` file before coding stateful agent workflows.
- Keep changes scoped to the active surface and its owning state.
- Add stable dimensions for toolbars, rows, compact windows, grids, and repeated cards so hover/action states do not resize layout.
- Add row-level disabled/pending/error states instead of page-wide spinners when possible.
- Preserve user drafts and visible recovery paths before dispatching mutations.
- Run focused tests or at least type/lint/build checks where available.

## Review Output

When reviewing an agentic interface, lead with risks:

- Hidden or ambiguous mutation.
- Missing blocked/running/recovery state.
- Draft or context loss.
- Project/workspace/run-location ambiguity.
- Tool-call or approval audit gaps.
- Escape/focus/outside-click conflicts.
- Toast-only durable events.
- Missing keyboard or accessibility names.
- Layout shifts in dense rows or compact windows.
- External handoff without return/retry path.

Then provide concrete fixes and cite relevant reference headings or line ranges when useful.

## Clean-Room Boundary

Use the reference as an HCI standard, not as a product clone. Recreate interaction principles, state contracts, accessibility behavior, and recovery patterns in the target product's own architecture, language, visual system, and brand.
