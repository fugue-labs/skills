# Accessibility, Layout, Sidebar, Messages, Attachments, Terminal, Resources

## Status And Resource Awareness

Users supervising agents need operational state:

- Provide a status slash command or equivalent command-surface entry named "Status"; it should not require an empty composer.
- The closed command description should say it shows chat ID, context usage, and rate limits.
- The opened status panel should have a plain "Status" heading and a Close action.
- Use a compact label/value grid so operational facts can be scanned and copied.
- Show the session or chat ID only when available.
- Make the session ID a copyable button with a copy tooltip, copied tooltip, and matching aria-label state.
- Reset copied feedback after a short timeout and clear the timeout on unmount.
- Render context only when usage percent exists; show remaining percent, used tokens, and total window.
- Format large context totals as K-token values where useful, but keep exact formatting locale-safe.
- Treat rate limits as rows grouped by time window and, when needed, model-specific sections.
- Show remaining percent and reset time; if reset metadata is missing, say that reset time is unavailable.
- If rate-limit rows cannot be fetched, show "Unavailable" rather than an empty menu.
- If there is a limit alert but no normal rows, insert a separate Alert row instead of overloading the normal rate-limit row.
- Keep compact text and wide progress representation equivalent; do not hide meaning in the visual bar.
- Keep model, service-tier, current reasoning, remote connection/auth, workspace/projectless/worktree/cloud, and running background-process indicators close to the composer or header, not buried only in settings.

Resource awareness should appear at three depths:

- Inline composer/footer indicators for the constraint that affects the next submit.
- Dropdown/menu detail for rate-limit windows, context budget, model-specific caps, and learn-more paths.
- Plain status diagnostics for support/debugging, including session ID, context, rate limits, alert fallback, and copied feedback.

The inline layer should be small but truthful:

- Context budget can be a compact ring/meter plus tooltip.
- Low-to-mid usage copy can say "`N%` used (`M%` left)".
- At an attention threshold, around half full, switch the phrasing to "`N%` full" so the user notices pressure without panic at low usage.
- Tooltips should include used/total token counts in thousands and mention automatic compaction only when it actually applies.
- If usage is unknown and no fallback is requested, omit the indicator rather than rendering false zero usage.

The dropdown layer should distinguish account scope:

- Default/core limits can appear without a section label.
- Named/model limits need section labels and cleaned display names.
- Primary and secondary windows should both be visible when relevant.
- A promotion or upsell tooltip may decorate the trigger, but it must not replace the actual remaining-percent numbers.
- Learn-more belongs as a persistent row, not as hidden help text.
- Compact layouts can indent details under the trigger; full layouts can use wider label/value spacing.

The diagnostic layer should be copy-safe:

- Copying a session ID should copy only the raw ID.
- Parenthetical reset/context metadata can be visually quieter, but it must remain text.
- Progress bars should be derived from the same percent-left value as the text.
- Spacer rows are structural only and should be hidden from assistive tech.
- Status command dependencies should include the active conversation/thread/rate-limit state so the panel refreshes when the target changes.

Rate-limit row labels should normalize backend shape:

- Use "Rate limit" when the window duration is missing.
- Use minute, hour, or day labels by duration.
- For model sections, clean backend limit names before display so underscores do not leak into the UI.

Expose this information in compact controls, not a settings page only.

## Accessibility Requirements

Minimum bar:

- Every icon-only button has an accessible label and tooltip/title.
- Collapsible controls use `aria-expanded`.
- Hidden visual placeholders use `aria-hidden` where appropriate.
- Radio-like option rows use radio roles or equivalent semantics.
- Dialogs have accessible titles/descriptions even when visually hidden.
- Keyboard shortcuts are discoverable but not required for basic use.
- Focus returns to the composer after transient overlays close.
- Row text truncation keeps full values available via tooltip/title or expansion.
- Error, warning, and loading states are not color-only.

Accessibility is not an add-on. It is what makes a dense agent workbench survivable.

Agent-specific accessibility rules:

- Collapsible turn/tool/thought/todo rows must expose `aria-expanded` on the actual trigger.
- The visual chevron is decoration; the trigger label should still name the content being expanded or collapsed.
- When a disclosure row has both a broad summary trigger and a small icon trigger, both controls should expose the same expanded state and the icon trigger should have a specific expand/collapse aria label.
- Collapsed bodies should become pointer-inert while hidden, not merely visually clipped, so keyboard and pointer users cannot interact with invisible controls.
- The collapsed summary should remain readable text; do not replace it with a decorative icon-only disclosure.
- Hover-only controls must appear on keyboard focus as well.
- Icon-only buttons need both tooltip copy for sighted users and `aria-label` copy for assistive tech.
- Toggle buttons such as find scope, ratings, view modes, rich preview, wrap, and selected permission modes should use `aria-pressed` or equivalent selected semantics.
- Radio-like decision options should be actual radios or equivalent keyboard-navigable option rows with selected state.
- Loading placeholders that are meaningful should use status semantics; decorative layout placeholders should be `aria-hidden`.
- Long-running embedded app/loading surfaces should use role/status and an accessible label such as loading app content.
- Screen-reader-only titles/descriptions should remain present even when visual UI is compact.
- Error and warning states need text, icons, and semantic labels; color alone is not sufficient.

Focus management rules:

- Opening a command menu, find bar, decision card, or modal should focus the first meaningful control.
- Closing a transient overlay should return focus to the composer or invoking control.
- Escape should close only the topmost dismissible layer and should not steal Escape from text editing when a textarea owns focus.
- Direct-comment popovers and annotation hover previews should not autofocus content just because the user hovers.
- Drag/drop overlays should not trap focus.
- Scroll-to-target and find-result navigation should not unexpectedly focus hidden or collapsed controls.

Dialog primitive rules:

- Dialog triggers should advertise `aria-haspopup=dialog`, current open state, and the controlled content ID.
- Modal dialogs should trap focus while open, disable outside pointer events, and restore focus to the trigger on close unless the user deliberately interacted elsewhere.
- Non-modal dialogs should not trap focus, but still prevent trigger clicks and focus events from creating immediate reopen/close loops.
- Every dialog must provide a real title ID and description ID, even when the visual title or description is compact or visually hidden.
- Right-click or platform modified-click outside a modal should not accidentally dismiss the modal; context-menu gestures are not the same as ordinary outside clicks.
- Dialog overlays should remove background scroll while preserving pinch zoom where the host platform expects it.
- Dialog content should stop pointer-down propagation so clicks inside the modal never leak to the transcript, sidebar, or native shell underneath.
- Close controls inside draggable desktop shells should be marked non-draggable and must keep a visible focus ring.
- Dialog content size should use named widths such as narrow, compact, default, wide, xwide, xxwide, or editor; ad hoc one-off modal widths make the product feel inconsistent.
- If dialog height changes after async content loads, measure the body first and only animate height after the first stable measurement, so the modal does not bounce from zero-height or stale content.
- Dialog footers should size buttons according to host context; a single action can expand to full width, while multi-action footers should align actions consistently at the end.

Desktop and compact-window rules:

- Draggable title bars must mark interactive controls as no-drag so pointer users can click buttons reliably.
- Header buttons in compact windows need tooltips and aria labels because icons often replace text.
- Compact-window header titles should reserve left and right safe-area space so OS window controls and app actions cannot overlap the title text.
- Popout header commands such as dismiss, start-new-chat, collapse-to-home, and open-in-main-window should be host actions with explicit labels; do not rely on icon shape alone.
- Pointer hit regions for floating overlays should be explicit so invisible overlay bounds do not block the main UI.
- Keyboard interaction with floating overlays should notify the host when the overlay is interactive, then release control when focus leaves.

Accessible density is the goal. The UI can be compact, but every compact control needs a name, state, keyboard path, and predictable focus return.

## Motion And Microinteractions

Use motion to preserve spatial continuity:

- Height/opacity animations for collapse and queued rows.
- Chevron rotation for expand/collapse.
- Hover-revealed chevrons/actions for low-priority controls.
- Shimmer or subtle animated text for active tool rows.
- Fade masks on scrollable compact lists.
- Stable min/max heights for panels so content does not jump.
- Avoid reflowing the composer when transient content appears.
- Keep inactive controls subdued, not invisible, when discoverability matters.

Motion should be state explanation, not decoration:

- Collapsing a turn should animate the body height/opacity so the user understands that work is being hidden, not deleted.
- Expanding a thought, notification, todo, or tool block should rotate the disclosure icon and expose content in place instead of opening an unrelated modal.
- Hover/focus action rails should fade or slide in within the same row so they read as row affordances.
- Active waiting states can shimmer or spin, but completed states should settle into static summaries.
- Dismissed or closed trays should become inert, `aria-hidden`, and pointer-inactive before they visually fade away.
- Scroll controls for older/latest activity should animate at the edge of a tray without moving the notification list itself.
- Reply forms should expand under the notification row they belong to, not appear in a detached corner.
- Dragging a floating overlay should visually enter a drag state only after a small movement threshold so ordinary clicks still open the window.
- Release velocity and placement transitions should belong to the host shell, while the web UI reports drag start/move/end and hit-region geometry.

