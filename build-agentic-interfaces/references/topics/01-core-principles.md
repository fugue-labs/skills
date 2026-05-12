# Core Principles, Layers, Navigation, Telemetry, Privacy

## Core Product Model

An agentic desktop app should have these primary surfaces:

1. **Sidebar**
   - Lists chats, projects, pinned/recent items, and entry points.
   - Keeps navigation separate from the current working surface.
   - Offers a persistent "new chat" action and search.

2. **Thread header**
   - Shows the chat identity, environment, current project/path, branch/worktree/cloud status, and secondary metadata.
   - Exposes durable thread actions: rename, archive, mark unread, copy session ID, copy working directory, copy deeplink, copy markdown transcript, fork, and open in a compact/mini window.

3. **Main timeline**
   - Renders user messages, assistant messages, tool activity, plans, todos, approvals, errors, generated artifacts, and terminal/diff/browser references as typed events.
   - Does not present raw event logs as the main UI.

4. **Composer**
   - Acts as a cockpit: prompt input, attachments, mode controls, model/reasoning/speed controls, workspace controls, context controls, submit/stop, voice, and slash commands.
   - Stays anchored at the bottom while work happens above it.

5. **Above-composer tray**
   - Holds transient but important work: pending approvals, queued follow-ups, background terminal cleanup, background agents, safety banners, latest-turn preview, and other active blockers.

6. **Side panel**
   - Holds artifacts that are too spatial or too detailed for the transcript: review/diff, browser, file browser, and previews.
   - Uses tabs and persistent panel state.

7. **Bottom panel**
   - Holds terminal sessions and logs when they are first-class work surfaces.
   - Toggling terminal visibility should not lose running processes.

The product should feel like "I am supervising a capable worker in my workspace", not "I am reading a chatbot transcript".

The core surface contract is coordination:

- One runtime turn can feed the transcript, above-composer blocker tray, generated resource cards, side-panel diff, latest-turn preview, background-agent panels, and fixed in-progress content at the same time.
- The UI should classify turn items first, then route them to the right surface. Do not decide layout by raw arrival order alone.
- User and assistant message items stay searchable in the timeline; tool work can collapse into a work summary; request items can surface as blocker cards; diffs can update an open diff panel; resources can render beside the final answer.
- Blocking requests should change thinking/progress presentation. If a turn is blocked on approval, user input, MCP elicitation, or permission, the UI should not keep pretending the agent is simply "thinking".
- A completed assistant answer can carry post-answer artifacts, generated resources, auto-review stats, rating/fork actions, and side-panel updates without making the answer bubble itself enormous.
- An in-progress turn can keep fixed content visible near the composer so the user can supervise current work without scrolling to the exact streaming position.
- Conversation detail level should affect how much tool detail is shown, but it should not remove the audit path for approvals, commands, diffs, or generated resources.
- Projectless chats, worktree chats, cloud/remote tasks, side chats, and child-agent threads should reuse the same surfaces with scoped differences rather than becoming separate products.

## Reusable Control Grammar

high-quality agent UX depends on a consistent interaction language. Every button, switch, menu, tooltip, and row should teach the user the same rules, even when the feature area changes.

Use the right control for the decision:

- Use icon buttons for compact, repeated, or spatial actions such as close, copy, reset, clear, reveal, open, collapse, and expand.
- Use text buttons for commands whose consequence needs a verb, such as Retry, Continue, Install, Enable, Connect, Restore, Submit, or Stop.
- Use icon-plus-text buttons for primary workflow CTAs that benefit from quick recognition and an explicit label.
- Use switches for persistent binary preferences.
- Use checkboxes when multiple independent options can be selected at once.
- Use segmented controls or radio rows for mutually exclusive modes, especially when all options can be shown together.
- Use dropdown menu triggers for larger option sets, host/project/model choices, and action menus.
- Use tables only for dense, repeated operational configuration such as keyboard shortcuts, not for ordinary settings copy.
- Use cards only for repeated items, decision options, or modal content; do not wrap every section in a decorative card.

Control groups should be boring and consistent:

- Use a shared inline-flex group with centered alignment and a small fixed gap for toolbar clusters.
- Do not invent per-feature margins between adjacent buttons; the group owns spacing.
- Keep grouped controls shrink-wrapped so labels and content around them decide layout, not hidden spacer divs.
- When a group mixes icon and text buttons, align by button height rather than by text baseline.
- Reserve separate groups for unrelated consequences, such as navigation controls versus destructive controls.

Segmented controls should behave like real mode pickers:

- Wrap the options in a labeled group, either with `aria-label` or `aria-labelledby`.
- Represent each option as a button with `aria-pressed`, not as an unlabeled visual chip.
- Use a selected color tier and an unselected/ghost color tier so the active mode remains clear in light and dark themes.
- Let individual options be disabled, but suppress their click handler instead of letting the disabled state fail later.
- Provide an option-specific `aria-label` when the visible label is only an icon.
- Use option tooltips as explanation, not as a substitute for the accessible label.
- Use uniform square sizing for dense icon segmented controls, especially when there are more than two options.
- Keep the wrapper as compact inline flex with a tiny gap so mode pickers feel like controls, not navigation tabs.

Selectable rows should have one row-level activation contract:

- Give actionable rows `role=button`, `tabIndex=0`, and an accessible label.
- Give disabled rows `aria-disabled=true` and `tabIndex=-1`.
- Activate on click only when the row is not disabled and the event has not been prevented by a nested control.
- Activate on Enter or Space only when focus is on the row itself, so nested buttons, menus, and links keep their own keyboard behavior.
- Prevent default on Space activation so the page does not scroll.
- Keep context-menu handling separate from primary selection.
- Use a stable row layout: optional icon, title, optional secondary title, optional right text, optional second line, and optional second-line right text.
- Truncate the primary title, secondary title, and right metadata independently rather than letting one long value collapse the row.
- Put full names, paths, or explanations in hovercards/tooltips instead of expanding list rows.

Every setting row should have a stable structure:

- Left side: label.
- Optional description under the label, written as practical consequence copy.
- Right side: the control.
- Optional row-level loading, lock, disabled, or error state.
- Optional action link only when it directly helps the setting.
- Long labels and descriptions should wrap within their column without colliding with the control.
- The control should remain aligned at the row edge so scanning a settings page is easy.
- Support a nested row variant for subordinate controls; use tighter vertical padding and allow mobile layouts to stack label/control columns.
- Support a compact diagnostic row variant for dense key/value settings, with a fixed label column and an overflow-hidden value column.
- Default setting rows should use comfortable padding and a clear gap between label text and control; nested rows should reduce height and padding but keep the same label/control grammar.
- Nested controls can stretch on small screens, but default controls should remain shrink-wrapped so toggles and menus do not look like full-width form fields.
- Compact diagnostic rows can use a shorter fixed height and a two-column grid, because they are for read-only state scanning rather than preference explanation.
- If a row has an icon, keep it in a shrink-wrapped leading slot and do not let it affect label truncation.
- Row controls should be shrink-wrapped unless the nested/mobile variant intentionally lets them stretch.

Settings content pages should keep a consistent shell:

- Top-level settings content should use a main surface with vertical scrolling inside the content pane, not body-level scrolling.
- Preserve a draggable toolbar/back-slot strip at the top of desktop settings pages.
- Use an optional back slot for nested settings pages and utility pages.
- Header title, subtitle, and page action should live in one row with truncation on title/subtitle and a shrink-wrapped action slot.
- Default settings content width should be constrained for readability; use a full-width flag only for tables, boards, or detail surfaces that truly need it.
- Settings groups should be actual sections with optional header, subtitle, and actions.
- Group content should be divided by subtle row separators inside one bounded surface, not by stacking unrelated card styles.
- If a group has no title, subtitle, or actions, omit the empty header instead of leaving dead space.
- Group headers with subtitles should align to the top and leave room for action buttons; headers without subtitles can use toolbar height and center alignment.
- Group content should use one panel background token so rows feel like one settings object, while half-pixel dividers separate individual controls without card clutter.
- Group action slots should be a compact horizontal cluster; long titles and subtitles should truncate or wrap in their own column rather than pushing actions offscreen.

Sectioned pages need their own navigation grammar:

- Use sectioned pages for long settings, diagnostics, onboarding reviews, or configuration pages where the user needs to jump between named groups without leaving the page.
- Keep content constrained to the normal thread/content max width unless the page is a dense table or board.
- Track active section from scroll position with a fixed top threshold so the nav follows what the user is reading.
- Recompute active section on scroll and resize; section nav should not get stale when content loads, collapses, or expands.
- Use `ResizeObserver` or equivalent when available, and degrade gracefully when it is not.
- Scroll to a selected section with smooth behavior when the user activates an in-page nav item.
- For wide layouts, show a vertical nav column beside the content and hide it on smaller widths where it would compete with the content.
- For horizontal layouts, render nav items as toolbar buttons with `aria-pressed` on the active section.
- Give the section nav an explicit aria label.
- Allow a nav accessory and footer for scoped filters, host pickers, or page actions, but separate accessories from section buttons with a subtle divider.
- Use real `section` elements with stable IDs for each content group.
- Section headers should have title, optional right-side action, and an optional divider.
- Section action slots should shrink-wrap; long section titles should not collide with actions.
- Apply scroll fade masks to long sectioned pages unless the page intentionally disables them.
- Keep scrollbar gutters stable so content does not shift when the page becomes scrollable.

Buttons need explicit visual and semantic tiers:

- Primary button for the one action that moves the workflow forward.
- Secondary or ghost button for safe alternatives.
- Keep visual tiers explicit and reusable: primary, secondary, ghost, ghost-active, ghost-muted, outline, outline-active, and danger.
- Destructive button for irreversible or removal actions.
- Toolbar-sized buttons for dense panels.
- Uniform square buttons for icon-only action slots.
- Keep size tiers explicit and reusable: composer, composer-sm, toolbar, default, medium, large, icon, and icon-sm.
- Disabled state only when the action truly cannot run; otherwise let the action run and show a useful failure if the condition is race-prone.
- Pending state should disable conflicting repeats but leave unrelated controls usable.
- Dangerous actions should not be represented by a tiny unlabeled icon unless they also have a confirmation or tooltip that names the consequence.

Button mechanics should be consistent everywhere:

