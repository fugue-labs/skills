# Pattern: Native Shell Bridge

## Use When

- A web renderer coordinates with a desktop host, native shell, or OS integration layer.
- Features include windows, compact capture, notifications, global shortcuts, menus, tray, clipboard, external opens, renderer recovery, or power management.

## Owned State

- Renderer readiness.
- Window registry and last-active window.
- Queued host messages.
- Global shortcut registration state.
- Notification IDs and action routing.
- External-open pending state.
- Crash/reload attempt state.

## Inputs

- Renderer route requests.
- Host lifecycle events.
- Window focus, bounds, close, and ready events.
- Shortcut presses.
- Notification clicks/replies/dismissals.
- Menu/tray/context-menu commands.
- Clipboard and external-open requests.
- Renderer crash or unresponsive events.

## Derived State

- `targetWindow`: owner, focused, main, compact, overlay, auxiliary, or last active.
- `messageStatus`: queued, delivered, stale, failed.
- `shortcutStatus`: unsupported, registered, conflict, failed, pending permission.
- `openConsequence`: external browser, editor, file manager, settings, or provider web.
- `powerState`: keep-awake needed while work is running.

## Algorithm

1. Define a small typed message contract between renderer and host.
2. Queue renderer-bound messages until the target window is ready.
3. Restore and clamp window bounds before showing windows.
4. Route commands to the focused/owner window when the action mutates running work.
5. Use host-mediated opens for browser/editor/file-manager/settings handoffs.
6. Prevent untrusted navigation from replacing the app route.
7. Register global shortcuts with validation, conflict handling, rollback, and platform gating.
8. Connect notifications to durable conversation/task targets, not just transient text.
9. Build native menus/tray items from current task state and disabled reasons.
10. Keep clipboard actions explicit and provide failure feedback.
11. Use power-save prevention only while real work is running.
12. On renderer crash, reload with bounded attempts and preserve route/start state.

## UI Contract

- Native actions should feel integrated but always show return/retry paths.
- External opens need labels explaining where the user will go.
- Shortcut and permission failures need settings or retry actions.
- Menus/tray/notifications should never be the only record of agent work.
- Compact windows and overlays must expose open-main and dismiss/collapse affordances.

## Failure Modes

- Renderer not ready: queue message and show pending only if user-visible.
- Shortcut registration fails: rollback and show conflict/unsupported reason.
- External open fails: show retry/copy path.
- Notification action targets missing task: open safe fallback route.
- Crash reload exceeds limit: show fatal recovery page with reload/config/docs actions.

## Accessibility And Keyboard

- Compact and overlay windows need labeled controls.
- Menu items need disabled reasons where platform supports them.
- Global shortcuts must be configurable and discoverable.
- Focus should return after native dialog or external handoff when possible.

## Acceptance Tests

- Messages sent before renderer readiness deliver after ready.
- Global shortcut conflict rolls back without losing prior binding.
- External file/browser opens report failure.
- Notification click opens the right task or safe fallback.
- Renderer crash reload preserves route or shows recovery.
- Menu command mutating a run routes to the owner window.

## Do Not

- Do not use stringly typed one-off host messages for every feature.
- Do not let external links navigate the app shell directly.
- Do not keep the machine awake after all work stops.
- Do not treat notifications as durable state.