Reduced-motion rules are part of the contract:

- Respect OS reduced-motion preferences for overlay movement, notification row entrance, chevron rotation, and width/height transitions.
- Replace springy movement with immediate state changes or very short opacity changes.
- Do not remove state feedback entirely; keep labels, icons, loading text, and selected/pressed states visible.
- Animated spinners should have non-motion fallback text or status semantics for assistive tech.

Microinteractions should preserve ownership boundaries:

- A button hover state should never make a row click fire accidentally; nested controls must stop propagation where needed.
- A hover-only action must also appear on keyboard focus.
- A drag area must not include buttons, inputs, links, or menus.
- An overlay hit region should be explicit so transparent bounds do not block the underlying app.
- Press/tap scaling should be subtle and only on controls where the action is immediate and reversible.
- Loading controls should disable repeat activation without changing their layout slot.
- Destructive confirmations should occupy the same right-side action slot and fade/mask the title side, so the row does not resize.
- Pointer-leave, Escape, and blur should clear transient confirmation states when that prevents stale destructive UI.

Use motion to connect cause and effect:

- Clicking collapse -> body compresses and summary remains.
- Opening command/find menus -> input focuses and selected row is visible.
- Adding an attachment -> chip appears in the composer tray and the source overlay closes only after capture succeeds.
- Queuing a follow-up -> row appears above the composer and the draft clears only after the packet is durable.
- Opening a side panel tab -> tab shell changes without losing scroll, comments, or preview state.
- Navigating from a notification -> the main thread opens and the matching OS/in-app notification is hidden.
- Restoring a missing worktree -> banner action enters loading, then updates the workspace/session state and disappears only after refresh succeeds.

Microinteractions should reduce ambiguity. They should not become decorative noise.

## Responsive Layout

Desktop agent apps still need responsive behavior:

- Use container queries for composer controls.
- Hide text labels before hiding controls.
- Convert long labels to icons plus tooltips at narrow widths.
- Keep composer input and submit/stop reachable at all widths.
- Truncate paths and commands in the middle/end with title or expansion.
- Keep side-panel tabs and header actions stable.
- Do not let long code, paths, branches, or model names resize the entire layout.

Responsive behavior should be based on available surface, not device assumptions:

- A desktop app can be narrow because of a side panel, compact window, split screen, or floating overlay.
- Composer controls should wrap or compress independently instead of forcing the whole footer taller.
- Header action groups should reserve stable icon slots so status badges do not shift the title.
- Side panels should choose between gutter, shifted, and overlay modes based on width.
- Above-composer trays should cap height and scroll internally so they do not push the composer offscreen.
- File paths, branch names, model names, plugin names, and app names should truncate with full values available through tooltip, title, copy, or expansion.
- Cards should not contain nested cards just to manage responsiveness; use bands, rows, panels, and disclosure instead.

The shell should protect usable space:

- Left, right, and bottom panels should have explicit minimum sizes before they collapse or close.
- A bottom panel should clamp to a sensible default and should not exceed roughly half of the main content height.
- If the user drags a bottom panel below the minimum threshold, close it instead of leaving a tiny unusable strip.
- A right panel should clamp its width against the remaining main content width and store a width ratio so it can restore proportionally after resize.
- If the user drags a right panel below the minimum threshold, close the right panel rather than forcing the transcript into an unreadable column.
- In full-width right-panel mode, hide the main content intentionally instead of half-rendering both surfaces.
- At narrow desktop widths, close or hide side panels and bottom panels that would make the main thread unusable.
- When a resize closes a panel, move focus ownership back to the main area so keyboard shortcuts do not target an invisible panel.
- Main content should reserve safe header offsets and top fades without letting them intercept pointer events.
- Panel focus areas should be tagged so shortcuts can distinguish main, right-panel, and bottom-panel ownership.

Concrete shell resizing rules:

- A bottom panel can default around 240px but should clamp between a usable minimum and about half of main-content height.
- A left/right panel dragged below about 200px should close rather than stay as an unusable sliver.
- Right-panel width should be stored as a ratio of remaining main-content width, not just raw pixels, so window resizing preserves intent.
- Full-width right-panel mode should animate the main content width to zero and treat that as deliberate focus, not accidental overlap.
- When both left and right panels are open and the desktop window narrows around a collision threshold, collapse the conflicting panel state before content overlaps.
- At a still narrower threshold, close left/sidebar state too if it prevents a usable main work area.
- When responsive logic hides a panel, reset keyboard focus ownership to main if focus had belonged to the hidden right or bottom panel.
- Publish bottom-panel height as a shell CSS variable so composer/tray content can reserve space.
- Notify registered bottom-panel children about height deltas so terminals/logs can preserve scroll position while resizing.
- Report app-shell shortcut state to the host with focus area, right-panel closeability, bottom-panel closeability, and active browser conversation ID.

Mobile/narrow layouts still need power:

- Keep submit/stop, attachment, command, project/run target, and model/status access reachable.
- Preserve keyboard shortcuts where hardware keyboards exist.
- Do not hide safety state, approval blockers, or pending queued follow-ups behind overflow menus.
- Use icon buttons for familiar actions, with labels in tooltips/aria labels.

Dense controls can be responsive without becoming mobile-first.

## Performance Rules

Long agent transcripts can get huge. The UI needs performance primitives:

- Group events before rendering.
- Collapse old work.
- Avoid mounting heavy offscreen content where possible.
- Use content visibility or virtualization for long blocks.
- Use intrinsic size estimates for offscreen turn bodies.
- Keep tool output scrollable and bounded.
- Defer heavy side-panel previews until opened.
- Cache measured line clamps for command previews.
- Avoid repeatedly re-rendering completed turns while the active turn streams.

Performance rules should preserve behavior:

- Do not virtualize away searchable user/assistant text without registering search units.
- Do not unmount expanded details the user is inspecting just because they are offscreen for a moment.
- Do not recalculate source aggregation, app matching, or syntax rendering for completed turns unless inputs changed.
- Keep active-turn rendering isolated so streaming text does not invalidate the whole transcript.
- Use bounded output containers for commands, MCP content blocks, embedded resources, and logs.
- Use loading skeletons or placeholders only where the eventual size is stable enough to avoid jumpy layout.
- Cache expensive derived labels such as app/source names, diff stats, and collapsed summaries.
- Prefer progressive rendering of old history over blocking the composer from becoming interactive.

Transcript virtualization should be search-aware and scroll-aware:

- Render turns through stable virtual entries keyed by turn ID, not by array position alone.
- Put a stable `data-turn-key` on each measured turn container.
- Measure row height with observer-based measurement instead of assuming all turns have the same height.
- Use border-box measurements when available and content-rect height as a fallback, because transcript rows include padding, borders, expandable controls, and generated-resource frames.
- Overscan above the visible range so fast reverse scrolling does not reveal blank transcript gaps.
- Preserve scroll anchoring using distance from bottom plus viewport height when rows are inserted, resized, or remounted.
- When a route/search/notification jumps to a turn, compute the restored bottom distance so the target turn lands near the viewport center rather than pinned awkwardly to the top or bottom.
- Keep a scroll-to-turn API for search, citations, side-panel links, and notification deep links.
- When scrolling to a collapsed search hit, expand that turn before calculating the final scroll target.
- Wrap searchable content in content-search unit keys so virtualized rows can still participate in thread find.
- Use CSS escaping or equivalent when querying data attributes from turn IDs.
- Keep a labeled "Scroll to bottom" button above the composer when the user is away from the latest turn.
- Hide the scroll-to-bottom affordance when the user is already at the bottom; do not reserve a large empty button slot.
- Defer offscreen diff rendering separately from transcript virtualization because diff rendering is heavier than ordinary message rows.
- Treat the latest active turn as a hot path: streaming should update that turn and fixed progress areas without invalidating old completed turns.

Performance is HCI: a laggy transcript destroys trust.

## Sidebar Organization And Navigation

The sidebar is a project and work management surface, not merely a chat list. A high-quality agent app should treat it as the user's long-term memory of active work.

Required behavior:

- Separate project/workspace groups from projectless chats.
- Provide a persistent new-chat button and a persistent chat-search command.
- Support pinned chats.
- Support custom sections for saved work.
- Let users move chats into pinned or custom sections from a context menu.
- Let users create, edit, move, and delete custom sections.
- Let users reorder pinned and sectioned chats with drag and drop.
- Use optimistic reordering so the sidebar responds immediately, then reconcile persistence in the background.
- Keep project groups collapsible with `aria-expanded` state and a rotating disclosure indicator.
- Offer collapse-all and reopen-previous group controls for dense workspaces.
- Keep keyboard or command-menu navigation for previous and next thread.

Sidebar row identity must be typed, not raw IDs:

- Prefix local conversations, remote tasks, and pending worktrees with distinct key namespaces.
- Normalize local conversation IDs before storing or comparing them.
- Allow remote task IDs and pending-worktree IDs to retain their own native identity.
- Build row keys from exactly one of local ID, remote ID, or pending ID; return null when no identity exists.
- Parse a row key back into a typed object before routing or mutating state.
- Throw on invalid row keys when the caller needs a resolved typed key, rather than silently navigating to the wrong item.
- Use the common ID only where a shared display/search operation truly applies; local-only operations should extract a local conversation ID.
- This prevents unrelated work types with coincidentally similar raw IDs from colliding in pinning, expansion, active-row, drag/drop, and route selection state.