- Default button type should be `button`, not submit, unless a form explicitly needs submit behavior.
- Loading state should render a small spinner inside the button and disable the button with the same disabled semantics as ordinary disabled state.
- Loading should not remove the original label; spinner plus label is easier to understand than a spinner-only button.
- Buttons should use `whitespace-nowrap` so labels do not wrap into unusable two-line chips; choose a larger size or responsive layout instead.
- Buttons in draggable desktop chrome should always be no-drag.
- Disabled buttons need disabled cursor and opacity, but should keep enough contrast for the label to be readable.
- Use uniform square buttons for icon slots so toolbars do not resize when the icon changes; the uniform mode should force an aspect-square box and remove extra horizontal padding.
- Composer and toolbar buttons should use stable height tokens so footer controls align with the input.
- Icon buttons can be more rounded in browser/extension contexts and slightly squarer in desktop contexts where that matches native chrome.
- Active/open menu-trigger states should reuse the same visual tier as hover so an open dropdown does not look inactive.

Icon-only controls must be self-describing:

- Always provide an `aria-label`.
- Add a tooltip when the icon is not universally obvious or when the action changes by row state.
- Keep decorative icons `aria-hidden` or give image logos empty alt text when adjacent text already names the item.
- Keep focus rings visible even when hover actions are visually subdued.
- Do not rely on color alone to distinguish selected, destructive, pending, or disabled states.
- In draggable desktop regions, mark interactive controls as no-drag so clicks do not become window drags.

Hover-revealed actions should not be hover-only actions:

- Reveal them on focus-within as well as hover.
- Reserve stable action-slot width so rows do not shift when icons appear.
- Make the row itself and the action icons separate hit targets.
- Stop propagation for nested buttons, menus, dismiss icons, and destructive actions.
- If a hover action changes meaning with a modifier key, update the tooltip and aria label while the modifier is active.
- Never hide the only path to a critical action behind hover; critical actions need a visible menu, button, or command path.

Menus should be predictable:

- Use a clear trigger affordance, usually chevron, kebab, or labeled dropdown.
- Group actions by consequence, not implementation module.
- Put safe copy/open/navigation actions before destructive actions.
- Keep destructive actions visually separated.
- Include current-value checkmarks for option menus.
- Include disabled rows only when the disabled reason is useful.
- Close the menu before opening a modal, routing, or dispatching a native command that changes focus.
- If a menu action mutates state, show operation-specific feedback after the menu closes.
- Do not let menu close erase the pending operation state.

Dropdown primitives should make menu behavior identical across the app:

- The trigger should be a real button with `type=button`, `aria-haspopup=menu`, `aria-expanded`, and `aria-controls` while open.
- Left click opens or toggles the menu; control-click and right-click should not accidentally become ordinary open gestures.
- Enter, Space, and ArrowDown should open from the trigger and prevent the default page/editor action.
- Menu content should be labelled by the trigger, return focus to the trigger on close, and use a special outside-interaction path for right-click/control-click so context actions do not cause jarring focus jumps.
- Menu content should be no-drag, viewport-bounded, collision-aware, scrollable when tall, and scaled consistently with the current shell zoom.
- Provide a small size scale for content width, such as icon, xs, sm, menuNarrow, menu, menuFixed, menuBounded, menuWide, sidebar, workspace, panel, and panelWide, rather than hand-tuned widths per feature.
- Provide a small max-height scale, such as list and tall, so long menus scroll without each feature inventing a new height.
- Use non-modal menu roots for ordinary dropdowns so they behave like lightweight controls rather than trapping the whole app; reserve modal behavior for real decisions.
- Dismiss stale tooltips when a dropdown opens so hover help does not float over the newly active menu.
- Apply shell zoom to menu content only when it is portaled to the default document; if the caller supplies a portal container, let that container own scale.
- Menu rows should support leading icon, label, right icon, right-side keyboard shortcut, optional subtext, disabled state, optional link target, optional tooltip, and explicit wrap flags.
- Disabled rows should remove click/select handlers, set `aria-disabled`, reduce emphasis, and remain readable enough to explain the unavailable action.
- Row text should truncate by default; enable wrapping only for rows whose content is explanation rather than navigation.
- Section labels, separators, empty messages, and error messages should use shared row spacing so every menu feels like the same surface.
- Link-backed rows should still render through the same menu-row primitive so links, buttons, disabled rows, keyboard shortcuts, icons, and subtext align exactly.
- Placeholder icon slots should keep row text aligned even when one row has a leading or trailing icon and its siblings do not.

Searchable menu input should behave like a tiny command surface:

- Render a search icon, flexible input, and optional trailing content in one menu row.
- Autofocus the input when the menu opens for search.
- Stop key propagation from the input so global menu shortcuts do not steal text editing.
- Cmd/Ctrl+A should select the input text rather than selecting the page.
- ArrowDown and ArrowUp should move from the search input to the next or previous enabled menu item.
- Search empty/no-results/loading/error rows should be real menu messages, not blank dropdown bodies.

Submenus need visible hierarchy without becoming new pages:

- Use a right chevron for submenu triggers.
- Keep submenu trigger rows selectable by keyboard and pointer.
- Animate inline collapsible submenus only when the content stays inside the current menu; flyout submenus should remain collision-aware.
- If a submenu is disabled, show a tooltip or subtext reason on the trigger row rather than letting the child menu open empty.
- Align flyouts to the parent unless the design explicitly needs parent-bottom alignment for constrained panes.

Segmented controls and radio rows should represent mode, not commands:

- Each option needs a stable ID, label, and accessible label.
- Selected state should be semantic, not only visual.
- If descriptions are needed, use row-style radio choices rather than cramped segment labels.
- Disabled options should explain why they are unavailable.
- Switching modes should update nearby explanatory copy when the effect is subtle.
- For agent modes, make the effect on the next submit explicit.

Shortcut capture is a model for any transient capture UI:

- Replace the normal value with an autofocus read-only capture input.
- Label the capture input with the affected command.
- Ignore repeat keydown events.
- Escape cancels capture.
- Blur cancels capture unless the user clicked the explicit cancel button.
- The cancel button should prevent mousedown from stealing focus before the click fires.
- After capture, clear the transient capture state before saving so the row does not remain in capture mode during mutation.
- Show command-specific errors inline on the affected row.

Tooltips should explain, not carry the product:

- Use them for icon names, disabled reasons, compact option descriptions, shortcut hints, and risk clarifications.
- Keep tooltip content short enough to read without losing the current task.
- Avoid hiding required instructions exclusively in tooltips.
- Show tooltip affordances on keyboard focus as well as hover.
- Use delayed tooltips for dense rows so incidental mouse movement does not create noise.
- Do not show tooltips over hard modals or blocking decision cards when they would obscure the decision.

Pending and error feedback belongs near the control that caused it:

- A failed row setting should show row-level error text.
- A failed table shortcut save should show the command error on that command row.
- A failed menu copy action can use a toast because the menu row disappeared.
- A failed destructive or setup-heavy action should leave the dialog/card open with the failure visible.
- Pending spinners should be scoped to the action or row, not the entire page unless the page truly cannot be used.
- Animated spinners should respect `prefers-reduced-motion`; when motion is reduced, keep the static progress glyph visible instead of removing the pending affordance.
- Spinners should be layout-contained and paint-contained so a tiny pending indicator does not resize the row, toolbar, or message bubble around it.
- Preserve the last known value while saving and roll back if persistence fails.

The control grammar rule: make the consequence visible before activation, make the state visible during mutation, and make the result visible after completion.

## Hovercards, Tooltips, And Context Menus UX

The small-control layer is what makes a dense agent workbench feel calm instead of mysterious. Hovercards, tooltips, context menus, badges, and right-click actions should reveal details and secondary commands without changing the user's current work state.

Hovercards are for read-only inspection:

- Use hovercards for metadata that helps a user decide whether to open an item, not for commands that must be discovered.
- Good hovercard content includes project, branch, environment, PR status, checks summary, active automation, unread/running state, related task metadata, and short path context.
- Keep hovercards stable while the pointer moves inside their content; do not flicker when crossing from row to card.
- Open hovercards on keyboard focus as well as pointer hover when the row has no separate accessible detail path.
- Hide hovercards while a modal, command palette, or blocking decision card owns attention.
- Do not let hovercard content mutate the selected row, mark a thread read, start a route change, or accept a suggestion.
- If a hovercard contains status badges, each badge should still have its own label or tooltip for compact contexts.
- Use compact rows inside hovercards; avoid paragraph-heavy cards that become hidden documentation.
- Truncate long paths or titles in the row and expose the fuller value in the hovercard or tooltip.
- If metadata is loading, show a small loading row or omit the section; do not render stale metadata as if it were current.
- If the metadata source errors, prefer a missing/unavailable row only when the failure affects the user's next action.

Tooltips should name, explain, or unblock:

- Icon-only buttons need tooltips unless the icon is universal in that exact context.
- Disabled controls should expose the disabled reason as close as possible to the disabled element.
- Status badges should expose their semantic meaning, such as running, waiting for input, draft PR, merged PR, failing checks, remote host disconnected, or worktree missing.
- Destructive actions should not rely only on a tooltip; the tooltip can name the action, but confirmation copy owns the consequence.
- Delay dense-list tooltips so ordinary mouse travel does not create noise.
- Use immediate or short-delay tooltips for icon-only toolbar buttons where the user is intentionally hovering a control.
- Cap tooltip width and allow wrapping for paths, commands, branch names, and check summaries.
- Use monospace for commands, paths, branch names, and identifiers when shown inside tooltip text.
- Avoid putting raw prompt text, file contents, diff hunks, OAuth URLs, browser URLs with secrets, or connector payloads in tooltips.
- Do not make required instructions tooltip-only. The visible row or disabled state should already say what matters.
- Keep tooltip and `aria-label` meanings aligned. A screen-reader user should not get a different action name than a pointer user.
- Track tooltip-shown telemetry only as safe metadata: surface, row type, stable ID, and tooltip kind, not tooltip body text.

Tooltip mechanics should be centralized:

- Use one default delay for ordinary hover tooltips, around 700ms, with a shorter open path for explicit delayed-toolbar use.
- Keep only one uncontrolled tooltip open at a time inside the shared provider.
- Support a global tooltip-dismiss event so route changes, menu opens, context menus, and modal launches can close stale tooltip layers before the next surface appears.
- Keep the tooltip-dismiss mechanism as a host/window event rather than a component callback chain; a named event such as `codex:dismiss-tooltips` lets unrelated overlays clear hover state without tight coupling.
- Dismiss tooltips when another tooltip opens, when the trigger scrolls away, when the trigger is clicked, or when pointer/focus leaves the trigger/content path.
- Preserve hoverability for interactive tooltip content only when the tooltip intentionally contains a link or control.
- Use pointer transit geometry between trigger and content so a tooltip does not flicker closed while the pointer crosses the gap.
- Open on keyboard focus unless the focus was caused by pointer-down.
- Close on blur by default, but allow close-on-blur to be disabled for interactive or managed tooltips.
- Context-menu capture should clear pending tooltip timers so right-clicking a row does not leave an orphan tooltip visible.
- If tooltip content is null or the control is disabled by policy, render the child without tooltip wiring rather than emitting empty tooltip chrome.
- Render shortcut hints as compact `kbd` badges inside tooltip content when the shortcut is truly active.
- Bound tooltip max width and max height to the available viewport, with wrapping and word breaks for paths and commands.
- Keep the accessible tooltip body present through role semantics, even when the visual content is compact.

Context menus are secondary command surfaces:

- Right-click and overflow-menu actions should share the same command definitions when possible.
- Opening a context menu should not also activate, select, archive, route, or mark-read the row beneath it unless that is the explicit command.
- Menu triggers inside draggable desktop chrome must be no-drag and pointer-interactive.
- Context menus need stable grouping: open/navigation actions, copy actions, workflow actions, configuration actions, then destructive actions.
- Place destructive actions at the bottom with separated visual treatment.
- Include disabled menu rows only when the disabled reason helps, such as branch mismatch, no git root, archived thread, unavailable host, missing file, or running task.
- Selection-aware menus should recompute when text/file/diff selection changes.
- For file and diff menus, include open primary target, open with, copy path, copy selection, word wrap, rich preview, blame, comments, and search-related actions only when the surface supports them.
- For thread/task rows, include pin, custom-section membership, mark read/unread, archive, copy link/session/cwd, fork, automation, and open-in-window actions according to thread type.
- Menus should close before opening a modal, navigating, launching an external app, or dispatching a native shell command.
- Closing the menu must not erase pending state. If an action is running after the menu closes, the row, toast, or dialog should still show it.
- Failed menu actions need operation-specific feedback because the menu row is gone.
- Menu keyboard behavior should support arrow navigation, Enter/Space activation, Escape close, and focus return to the trigger or originating row.

Badges and compact status dots need semantic backup:

- Every badge that encodes status by color or icon needs a label, tooltip, or hovercard row.
- Use badges for compact scanning, not as the only place where a blocker appears.
- Waiting-for-approval and waiting-for-response badges should also surface in the header/composer blocker path.
- PR/check badges should distinguish draft, open, ready, failing, pending, merged, and closed.
- Environment badges should distinguish local, remote, cloud, worktree, remote worktree, projectless, and missing environment.
- Unread/running dots should not be purely decorative; keyboard and assistive users need the same information.
- If a badge represents a hidden filter or user preference, make the filter state explicit elsewhere in the row or toolbar.

Pointer handling should protect the user's current work:

- Stop propagation for nested buttons, menu triggers, dismiss icons, copy buttons, and destructive actions inside clickable rows.
- Prevent mousedown from stealing editor focus when the next click depends on the existing selection, such as selected-text chips or annotation actions.
- Use pointer capture for drag/resize interactions and release it reliably on pointer up/cancel.
- Distinguish click from drag with a threshold for floating overlays and draggable panes.
- Right-click menus on selectable code, file, diff, or terminal text should preserve the selection the command will act on.
- Hover and focus actions should not change layout; reserve the action slot even when opacity is zero.

The small-control rule: the main surface owns the work state, while hovercards, tooltips, and context menus add inspectability and secondary actions without surprising navigation, mutation, or privacy leakage.

## Modal, Popover, And Overlay Stack UX

Agentic apps need a layer model. Without one, Escape, outside click, focus restoration, tooltips, command panels, and blocking setup flows fight each other.

Use a clear layer taxonomy:

- Tooltip: short explanatory text for a visible control.
- Hover card: read-only details for an item the user is inspecting.
- Popover: lightweight interactive content tied to a trigger.
- Dropdown menu: a command or option list tied to a trigger.
- Composer-anchored panel: slash command panel, command menu, disabled-submit explanation, or memory/status panel.
- Above-composer tray: blockers, queues, suggestions, terminals, agents, and latest-turn preview.
- Side-panel overlay: file, browser, review, or artifact inspection in narrow layouts.
- Modal dialog: focused decision or setup surface that owns interaction until closed.
- Blocking card: transcript-owned decision surface for approvals, questions, and implement-plan requests.
- Native/OS modal: file picker, system permission, browser OAuth, or host window action outside renderer focus control.

Layer choice should follow consequence:

- Use a tooltip for naming or explaining an existing control.
- Use a hover card for extra metadata that should not steal focus.
- Use a popover for small scoped interaction, such as comment details or command preview.
- Use a dropdown for choosing among options or actions.
- Use a composer-anchored panel when the action changes the next prompt or current thread setting.
- Use an above-composer tray when the user needs awareness while still composing.
- Use a side panel when the user needs spatial inspection.
- Use a modal only for destructive actions, high-risk setup, OAuth/app connection, install/uninstall, branch/worktree transactions, or decisions where continuing without answering would be unsafe.
- Use a transcript blocking card when the decision is part of the agent's audit trail and must remain inspectable after the decision.

Popover content should feel attached but never trapped:

- The trigger and content need shared open state, not a loose absolute-position element.
- Default alignment should start from the trigger with a small offset.
- Content should use collision padding and max width/height derived from available viewport space.
- Bound popovers to the visible viewport with a small margin, for example `calc(100vw - 16px)` and `calc(100vh - 16px)`, so help panels do not run under window edges.
- Use a compact default width, around `w-72`, and internal scrolling instead of expanding a popover into a page.
- Keep popover chrome visually aligned with menus: dropdown background, subtle ring, rounded corners, shadow, and backdrop blur, while avoiding menu semantics when the content is not a command list.
- If the host shell applies UI zoom, popover content should inherit the same scale so placement and text do not drift.
- Popovers should be no larger than the task they explain; route anything multi-step to a modal, side panel, or settings page.
- A popover title is useful for short titled panels; do not invent one for simple command previews.
- Popover titles should be medium-weight and compact; the title names the scoped object, while the body carries the detail.
- Popovers should close before opening a modal, navigating, or dispatching a native command.

Modal anatomy should be predictable:

- Accessible title, even when visually hidden.
- Optional icon only when it clarifies the decision type.
- Title that names the object and action.
- Subtitle/body that states the consequence in ordinary language.
- Body content that fits within viewport height and scrolls internally.
- Footer with cancel/back on the left or secondary position and the primary/destructive action in the expected primary position.
- Loading state on the action that started the operation.
- Disabled state for conflicting actions while pending.
- Explicit close control only when closing is safe and not redundant with native chrome.
- No close icon for high-risk confirmation flows where Cancel is the intended negative action.

Shared dialog layout details matter:

- Dialog triggers should advertise `aria-haspopup=dialog`, expanded state, and the controlled content ID.
- Modal content should trap focus while open and restore focus to the trigger when closed.
- Non-modal content should not trap focus, but should still avoid closing from a click on its own trigger.
- Modal right-click and control-click outside events should not dismiss the dialog accidentally.
- Focus moving outside a modal should be prevented unless the dialog explicitly allows it.
- Dialog content needs title and description wiring; missing accessible title/description should be treated as a development-time error.
- Provide a size scale rather than ad hoc widths: narrow, compact, default, wide, xwide, xxwide, and editor-like tall layouts.
- Make the size scale concrete so dialogs feel intentional: roughly 380px narrow, 400px feature, 420px compact, 520px default, 600px wide/editor, 680px xwide, and 800px xxwide, all capped by viewport width.
- Keep dialog max width bounded to the viewport.
- If desktop zoom is applied by the shell, apply it only to default-portal dialogs; custom portal containers should own their own coordinate space.
- If dialog height is content-derived, measure the body with `ResizeObserver`, set a CSS variable, and animate height only after the first real measurement.
- Do not animate content-height for fixed-height, editor, or explicitly sized dialogs.
- Put the close icon in a no-drag absolute corner and stop propagation on it.
- Stop pointer-down propagation inside dialog content so parent layers do not treat dialog clicks as outside workbench clicks.
- Offer a per-dialog outside-click guard for setup flows that must stay open.
- Let body, section, form-row, and field-stack subcomponents provide consistent spacing instead of custom margins in every modal.
- Dialog footers should normalize button sizing by shell: desktop dialogs can use medium buttons, while extension-like surfaces can use toolbar-sized buttons.
- If a footer has one button, make it wide/centered enough to read as the only action rather than a stray secondary control.

Outside click and Escape need per-layer policy:

- Tooltips close on pointer/focus exit.
- Hover cards close when neither trigger nor content is hovered/focused.
- Popovers and dropdowns close on outside click unless they contain an active editor or nested menu.
- Composer-anchored panels close through Escape or command completion but restore composer focus.
- Blocking transcript cards should only dismiss when the product offers a visible dismiss/skip/decline path.
- Setup modals should ignore outside click while work is pending.
- Permission setup modals should guard Escape while the user is in the middle of OS permission handoff.
- Install/OAuth modals should remain open or show pending copy while install/connect is in progress.
- Escape should close the topmost dismissible layer before it can stop an agent run.
- Escape should not cancel a modal text field or shortcut capture unless that surface explicitly maps Escape to cancel.

Close handlers should be transactional:

- `onOpenChange(false)` should mean "the user asked to close", not "throw away all state immediately".
- If a close is blocked by pending work, keep the modal open and explain the pending state through disabled controls or progress copy.
- If close is allowed, abort pending local-only work where appropriate, such as auth draft entry or shortcut capture.
- Clear transient modal-only errors only when reopening or when the user edits the affected field.
- Preserve durable operation records outside the modal if the operation continues after close.
- When closing opens another surface, close the current menu/dialog first, then route or open the next modal to avoid stacked ambiguity.
- If the invoking control unmounts while the modal closes, restore focus to the composer or stable workbench root.

Global modal ownership should dedupe by modal type:

- Keep modal stack state in one controller rather than letting unrelated components open competing copies.
- Store entries as component identity, props, and a stable key.
- Opening a modal whose component is already present should replace that modal's props instead of appending a duplicate.
- Preserve the existing key when replacing props so internal transition/focus state is not unnecessarily destroyed.
- Assign increasing keys only for newly added modal types.
- Closing should remove all entries for that modal component and no-op when none are present.
- Expose a query such as "is this modal open" so callers can avoid opening conflicting flows.
- This pattern is especially useful for settings, install, auth, branch, feedback, and older-turn fork modals where duplicate dialogs can create contradictory state.

Destructive confirmations must be specific:

- Title names the object and action, such as uninstalling a plugin or removing it from the product.
- Body states what will and will not be removed.
- Confirm button uses the destructive verb, not a vague "OK".
- Cancel remains available while no operation is pending.
- While pending, disable cancel only when cancellation would be dishonest.
- Success and failure feedback names the operation and object.
- If the destructive action only removes a wrapper but leaves bundled apps, capabilities, or files behind, say so before confirmation.

Setup and connection modals need recovery paths:

- Loading connection details is a visible state, not a blank modal.
- If connector details fail, offer the browser fallback path.
- If auth requires unsupported fields or methods, route to browser with explanatory copy.
- If the app is already connected, primary action becomes manage-on-web or equivalent.
- If the install URL is missing, show a specific missing-URL error.
- During OAuth callback completion, both the body and primary button should show finishing state and disable conflicting actions.
- Full-width primary actions are appropriate when the modal has exactly one sensible next step.
- If the setup flow opens the external browser or system settings, close or visibly park the modal so the app does not appear stuck behind another application.

Older-context and branch/worktree modals need extra honesty:

- When forking from an older message, say that current files and worktree state stay as-is.
- Warn that filesystem state may no longer match the old transcript point.
- Show each target as a row with icon, title, description, and disabled reason.
- Disable every target while fork creation is pending.
- If worktree fork requires a git repository, keep the row present with the requirement instead of hiding it.
- Route long-running fork/worktree setup into a visible pending setup surface instead of leaving the user in a closed dialog.

Popovers and hover cards should be light:

- Do not autofocus read-only hover content.
- Keep them open while pointer/focus moves from trigger to content.
- Bound height to the viewport and make inner details scroll.
- Use them for metadata and previews, not for high-risk decisions.
- If a popover contains a command, its close path should not destroy the command result.
- Do not let a hover preview obscure the row action the user is trying to click.

The overlay stack rule: the user should always know which layer owns input, which layer will close on Escape, and whether closing the layer cancels, continues, or merely hides the underlying operation.

## Microcopy, Labels, And Language Contracts

Agentic HCI lives or dies on precise copy. The user is supervising work with filesystem, network, credential, and billing consequences, so labels must describe state, scope, and consequence instead of sounding like generic chatbot encouragement.

Every important string should answer one or more concrete questions:

- What action is available?
- What object will it affect?
- Who owns the next step: user, agent, host, browser, OS, or remote service?
- What scope applies: current turn, current chat, new chats, current project, host, workspace, account, or global app?
- What capability will be granted or used?
- What changed, failed, remained unchanged, or needs retry?
- Where can the user inspect or undo the result?

Use verbs for buttons:

- Good action labels: Send, Stop, Retry, Continue, Install, Enable, Connect, Restore, Archive, Unarchive, Fork, Open, Copy, Reset, Clear, Save, Cancel.
- Avoid vague labels like OK, Done, Next, Apply, or Confirm unless the body has already made the operation unambiguous.
- Informational acknowledgments can use OK, but decisions should use the exact action verb.
- Destructive buttons should repeat the destructive verb and object class when space allows.
- Running actions should switch to an active label such as Installing, Connecting, Saving, Starting, Finishing, or Restoring.
- If a button opens an external browser, system settings, or host surface, the label should say that or include an external-open icon.

Use consequence-oriented descriptions:

- Settings descriptions should explain what changes in the agent's behavior, not restate the label.
- Permission descriptions should say what the agent can read, write, run, or access.
- Sandbox descriptions should say how much the agent can do when running commands.
- Network descriptions should name when network access applies.
- Notification descriptions should identify which event creates the notification.
- Memory descriptions should distinguish use existing memories from generate new memories.
- Suggested-prompt descriptions should disclose project-file and connected-app scanning when applicable.
- Project/workspace selection copy should say selected folders can be edited and used for commands.

Disabled reasons should be first-class copy:

- Show disabled rows only when the reason helps the user understand or recover.
- Put lock reasons near the disabled control, not in a distant toast.
- Do not use "Unavailable" by itself.
- Name the missing prerequisite: git repository, connected host, installed plugin, enabled skill, workspace-write sandbox, supported model, account capability, local app, or OS permission.
- If a disabled state is policy-managed, say that it is managed by the organization or host.
- If a disabled state is loading, keep the original label visible and show a spinner or loading text.
- If the condition can change, offer Retry, Refresh, Connect, Install, Open settings, or Learn more near the control.

Error copy should be scoped and recoverable:

- Title states the failed action, such as "Unable to send message".
- Body states why when known.
- If the app knows nothing changed, say so.
- If partial changes happened, preserve details in a dialog, row, or result panel.
- If retry is safe, label it Retry and keep the original intent visible.
- If retry is unsafe or impossible, explain the next manual step.
- Normalize backend error payloads before showing copy. Support plain string details, `{type, message}` details, and `{error_code, type, message}` details, then display the message and use the type/code only for classification or logging.
- Retry eligibility should come from the error class, not from a generic failure branch. Network/transcription failures can be retryable; permission denied, unsupported device, missing microphone, and rate-limit errors may need no-retry copy.
- Log sensitive details separately; show safe details to the user.
- Use stable repeated error IDs so repeated retries update feedback instead of stacking noise.

State labels should be short but meaningful:

- Starting for handoff before work exists.
- Running or Working while the agent owns the next step.
- Thinking for active reasoning, Thought for completed reasoning.
- Awaiting approval when a safety/tool decision owns attention.
- Awaiting response when the agent asked a user question.
- Queued when a follow-up will run later.
- Paused when a queue item or automation cannot continue without intervention.
- Needs resume when durable work exists but runtime attachment is missing.
- Ready when setup or worktree creation succeeded and the next step can proceed.
- Failed only after the product knows the operation failed.
- Missing when a referenced conversation, workspace, path, or app no longer exists.

Agent-specific copy must preserve agency:

- Prefilled prompts should look editable, not auto-submitted.
- Suggestions should say what they will prefill, install, connect, or start.
- Approval cards should say whether approval is for one command, a session, a prefix, an app connector, or a capability scope.
- Tool cards should identify the tool/app/server before the action detail.
- Background work should say whether it is still running, stopped, failed, or merely hidden.
- Notifications should say whether they are completion, approval-needed, question-needed, or automation completion.
- Voice/dictation labels should distinguish dictation, realtime voice, voice steering, and delegated messages.

Labels should separate display names from sensitive payloads:

- Display repo, branch, app, model, and workspace labels in UI.
- Keep full paths available through tooltips, details, or copy actions when audit needs precision.
- Do not log or expose raw prompt text, file contents, connector payloads, or credentials in telemetry labels.
- Use friendly labels for generated resources while preserving original filenames in details.
- Truncate long labels, but keep a tooltip or detail view when exact text matters.

Localization rules matter even in a one-person product:

- Every user-facing string should have a translator description that explains where it appears and what it means.
- Avoid stitching sentences together from fragments when grammar can change by language.
- Use formatted values for counts, dates, durations, reset times, and percentages.
- Use plural-aware count labels for files, comments, selections, pages, tasks, and prompts.
- Avoid idioms, jokes, and metaphors in safety, billing, permission, and error copy.
- Do not put punctuation or casing assumptions inside interpolated values.
- Keep shortcut names and command literals distinct from natural-language strings.

Accessible names should match visible meaning:

- Icon-only aria labels should say the same action the tooltip says.
- Hidden titles/descriptions should not contradict visible titles.
- If the visible label changes by state, update the aria label too.
- Decorative icons should not add duplicate screen-reader text.
- Status regions should announce meaningful changes, not every animation tick.
- Shortcut hints should not replace accessible labels.

The copy rule: name the action, name the scope, name the consequence, and name the recovery path. If the copy cannot answer those, the UI state is not ready.

## Localization, Locale, And Text Resilience UX

Agentic products often start in one language, but the UI vocabulary is too operational to retrofit localization later. Permissions, approvals, billing, paths, branch names, tool names, timestamps, and error details all need to survive translation without losing precision.

Locale resolution should be explicit:

- Resolve the preferred locale from the app override, IDE locale, system locale, or first available locale in a predictable order.
- Canonicalize locale tags before using them as provider keys.
- Load message bundles asynchronously without blanking the app while a bundle is missing.
- Fall back to the default locale when message loading fails.
- Log locale resolution with safe metadata such as resolved locale and best-match locale.
- Do not log raw user text, paths, prompts, or translated message content.

Language settings should be a real picker, not a raw code field:

- Show Auto Detect as a first-class option.
- Search by both native language name and label localized into the current UI language.
- Display native label first, with localized label as secondary when different.
- Sort by native label so users can find their own language.
- Normalize aliases back to the baseline/default code instead of saving redundant variants.
- Disable rows while the setting is loading or saving.
- Keep the selected checkmark visible.
- Use telemetry for selected language code or auto only, not the search query.

Translator descriptions are part of the product contract:

- Every user-facing string should have a description that names the surface and intent.
- Button descriptions should say whether the action starts, stops, confirms, cancels, saves, opens, or deletes.
- Toast descriptions should name the operation and success/failure state.
- Tooltip and aria-label descriptions should match visible meaning.
- Permission strings should include scope: turn, session, conversation, future host, project, workspace, account, or global app.
- Destructive strings should tell translators when the wording must remain serious and literal.
- Agent-state strings should distinguish thinking, working, queued, paused, failed, ready, and needs resume.

Do not assemble grammar from fragile fragments:

- Avoid stitching sentence prefixes and suffixes around values when word order may change.
- Use whole ICU-style messages for plurals, lists, and conditional copy.
- Keep punctuation outside interpolated variables unless the variable is a command literal.
- Do not force English casing rules onto interpolated branch, repo, app, model, or person names.
- Let translators reorder values such as count, file name, branch, actor, and scope.
- Avoid idioms in safety, permission, billing, and recovery copy.

Counts and quantities need localized formatting:

- Use plural-aware strings for files, comments, selections, pages, tasks, CI jobs, conflicts, chats, prompts, warnings, and errors.
- Use zero states when zero has a different product meaning from no data loaded yet.
- Use compact count labels only when the full count is available through tooltip or detail.
- Avoid embedding counts into icons without accessible text.
- Keep count badges stable in width where layout would otherwise jump.
- Treat capped counts as capped, for example 99+ or 100 results, not as exact counts.

Date, time, and duration formatting should use locale-aware helpers:

- Render machine-readable timestamps with a `time` element or equivalent metadata when possible.
- Use localized date and time formatting for archived chats, dictation history, PR activity, automation runs, usage resets, and notification times.
- Preserve exact timestamps in tooltip/detail when relative labels are shown.
- Distinguish created, updated, last ran, next run, reset, and completed timestamps.
- Hide timestamps when neither created nor updated values parse.
- Use tabular numbers only for visual alignment, not because dates are unlocalized.
- Avoid hard-coding month/day ordering.

Relative time and elapsed work labels should be scoped:

- Working for, Worked for, Last ran, Runs in, Reset in, and Next run are different labels.
- Active timers should update at a reasonable cadence without causing screen-reader spam.
- Completed durations should stop changing and remain inspectable.
- If elapsed time is unavailable, fall back to a count or state label rather than an empty string.
- Do not reuse final-answer duration labels for background automations or remote tasks if their lifecycle semantics differ.

Long text and non-Latin scripts require layout resilience:

- Let labels wrap in settings rows, dialogs, and cards where wrapping is expected.
- Truncate only navigational rows, compact buttons, and dense lists, with tooltip/detail access to the full value.
- Reserve stable action slots so a longer translation does not push destructive controls into new positions.
- Avoid fixed-width buttons for translated text unless icon-only with tooltip/aria label.
- Test with languages that expand strings, lack spaces, use accents, and use right-to-left direction.
- Keep path, branch, command, and code literals directionally isolated so mixed-direction text remains readable.
- Do not rely on negative letter spacing or viewport-scaled text to fit translations.

Keyboard and shortcut labels must stay locale-safe:

- Keep command literals, slash commands, file paths, keyboard chords, and model IDs visually distinct from translated prose.
- Localize key names only through a platform-aware shortcut formatter.
- Keep Enter/Escape/Tab hints synchronized with the user's input settings and platform.
- Do not translate slash-command IDs or hidden command identifiers.
- Translate command titles and descriptions separately from their machine IDs.

Agent transcript localization needs special rules:

- Do not translate user prompts, assistant output, shell output, file contents, diff contents, or tool payloads.
- Do translate UI wrappers around those payloads: labels, statuses, buttons, warnings, and metadata.
- Tool names from external apps may remain product names, but action verbs around them should be localized.
- Raw JSON and command output should keep original content and localized chrome.
- Search should operate on original transcript content and localized UI labels where appropriate.
- Copy Markdown/export should preserve transcript content and avoid injecting localized UI-only labels unless the export explicitly includes audit metadata.

RTL and mixed-direction UI should be tested deliberately:

- Composer text input follows the user's typed content direction where the editor supports it.
- Transcript chrome should not reorder command literals, file paths, or code snippets.
- Sidebar and command-menu rows should preserve icon/action placement consistently.
- Direction changes should not flip semantic icons such as play/stop, but directional navigation icons should follow platform expectations.
- Focus order should remain logical when row layout mirrors.
- Tooltips, popovers, and overlays should align without clipping in both directions.

The localization rule: operational meaning must survive translation. A user in any locale should know the same action, scope, consequence, recovery path, and agent state as an English-language user.

## Navigation, Routing, And Deep-Link UX

Navigation in an agentic desktop app is not simple page switching. Routes carry work identity, shell context, focus intent, selected panels, callback recovery, and safety against stale/missing work.

Initial route bootstrapping should be deterministic:

- Prefer a trusted document-level initial-route value over a URL query fallback.
- Trim the route before using it.
- Treat missing or blank values as no initial route.
- Do not let a blank `initialRoute` query param create a phantom page.
- Resolve boot-time routing through the same route classifier as later navigation so cold starts, deep links, and host-dispatched route messages share one contract.
- If both a meta-provided route and query-provided route exist, the meta route should win because it is controlled by the shell that created the renderer document.

Classify routes by work semantics:

- Home/new conversation.
- New-thread panel for extension or embedded shells.
- Local thread.
- Remote/cloud thread.
- Pending worktree setup.
- Thread overlay or compact-window thread.
- Settings/app management.
- Pull request, automation, skill/plugin, and capability routes.
- Callback or transient handoff route.
- Other/non-work route.

Route kind should drive behavior:

- Home routes initialize composer and project controls.
- Local-thread routes bind to a conversation ID and host/cwd state.
- Remote-thread routes bind to a task ID and remote status.
- Pending-worktree routes bind to setup state and launch mode.
- Compact routes should reuse the same thread semantics while changing layout and shell commands.
- Callback routes should do work and replace themselves with the resume target.
- Other routes should not receive thread-only shortcuts or notifications unless explicitly scoped.

New chat creation should be a route transaction, not a blank reset:

- Every new-chat entry point should route through the same start-new-conversation contract.
- Before routing, reset draft permission-mode state so one prior chat's temporary permission selection does not leak into the next chat.
- Add a fresh focus nonce to route state so the composer can focus even when the path is still `/`.
- Carry optional prefill prompt, prefill cwd, prefill composer mode, and prior-conversation context in route/shared state rather than hiding it in global mutable UI state.
- In the desktop shell, navigate to the home/new-chat route with structured route state.
- In an extension/sidebar shell, dispatch the host command that opens the new chat or new agent panel, then place any composer prefill in a shared object for the target panel to consume.
- Do not auto-submit prefilled content; new-chat handoffs should land in an editable composer unless the entry point is explicitly a starter action.
- When a new chat comes from an external link, command-line project open, compact window, or plugin/skill launcher, parse it into the same route-state packet before touching visible UI.

The composer should consume new-chat prefill exactly once:

- If route state contains a focus nonce, update composer activation even when the visible route did not change.
- If route state contains a prefill composer mode, apply it before the user edits the first prompt.
- If route state contains prior-conversation context, store it as visible composer context rather than silently merging it into prompt text.
- If route state contains prompt text, set prompt text only when it differs from the current editor text.
- Shared-object prefill should apply only when no conversation exists; an existing thread should not be overwritten by a late new-chat prefill.
- After shared-object prefill is consumed, clear it so focus changes or remounts do not duplicate the draft.
- If a shared prefill includes cwd, update the draft cwd; if it has no cwd, clear the shared cwd override.
- Once a real conversation exists, clear any remaining new-chat cwd override so later project changes belong to that conversation.

Sidebar new-chat behavior should expose both project and projectless starts:

- The primary sidebar action is "New chat" with a tooltip, shortcut affordance, and compact icon button.
- Holding Option can temporarily switch the action to "Quick chat" for a projectless local chat.
- Do not switch to the Option quick-chat affordance while focus is inside an editable field, textarea, select, contenteditable element, or the composer.
- Reset the temporary quick-chat state on keyup and window blur.
- Clicking "New chat" should log navigation as a new-thread action before route changes.
- If the user is currently in a remote project, select that remote project before starting the new chat.
- If the user is in a local project, clear selected remote project state, dispatch the active workspace root to the host, and route to a new chat with that cwd.
- If the user explicitly chooses projectless or the current chat is projectless and no concrete local project should be carried over, clear active workspace roots and route home with an empty/rootless draft.
- Avoid creating a hidden conversation record when the user only opens a blank composer; the conversation should materialize on submit or explicit starter launch.

Command-menu new-chat project rows should be first-class:

- Register a "new chat in project" command only when project groups are available.
- Put it in the workspace command group with an early order so project-scoped new chat is easy to reach.
- Search rows by label, path, host display name, and keywords such as "new chat", "project", and "thread".
- Use project icons that distinguish ordinary folders, git repositories, managed worktrees, and remote projects.
- Selecting a remote project should set selected remote project state and start a new chat without implying a local cwd.
- Selecting a local project should clear remote project state, dispatch the active workspace root to the host, and route home with `prefillCwd`.
- Close the command menu immediately after a project row is selected; the next visible surface should be the composer in the selected scope.

Compact-window new chat should mirror main-window semantics with compact chrome:

- The compact new-thread page should still be titled "New chat" and have a main-window path back to `/`.
- It should not show redundant collapse-to-home controls when the compact page itself is already the home/new-chat surface.
- Use the same shared composer but suppress footer workspace dropdowns when the compact task-settings menu owns project selection.
- On successful local conversation creation, reopen the created conversation inside the hotkey window rather than forcing the main window.
- Compact home placeholders should reflect the selected execution target: projectless local, cloud, worktree in project, or local in project.
- The compact task-settings menu should include Project, Start in, Environment for worktree, Branch where relevant, and Permissions for local modes.
- Disable cloud/worktree start modes with exact prerequisite copy when the project is projectless or not a git repository.
- Notify the native shell when the compact composer enters/leaves an interactive region so dragging and pointer capture feel native.

Starter prompts should be editable suggestions until explicitly launched:

- A starter prompt that says "new-thread" should fill the composer and optionally switch plan/default mode, not create a background thread immediately.
- A starter prompt that continues an existing thread should route/focus that thread and submit the packaged prompt into that existing conversation.
- A starter prompt that starts work in a new thread should build the same start-conversation packet as ordinary submit.
- If the selected target supports worktree start, route to the pending worktree setup flow with the prompt, starting branch, environment config, and start-conversation packet instead of hiding setup in the background.
- If a starter prompt needs a plugin or skill, install/refresh that dependency first, then inject the skill or plugin mention into the prompt before launch.
- While a starter prompt is launching, disable competing starter rows and show pending state on the active row.
- On launch failure, show a stable toast such as "Unable to start this suggestion" and clear the active pending row.
- Dismissed suggestion state should be persisted separately from accepted state so a user can remove noisy suggestions without breaking normal new-chat creation.

The start-conversation packet is the product contract:

- Include input items as structured content, not just a prompt string.
- Include comment attachments, file attachments, added files, image/context attachments, collaboration mode, service tier, memory preferences, and execution mode when present.
- Include workspace roots and cwd separately; the visible project root and actual execution cwd can differ for worktrees, remote hosts, and projectless chats.
- Compute permissions from agent mode, workspace roots, and current config, then include both permissions and approvals reviewer.
- Deduplicate file attachments and newly added files before launch.
- Mark `workspaceKind` as project or projectless explicitly.
- For projectless chats, require a generated output directory before launching; failing to allocate one should block launch with a real error rather than starting in home or `/`.
- For worktree launches, preserve the exact start-conversation packet inside the pending worktree record so retrying setup or start does not rebuild intent from stale UI.

