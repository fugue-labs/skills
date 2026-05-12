# Pattern: Command Menu Routing

## Use When

- The app has a global or scoped command menu for navigation, file actions, prompt actions, project rows, slash commands, or capability actions.
- Commands may execute immediately, prefill composer, open dialogs, or route to settings.

## Owned State

- Menu open state and mode.
- Search query.
- Active result index.
- Scoped context: root, chat, file, diff, project, settings.
- Pending action state.
- Recent/frequent command memory.

## Inputs

- Keyboard shortcut, toolbar button, slash command, or contextual action.
- Search text.
- Current route, conversation, workspace, file, selection, and capability flags.
- Auth/runtime/permission availability.
- User activation: Enter, click, shortcut, secondary action.

## Derived State

- `mode`: root, chat, file, project, settings, or slash.
- `sections`: grouped result categories.
- `resultState`: enabled, disabled, hidden, loading, destructive, external.
- `activationKind`: execute, prefill, navigate, open dialog, open external, copy.
- `emptyState`: no matches, unavailable capability, no projects, no files.

## Algorithm

1. Determine mode from invocation context before filtering results.
2. Build command candidates from route, capabilities, workspace, selected file, and account state.
3. Hide commands impossible in the current shell; disable commands that are visible but temporarily blocked.
4. Group results by consequence and object type.
5. Use search over labels, aliases, paths, and descriptions.
6. Keep project/file rows visually distinct from executable commands.
7. For commands that start agent work, prefer prefill/start-packet unless label explicitly says run now.
8. For external opens or destructive actions, route through confirmation or explicit host handoff.
9. On activation, close the menu only after the command has safely claimed focus or completed.
10. Preserve typed slash-command text if the selected command cannot run.

## UI Contract

- Results should communicate what will happen: navigate, prefill, run, open, copy, or configure.
- Disabled rows need reasons.
- Empty states should suggest the next useful scope or setup.
- Keyboard behavior must be predictable: arrows move, Enter activates, Escape closes to invoker.
- Destructive or external commands need stronger affordance than ordinary navigation.

## Failure Modes

- Command provider errors: show partial results plus provider error row.
- Activation fails: keep or restore menu context and show retry.
- Capability disappears while menu open: update row disabled state without losing query.
- No owner window: forward action or show blocked owner-state.

## Accessibility And Keyboard

- Use combobox/listbox or command-menu semantics.
- Active descendant must track highlighted row.
- Row labels need object names and action consequences.
- Escape returns focus to invoker, not arbitrary page root.

## Acceptance Tests

- Root, chat, file, and project modes expose different command sets.
- Disabled command includes reason text.
- Prefill command does not auto-submit.
- External open uses explicit handoff.
- Keyboard navigation and activation work without mouse.
- Provider failure does not crash the menu.

## Do Not

- Do not execute hidden mutation from ambiguous command text.
- Do not show unavailable shell-only commands without reason.
- Do not mix project selection and destructive commands without visual grouping.
- Do not drop slash text after failed activation.