Project labels should be derived predictably:

- Prefer an explicit project display name when it trims to a non-empty string.
- Otherwise derive the label from the basename of the path.
- Split on both POSIX and Windows separators.
- Filter empty path segments before choosing the basename.
- Return no label for missing, blank, or whitespace-only input.
- Truncate display labels to at most the first three whitespace-separated words so long folder names do not stretch sidebar rows.
- Keep the full path available in tooltip, secondary text, command search value, or detail views.

Remote project selection needs reconciliation:

- Store the active remote project ID separately from the remote project list.
- Derive the selected remote project by ID from the current list on render.
- If the stored active ID no longer exists after projects finish loading, clear it instead of showing stale remote context.
- Match remote projects by host ID plus normalized remote path, not by display label.
- Query git origins only when there is at least one directory candidate, but allow the query when directories are still unknown.
- Use a short stale window for git origin data so project mapping refreshes quickly without flickering on every render.

Repository grouping should be evidence-based and conservative:

- Do not group local conversations that have no usable cwd; log a safe diagnostic with only the conversation ID and leave the row out of repository groups.
- Do not group projectless conversations into repository sections, even if they happen to have a cwd-like string.
- Ignore remote-host local conversations when the host is disabled or missing from the known remote project list; a stale host should not create a fake local project group.
- For worktrees created under the product's own worktree home, map back to the original project using git origin/common-dir evidence and any stored thread workspace-root hints.
- If a worktree maps back to a known project, persist or rediscover the workspace-root hint so future sidebar renders do not need to infer from the transient worktree path again.
- Pending worktree rows should group by the original clone/root, choosing the first available value from start-conversation workspace roots, start-conversation cwd, then source workspace root.
- If a pending worktree has no original root, log a safe diagnostic with only the pending-worktree ID and do not attach it to a random project.
- Remote cloud tasks should group through environment repository metadata such as clone URL owner/repo, not through display label alone.
- If the cloud environment cannot provide an owner/repo mapping, skip grouping and log safe task metadata rather than placing the task under a misleading project.
- Build git-origin query directories from primary workspace roots, eligible local conversation cwd values, pending worktree source roots, and known remote project paths.
- Exclude `~` and projectless roots from those queries so a home-directory chat does not become a giant implicit project.
- When multiple local roots share the same origin, prefer the exact repo subpath, then the repository root, then the first matching project as a last resort.

Project-level context menus should include:

- Pin or unpin project.
- Rename project.
- Archive chats in project.
- Remove project from the sidebar.

Archiving deserves confirmation. The dialog should show what will be archived, expose cancel and destructive confirm actions, show an in-progress state, and report full success, partial success, or failure with a toast or inline status.

Project-level archive has its own bulk-operation contract:

- Compute an archiveable task list before opening the destructive flow; do not count rows that cannot safely be archived.
- Local conversations can be archived by conversation ID and host ID.
- Remote tasks should be archived by task ID, but skip remote rows whose latest turn is still `pending` or `in_progress`.
- Skip remote rows without a usable created/updated timestamp instead of treating incomplete task metadata as archiveable.
- The confirmation title should pluralize from the archiveable count, not the total visible project row count.
- The subtitle should name the project label and remind the user that the chats can be found later in archived chats.
- Cancel and outside-close should be disabled while the archive mutation is running.
- The destructive confirm label should switch from "Archive all" to an in-progress label such as "Archiving..." while work is running.
- Each archive request should resolve independently so one failed chat does not prevent all possible chats from archiving.
- Success feedback should name the number archived.
- Partial failure feedback should name the project, successful count, and failed count.
- Total failure feedback should name the project and make clear that active chats could not be archived.
- If any archived item is the current thread, route away through the same current-thread archive handler used by row-level archive.
- If remote tasks were archived, invalidate the remote task query so cloud/sidebar state refreshes after the toast.
- Close the confirmation dialog after the operation settles, not before, so the user can see that the destructive click is owned by the modal.

The sidebar should answer these questions in one glance:

- Which project am I in?
- Which chats are active?
- Which chats matter enough to pin?
- Which chats belong to custom work streams?
- Which group is expanded or collapsed?
- Where will a new chat start if I click now?

New chat from the sidebar must preserve context. If the user starts from a project group, the active workspace root should be set before opening the new-chat surface. If the user explicitly starts projectless, clear the active project first. This avoids the common failure mode where "new chat" silently starts in the wrong repository.

Subagent rows should behave like scoped thread hierarchy, not ordinary flat recency:

- Keep child/subagent rows adjacent to their parent thread whenever the parent exists in the visible list.
- Filter out orphaned child rows whose parent is not available in the current sidebar slice; a child without context is hard to trust.
- Keep the current thread visible even if it would otherwise be hidden by parent slicing or closed-child filtering.
- Hide closed subagent children by default when the parent also has active visible children, but count them per parent.
- Add a per-parent Show more/Show less row for closed subagents instead of expanding the whole sidebar group.
- Parent rows with subagent children should expose a compact expand/collapse icon action with distinct "Expand agent chats" and "Collapse agent chats" accessible labels.
- Reveal the parent subagent toggle on hover and keyboard focus, not as permanent visual noise.
- The subagent toggle should stop at the parent/child visibility state; it should not also activate, archive, pin, or navigate the parent row.
- If the sidebar caps long task lists, add global Show more/Show less controls for the capped list, but automatically include the current thread path so navigation never makes the selected chat disappear.
- Closed-child expansion state should be keyed by parent thread ID, not by row index or title.

Sidebar list capping should count parent work, not every child row:

- Apply a max-visible cap to parent rows so one parent with many child agents does not consume the whole list budget.
- Include child rows that belong to visible parents without counting each child against the parent cap.
- If the current thread is beyond the parent cap, force the recent list expanded so navigation never hides the selected work.
- Compute Show more from parent count, not raw rendered row count.
- Insert closed-child Show more/Show less rows after the parent group they affect, not as a global sidebar footer.
- Use stable keys for synthetic rows, for example closed-subagents-toggle plus parent thread ID.
- Treat expanded closed-child state separately from expanded subagent-parent state: one controls completed child visibility, the other controls active parent scoping.
- For pinned sections, only show child rows when their parent is pinned, explicitly expanded, or the child is the current route.

Sidebar navigation shortcuts should operate on the visible operational list:

- Build a flattened ordered list from pinned work, visible project groups, recent chats, custom sections, and connection groups.
- Deduplicate by task key before assigning numeric quick-jump indices.
- Limit direct number shortcuts to the first nine visible rows so shortcut labels remain predictable.
- Previous/next thread commands should wrap around the current visible list when no row is selected.
- Route activation should parse the typed sidebar key before navigating so local, remote, and pending-worktree rows cannot collide.
- Keep current-thread identity in an optimistic state during route transitions so the selected row updates immediately.
- Store sidebar scroll position on scroll and restore it on remount; flush pending scroll persistence on unmount.
- Dragging files or folders over the sidebar can show a scoped drop affordance, but thread rows should not lose selection or hover state because a root import is active.

## Custom Sidebar Sections, Pinning, And Ordering UX

Custom sidebar sections let users create durable work streams that cut across projects. They should behave like lightweight collections, not folders that move files on disk.

A section record should include:

- Stable section ID.
- Display name.
- Optional emoji/icon.
- Ordered thread ID list.

Section creation rules:

- Trim the submitted name.
- Do not create a section from an empty name.
- Normalize emoji to a single grapheme.
- Drop invalid emoji instead of storing arbitrary text as the icon.
- If created from a thread context, add that thread as the first member.
- Remove that thread from other custom sections so membership remains clear.

Section editing rules:

- Trim edited name.
- Keep the prior section when the edited name is empty.
- Normalize emoji the same way as create.
- Do not persist a no-op edit.

Section deletion should remove the section record without deleting chats. This must be copy-clear because users can confuse "remove section" with "delete work."

Thread membership menus should use a Move to submenu:

- The thread context menu should expose a single Move to row that opens pinned/custom-section destinations.
- The first destination toggles Pinned or Remove from Pinned depending on current membership.
- Each custom section destination toggles add/remove for that specific section.
- Add a separator before New section only when custom sections are present.
- New section should remain available from the submenu so users can organize the current chat without leaving the row.
- When adding a pinned chat to a custom section, remove it from Pinned if the product treats custom sections as exclusive saved streams.
- Removing a chat from a custom section should not archive, delete, or unpin it unless the user selected that separate action.
- Membership menu rows should use section display labels, not raw section IDs.

Custom section headers need their own action menu:

- The header action button should be icon-only, hover/focus revealed, and remain visible while its menu is open.
- Its accessible label should include the section name, for example "Section actions for X".
- Header actions should include New section, optional Move up, optional Move down, Edit section, and Delete section.
- Move up should be hidden for the first visible section; Move down should be hidden for the last visible section.
- Insert separators only when a move group exists.
- Edit and delete act on the section record, not on chats inside it.
- Empty custom sections should render an explicit No chats state rather than disappearing.