Use route state for one-shot UI intent:

- Focus composer nonce.
- Prefill prompt.
- Prefill cwd/project.
- Initial tab, such as plugins or apps.
- Host ID to preselect.
- App ID or connector ID to focus after setup.
- Return-to route after OAuth or external setup.
- Search/query seed for command or file search.
- Selected panel or detail target only when it is not worth encoding in the path.

Use path segments for durable identity:

- Conversation ID.
- Remote task ID.
- Pending worktree ID.
- Settings section.
- Pull request or repository selection when the user should be able to copy/reload the address.
- Artifact or file identifiers when deep-linking into an inspector is a real workflow.

The push-vs-replace rule:

- Push when the user intentionally navigates to another durable place.
- Replace for callback routes, hidden redirects, capability fallback redirects, post-onboarding redirects, new-chat project changes, and route repairs.
- Replace when changing route state that only configures the current surface.
- Replace stale or invalid routes with the nearest safe recovery route.
- Do not leave dead callback, login-completion, setup-completion, or not-found routes in the back stack.

Route state and visible controls must stay synchronized:

- If route state preselects a project, the composer project control must show it.
- If projectless mode is selected, route state, active workspace root, and composer cwd should all agree.
- If a remote project is selected, local cwd display should not imply a local checkout.
- If a settings route preselects a host or tab, the host dropdown and visible section should reflect that state.
- If a callback route resumes to apps or plugins, the resumed surface should preselect host/app/tab from state.
- If the user changes the visible selection, update route state with replace so reload/back behavior remains sane.

Native shell navigation should be structured:

- Renderer can dispatch a host route command with path and structured state.
- Host can dispatch `navigate-to-route` with the same path/state payload.
- Host back/forward commands should be ignored in shells where browser history is not meaningful.
- Host open-main/promote commands should preserve route path and state when moving from compact to main window.
- Compact windows should build compact-specific paths for home, thread, remote thread, and worktree setup.
- Native commands that cannot carry rich state can use a short-lived shared object, but durable identity still belongs in route/path state.

Native protocol and argv handling should be an intent parser, not a direct router:

- Register the custom app protocol only in packaged desktop contexts where the OS can actually deliver it.
- Log protocol-registration failure as a host warning with safe packaging/platform metadata, not as a user-facing blocker.
- Parse only the supported protocol, host, path, and query patterns; unknown hosts, malformed URLs, invalid IDs, or unexpected query keys should no-op instead of routing to a generic blank page.
- Treat `codex://new` and `codex://threads/new` as editable new-chat handoffs. Optional prompt, origin URL, and path query params should prefill context, not auto-submit.
- Treat a valid thread UUID under `codex://threads/{id}` as durable conversation identity. Invalid UUID-like strings should not produce fake conversation routes.
- Treat plugin install links as a separate install intent with marketplace and plugin name, and reject extra unknown query keys so copied or malicious URLs cannot smuggle hidden behavior.
- Treat plugin detail links as a non-install detail intent with optional host ID and source, so management surfaces can reopen the correct host/plugin row.
- Treat connector OAuth callbacks as callback intents carrying the full redirect URL plus optional return target; the callback page should finish or fail, then replace itself with the resume surface.
- Treat settings, skills, automations, and apply-config links as capability routes whose visibility still depends on auth, host, policy, and shell capability.
- Decode URL path components defensively, trim decoded IDs/names, and reject empty decoded values.
- Command-line `--open-project path` and `--open-project=path` should become new-thread path handoffs rather than direct filesystem mutation.
- On packaged Windows, a bare path argument after the executable can be accepted only if it looks like a Windows absolute path or UNC path; other stray process arguments should be ignored.
- Initial argv, later process argv, and macOS `open-url` events should all feed the same pending-intent queue.
- Enforce single-instance behavior in packaged desktop builds. A second launch should hand its argv to the already-running app instead of creating a duplicate app state.
- If a second-instance argv packet arrives before the deep-link handler is installed, queue it and replay it after handler registration.
- If second-instance args parse as a valid process/deep-link intent, route through the same intent queue as initial argv. If they do not parse, treat the launch as "show the app": hide compact/hotkey windows, restore a minimized primary window, show it, and focus it.
- If the app is not ready or no primary window exists yet, queue intents and flush only after a primary window is visible.
- When multiple pending deep links accumulate before readiness, navigate to the last intent and clear earlier stale intents, because the most recent external open is the user's current intent.
- Flush failures should be reported as non-fatal bridge errors; they should not leave the app in a half-routed state.
- Opening or focusing the existing window from a second launch can fail; report that as a non-fatal native bridge error rather than starting a second independent agent workspace.
- Every native deep-link target should still pass through the normal route/capability/new-chat contracts after parsing. The parser validates shape; the renderer owns visible recovery and setup state.

Navigation must respect active work:

- Do not navigate away from a scratchpad, capture surface, or blocked conversation when a navigation lock says the current work should remain visible.
- If a target conversation is already blocked by a modal or scratchpad lock, route to a safe inbox/home surface instead of stealing attention.
- If the active route is the same work item, do not create redundant history entries.
- If the user opens the currently visible item from a task row, treat it as focus/refresh, not navigation.
- If background notifications are opened, hide stale notification rows after route match but allow new notifications for new turns.

Missing-route recovery should preserve intent:

- If a local conversation route has no conversation but is still resuming, show loading rather than redirecting immediately.
- If a conversation was once present and then disappears, replace to home/new chat with the last known cwd prefilled when available.
- If a thread was archived, route to archived recovery or active inbox rather than rendering a fake blank chat.
- If a settings section becomes hidden by capability/account/host filtering, replace to the first visible section after loading resolves.
- If a workspace path is missing, keep the thread route and show workspace recovery rather than navigating away.
- If a callback lacks usable pending state, use shell-appropriate defaults such as plugins/settings or skills/apps, with host/app fallback where possible.

Deep links should open the right inspection surface:

- File/path links open side panel or external editor at path/line when resolvable.
- PR links open in-app PR detail when data is available, otherwise browser.
- Artifact links open the artifact panel or preview route.
- Automation links open detail rail without losing inbox context.
- Delegated-thread labels route back to the source thread.
- Compact windows should use compact paths when the user is already in compact context.

Back-stack hygiene matters because agent apps have many transient handoffs:

- OAuth callbacks, connector setup, worktree setup completion, onboarding completion, login redirects, and hidden settings redirects should not force the user to press Back through implementation states.
- Menus and modals should close before navigation starts.
- If navigation triggers a long-running operation, the operation must outlive the route change or visibly move into a pending route.
- If a route unmounts while an async action is pending, keep enough durable state to finish, retry, or show failure after remount.
- Route changes should not clear drafts, queued follow-ups, selected side-panel tabs, or active terminal/browser state unless the route represents a different conversation or workspace.

The navigation rule: durable work identity goes in the path, one-shot focus/setup intent goes in route state, and transient handoff routes replace themselves as soon as they have done their job.

## Telemetry And Instrumentation UX

Instrumentation is part of HCI because it decides which interaction problems the team can see and fix. In an agentic product, analytics must observe friction without becoming a shadow transcript.

Instrument lifecycle, not raw content:

- Viewed or displayed.
- Tooltip shown.
- Selected.
- Clicked.
- Accepted.
- Dismissed.
- Submitted.
- Started.
- Succeeded.
- Failed.
- Retried.
- Opened.
- Closed.
- Canceled.

Use safe metadata:

- Surface or source, such as sidebar, home, composer, command menu, notification, overlay, settings, or browser panel.
- Route kind, not full route with sensitive IDs unless IDs are already product-safe.
- Item type, not raw item body.
- Suggestion ID, prompt ID, app ID, plugin ID, or stable row ID, not generated prompt text.
- Index within a visible list.
- Count of visible options, selected workspaces, attached files, comments, selections, or prompts.
- Mode, such as plan/default, local/cloud/worktree, queue/steer, inline/detached, or voice/dictation.
- Status, such as success, failed, dismissed, accepted, partial, unavailable, or canceled.
- Scope, such as hunk, file, patch, chat, project, host, or account.
- Feature flag or experiment arm when evaluating onboarding or new capability exposure.

Avoid sensitive metadata:

- Raw prompt text.
- Assistant text.
- Hidden reasoning.
- Tool input or output.
- File contents.
- Full local paths unless the product privacy policy explicitly permits them.
- Connector payloads.
- Credentials, tokens, OAuth URLs, or redirect URLs.
- Browser page content.
- Git diff contents.
- User-entered feedback unless the surface explicitly states that feedback will be sent.

Deduplicate noisy events:

- Log starter prompts displayed only when the displayed ID set changes.
- Log route-opened events only when the work target changes.
- Log realtime turn-start events once per response ID.
- Log tooltip-shown events only when the tooltip actually opens.
- Use stable toast IDs and event IDs for retry loops.
- Avoid logging every stream delta, animation frame, row render, hover flicker, or background refresh.

Tie telemetry to visible state transitions:

- If a suggestion is accepted, persist accepted status and log accepted/selected at the same decision point.
- If a suggestion is dismissed, persist dismissed status and log dismissal with source/type metadata.
- If a setup flow opens browser fallback, log the fallback outcome rather than only the original click.
- If an operation partially succeeds, log partial status and keep the result inspectable.
- If a review target is selected, log target type before launching the review.
- If a patch action succeeds or fails, log action, scope, and status.
- If a route opens local, remote, or pending-worktree work, log route kind.

Analytics should never block the UI:

- Catch logging errors.
- Log analytics failures separately with safe event name and sensitive error/metadata separated for diagnostics.
- Do not fail the user action because analytics failed.
- Do not delay visible feedback on network analytics.
- Do not show analytics errors to ordinary users.

Use instrumentation for HCI quality questions:

- Did users see the suggestion?
- Did they hover for more detail?
- Did they dismiss, accept, install, or start?
- Did disabled reasons lead to recovery actions?
- Did setup finish in-app, in browser, or fail?
- Did users choose inline or detached review?
- Did route repair preserve the intended workspace?
- Did queue, steer, and send-now choices match user preference?
- Did approval denials cluster around missing risk copy?
- Did users open artifacts from transcript, summary sidebar, command menu, or notification?

