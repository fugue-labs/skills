# Pattern: Side Panel And Tab Lifecycle

## Use When

- A task needs spatial surfaces for artifacts, browser, file viewer, diff review, terminal, document preview, or generated resources.
- The transcript should reference rich work without becoming the work surface itself.

## Owned State

- Panel open/closed and width.
- Active tab and tab order.
- Per-tab route/ref payload.
- Loading/error/stale state.
- Pinned or retained tabs.
- Focus return target.

## Inputs

- Transcript resource open actions.
- File/diff/browser/artifact events.
- User tab actions: open, switch, pin, close, resize, refresh.
- Route params and deep links.
- File/provider availability and runtime capability.

## Derived State

- `tabKind`: artifact, browser, file, diff, terminal, document, preview, or custom tool.
- `tabStatus`: loading, ready, error, stale, unavailable, closed.
- `closeBehavior`: close tab, hide panel, or persist background process.
- `panelAffordance`: badge, active indicator, attention marker, or disabled reason.

## Algorithm

1. Treat the side panel as a first-class work surface with its own state, not a modal transcript detail.
2. Open resources in typed tabs keyed by stable source identifiers.
3. Reuse existing tabs for the same resource unless the user explicitly opens a new view.
4. Persist panel width and active tab per conversation or workspace.
5. When a tab owns a running process, closing the tab should hide or confirm stop according to process semantics.
6. Keep route state and tab state in sync without making browser back/forward destructive.
7. Show loading, error, stale, and unavailable states inside the tab body.
8. If the panel closes, preserve running terminal/browser/process state where safe.
9. When opening from transcript, focus the panel or tab header predictably and provide return to transcript.
10. Provide compact tab labels and tooltips for long paths/titles.

## UI Contract

- Rich resources should open quickly without displacing the transcript permanently.
- Tabs need visible kind, title, close affordance, and status.
- The user should know when a tab is stale relative to current files or run state.
- Close/hide/stop consequences must be distinct.
- Side panel state should survive refresh when the underlying resource still exists.

## Failure Modes

- Resource missing: show missing-state with reveal/refresh/remove choices.
- Preview crashes: isolate the tab and offer reload/open externally.
- File too large or unsupported: show fallback with open/export.
- Browser unavailable: explain capability and settings path.
- Tab payload stale: show refresh or reopen from source event.

## Accessibility And Keyboard

- Tabs need proper tablist semantics or equivalent keyboard navigation.
- Resize handle needs keyboard alternative or accessible preset widths.
- Focus should move into opened panel only when user intent is clear.
- Close buttons need labels naming the tab.

## Acceptance Tests

- Opening a file from transcript creates or focuses one file tab.
- Panel width and active tab survive refresh.
- Closing a terminal tab does not kill the process without confirmation.
- Missing resource renders recoverable state.
- Keyboard can switch and close tabs.
- Long paths truncate visually but remain available in tooltip/copy.

## Do Not

- Do not replace the main route for every resource open.
- Do not kill background work when hiding a panel.
- Do not put rich previews only inside chat bubbles.
- Do not let tab labels reflow the whole panel.