Section and thread ordering should be optimistic but identity-safe:

- Store custom section order using stable section keys, not row indices.
- Prefix custom section keys separately from built-in groups such as chats and threads.
- If stored order is missing or stale, preserve known custom sections and append built-in groups in the configured chats-first or projects-first order.
- Drop duplicate or unknown section keys during render instead of showing phantom headers.
- Moving a section should rewrite only the visible section order, preserving hidden or future keys.
- Thread ordering inside Pinned, Chats, Projects, and Custom sections should use visible thread IDs derived from typed task keys.
- During drag, render the pending visible order immediately, then clear it only if the save promise that created it is still the latest pending order.
- If persistence fails, log the failure safely and let the next query/render reconcile the sidebar instead of trapping users in a local-only order.
- Pending worktree rows need special pinned-before-thread handling because their final conversation ID may not exist yet.

Group collapse controls should remember useful state:

- Collapse all should appear only when more than one visible group is currently open.
- Reopen previous should appear only after every visible group is collapsed and there is a saved previous-open set.
- Recent mode should suppress collapse-all/reopen-previous because it is already a flat attention list.
- Collapsing all should save the set of groups that were open before collapse so the next reopen action restores intent, not every possible group.
- Reopen previous should ignore groups that no longer exist.
- Section-order controls and collapse controls should be separate; moving a section should not expand or collapse it.

Thread membership rules:

- A thread can be added to a section.
- A thread can be removed from a section.
- Adding a thread to one custom section should remove it from other custom sections when the product treats custom sections as exclusive.
- If a section no longer exists, membership changes should no-op rather than corrupting state.

Reordering rules:

- Dragging within a custom section should update only that section's ordered thread list.
- Drop-before-target should insert before the target thread when possible.
- Dropping without a target can append to the end.
- Hidden or filtered threads should not destroy the saved order.
- When visible thread sets change, reconcile the section order against the next visible thread IDs.

Pinned chats are separate from custom sections:

- Pin/unpin should update the pinned set.
- Pinning a chat can remove it from custom sections if the product treats pinning as a top-level location.
- If pin persistence fails after optimistic section changes, rollback the section membership where possible.
- Pin state should be visible from context menus and rows.

Forks and thread ID replacement need sidebar maintenance:

- If a thread is forked or migrated and receives a new thread ID, replace the old ID in custom sections.
- Avoid duplicate IDs after replacement.
- If a fork creates a new worktree pending row, do not insert it into an ordinary thread section until it has a real conversation ID.

Subagent and child-thread ordering should stay comprehensible:

- Child agent rows should appear near their parent when the parent is expanded.
- If the parent is not expanded and the child is not current, hide the child from ordinary custom-section ordering.
- Current child threads may remain visible even when the parent group is otherwise collapsed.

Persistence should be serialized:

- Queue section updates so simultaneous drag, pin, and edit operations do not race.
- Read the latest global/sidebar state before applying an update.
- Write only when the computed state changed.
- Catch and log persistence failures.
- Preserve the current UI state or rollback deliberately; do not leave half-applied membership silently.

The clean-room rule is that sidebar organization is user-authored navigation state. Treat it with the same care as document organization: stable IDs, reversible operations, optimistic but recoverable updates, and no accidental deletion.

## Task Row Operational Inbox UX

Task rows are not only navigation links. In an agentic desktop app they are the operational inbox for running, blocked, unread, failed, archived, pending-worktree, cloud, remote, automation, and child-agent work. A row should tell the user both "what is this work?" and "what does it need from me?" before the transcript opens.

Recent-task menus are a separate attention surface from the sidebar:

- The trigger should have an accessible label that includes the current in-progress count, plus a polite live-region update for screen readers.
- When there is more than one relevant in-progress task and the current route is not the only one, show a count badge over the task-history icon; otherwise keep the icon quiet.
- Opening the menu should refresh currently relevant cloud tasks when authenticated, but the menu should still render local tasks if cloud loading fails.
- The menu should also open from a global custom event so header summaries, compact feeds, and other non-button surfaces can route into the same full recent-task menu instead of duplicating it.
- A compact inline recent-feed can show only active/unread/local-resume/pending work and include a "View all" row that opens the full recent-tasks menu.
- In extension shells, prioritize unread, in-progress, pending, and local-resume items before ordinary history so the small menu is an attention inbox rather than a chronology dump.
- The full menu should merge local conversations, cloud tasks, and pending worktrees into typed rows. Do not flatten them into generic strings.
- The menu should know the active local or remote route and avoid counting the current task as another task needing attention when it is the only item.
- Pending worktree rows should navigate to the worktree setup route and expose cancel/archive for failed setup, not pretend a chat already exists.
- Trigger counts should include only actionable current work: remote turns with latest status pending/in-progress and local conversations that need resume or equivalent attention.
- Opening the menu should autofocus search only when the open path asked for it; ordinary pointer opens should not steal text selection unexpectedly.

Recent-task menu search and filtering should be first-class:

- Put a labeled search input at the top, with optional autofocus when opened from a command or keyboard path.
- Include a clear-search icon button only while the search query is non-empty.
- Filter local rows by conversation title, remote rows by task title, and pending worktree rows by their label or fallback status title.
- Search should use deferred/normalized lowercase text so typing does not block row rendering.
- Empty unfiltered state should say "No chats yet"; empty search state should say "No result" or equivalent so users know the filter, not the account, is empty.
- If the user is signed in with cloud capability, provide a filter picker for All tasks, Cloud tasks, and Local tasks.
- In non-local task filters, include an environment filter button that opens a bounded submenu with All, environment search, loading/error states, and selected checkmarks.
- Environment search failures and list failures should each have a Retry action; no-environment state should be explicit instead of a blank menu.
- Keep the tasks list height bounded with a local scroll/fade region, around a large fraction of viewport height, so the menu cannot cover the whole workbench.
- Persist the task filter independently from the menu open state so All tasks, Cloud tasks, or Local tasks remains the user's last chosen operational lens.
- Persist the cloud environment filter independently from the task filter, and render the selected environment label directly inside the environment filter trigger when one is selected.
- Hide the environment filter when the user is looking only at local tasks; environment is a cloud-task dimension, not a local-chat dimension.
- When searching environments, use search-specific error copy and retry; when listing all environments fails, use list-specific error copy and retry.
- Use an inline spinner while environment search/list data is loading, not a full menu skeleton that hides the filter controls.
- Selecting an environment or All should close only the environment submenu, not the entire recent-task menu.
- In the mixed "All tasks" lens, show an inline cloud error with Retry if local rows still exist. Reserve the full "Failed to load tasks" panel for cloud-only views or when no rows can be shown.

Use one row shell for local chats, remote tasks, and pending worktrees:

- The row itself should be a focusable button with Enter and Space activation.
- The active row should expose `aria-current=page` or equivalent selected-route semantics.
- Disabled rows should use `tabIndex=-1`, pointer suppression, and visible opacity treatment; they should not look clickable when the host/runtime is disconnected.
- Click activates the row; double-click on the visible title can start rename only when the row is already active and the target is specifically the title.
- Context menu, pin, archive, subagent toggle, and badge buttons must stop propagation so they do not also navigate.
- Hover/focus action slots should be stable. Reveal action buttons with opacity and pointer-events changes rather than inserting new layout that shifts the title.
- Keep a small minimum width for the action/status slot so status icons, archive confirm, and hover controls do not resize the row.
- Use a fade mask at the trailing edge of long titles when hover actions overlap; do not wrap task titles inside dense navigation.

Task status should be derived from runtime state, not only from the last message:

- A system-level runtime error maps to an error status even if the last transcript item is ordinary text.
- A pending or active response maps to loading/running status.
- A `needs_resume` conversation is idle unless the runtime is actively reconnecting, in which case it should show loading.
- A visible system-error item in the latest turn should map to row error.
- Pending worktrees map queued/creating to loading, failed to error, and other phases to idle.
- Remote/cloud rows should use their own status display instead of pretending every remote task is a local thread.
- Unread state should be separate from running/error state. A row can be both unread and failed, or unread and awaiting response.

Awaiting-human chips should be explicit:

- If the current pending request is an approval, show an "Awaiting approval" chip.
- If the current pending request is user input, show an "Awaiting response" chip.
- If a child/subagent has a pending approval, let the parent row also surface the approval chip so the user does not miss a blocker hidden under a collapsed child.
- These chips should be compact pill labels, not badges with unexplained icons.
- If a row is grouped or pinned and metadata is hidden, the awaiting chip can replace secondary metadata rather than competing with it.

Subscription and ownership indicators should explain stream role:

- Use distinct indicator states for active owner, follower/mirror, inactive subscribed, needs-resume, and read-only snapshot.
- Give every dot an accessible label and tooltip such as "Subscribed: active", "Subscribed: follower", "Subscribed: idle", "Needs resume", or "Read-only snapshot."
- Treat needs-resume as a first-class state, not a generic error dot.
- In development or diagnostic builds, let a context-menu toggle show/hide active-status dots, but keep production state signals consistent by default.