Stable identifiers serve three jobs:

- Persistence keys.
- Test selectors.
- Telemetry dimensions.

Keep those jobs aligned, but do not overexpose user content in IDs. Prefer product-generated IDs, request IDs, turn IDs, suggestion IDs, plugin IDs, and route kinds over raw text.

Product dashboards should distinguish:

- Discoverability friction: viewed but not clicked.
- Comprehension friction: tooltip opened then dismissed.
- Capability friction: clicked but setup missing.
- Policy friction: blocked by auth, account, host, model, sandbox, network, or OS permission.
- Reliability friction: action attempted and failed.
- Recovery quality: retry, fallback, or route repair succeeded.
- Trust friction: user denied, canceled, or disabled the capability.

The telemetry rule: measure the interaction state machine, not the user's private work. If an event cannot be explained without logging content, redesign the event.

## Feedback, Ratings, And Diagnostic Capture UX

Feedback is a product safety valve. It lets users report broken behavior, bad results, good results, safety issues, and performance problems without turning every interaction into a support ticket or leaking private work by default.

Use three distinct feedback channels:

- **Message rating:** lightweight thumbs up/down on a completed assistant answer.
- **Product feedback:** explicit `/feedback` or menu/dialog flow with category, description, and optional logs.
- **Diagnostic capture:** explicit trace recording flow for performance/reliability investigations.

Assistant message ratings:

- Show rating buttons only when there is a completed assistant answer and a rating context.
- Use two icon buttons with accessible labels such as Good response and Bad response.
- Use `aria-pressed` or equivalent selected state so the chosen rating remains visible.
- Stop propagation so rating does not expand/collapse or navigate the message.
- Submit an event only when the user changes to a new rating.
- Do not require written feedback before recording the rating.
- Do not include assistant text, prompt text, tool output, or hidden reasoning in the rating event.
- Rating submit failure should log a safe warning and not interrupt the user's workflow.

Product feedback dialog:

- Make `/feedback` available mid-draft; it should not require an empty composer.
- Use a real modal/dialog titled Feedback.
- Provide category chips for bug, bad result, good result, safety check, and other.
- Category chips should have pressed state and be keyboard reachable.
- Provide an autofocus textarea with a direct placeholder such as "Describe the issue here".
- Disable submit until the description has non-whitespace content.
- Support Cmd/Ctrl+Enter submit from the textarea.
- Include an explicit checkbox for whether current session logs are included.
- Default log inclusion may be on, but the user must be able to turn it off.
- Submit button should show pending/loading state and block duplicate submits.
- Failed submit should leave the dialog/draft intact and show a retry-safe error.
- On close after success or cancel, reset category, description, and include-logs state for the next feedback session.

Feedback upload success:

- Show a success dialog after upload rather than only a toast.
- Include a copyable correlation/report ID in monospace.
- Provide a copy button local to that ID.
- Offer an external issue link prefilled with the uploaded-thread or trace ID when the product uses a public issue tracker.
- Offer a link to search or mention an existing open issue.
- The success dialog should distinguish normal feedback from performance trace upload.
- External issue links should use safe encoded IDs, not raw conversation content or log payloads.
- Dismiss should close only the success dialog, not destroy the underlying thread state.
- If the product has multiple shells, choose the issue template or support destination from the current shell, such as desktop app versus extension.
- The issue-link prefill should include a short safe prefix such as uploaded feedback or uploaded performance trace plus the correlation ID, not the feedback body.
- The report ID row should be a bordered, selectable-looking row with truncation and a local copy button so long IDs do not widen the modal.

Performance trace recording:

- Treat trace recording as a high-friction diagnostic mode, not a hidden background behavior.
- Start with a blocking explanation modal before recording begins.
- The start modal should explain that the user should reproduce the performance issue and then click a floating stop indicator.
- Provide Cancel and OK, Start Recording actions.
- Ignore outside click and Escape while start/cancel confirmation is pending so the state does not become ambiguous.
- While recording, show a visible floating control with an accessible label such as Stop trace recording.
- Stopping recording should open a details modal before upload.
- The details modal should ask what the user was doing, with an optional textarea.
- Attach the active conversation ID when available from normal thread, overlay thread, or hotkey-window thread routes.
- Saving and uploading should use a modal progress state with copy such as Saving trace or Uploading trace and keep-app-open guidance.
- Do not let the user close the progress state while save/upload is active unless the backend supports cancellation.
- On upload success, show the same correlation-ID success dialog pattern as product feedback.
- Model trace recording as explicit states: idle, awaiting-start-confirmation, recording, awaiting-upload-details, saving, uploading, and uploaded.
- When entering start-confirmation, reset stale cancel/start loading flags; when entering upload-details, reset stale note text and submit loading flags.
- During start confirmation, suppress the floating stop button because recording has not started yet.
- During recording, use a fixed-position floating control with a strong visual indicator, but keep it as a button with a normal accessible name.
- During saving or uploading, keep the same red activity indicator visible only as a noninteractive, `aria-hidden` status dot so users see the diagnostic mode is still active without being offered an impossible action.
- The stop control should dispatch one host-level toggle command and let host state drive the next UI state; the client should not guess whether stopping means details, saving, uploading, or uploaded.
- During saving or uploading, use a non-dismissible progress modal; outside click and Escape should be ignored because leaving halfway produces an ambiguous artifact.
- Trace start, trace details, and trace progress dialogs should hide the normal close affordance and ignore outside click/Escape while their host transaction is in flight.
- If the upload details note is optional, submit trimmed text and allow empty notes rather than forcing the user to invent a description.
- When the active route is a local thread, thread overlay, or hotkey-window thread, attach that conversation ID to the trace details so support can correlate the trace with the right work context.

Privacy and diagnostic boundaries:

- Feedback description is user-entered private content; submit it only through the explicit feedback action.
- Include-logs must be disclosed as logs, not disguised as generic diagnostics.
- Trace recording must be opt-in and should not start merely because the user opened feedback.
- Issue links should carry only correlation IDs and a short safe prefix.
- Ordinary telemetry should log feedback dialog open/submit/fail metadata, not feedback text.
- Diagnostics may have a sensitive channel, but UI copy must make the user action explicit.
- If a report upload returns a rate-limit or accepted-but-not-linked state, avoid false failure copy; keep the recoverable ID if one exists.

The feedback rule: make lightweight ratings easy, make rich feedback intentional, make diagnostics explicit, and make every submitted artifact recoverable by a copyable correlation ID.

Internal debug surfaces should be gated and visibly separate from support UX:

- Show debug panels only in internal/debug-enabled builds or behind an explicit debug-menu gate.
- Embedded debug should be `role=dialog` but `aria-modal=false`, because it is an inspector overlay rather than a user-facing modal that owns the whole app.
- If a standalone debug route is opened without permission, replace back to the normal home route instead of rendering a broken or partially privileged page.
- Allow the debug window to receive an origin-conversation change message so it can inspect the correct thread without becoming that thread's owner.
- Keep the debug surface inside a normal Electron/window wrapper, but remove pop-out controls when it is already popped out.
- Debug sections should be collapsible with `aria-expanded`, a rotating disclosure icon, and open/closed state persisted in local storage by section key.
- Debug sections can use different visual variants for globally scoped diagnostics versus selected-thread diagnostics, so the user can tell whether a row belongs to the current inspected thread.
- Debug section action buttons must stop propagation so clicking Run, Export, or another utility action does not collapse the section.
- Heavy debug children can be unmounted while closed when they are expensive or risky to keep live, but ordinary diagnostic rows can remain mounted for faster reopen.
- The embedded debug header should be draggable when floating, but close/pop-out buttons must be no-drag controls with pointer-down propagation stopped.
- Pop-out debug should appear only when the host bridge can open a debug window and the debug menu gate allows it; the standalone debug window should hide the pop-out button because it is already popped out.
- Diagnostics should include an app session ID when the native bridge provides one, with an explicit Unavailable fallback.
- Log export should be a scoped menu, not one vague button: support at least this session, today, and last 7 days, and show a spinner/disabled state while export is running.
- Crash-reporting test actions should be gated by the native bridge and disabled while a test error is being sent.
- Raw app-action testing should live in the debug surface only: provide a JSON textarea, a Run action disabled while running, request/response correlation, and a result panel that shows success or error plus the sent payload.
- Raw app-action failures can log input JSON and errors to a sensitive diagnostic channel, but the ordinary UI should not normalize raw app actions as a user support mechanism.
- Close in-window debug with the normal close button; close standalone debug by closing the window.
- Use a draggable header where appropriate, and mark close/pop-out controls as no-drag with pointer-down propagation stopped so window movement never eats the button click.
- Expose pop-out only when the native bridge can open a debug window and the debug menu is allowed.

Debug sections should be inspectable but compact:

- Use collapsible sections with `aria-expanded`.
- Persist each section's open/closed state in local storage by a narrow storage key.
- Rotate the disclosure chevron and hide collapsed content with display/content-visibility so large debug logs do not keep painting.
- Allow debug entries to register themselves with an ID, title text, and rendered lines.
- Replace a debug entry with the same ID instead of appending duplicates.
- Use a non-serializable-title fallback when a debug entry's title is not plain text.
- Keep a bounded product-event log, such as the latest small fixed count, with stable generated IDs.
- Let debug-only raw app actions run through request IDs and explicit result/error panels rather than through silent bridge calls.

Debug diagnostics still need privacy boundaries:

- Export logs should be an explicit action with visible scopes such as current session, today, or recent days.
- Keep export scopes concrete: "this session", "today's logs", and "last 7 days" are clearer than a vague "export diagnostics".
- Show pending state while exporting logs and disable duplicate export actions.
- Sentry/test-error controls should appear only when the bridge exposes those functions.
- App session ID should be shown as a diagnostic value, not hidden inside an error payload.
- Pop-out debug view should be gated by both native bridge support and debug-menu permission, and it should close the in-window debug surface after the standalone window opens.
- Raw app-action JSON and errors can be logged through a sensitive diagnostics channel, but the visible product should not normalize that pattern into ordinary user feedback.
- Internal debug copy can be terse, but the controls still need labels, disabled states, and recoverable failures.

## Privacy, Sensitive Context, And Consent UX

Privacy is not a legal footer in an agentic coding product. It is an interaction state that changes what the user can safely ask, what the agent can inspect, what the host can store, what appears in telemetry, and what future chats can inherit.