Environment badges should carry execution context:

- Distinguish worktree, cloud task, remote, remote worktree, grouped local project, and projectless chat.
- Environment icons should have tooltips or hover-card rows that explain the environment label, not only an icon.
- Remote and remote-worktree icons should be host-aware; local worktree icons should not imply cloud or remote execution.
- While a pending worktree is queued or creating, pulse the worktree environment icon so the row reads as an in-progress resource.
- In grouped project rows, hide redundant project metadata but keep enough environment state to distinguish local project work from remote/cloud work.

Hover cards should be deferred and structured:

- Defer mounting/fetching expensive hover content until the card opens.
- Keep hover-card max width bounded to the viewport, around the smaller of a fixed readable width and available screen width.
- The hover card should include thread title, project/workspace label, environment rows, branch rows, and automation rows when present.
- Derive the project label from workspace path or explicit project metadata; projectless chats should use a neutral "Chat" style fallback instead of a fake folder.
- Branch details should be fetched only when hover opens and only when a local branch comparison is relevant.
- If the stored chat branch differs from the currently checked-out branch, show both a tooltip explanation and a warning row that says sending a message will update the chat branch.
- Automation/heartbeat rows should show the automation icon plus the next-run tooltip when available.

Inline archive needs a two-step row-level confirmation:

- The default archive affordance should be icon-only, revealed on hover/focus, with an accessible label such as "Archive chat."
- First click enters a confirm state inside the same row rather than immediately hiding the row.
- The confirm button should use destructive styling and a direct label such as "Confirm."
- While confirm is active, keep the action slot fully visible so the user can complete or abandon the action without hunting for a moved button.
- If external archive handling exists, call the supplied archive-start/success/error hooks; otherwise keep local archived state until success or rollback.
- On local archive success, remove the row from active navigation and show a toast that explains where archived chats live. Desktop can link to settings; extension hosts can point to the `.codex` folder.
- On archive failure, restore the row and show a specific "Failed to archive conversation" style message.
- If an attached heartbeat automation exists, open a separate confirmation dialog because archiving may remove or affect a durable scheduled behavior.

Pin and membership controls should be row-local but organization-safe:

- Pin/unpin controls can appear as hover/focus actions on the leading side when the row belongs to a pinnable collection.
- The same pin action should be available from the row context menu and from custom-section membership menus.
- Pinning a pending worktree should store pending-worktree pin state by pending ID, not by eventual conversation ID.
- Pinning a real conversation should store the conversation/thread ID and reconcile with custom sections according to the product's exclusivity rule.
- The row should not navigate when the user clicks pin, unpin, archive, or a section-membership control.

Pending worktree rows are resources before they are chats:

- Use the pending worktree ID as the route and row key until a conversation ID exists.
- Title failed pending rows as "Worktree init failed" or equivalent rather than leaving the stale intended label as the primary status.
- Show created time as row metadata so the user can sort/recognize old failed setup attempts.
- Hover-card metadata should include source branch when known and worktree path information.
- Click should open the worktree setup route or call a supplied activation callback, not pretend a normal chat exists.
- Context menu should allow pin/unpin and rename for all pending rows, but archive/dismiss only for failed rows where canceling setup is meaningful.
- Archive/cancel of a failed pending worktree should call the pending-worktree cancellation path and then refresh the sidebar state.

Remote and cloud rows should be narrower than local rows:

- Remote rows can expose pin/unpin, unread/read state, remote status, environment icon, hover metadata, and optional archive/menu actions.
- Do not show local-only actions such as open local folder, copy working directory, fork into local/worktree, or mini-window unless the runtime can actually perform them.
- Remote row selection should route to the remote task/conversation path using the typed remote key.
- If a remote row has no local host ID, do not render local host diagnostics or folder actions.

Subagent rows need hierarchy cues:

- Child rows should be indented relative to their parent and can use a lower-opacity style when they are closed/completed.
- A child row title should include the child title plus agent nickname when available.
- Remove a leading `@` from agent nicknames before displaying the bracketed name so the row does not look like a command mention.
- Parent rows with child agents should expose an expand/collapse affordance labeled "Expand agent chats" or "Collapse agent chats."
- The expand affordance should reveal on hover/focus and should not activate the parent row.
- Closed child rows should be hidden under per-parent Show more/Show less controls when there are active children or when the list is capped.
- If a child is currently selected, force it visible even if the parent would normally hide closed children.

Task rows should carry safe data attributes for automation and tests:

- Include active state, host ID, typed row kind, row ID, pinned state, and visible title where appropriate.
- Keep sensitive content out of diagnostic attributes; titles may still be private, so avoid adding prompts, paths, or raw tool output.
- Use typed kinds such as local, remote, and pending-worktree so test automation and context menus do not guess from ID shape.

The task-row rule: every row should answer ownership, attention, environment, state, and next action without forcing the user to open the transcript. It is the bridge between inbox navigation and live supervision.

## Assistant Answer Rendering And Markdown UX

The assistant answer is the durable work product most users come back to. Render it as a readable artifact, not as a raw stream dump and not as the same surface as hidden reasoning, tool output, or system status.

Answer-body rendering should support:

- Markdown prose.
- Headings, lists, ordered steps, block quotes, inline code, fenced code, links, and tables.
- Generated resources or end artifacts adjacent to the answer when they are part of the completed result.
- Search-unit wrapping so transcript find can target the answer body.
- Copy/export scopes that distinguish visible answer text from full transcript export.

Markdown typography rules:

- Keep headings compact inside the transcript; do not use hero-scale headings inside chat.
- Use readable paragraph rhythm, but keep dense coding answers scannable.
- Keep list indentation stable and avoid layout shifts while streaming.
- Preserve whitespace in code blocks and command snippets.
- Let wide code blocks and tables scroll or wrap inside their own bounds instead of widening the transcript.
- Keep long URLs, paths, stack traces, and identifiers from overflowing the message column.
- Do not translate or rewrite user prompts, assistant text, code, diffs, shell output, or file content during localization.

Streaming behavior should make the partial answer readable without implying completion:

- Render partial Markdown progressively where possible.
- Avoid showing an empty assistant bubble when there is no meaningful text yet; use thinking/progress rows for waiting states.
- Do not expose copy/rating/fork actions until there is a meaningful answer boundary or copyable text.
- Keep generated images, diffs, and end resources from jumping above the answer unless they are explicitly the primary result.
- Preserve scroll position unless the user is already near the bottom.

Compact and prose-focused surfaces may hide heavy code blocks, but only with an alternate inspection path:

- Hide code blocks in plan/prose modes only when the full content is available through a plan export, file/diff panel, transcript expansion, or copy/export path.
- Never hide the only actionable code or command without a visible disclosure.
- Do not summarize away line numbers, filenames, command names, error names, or URLs that the user needs for follow-up action.
- Keep search aware of hidden or collapsed answer content.

Link handling inside assistant Markdown should be deliberate:

- Normalize `www.` links before opening.
- Offer an in-app browser action when the app has one.
- Offer an external browser action with clear boundary copy.
- Offer copy link as a fallback.
- Use host-mediated opening for desktop shells instead of letting a raw anchor replace the app route.
- Preserve the originating thread and scroll position when a link opens a side panel or browser.
- Do not log full private URLs, OAuth URLs, local paths, or query strings in ordinary telemetry.

Code-block and table affordances should be quiet but complete:

- Provide per-block copy where supported.
- Preserve exact text for copy, including indentation and trailing newlines when meaningful.
- Use syntax highlighting only when it improves reading and does not break selection/copy.
- Keep code block labels, language tags, and file names visible when available.
- Make table overflow horizontal and keyboard-scrollable if it cannot fit.
- Avoid wrapping a code block in a nested card unless the surrounding design system already uses framed code surfaces.

Search and export boundaries:

- Wrap assistant answers in stable search-unit keys.
- If search hits collapsed or virtualized content, reveal or scroll before claiming no result.
- Copy response should copy only the visible assistant answer text.
- Copy conversation as Markdown should include the transcript according to the product's export rules.
- Ratings, analytics, and debug events should not include raw answer text unless the user explicitly submits feedback under a separate privacy contract.

Accessibility requirements:

- The answer body should preserve semantic heading/list/table/code structure.
- Links need accessible names that match visible text or destination meaning.
- Code-copy buttons need labels such as "Copy code" rather than unnamed icons.
- Hover-only actions must also appear on keyboard focus.
- Streaming updates should not spam screen readers; use status regions only for meaningful lifecycle state.
- Collapsed or hidden answer sections should expose `aria-expanded` where the user can toggle them.

The clean-room rule: treat assistant answers as readable artifacts with Markdown typography, bounded rich content, safe link menus, visible copy/export boundaries, source citations, search participation, and streaming/completed distinctions.

## Message Actions, Ratings, Forks, And Citations

Assistant message actions should be available but visually quiet. high-quality agentic behavior hides secondary actions until hover or keyboard focus, while preserving accessibility through real buttons and labels.

An assistant message action row should support:

- Copy response.
- Positive rating.
- Negative rating.
- Fork conversation from this point.
- Auto-review statistics, when present.
- Sent timestamp, when present.

Rules:

- Do not make these actions permanently loud on every message by default.
- Reveal them on hover and focus-within.
- Allow an explicit always-visible mode for touch, accessibility, debugging, or narrow layouts.
- Use icon-only controls only when each control has a tooltip and an `aria-label`.
- Rating buttons must expose selected state with `aria-pressed`.
- Fork must be tied to a concrete message boundary, not a vague "duplicate chat" action.
- Keep action order stable: copy, rating controls, fork, auto-review stats, then timestamp. Reordering per message makes repeated review work harder.
- If the row is not always visible, hide it visually with an opacity transition that reveals on hover and focus-within; keyboard users should still be able to discover controls by tabbing.

Forking is a core agentic HCI feature. It lets a human branch from a promising answer without destroying the original work. A strong implementation should record the fork source message, preserve context up to that point, and visually return the user to a live composer in the forked thread.

The action row should render only when at least one primary action or statistic is meaningful. If there is no copyable text, no rating context, no fork handler, and no auto-review stats, omit the row entirely. Timestamp alone should not create an action rail; it should piggyback quietly when the row already exists. Empty action rails create noise and misleading affordances.

Action-row gating should be literal:

- Trim copy text before deciding whether copy exists; whitespace-only answer text should not create a copy button.
- Rating controls exist only when the renderer has a rating event context with durable thread and turn identity.
- Fork exists only when a fork callback exists for the assistant message boundary.
- Auto-review stats exist only when a completed answer has review metadata.
- Sent timestamp is rendered only inside an already-meaningful action row; it is not part of the row-existence predicate.
- An always-visible action mode should remove the row opacity hiding, but timestamp can still remain secondary and reveal only on row hover/focus.
- Keep row height compact and stable; adding rating, fork, stats, or timestamp should not change the answer text layout.

Copy response behavior:

- Only show copy when assistant text is non-empty after trimming.
- Copy exactly the user-visible assistant text, not hidden reasoning or tool metadata.
- Use an icon-only copy button with tooltip and accessible label.
- Avoid replacing the message with a copied state; keep feedback local to the button or a toast.

Ratings should be two separate actions:

- Good response.
- Bad response.

Each rating button should:

- Use `aria-pressed` for selected state.
- Stop event propagation so rating does not open/collapse the message.
- Swap selected and unselected icon states.
- Send a rating event only when the user changes to a new rating.
- Keep the selected rating visible after click.
- Use plain labels such as "Good response" and "Bad response" for both tooltip and aria label.
- Submit only the rating event metadata needed for analytics, such as thread ID, turn ID, rating, and created timestamp. Do not send answer text, tool output, or prompt content through the lightweight rating event.
- Treat rating telemetry failure as non-blocking: log or report the failure safely, but do not punish the user by clearing the selected thumb.

Rating state should feel immediate even if telemetry is best-effort:

- Keep selected rating in local UI state as soon as the user clicks.
- Do not send a second rating event when the user clicks the already-selected thumb.
- Use the same plain label for tooltip and accessible name: "Good response" or "Bad response".
- Use the same icon asset for both directions where possible, rotating the negative thumb instead of loading a visually inconsistent second icon.
- Send only `thread_id`, `turn_id`, `rating`, and a current created timestamp in the lightweight analytics event.
- On rating-submit failure, log safe metadata such as the rating value and keep the error object in sensitive diagnostics.
- Do not show a failure toast for a lightweight rating failure; the user was giving a quick signal, not performing a blocking operation.

Do not ask for written feedback as the first step. The thumb action should be lightweight. If the product later opens a detailed feedback dialog, do it as a follow-up, not as a blocker before the rating is recorded.

Fork action behavior:

- Show a fork tooltip.
- Use an accessible label like "Fork from this point".
- Stop event propagation.
- Disable or omit while the message or turn is still in progress.
- Fork from the exact assistant message boundary.
- Preserve the source conversation, turn/message ID, cwd, host, model/mode context, and relevant attachments up to that point.

Forking from a message differs from forking from a thread header. Header fork means "branch the whole current conversation state"; message fork means "branch from this exact answer boundary." The UI copy should make that distinction visible.

Auto-review statistics belong in the action row only when they summarize the completed answer. They should be compact and secondary. A score or count should not visually outrank copy, rating, or fork.

Auto-review stats should open as a constrained tooltip, not a transcript block:

- Icon button with accessible label such as "Auto-review stats".
- Tooltip title.
- Accepted command count.
- Rejected command count.
- Total elapsed review time.
- Command history with decision, command text, and per-command duration.
- Millisecond formatting for sub-second durations and compact seconds otherwise.
- Width constrained to the viewport so long commands wrap instead of overflowing.
- Put accepted, rejected, and total duration in a compact two-column label/value grid.
- Render command history as rows with decision, monospace command text, and duration. The command column should be minmaxed and wrap, because commands can be long and should not overflow the tooltip.
- Keep the stats trigger icon-only and secondary; it is audit metadata, not a primary transcript action.

Timestamp behavior:

- Show timestamp only when a sent timestamp exists.
- Reveal it with the action row on hover/focus.
- Treat it as secondary metadata; timestamp alone should not cause the action row to appear.
- Keep it visually secondary.
- Use a relative or compact display in the row.
- Provide exact date/time in a tooltip or accessible label when available.

Do not show timestamps on every intermediate tool row by default. The message timestamp answers "when was this answer sent?", not "when did every protocol event occur?"

Citations should use collapsible evidence disclosure:

- Show a compact citation count by default.
- Expand into a list of source entries.
- Include path, line or line range, and a short note when available.
- Make every citation clickable into the side panel or file viewer.
- Truncate long notes after a couple of lines.
- Hide the whole citation component when there are no usable source entries.

Automation and generated-action citations should be rendered as product artifacts:

- If the assistant answer already ends in normal prose, append compact inline action citation markers to the answer so they read as references attached to the sentence.
- If the answer content is empty or already marker-heavy, render action citations as separate compact chips below the answer instead of creating broken inline syntax.
- Each action citation should resolve against the stored automation/action result, not against the rendered text alone, so copy/export and click behavior stay stable.
- The renderer should provide custom marker components for supported citation kinds rather than letting raw marker syntax leak into Markdown.
- Inline citation injection should trim only trailing whitespace; it must not rewrite the assistant's answer body or move citations into hidden metadata.
- Action citations should be visible before the secondary action rail, because they are part of the answer evidence rather than feedback controls.

Citation filtering and normalization rules:

- Ignore entries with blank paths.
- Trim paths before display.
- Prefer the current host's workspace root for relative source links.
- Fall back to the default workspace root when host-specific root is unavailable.
- For memory citations, resolve relative paths against the host workspace's `memories` area rather than treating them as arbitrary project files.
- Treat absolute paths as absolute references.
- For one-line citations, say "line N".
- For ranges, say "lines A-B".
- Use the basename/path label that is useful for scanning, but keep the full path in tooltip text.

Memory citation root resolution should be deterministic:

- Prefer the current host's workspace root when resolving memory citation paths.
- Fall back to the default/local workspace root only when the current host root is missing.
- Append `memories` to the chosen root before resolving relative memory citation paths.
- If the citation path is absolute, treat it as an absolute source reference and avoid adding a cwd.
- If the citation path is relative and a memories root exists, use that root as cwd and open the relative path from there.
- Use the full original citation path as tooltip text even when the visible path is shortened or normalized.
- Key citation rows by path, start line, end line, and row index so duplicate line references remain distinct in the list.

File citation markers need a lossless parsing layer:

- Parse the original marker text, character index, path, start line, and optional end line before rewriting display text.
- Decode URI-escaped paths when possible, but fall back to the original path if decoding fails.
- Validate ordinary marker paths against the product's source-path rules.
- Allow an explicit file-prefixed marker path to bypass normal path validation when the marker format is intentionally carrying a file reference.
- Rewrite markers into compact `path:line` or `path:start-end` labels for display and copy.
- For a single-line citation on line 1, display just the path when that is the more readable label.
- Preserve the full original marker so copy/export/recovery can reconstruct or audit what was generated.
- Use stable short hashes for citation IDs so React keys, telemetry IDs, and disclosure state do not change when the row re-renders.

Citation labels should preserve domain casing:

- Keep common acronyms uppercase, including API, CI, CLI, CPU, GPU, LLM, MCP, PDF, PR, SQL, UI, and URL.
- Preserve plural acronym forms such as PRs.
- Preserve known product, protocol, or library casing from the target product's own domain dictionary.
- In title-style labels, keep small connecting words such as and, or, to, up, and with lowercase after the first word.
- Replace underscores and hyphens with spaces for human-readable labels, but do not mutate the actual source path.

The citation disclosure should use a native or equivalent details/summary pattern:

- Summary row with chevron.
- Chevron rotates on open.
- Count pluralization.
- Ordered list of evidence entries.
- Clickable row for each entry.
- Each clickable citation row should have an aria label that combines action, path, and line label, for example "Open path, line N".
- Use the full source path as tooltip text even when the visible row truncates to fit.
- Hover/focus background for rows.
- Path plus line label on the first line.
- Optional note on the second line.
- Suppress the note line entirely when the note is empty after trimming.

Memory citation disclosure details should preserve provenance without crowding the answer:

- Drop blank or whitespace-only citation paths before counting, so the collapsed summary never promises evidence rows that cannot open.
- Count label should be pluralized directly in the summary, for example "1 memory citation" versus "N memory citations".
- Hide the browser's default disclosure marker and provide a small chevron that rotates with the native open state.
- Render the expanded evidence as an ordered list of compact clickable rows, not as full prose paragraphs.
- Build each row's open target from the original path plus line start and optional line end, while resolving relative memory paths against the selected memories root.
- If the visible path is shortened or normalized, preserve the original path in tooltip text and in the open target.
- Make the row aria label action-oriented, combining "Open", the displayed path, and the computed line label.
- Clamp notes to two lines and omit the note row entirely when the trimmed note is empty.
- Key rows by path, line start, line end, and list index so duplicate citations remain independently clickable.
- Keep memory citations visually below the answer body but above feedback actions; they are evidence for the response, not post-answer chrome.

Memory citations deserve special care because they explain personalization. They should answer "which remembered source affected this answer?" without exposing unrelated memory content. Keep the note short, source-linked, and user-openable.

The important HCI distinction is that citations are not decorations. They are provenance controls. The user should be able to move from answer to evidence without copying a path manually.

## Attachment And Context Tray

The composer is a cockpit partly because every attached piece of context becomes visible before submit. Hidden context is dangerous in an agent UI; the user needs to know what the agent will see.

The attachment tray should render every non-text context item as a visible, removable chip or tile:

- Images.
- Files.
- Added context files.
- Selected text snippets.
- Browser comments or annotations.
- Diff comments.
- Review findings.
- Pull request checks.
- Prior conversation context.

Image attachments need:

- Thumbnail preview when supported.
- Filename.
- Uploading/loading state.
- Remove action.
- Optional click-to-preview behavior.

File attachments need:

- Filename.
- Optional line info or selection range.
- Click-to-open behavior.
- Remove action.

Aggregated context needs count chips:

- Browser annotation count.
- Diff comment count.
- Selected text count.
- Failing check count.
- Review finding count.

Prior conversation context should be shown as its own chip. Treating it as a first-class attachment prevents the user from forgetting that old thread content is being sent into the next request.

Submit should never silently include hidden context. A user should be able to inspect the composer and predict exactly what context is attached.

Selected text should have an inline acquisition affordance:

- When the user selects text in a readable surface, show a compact anchored overlay near the selection.
- The overlay action should say "Add to chat" instead of generic "Attach" copy.
- Use an icon plus text button, not only a floating icon, because selection capture is not yet universal muscle memory.
- Wrap the button in a pointer-enabled pill so it can float over otherwise pointer-inert or transcript surfaces.
- Use `onMouseDown`/press prevention so clicking the overlay does not clear the selected text before the app captures it.
- The overlay should call the same selected-text attachment path as any other source; after capture, the composer chip is the durable visible contract.
- The selected-text chip should show a localized selection count rather than the full quoted text, keeping the composer compact.
- The chip needs one remove action that clears all selected-text snippets from the draft.
- The remove action needs an explicit aria label such as "Remove selected text attachment".

## Attachment Pill And Visual Evidence UX

The attachment tray is the user's last chance to verify the context going into the next turn. It should be visual, removable, and type-specific.

Represent each attachment as a stable chip or tile:

- Image attachments render as thumbnails with upload pending state, remove action, and optional full preview.
- File attachments show filename plus line or range metadata when available.
- Newly added local files and referenced files use the same row grammar so users do not have to learn two attachment styles.
- Local file chips should be suppressed or converted before a remote/cloud submission when the target cannot access local paths; visible chips must represent context the agent can actually receive.
- Prior-conversation context appears as a "Previous context" pill with a remove action.
- Browser/PDF annotations summarize as annotation counts.
- Diff comments summarize as comment counts.
- Mixed annotation/comment groups should show both counts.
- Selected text should show a selection-count pill.
- Failing PR checks should show a failing-check count pill.
- Review findings should show a finding-count pill.

Attachment tray ordering should make the highest-risk context visible first:

- Image thumbnails first, because images are large, lossy, and easy to attach accidentally.
- Prior-conversation context next, because it silently changes the agent's prompt surface.
- Browser/PDF annotations and diff comments before compact text counts such as selected text, failing checks, and review findings.
- File attachments and added local files after the context-count pills, using the same chip component and line metadata.
- Every removable aggregate pill needs a type-specific aria label, not a generic remove label.
- File and added-file chips should call the same open-file path when clicked; removable state should not remove the open affordance.

Comment and annotation evidence should be inspectable without flooding the transcript:

- Count pills may stay compact, but hovering or focusing should reveal a bounded popover with the actual comments.
- PDF annotation screenshots should be labeled "PDF annotation attached".
- Browser region screenshots should be labeled "Selected region attached".
- Diff comment popovers should show path, side, and line range before the body.
- Use short side labels such as "L" and "R" for diff comments, but keep the path and line range visible so the label is meaningful.
- When a diff comment path can be opened, the path in the popover should be a side-panel-aware file citation.
- Preserve user-entered line breaks in comment bodies with pre-wrap behavior.

Sent user messages should preserve the evidence, not only the submitted text. Render attached files/images above the message, render comment and annotation summaries near the message, keep popover detail available after submit, and keep parent-thread context visible in forked or child-agent conversations.

For images, use a small thumbnail as the timeline artifact and a modal/dialog preview for inspection. Loading thumbnails need an accessible loading label. Failed thumbnails should fail quietly if the asset is unavailable, but the app should avoid showing broken image chrome.

Image preview behavior should avoid nested preview traps:

- Enable click-to-preview from normal composer and transcript surfaces.
- Disable nested thumbnail preview inside routes or panels that are already image/artifact preview surfaces.
- Keep upload-pending thumbnails visible but clearly loading, because the user needs to know why submit may be blocked.
- Removal should target the attachment ID, not array position, so reordering or concurrent uploads do not remove the wrong image.
- If the selected model cannot accept images, show a specific model-unsupported toast and block submit with durable composer copy; throttle repeated toasts so every hover/click/key retry does not spam the user.
- If an image upload fails, show a scoped failure toast and remove or mark only that failed attachment. Do not leave an inert broken chip that still appears to be part of the next prompt.

Generated images follow the same rule in reverse: show the completed image inline as an output, make it keyboard-focusable, and open a larger preview with a clear close label and a downloadable/openable source when available.

## Image, Thumbnail, And Visual Preview UX

Images are evidence in agentic work. They can be user attachments, browser screenshots, generated outputs, PDF crops, remote task assets, diff preview assets, or artifact previews. Treat them as inspectable visual objects with loading, failure, keyboard, and privacy states.

Thumbnail rules:

- Use fixed thumbnail dimensions so loading images do not shift message layout.
- Use object-contain behavior so screenshots and generated images are not cropped in misleading ways.
- Give each image a useful alt label, such as user attachment or generated image number.
- Show a loading placeholder with an accessible loading label while the asset URL is resolving.
- If a remote image fails to load, avoid rendering broken browser image chrome.
- Retry or refetch when the rendered image emits an error if the backing asset system supports it.
- Use `no-referrer` or equivalent for remote image display unless the product explicitly requires referrers.
- Revoke blob URLs created from temporary downloads when the image changes or unmounts.
- Preserve image width, height, byte size, filename fallback, and uploaded asset pointer metadata after upload so downstream transcript rows, previews, and remote runs do not have to rediscover visual facts from pixels.

Preview-dialog rules:

- The thumbnail should be a keyboard-focusable button or equivalent trigger.
- Enter and Space should open the preview when focus is on a thumbnail.
- The preview dialog needs an accessible title such as image preview.
- Close must have a clear accessible label.
- Clicking the dark dismiss area should close only when the click target is the dismiss area, not when the user interacts with controls.
- Provide download/open action when the source is available and policy allows it.
- If the source is a data URL, convert it to a temporary object URL for download rather than navigating the app route.
- Reset zoom when closing and reopening unless the product intentionally persists per-image zoom.
- Respect viewport bounds and use full-screen or near-full-screen layout for detailed inspection.

Zoom behavior:

- Include zoom in and zoom out controls.
- Disable zoom controls at min/max zoom.
- Show current zoom as a percentage.
- Scale based on measured natural image dimensions and preview container size.
- Recompute layout with ResizeObserver or equivalent when the dialog or viewport changes.
- Keep zoom controls outside the image hit target so panning/click-to-close does not accidentally trigger controls.

Generated image behavior:

- Give generated images stable human labels, such as Generated image 1.
- Show pending generated-image placeholders while generation is in progress.
- Show completed generated images inline only when not already represented by a richer end resource.
- Make completed images keyboard-openable.
- Use the same preview dialog contract as user image attachments.
- Keep generated-image preview tied to the originating conversation so downloads and telemetry have the correct scope.