The product should treat these as distinct sensitive-context classes:

- Prompt text and unsent draft text.
- Assistant responses and hidden reasoning.
- File contents, diffs, generated patches, command output, logs, and local paths.
- Attachments, images, selected text, browser screenshots, PDF annotations, and review comments.
- Tool inputs, tool outputs, MCP/app connector payloads, OAuth URLs, redirect URLs, tokens, cookies, and browser cache.
- Screen context, captured windows, desktop activity, app names, open pages, notifications, meeting content, and other visible system state.
- Memories, memory citations, generated memory summaries, prior-chat references, and cross-chat personalization state.
- Ambient suggestions, starter prompts, project indexing, connected-app search, and background recommendation inputs.
- Account, plan, host, workspace, model, feature flag, and telemetry metadata.

Do not collapse those into one "privacy" switch. Each class has a different expectation of consent, storage, revocation, and auditability.

Use consent tiers:

- **No special disclosure:** ordinary visible chat UI where the user typed or attached the exact content being sent.
- **Inline disclosure:** contextual controls that expand the agent's scope, such as attaching selected text, adding a browser screenshot, using a connected app, or enabling a project-aware suggestion.
- **Settings disclosure:** persistent preferences that affect future work, such as memories, ambient suggestions, notification modes, browser history approval, or allowed computer-use apps.
- **Modal consent:** features that introduce background capture, cross-chat retention, external service access, or non-obvious risk, such as screen-context memory, connector installation, OAuth, or destructive data reset.
- **OS permission setup:** system-level Screen Recording, Accessibility, microphone, notification, filesystem, and browser permissions. These need setup state, system-settings handoff, retry, restart guidance, and clear disabled states.
- **Destructive confirmation:** reset memories, clear browsing data, remove app access, uninstall plugins, delete worktrees, or archive/delete conversation data. These must name scope, recovery, and remaining artifacts.

Point-of-use disclosure matters more than buried policy copy. If a feature searches project files and connected apps to suggest prompts, the row that enables it should say that directly. If screen context can see sensitive visible information, the consent dialog should name screen captures, local storage, server processing, rate-limit cost, prompt-injection risk, pause/disable behavior, and what is not captured, such as microphone or system audio. If connected apps can provide connector data, the connect modal should show connector identity, permission rules, data-use copy, risk copy, personalization controls, and revoke/manage paths before the user continues.

Memory has special HCI requirements because it changes future chats:

- Separate global enablement from per-chat use.
- Separate using existing memories from generating new memories.
- A global memory enable switch should update both use-existing-memory and generate-new-memory defaults together, because users read the top-level control as "memories are on."
- Let new-chat memory settings be draft-local until a conversation exists.
- Let current-chat memory generation change with pending state and rollback if saving fails.
- Provide a "skip tool-assisted chats" privacy switch for conversations that used MCP tools, web search, browser access, connector data, or external app context.
- Disable skip-tool-assisted controls when memories are disabled; otherwise the user can change a policy that currently has no effect.
- When replacing an older memory config key with a clearer one, clear the legacy key at the same time so the UI does not later resurrect stale policy.
- Explain collection, retention, consolidation, local storage, server processing, and cross-chat reuse in the settings area that controls it.
- Show reset as a destructive operation with exact scope and pending/failure states.
- Reset should be a compact confirmation dialog with Cancel and destructive Reset, disable both duplicate reset paths while pending, close only on success, and show success/failure feedback scoped to memories.
- Keep memory citations visible enough that a user can understand why a response referenced something outside the current prompt.

Ambient suggestions should be treated as proactive agent access, not as decoration:

- State whether suggestions use project files, open workspaces, connected apps, previous chats, current route, onboarding state, or generated starter-prompt pools.
- Provide an enable/disable control before any surprising background search.
- Persist dismissed/accepted suggestions by narrow IDs so the user is not repeatedly nudged with the same idea.
- Never log generated prompt text or search text as telemetry.
- Make accepted suggestions fill the composer or launch setup; they should not silently submit work on the user's behalf.

Ambient connected-app suggestions need their own consent memory:

- Persist whether the user has seen the connected-app ambient-suggestions consent, so the app does not reframe the same privacy choice on every launch.
- Persist whether the user dismissed the connect-apps suggestion row, separately from the broader ambient-suggestions setting.
- Filter suggestion sources to connected apps that are both accessible and enabled; installed-but-disabled or inaccessible apps should not appear as proactive suggestion sources.
- Treat app-based ambient suggestions as a privacy disclosure surface, not only as a growth or onboarding surface.
- Keep the consent and dismissal flags narrow, named, and auditable, such as `has-seen-ambient-suggestions-connected-apps-consent` and `has-dismissed-ambient-suggestions-connect-apps-row`.

Connected-app consent needs both a human-readable and operational model:

- Show the app name, developer/source, logo fallback, admin-approved state, and capability category.
- Visually pair the product logo and app logo so the user understands this is a connection between two systems, not just a generic permission screen.
- If the connector is admin-approved, show that as a separate trust signal near the app identity rather than burying it in the body copy.
- Show connector-provided permission/data/risk blurbs when available; otherwise use truthful fallback blurbs.
- While connector details or terms are still loading, keep the modal open and show skeleton/finishing copy instead of swapping to a blank body.
- Include a personalization toggle when the app can use reference memories and chats.
- Name the primary action by state: connect, continue to app, open in browser, manage, loading details, finishing connection, or failed.
- Handle unsupported auth, required link parameters, missing install URL, load error, OAuth started, browser fallback, direct success, and callback completion as visible states.
- Keep a pending OAuth record with app ID, host, return route, state, and target so the UI can resume after browser handoff.
- Browser fallback should be explicit: show an "Open in browser" primary action, helper copy that setup continues in the browser, and an "Advanced settings" secondary action only when a useful external settings URL exists.
- Already-connected apps should switch the primary action to a management path rather than pretending the user needs to connect again.
- OAuth completion should disable conflicting actions and label both body and primary button as finishing connection until the callback result resolves.
- Make revocation discoverable through disable/manage access copy, not only through a remote settings page.

Browser and computer-use privacy should be governed through explicit scope controls:

- Browser-use settings should include approval mode, allowed domains, blocked domains, clear browsing data, plugin setup, and try-in-chat entry points.
- Computer-use settings should include allowed apps, sound mode, plugin setup, try-in-chat, loading/error/removal states, and per-app removal affordances.
- Browser screenshots, page content, cookies, cache, history, and annotations should be treated differently from a normal text prompt.
- Computer-use app access should be shown as a list of concrete apps or domains rather than an abstract permission bit.
- Clearing browsing data should be a visible data operation with loading and failure feedback.

Computer-use policy settings should refresh like live safety state:

- Allowed-app visibility should refetch on mount and on window focus with a short stale window, so UI entry points do not show stale capability availability.
- Allowed-app lists should also refetch on mount and focus, but can use a longer stale window than visibility because they are a settings list.
- Sound mode should refetch on mount and focus, return a simple selected value, and use a short stale window because audible supervision can change outside the current component.
- Removing an allowed app should key the mutation by bundle identifier, not display name, because app names are cosmetic and localizable.
- Writing sound mode should return and cache the normalized value so the dropdown trigger updates immediately after save.

Screen-context features need stronger copy than ordinary memory:

- Name that screen captures can include sensitive visible information.
- State that background capture may consume rate limits quickly.
- State prompt-injection risk from visible web pages, documents, terminals, or other app content.
- State what is processed on servers and what is deleted after processing.
- State what is temporarily stored locally, whether it is encrypted, and where future model-improvement settings can affect use.
- Provide pause/disable affordances close to the status, not only in a distant settings page.
- Require OS permission readiness and show missing Screen Recording, Accessibility, sidecar, restricted, failed, and ready states.
- Gate screen-context memory behind global memories; if memories are off, keep the screen-context toggle disabled with a tooltip explaining that memories must be enabled first.
- Show screen-context setup only on local hosts with the native sidecar/capability present; remote or unsupported hosts should not display a toggle that can never succeed.
- Poll or refetch OS permission state while setup is active and on window focus, because users may grant permissions in System Settings outside the app.
- While Screen Recording is missing, make that the primary linked status. After Screen Recording is granted, switch the visible status to the sidecar process state and append Accessibility status when it is still missing.
- Distinguish permission status from process status. Permission status can be checking, unknown, granted, not determined, restricted, or denied; process status can be paused, starting, stopping, or running.
- Treat running status as success only when required permissions are granted; otherwise a running sidecar with missing Accessibility is still a setup problem.
- If disabling global memories also makes screen-context memory invalid, disable screen-context capture in the same transaction rather than leaving background capture enabled under a dead parent setting.
- Do not imply that screen-context memory can record meetings or communications without participant consent.

Telemetry must preserve the same privacy boundary the UI promises:

- Safe telemetry can include surface, route kind, feature flag, setting key, app/plugin ID, item type, count, index, mode, status, scope, and coarse host/account eligibility.
- Sensitive diagnostics can include errors or payloads only in explicitly separated diagnostic channels with access controls and retention rules.
- Never mix raw prompts, file contents, diffs, browser content, connector payloads, OAuth URLs, screenshots, memory text, or generated suggestion text into ordinary analytics.
- Logging failures should never block the user action.
- Copyable debug IDs should help support reproduce state without requiring the user to disclose private prompt or file content.

Copy/export boundaries need the same precision:

- Copy visible assistant answer is different from copy Markdown transcript.
- Copy session ID is different from copy deeplink.
- Copy working directory is different from copy full context.
- Exporting a transcript should reveal whether tool outputs, hidden details, memories, images, or attachments are included.
- Feedback submission should make clear whether only ratings are sent or whether freeform text/context is included.

Error surfaces should be privacy-preserving:

- Show safe user-facing errors near the failed control.
- Avoid echoing secrets, OAuth URLs, full local paths, connector payloads, browser page content, command output, or raw file snippets unless the user opened an inspectable technical detail surface.
- When a setup flow fails, say whether anything changed, whether retry is safe, and which permission/account/app must be fixed.
- When a privacy control fails to save, rollback the visible switch or show a row-level error that the saved state may differ from the visible state.

The privacy rule: any feature that lets the agent see more, remember more, store more, search more, notify more, or act in another app needs a visible scope, a consent tier, a revocation/reset path, safe telemetry, and failure states that do not leak the data they are protecting.