Remote image attachment behavior:

- Normalize remote asset pointers before fetching.
- Fetch a temporary download URL before fetching bytes when the backend requires it.
- Render a small fixed thumbnail while retaining original width/height metadata when available.
- Use no-referrer loading for both thumbnail and preview.
- Avoid showing a broken thumbnail on error; either suppress it or show a deliberate unavailable state.
- Refetch on image error only in a bounded way so one broken asset does not loop forever.

Privacy boundaries:

- Browser screenshots, screen captures, image attachments, and PDF crops can contain sensitive visual data.
- Do not put raw image URLs, temporary download URLs, screenshot pixels, or OCR text into ordinary telemetry.
- Copy/export should disclose whether image handles or thumbnails are included.
- If images are uploaded for cloud or remote runs, show upload pending/error state before submit.
- If the selected model or route cannot accept images, block submission with a specific reason instead of dropping the image.
- Data-URL handling should validate structure, MIME type, payload presence, and decode mode before upload; malformed image data should fail as an attachment error, not as a mysterious submit failure.
- Finalizing an uploaded image can have its own diagnostic failure path, but the user-facing attachment state should reflect whether the image is actually usable for submit.

The HCI standard: every image should have a small stable representation in the transcript and a larger accessible inspection path. Loading, failure, zoom, download, and privacy behavior must be explicit enough that visual evidence does not become a fragile black box.

## Shell And Terminal Blocks

Shell output is one of the most important trust surfaces in a coding-agent app. It must be compact, copyable, collapsible, and inspectable.

A shell block should expose:

- The command line.
- Current working directory, at least in a tooltip or secondary metadata row.
- Output.
- Exit/error status when available.
- Copy command.
- Copy output.
- Copy combined shell contents.
- Collapse and expand.

Embedded shell output inside a turn should stay bounded. high-quality agentic output uses a fixed-height scroll area with a fade mask so the user can tell more content exists without flooding the transcript.

Command text should be cleaned for display:

- Strip common shell-launch wrappers such as `zsh -lc`, `/bin/zsh -lc`, `bash -lc`, or `/bin/bash -lc` when they only wrap the real command.
- Keep the actual command text available for copy after wrapper stripping.
- Prefix embedded command display with a prompt marker such as `$ `, but do not include that marker in the copied command.
- Treat command text as preformatted terminal text, not Markdown.

Default shell blocks should have a header. The header should carry cwd metadata, copy controls, and collapse controls. The output pane should animate open and closed enough to preserve spatial orientation, but not so much that it slows down dense transcripts.

Default shell-block header behavior:

- Show the shell kind label, for example "Shell", in the header.
- Put cwd behind a small disabled metadata icon with a tooltip that labels `cwd` and shows the full path in monospace.
- Use a copy-contents icon button that switches to copied feedback after success.
- Use a separate expand/collapse icon button with truthful tooltip copy.
- Keep header controls on the right and prevent them from changing the command/output scroll position.

Embedded shell body behavior:

- Make the visible command row keyboard focusable with `role=button` and `tabIndex=0` when clicking it performs an action.
- Reveal "Copy command" only on hover/focus of the command row, while preserving the row width when the control appears.
- Reveal "Copy output" only on hover/focus of the output group.
- Keep output scrollable in both axes, with `whitespace: pre`, editor font, and a maximum height around 140px.
- Add top and bottom fade overlays only when the output is actually scrollable in that direction.
- Auto-scroll to bottom only for in-progress commands whose type benefits from live output following; do not yank completed output while the user is reading.

Inline exec rows should optimize for summary-first inspection:

- Default state should be collapsed unless the command is actively running and the surrounding detail level calls for expansion.
- The header should be a compact clickable row with a command/status summary, optional icon, elapsed timer, and chevron.
- The chevron should stay quiet until hover, then rotate when expanded.
- The command body should animate height and opacity, with overflow hidden while closed.
- Set pointer events to none on the collapsed body so hidden terminal buttons and selectable text cannot steal input.
- Mark collapsed command bodies as skipped for thread-find indexing; searching should hit the visible summary or expanded output, not invisible terminal content.
- Auto-scroll command output only while the command is in progress and the row is expanded enough to show the output.
- Keep the output footer visible in the expanded block, with in-progress, success, exit-code, and interrupted status.
- Use tabular elapsed timers so running-command headers do not jitter as seconds change.
- Default expansion should be possible for active shell commands, but completed historical commands should not all open by default.
- If a command continues as a background terminal after the turn stops being active, summarize it as background-running rather than ordinary in-progress transcript work.
- If a command has a `processId` after completion, distinguish finished-background-terminal state from an ordinary synchronous command.

Command summaries should describe intent, not just process state:

- Search commands should say `Searching for {query}` or `Searched for {query}`, optionally scoped to `in {path}`.
- File-listing commands should say `Listing files` or `Listed files`, optionally scoped to a path.
- File reads should render as `Read {path}` only after the read is finished; do not flash a finished-looking read label while the command is still running.
- Skill-definition reads should name the skill, with simpler prose in low-detail modes and technical labeling in detailed modes.
- Unclassified active commands should fall back to `Running command for {elapsed}`.
- Completed unclassified commands should use `Ran command`, or `Ran {command}` when the command text is safe and useful.
- Interrupted commands should say `Stopped command` or `Stopped {command}`, not `Failed`, because interruption can be user-directed.
- If a command is recognized as a skill script, summarize it as `script {fileName} from {skillName} skill` rather than exposing only a raw shell invocation.

Exec footers should be small but explicit:

- In-progress footers may reserve the footer slot without adding misleading status text.
- Interrupted commands should show "Stopped" on the right.
- Successful commands should show a check icon and "Success."
- Failed commands should show "Exit code {code}."
- Missing exit code should be represented as "unknown" rather than an empty footer.

Background-terminal summaries should be lifecycle-specific:

- When a command continues after the turn, say `Started background terminal` or `Started background terminal with {command}`.
- When the background terminal is a skill script, name the script file and skill.
- When the background command later finishes, say `Background terminal finished` or `Ran {command}` depending on whether command text is available.
- When the background command is interrupted, say `Background terminal stopped` or `Background terminal stopped with {command}`.
- Keep background-terminal text in the subdued description style but make it brighten on hover so the row remains discoverable.

Copy granularity matters:

- Copy command when the user wants to rerun it.
- Copy output when the user wants to debug or share results.
- Copy combined contents when the user wants an audit snippet.

Avoid raw terminal dumps as the main transcript layout. The terminal can be full fidelity in a bottom panel, but timeline shell cards should summarize and bound.

## Background Terminal Supervision UX

Long-running terminal processes are different from ordinary shell-command output. When a turn ends but a process keeps running, the UI should surface that process as live operational state near the composer, not bury it inside old transcript output.

Background terminal detection should be conservative:

- Scan previous turns for command-execution items still marked in progress.
- Ignore the current in-progress turn; its active command belongs in the normal live turn UI.
- Ignore commands that were explicitly interrupted.
- Track terminal ID, command text, cwd, process ID, and a preview line.
- Build the preview line from the last non-empty line of aggregated output.
- Return no panel when there are no background terminals.

The above-composer background-terminal card should be a collapsible blocker-adjacent panel:

- Collapsed summary: "Running N terminal(s)".
- Use a terminal/process icon in the summary.
- Keep the panel near queued follow-ups and latest-turn preview because it affects whether the next agent action can proceed safely.
- Use shared collapse/expand affordances with explicit labels: "Expand running terminals details" and "Collapse running terminals details".
- Expanded body should list each terminal in a compact vertical stack.
- Use bounded detail rows rather than embedding full terminal output.

The stop action needs to be global and explicit:

- Header action: "Stop" with aria-label "Stop".
- Tooltip: "Stop background terminals".
- Show loading state while cleanup is in progress.
- Disable duplicate cleanup while a cleanup request is already running.
- If cleanup fails, show a toast such as "Unable to stop background terminals".
- Do not let a failed cleanup silently remove the panel; keep terminals visible until the backend confirms they stopped.

Each terminal row should be inspectable but compact:

- Title line is the command, monospace, truncated in the row.
- Meta line is the last output preview line when one exists.
- Tooltip/popover contains command plus preview in a bounded monospace scroll area.
- Disable the tooltip when both command and preview are empty.
- Use `break-all` and `whitespace-pre-wrap` behavior so long commands and paths remain inspectable without overflowing the viewport.
- Cap the tooltip around a modest height and width, for example `max-h-40` and `max-w-[36rem]`.

Transcript summaries should distinguish background processes from completed command cards:

- "Started background terminal".
- "Started background terminal with {command}".
- "Started background terminal running {fileName} from {skillName} skill".
- "Background terminal finished".
- "Background terminal finished running {fileName} from {skillName} skill".
- "Background terminal stopped".
- "Background terminal stopped with {command}".
- "Ran {command}" for a background terminal that finished normally and has useful command text.

This distinction matters because a background terminal is an active resource leak and possible source of side effects. The user needs a single place to see and stop those processes without scrolling backward through the transcript.

## Generated Resource Cards
