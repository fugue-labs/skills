# Plans, Side Panels, Browser, Diff, Background Work, Status

## Plans And Todos

Plans and todos should be structured UI elements:

- Proposed plans are collapsible cards, not just assistant prose.
- Plan mode should be a visible mode toggle and slash command.
- "Implement this plan?" should be a request card with an affirmative option and freeform feedback path.
- Todo list card should show total task count and completed count.
- Expanded todo list should show individual tasks with completed visual state.
- Completed tasks should be visually distinct, for example a check icon and subdued/struck text.
- Todo cards should be compact by default and expandable on demand.
- The collapsed summary should distinguish "to do list created with N tasks" from "X out of N tasks completed".
- The chevron can stay quiet until hover/focus, but when expanded it should remain visible and rotated.
- Expanded task lists should be numbered, use status icons, and cap height with a scroll fade rather than pushing the transcript down indefinitely.
- Collapsed todo details should have pointer events disabled so hidden rows cannot catch clicks.

Plan summaries need their own state machine:

- While the plan is still being written, title the card "Writing plan" and run the same quiet shimmer used for live thinking states.
- After completion, retitle the card "Plan".
- Default-collapse incomplete plans, and default-collapse plan summaries in compact extension-style surfaces.
- In collapsed mode, cap the content around a fixed preview height and use a bottom fade plus an explicit "Expand plan" button.
- Provide a chevron button with "Expand plan" and "Collapse plan" accessible labels and matching tooltips.
- Only show copy, download, and open actions when the plan is completed and has non-empty content.
- Copy should copy the plan markdown exactly.
- Download should save a markdown file named `PLAN.md`.
- Open should launch a separate plan-summary surface with the plan content and conversation ID.
- In prose-focused transcript modes, hide noisy plan code blocks without removing the underlying plan content from copy/open/export actions.
- Track the completed-step count and the first incomplete step separately. When the current active/incomplete step changes, scroll that step into view smoothly and center it within the bounded plan body.
- The plan body should animate between measured expanded height and collapsed preview height. A mature implementation can use a roughly 320px collapsed preview with a bottom fade and an explicit "Expand plan" button.
- While the plan is incomplete, render the Markdown with an indexed/faded treatment so the user understands it is still being written. Completed plans should render without that in-progress fade.
- Copy, download, and open controls should be gated by both completion and non-empty trimmed content. Do not show a dead copy/download action for a streaming empty plan.
- Extension or compact surfaces may suppress download/copy/open actions, but the plan content should remain renderable and expandable.

The standalone plan-summary surface should be a focused reader, not another chat:

- Require route state with both `planContent` and `conversationId`.
- If either value is missing, render a plan-card skeleton instead of a broken blank page.
- Render the plan by reusing the same plan-summary item renderer, so copy/download/body formatting match the transcript card.
- Wrap the plan content as a completed assistant-message item with null sent timestamp rather than inventing a new event type.
- Disable the nested Open action inside the standalone page so the page cannot recursively open itself.
- Use an internally scrolling content area with normal panel padding.
- Keep the original conversation ID attached so plan actions that need conversation context still know their owner.
- Do not show composer, timeline controls, or unrelated thread chrome on the standalone plan reader; the point is concentrated inspection of the plan artifact.

Todo list details should animate like a transcript disclosure, not like a modal:

- Compute total tasks from the plan array and completed tasks by counting `completed` statuses.
- Use a created-summary when zero tasks are complete and a completed-progress summary after progress begins.
- Expand/collapse the details by animating measured height and opacity rather than remounting the list abruptly.
- Disable pointer events on the collapsed detail body so hidden task rows cannot catch clicks.
- Keep the expanded task list bounded with a vertical scroll fade; A mature implementation can use a compact max height around `10rem`.
- Render each task with a status icon, a localized one-based index prefix, and line-through text only for completed tasks.
- Keep the chevron quiet until hover/focus, but make it persist and rotate while expanded.

The implement-plan request should not be a normal approval card bolted onto the transcript. Treat it as a plan-mode decision:

- Prompt: "Implement this plan?"
- Primary option: "Yes, implement this plan".
- Include an "other" freeform path for corrections or redirection.
- On the affirmative option, remove the pending implementation request, switch the conversation out of plan mode into default execution mode, and send the plan content as the next instruction.
- On freeform text, remove the pending request and send the user's trimmed feedback as the follow-up instead of executing.
- On Escape/dismiss, remove the pending request and log the dismissal; do not leave a dead blocker card in the transcript.
- Keep the decision card grammar identical to other request cards so keyboard selection, freeform entry, and dismissal semantics stay learnable.

Plan mode is an HCI contract: first align on intent, then execute.

## Side Panel And Artifacts

Do not force every artifact into the transcript. Use side panels for spatial and inspectable work:

- **Review/diff tab:** changed files, unified diff, comments, request-changes actions, open-in-editor, copy path/selection, line wrap toggle, binary-file placeholder.
- **Browser tab:** local app/browser preview, address bar, navigation, reload/stop, external open, screenshot, annotation/comment mode, find-in-page, zoom, cookies/cache controls.
- **Device toolbar:** responsive, desktop/laptop/tablet/phone presets, width/height controls, rotate, zoom, resize handles.
- **File browser:** search files, empty/loading states, add file to chat, open in app/editor.
- **Preview tabs:** images, PDFs, documents, generated artifacts, logs, or resources.

Side panels should behave like persistent workspaces, not throwaway drawers:

- The header toggle should expose pressed state, shortcut metadata, and a disabled state when the current thread cannot show a relevant panel.
- Local threads can register a right-panel outlet, tab strip, empty state, open-tab action, and close-panel action independently of the transcript.
- The empty side-panel state should be quiet and specific, for example "Nothing here yet".
- Opening a Browser tab should preserve browser conversation ID, host display name, cwd, and whether the agent is currently working.
- The open-tab control should offer only tabs that make sense for the current project state; for example, a review tab should require a git-backed context.
- Closing the side panel should not destroy the open-tab list. Reopening should be able to restore or activate a previously open tab.
- Remote and local threads can expose different panel affordances, but the user should still see a consistent toggle location and panel grammar.

Artifact summaries should create a shallow path into deeper inspection:

- Show an Artifacts section only when artifacts exist, with a count suffix.
- Label website artifacts from the URL/target when possible, otherwise fall back to "Web preview".
- Label generated image files as "Generated image 1", "Generated image 2", and so on when the raw filename is not a useful user-facing label.
- Use file-type icons for file artifacts and browser-style icons for website artifacts.
- Collapse long artifact lists behind "Show N more" and "Show less" rather than letting the summary panel become a transcript substitute.
- Clicking a file artifact should prefer an artifact tab or side-panel preview when enabled; keep source/open-in-editor fallbacks available.
- Clicking a website artifact that is already a URL should open it in the browser surface; local website targets should route through the host/file-open path.

Artifact previews need their own small-state machine:

- Show a preparing/loading state while preview data is being generated or fetched.
- Show a preview-specific error state if rendering fails.
- Show a too-large state when the file exceeds the side-panel preview limit.
- Provide an options menu with a "View source" action so rich preview never hides the underlying file.
- Keep preview controls close to the previewed object, not in a global settings area.

Side panel controls should be reachable from:

- Header buttons.
- Global command menu.
- Tool output/resource links.
- Context menus.

## Side Panel Runtime And Tab Lifecycle UX

The side panel is a persistent workspace shell. It should not behave like a modal, a disposable popup, or a one-off preview drawer. Its job is to keep spatial work available while the transcript and composer remain usable.

The right panel should have a tab model:

- Timeline/main thread remains outside the panel.
- Review/diff tab.
- Browser tab.
- File browser tab.
- Artifact/preview tabs when needed.
- Active tab state.
- Open tab list.
- Empty state when no tab is active.
- Close-panel action that preserves open tab identity.

App-shell tabs should behave like real tabs:

- Each tab trigger should use `role=tab` and `aria-selected`.
- Tab panels should use `role=tabpanel` and an accessible label based on the tab title.
- Tab titles should be single-line and measured for overflow so a tooltip appears only when the label is actually clipped or extra explanation exists.
- Overflowing tab labels need a fade at the right edge rather than wrapping or resizing the strip.
- Closable tabs should reveal a close affordance on hover/focus with an accessible label that includes the tab title.
- Middle-click on a closable tab can close it, but ordinary click should activate it.
- The close affordance must be no-drag, stop pointer propagation, and not activate the tab underneath.
- Tab shimmer/loading should preserve the tab's stable width so loading labels do not shift the strip.
- Dragging/reordering state should use a highlighted icon/background without changing the tab's semantic selected state.
- Drag reordering should require a small movement threshold, such as about 6px, so a normal click or slight pointer jitter does not start a reorder.
- Context menus on tabs should include close only when closing is allowed.
- If a tab contributes custom context-menu items, append Close after a separator; if there are no custom items, show Close without an orphan separator.
- Horizontal tab strips need hidden scrollbars, leading/trailing fades, and scroll padding so active tabs are not hidden behind sticky menu buttons.

An empty side panel should say that nothing is available yet. It should not show a broken frame, a blank white pane, or a fake loading state. The empty state is a legitimate "no selected surface" state.

Panel entry points should converge on the same tab state:

- Header side-panel toggle.
- Header overflow "open tab" menu.
- File browser command.
- Review command.
- Browser command.
- Resource-card open action.
- Diff/change row open action.
- Global command menu.
- Keyboard shortcut.

The open-tab menu should be capability-aware:

- Show file browser only when the current thread can browse files.
- Show review only when the current workspace supports review/diff.
- Show browser only when browser context exists or can be started.
- Separate unrelated groups with menu separators.
- Restore focus after the menu closes.
- Do not offer a tab that is already open if selecting it would only duplicate state.
- Keep the "Open file" action as an entry into the file-search command surface, not necessarily as a persistent tab clone.
- In projectless chats, suppress file browsing because there is no meaningful workspace root.
- For plain, non-git workspaces, allow file browsing only when a cwd or root is known.
- For git-backed workspaces, allow both file browsing and review when their respective backing state exists.
- Defer browser-tab opening until the dropdown close/focus cycle completes when needed, so focus does not jump between the menu and the newly opened browser surface.

Do not list unavailable panels as dead commands unless the disabled state teaches the user what is missing. For example, "Review" can be absent for a non-git chat, while "Browser" can be disabled with setup copy if browser use exists but is not configured.

The side-panel toggle should communicate state:

- Pressed/open state.
- Closed state.
- Disabled state when no panel can open.
- Keyboard shortcut label.
- Directional icon that flips with open/closed state.
- Header divider when the closed panel has open tabs.

When the side panel is closed but tabs remain open, show a compact open-tab strip beside the toggle:

- Display up to a small number of tab icons, such as three.
- Clicking an icon reopens the panel directly to that tab.
- Animate icon strip appearance/disappearance without pushing header content abruptly.
- Keep icon buttons square and stable.
- Use the tab icon rather than text labels in the compact strip.
- Preserve tooltips or accessible labels for each icon.
- When closed with open tabs, shrink the main toggle to an icon-sized button and give the surrounding strip a hover border.
- When the panel is open, use a selected/secondary visual treatment for the toggle and hide the compact icon strip.
- If a terminal or git header action already creates a visual group, show a slim divider before the side-panel toggle while the side panel is closed.

This small strip is an important HCI pattern. It tells the user "your browser/review/file surface still exists" without occupying the full panel width.

Remote and local threads can expose different panel controls:

- A local thread can expose file, terminal, browser, and review controls.
- A remote/cloud thread may expose review without local terminal or file browsing.
- A git-backed local thread can show review actions.
- A non-git thread should avoid review affordances that would fail.
- Remote thread headers can use a single side-panel toggle instead of the richer local open-tab menu.
- Disable the remote side-panel toggle when no review tab exists; do not imply local browser/file capabilities.

The panel shell itself needs stable insertion points:

- A right-panel outlet renders active tab contents.
- A tab-list "after sticky" slot can hold the open-tab menu button, keeping it visible even when tabs scroll or resize.
- A right-panel empty-state slot renders "Nothing here yet" when the panel opens without an active tab.
- Header actions and right-panel tabs should be separate registration surfaces so a feature can add a tab without rewriting the thread header.

The terminal is related but not the same surface. Treat it as a bottom panel with its own lifecycle:

- New terminal action.
- Close terminal tab action.
- Toggle terminal visibility.
- Pressed state while visible.
- Keyboard shortcut label.
- Running process preservation when hidden.
- Separate placement from the right-side artifact panel.

This separation matters because terminals are chronological command surfaces, while browser/review/file panels are spatial inspection surfaces. Hiding a terminal should not close browser review, and closing the side panel should not kill terminal sessions.

Panel sizing and focus need shell-level rules:

- The right panel should support normal and full-width modes, with a toolbar button whose `aria-pressed` state matches full-width.
- The full-width toggle tooltip should switch between expand-panel and restore-width copy.
- In full-width mode, hide the main content frame with zero width instead of overlaying the panel on top of the transcript. This prevents invisible transcript controls from sitting underneath the expanded panel.
- The right panel width should be stored as a ratio of main content width so resize survives window width changes.
- Right-panel resize below a minimum usable width, roughly 200px, should close the panel rather than leaving a sliver.
- Bottom-panel height should be clamped to a minimum and at most about half the main content height, with a stable default around 240px.
- Dragging the bottom panel under roughly 200px should hide it; reopening should restore the last usable height.
- Left-panel/sidebar resize below roughly 200px should close the left panel instead of preserving an unusable rail.
- Shell layout should publish bottom-panel height as a CSS variable so composer/tray content can reserve space accurately.
- Right and bottom panels should mark focus areas, letting global shortcuts know whether main transcript, right panel, or bottom panel owns close/find/navigation.
- When focus leaves the app shell, reset focus ownership to main so stale panel shortcuts do not fire.
- Pointer-over can update focus area for mouse users, but keyboard focus should remain authoritative.
- If narrow window thresholds are crossed, collapse conflicting right/full-width/sidebar panel states before content overlaps.
- Use explicit narrow-window breakpoints for the desktop shell. Around 960px, collapse right/full-width conflicts when left and right panels would overlap; around 720px, collapse the left panel too.
- When a narrow breakpoint forces a panel closed, reset focus ownership to main so right-panel shortcuts do not keep firing after the panel disappears.
- Bottom-panel scroll synchronization should let registered children receive height deltas so terminal/log surfaces can preserve scroll position while the panel resizes.

Browser tabs need thread context:

- Browser conversation ID.
- Browser host display name.
- Current working directory.
- Whether the agent is currently working.
- Transfer source conversation when a browser session moves between contexts.

The browser panel should know whether the agent is working because screenshot, annotation, navigation, and local-server preview states can change while the agent is still mutating the app.

Review tabs need runtime refresh behavior:

- Load or refresh when the active diff tab becomes focused.
- Refresh when the last-turn diff changes.
- Refresh when conversation turns add file changes.
- Queue a refresh when the agent transitions from working to idle.
- Keep stale review content visible while refresh is queued.
- Avoid destroying the user's selected file or scroll position when possible.

When the agent completes a file-change event, the review bridge should derive the affected paths:

- Added path.
- Deleted path.
- Updated path.
- Old and new paths for moved files.

Use those paths to update or highlight the review surface. This connects transcript file-change events to the diff panel without making the user manually hunt for changed files.

The review panel should report snapshot metrics to the host shell:

- Total changed files.
- Total changed lines.
- Estimated diff bytes.
- Reset metrics when the panel unmounts or the thread changes.

Host-level metrics let native chrome, overlays, or status summaries show review scale without opening the diff. They also help command menus and summary sidebars present useful counts.

Panel lifecycle should protect focus and state:

- Closing a menu should not accidentally toggle the panel.
- Opening a tab should not steal composer focus unless the user explicitly invoked the panel.
- Closing the panel should not discard open tabs.
- Switching tabs should preserve each tab's internal scroll/search state.
- Route changes should not leave stale host metrics.
- Agent refreshes should not erase human annotations or unsent comments.

The clean-room rule is that a side panel is a stateful work surface manager. It coordinates tabs, visibility, host metrics, refreshes, and focus. A high-quality agent UI treats "open review", "open browser", "open file", and "toggle terminal" as durable workspace operations, not transient previews.

## Conversation Summary Sidebar UX

The conversation summary sidebar is different from the artifact side panel. It is not a file viewer or browser. It is an ambient summary of the current thread's work state: progress, branch, artifacts, and sources.

The sidebar should render only when there is something useful to summarize:

- A git-backed workspace.
- A plan or todo list.
- Generated artifacts.
- Tool sources.
- Web search usage.

This keeps the UI quiet for simple chats while making long agent runs easier to supervise.

The summary panel should be scoped to the active local thread. It should derive content from the thread route and current host/workspace state rather than from global app state, otherwise it will leak stale context when the user switches chats.

The summary panel should adapt to available width:

- Use a gutter mode when there is room beside the main thread.
- Use a shifted or overlay mode when space is constrained.
- Allow pinning when the layout supports it.
- Hide or make the panel non-interactive when the right-side artifact panel is already taking focus.
- Animate expansion/collapse without changing the transcript scroll position.

Responsive behavior should be based on available main-content width, not just viewport width. A desktop window with the browser/diff panel open has less usable space than the same viewport with no right panel. The summary panel can move through three modes:

- Gutter: enough room to sit beside the transcript.
- Shift: enough room to offset without fully covering content.
- Overlay: narrow space; behave like an overlay and avoid pinning.

When the panel is closed or non-interactive, mark it inert so keyboard focus does not get trapped in offscreen controls.

Pinning should be subtle:

- Show the pin/unpin button only when the mode supports pinning.
- Reveal the pin control on hover/focus rather than giving it permanent visual weight.
- Pinning should persist while the current layout mode remains pinnable.
- Overlay mode should not expose pinning because it is inherently transient.

Each section should be collapsible with a sticky section header:

- The header should show a title.
- A count suffix should appear when the section has countable items.
- The chevron should reflect expanded/collapsed state.
- Long labels should truncate.
- In dropdown mode, section options can appear from the same header control.
- Section content should animate open and closed without destroying internal state unnecessarily.

The count suffix is most useful while the section is collapsed. When expanded, the visible rows already show scale, so the count can be quiet or hidden to reduce clutter.

Do not let dropdown-mode section headers double as collapse toggles. If a section header is being used to choose among section options, keep the content rendered and reserve expansion/collapse behavior for plain accordion sections. This prevents a single click target from meaning both "choose an option" and "hide the section."

Progress summary should show the current plan or todo list:

- Completed steps use a completion icon.
- In-progress steps use a spinner.
- Pending steps use a pending icon.
- Step text can line-clamp to a few lines.
- If a step is truncated, a tooltip should expose the full step.

Use line clamping instead of truncating the raw text. Plan steps can be long, and the first few lines often carry the important object and action. Detect actual overflow before enabling the tooltip so short items do not create useless hover affordances.

Three visible lines is a good default for plan steps in a narrow summary rail. It preserves the object/action/context shape of most steps while keeping the progress section skimmable.

Branch details should summarize git state in plain language:

- Show "No changes" when the working tree is clean.
- Show a "Changes" row when staged, unstaged, or untracked files exist.
- Include additions/deletions diff stats when available.
- Clicking the changes row should open the review/diff surface.
- Include a "Git actions" row that opens the branch/git action menu.
- Disable git action rows while their backing state is loading.

The branch section should compute its workspace root intentionally:

- Projectless chats can use a stored thread workspace root hint or active workspace root.
- Plain project chats can use the active workspace root or project cwd.
- Git project chats should use the git root.
- Do not show git branch details for projectless non-git contexts.

Working-tree diff stats should combine staged and unstaged review summaries. The user needs a single lightweight sense of change volume, not two competing rows.

Branch-state refresh cadence should match volatility:

- Working-tree review summaries can be short-lived, on the order of a few seconds, and should be fetched only when the status summary says there are changes.
- code-hosting CLI availability/auth status can refresh less aggressively, around once per minute.
- Pull request status should refresh faster than CLI status, around every 15 seconds, because CI and review state are more active.

Pull request state belongs in branch details because it answers "where will this branch go?"

- Show PR number with status when a pull request exists.
- Show loading and error states for PR status.
- Show create-PR action only when current branch, code-hosting auth, and action metadata are available.
- Disable create-PR if a create action is already in progress or unavailable.
- Show related threads for the branch when available.
- Keep PR rows compact; the full PR workflow can remain in a detail dialog or external surface.

PR rows need graceful code-hosting CLI states:

- Checking pull request.
- code-hosting CLI unavailable.
- code-hosting CLI not authenticated.
- Pull request status unavailable.
- Create pull request.
- Existing PR with number and state.

If an embedded PR board item is available, clicking the PR row can open an in-app PR detail tab with the PR detail view toggle hidden. If only a URL is available, open the PR in the browser instead. This keeps the summary panel compact while still providing a path to full review.

When opening the embedded PR detail, key the tab by PR URL and title it with the PR number, for example "PR #123". Pass the thread-side-panel surface through to the PR detail view and hide its view toggle so the panel stays a compact drill-in, not a full pull-request workspace.

Artifacts should be summarized as durable outputs:

- Show an "Artifacts" title with count.
- Render each file, website, or generated output as a row.
- Clicking a file artifact should open the side panel or artifact tab.
- Clicking a web target can open the browser panel if it is a local/app URL.
- Unsupported targets should still expose an open/reveal fallback.

Artifact extraction should be deduplicated:

- Normalize file paths before comparison.
- Normalize website URLs before comparison.
- If the same target appears as both a file and website, prefer the website artifact because it better represents a preview/open target.
- Include referenced file paths.
- Include generated image item sources.
- Include assistant-discovered artifacts only after the turn is complete.

While a turn is still running, show only artifacts that came from structured references or image-generation item sources. Defer scraping assistant prose for URLs and file paths until the turn is complete so the sidebar does not expose half-written Markdown, temporary paths, or URLs that may disappear before the final assistant message settles.

Review-file lists should be route-scoped and order-preserving:

- Store the conversation file model under route scope, not a global app atom.
- Extract edited file paths and referenced file paths from structured assistant artifacts rather than scraping visible Markdown.
- Deduplicate each list with a set while preserving first-seen transcript order.
- Keep edited and referenced lists separate because they answer different review questions.
- Recompute from the relevant conversation artifacts when the route changes so another thread's files do not leak into the current summary panel.
- Do not sort these lists alphabetically by default; chronological first-seen order usually maps better to how the agent introduced the work.

Artifact rows should cap the initial list at a small number, such as six, then show "Show N more" and "Show less". Generated image filenames can be converted into human labels like "Generated image 1" rather than exposing opaque generated IDs.

Website rows should use readable URL labels:

- For normal URLs, show host plus path/search.
- For file/path targets, show basename when available.
- Fall back to the raw target only when no friendlier label exists.

Sources should summarize what external context informed the conversation:

- Deduplicate MCP/app tool sources by server or connected app.
- Use app logos when available, with a generic fallback icon.
- Show plugin display names when they better explain the source than the raw server name.
- Add a web-search source row if web search was used.
- Show a count suffix across tool sources plus web search.
- If there are many sources, show the first small batch and a "show more" row.
- Provide "show less" after expansion.

Source aggregation should scan the transcript from newest to oldest and keep the latest unique tool source. Skip internal implementation tools that are not meaningful to users, such as a node REPL server. If an MCP tool maps to a connected app, show the app/plugin display name and logo; otherwise show a cleaned server name with a generic tool icon.

Like artifacts, sources should cap the initial list at a small number, such as six. The source count should include web search as one source when present.

The panel's visual style should be lightweight: bounded, scrollable, and quiet. It should not compete with the primary artifact panel. Its job is to keep the user oriented while the transcript remains the canonical audit trail.

## Browser And Visual Feedback

For agents that build UI, browser integration is not optional.

Browser HCI requirements:

- Address input with placeholder and history/local server affordances.
- Back/forward/reload/stop controls.
- Screenshot capture with copied/error feedback.
- Open in external browser.
- Find-on-page with result count and previous/next.
- Comment/annotation mode with coachmark.
- Click or drag-to-select visual comments.
- Site-level annotation unavailable state.
- Device toolbar with responsive and named viewport presets.
- Zoom controls and visible zoom percent.
- Options menu for device toolbar and floating composer visibility.
- Clear cache/cookies controls.
- Local servers section with running/offline status and source labels.

Browser availability should be a computed capability, not a scattered flag:

- Require the host feature for browser use.
- Require the global/window-level browser support signal.
- Require the rollout or feature-gate value that enables the browser surface.
- Treat host-feature loading and WSL configuration loading as part of the availability loading state.
- Suppress browser availability when the runtime is configured to run in WSL and the browser agent cannot operate there.
- Return both `available` and `isLoading` so menus can distinguish "not ready yet" from "not supported."
- Filter browser commands, settings entry points, side-panel tabs, and try-in-chat buttons from that same computed result.
- When browser use is unavailable but recoverable, show setup or explanatory copy; when it is impossible in the current runtime, hide it from dense menus.

Reusable navigation rows should keep sidebar/browser/tool panels consistent:

- Use a real button for rows that navigate or activate a panel.
- Set `aria-current="page"` on the active row.
- Support disabled state with reduced opacity and not-allowed cursor.
- Keep active and hover backgrounds in the same visual family.
- Allow icon-only rows through `hideLabel`, but preserve a tooltip or accessible name elsewhere.
- Reserve a right-side slot for numeric badges so count changes do not push labels around.
- Allow optional trailing content for status badges or controls.
- Keep full-width and inline-width row variants, but use the same height, padding, focus ring, and truncation rules.

Local dev-server suggestions should be launchable cards:

- If no URL is open and no usable local servers are known, show a centered empty state with a browser icon, "Start browsing", and "Enter a URL to open a page."
- If local servers exist, replace the generic empty state with a Local section.
- Cap the number of local server rows so the empty browser panel stays scannable.
- Five local server rows is a good cap for the empty browser surface; it fits recent/local candidates without turning the empty state into a server inventory page.
- Each row should be a button that dispatches a normal browser navigate command with the server URL and a manual source.
- Show a fixed preview thumbnail box. Use the captured preview image when available; otherwise show a browser/page fallback icon so layout stays stable.
- Use the server title when known; otherwise show a friendly URL label that strips a root slash and keeps path/search/hash when meaningful.
- Show the friendly URL as secondary text even when a title exists.
- Show a status dot with `role="img"` and an accessible label such as Running or Offline.
- Running should use a positive status color; offline should use muted status color and reduce row opacity without disabling inspection.
- Show a compact source badge only when it teaches provenance, such as Current Chat for servers discovered from this conversation. Port scan and generic recent sources can stay unbadged to avoid noise.

Browser navigation chrome should be command-backed and focus-aware:

- Address paste should insert text at the current selection instead of replacing the whole field unexpectedly.
- Navigating should normalize user-entered text into a URL before dispatch, but keep the visible address field editable.
- If the normalized URL matches the current page and the caller explicitly allows unchanged navigation, reload rather than creating a duplicate navigation record.
- Back, forward, reload, stop, focus-address, open-external, screenshot, and interaction-mode changes should all dispatch typed browser-sidebar commands keyed by conversation ID.
- Stop and reload should share one control slot: while a page is loading, the control stops; otherwise it reloads.
- External-open should ignore empty URLs, normalize the URL, log only a safe opened-in-external-browser event, and hand off through the host browser bridge.
- Screenshot success and failure should return to the browser panel as toasts scoped to the same conversation. Success says the screenshot was saved to the clipboard; failure says capture was not possible.
- Comment/annotation mode should have a disabled tooltip when the current site cannot be annotated; do not leave a clickable icon that silently fails.
- Safe-area expand/collapse should be an explicit toolbar action because a floating composer or bottom tray can cover browser pixels.
- Browser toolbar controls inside desktop chrome should be no-drag and stop propagation where they sit inside draggable headers.

Browser annotation mode should teach the user once, then get out of the way:

- Persist a coachmark dismissal key for annotation mode so the same user is not repeatedly interrupted.
- Tooltip text should be "Annotate" in browse mode and an active-state label such as "Annotating" once the mode is on.
- The coachmark title can be direct, for example "Try Annotation Mode", and the body should explain the actual interaction: single click for a point comment or drag to select an area.
- Hide the coachmark while annotation mode is active, disabled, or already dismissed.
- Align coachmark side and arrow for text direction; RTL layouts should not inherit LTR popover placement.
- Disabled annotation mode should still expose the disabled reason in a tooltip wrapper.
- Toggling annotation mode should dispatch a typed browser command, not only flip local button state.
- Clearing local unsent comments should also dispatch a typed clear-comments command to the browser panel so the page overlay and composer state agree.

Browser comment editors should behave like a compact composer:

- Use a real form surface, not a textarea floating alone.
- Keep the editor pointer-interactive while the surrounding browser overlay remains otherwise transparent.
- Autofocus the editor when the popup or compact comment window receives focus.
- Placeholder text should say "Add a comment..." unless a more specific caller supplies one.
- Support `@` mentions and skill mentions from the same menu system as the main composer.
- Support dictation only for new comments, not when editing an existing saved comment.
- Support pasted or dropped image attachments when image attachment support is enabled.
- Preserve pasted image filename and local path when available.
- Show attached image thumbnails in a bounded horizontal strip with per-image remove actions.
- On file drag enter/over, prevent default browser navigation and set `dropEffect` to copy.
- Track nested drag enter/leave count so the drag overlay does not flicker.
- On drop, decode accepted files asynchronously, append valid images, and clear the drag state.
- Render an invisible measurement span for typed text so the input can switch from one-line compact mode to expanded mode before text collides with submit controls.
- Prevent mouse down on the submit icon from stealing editor selection.
- Escape should close the comment editor and stop propagation.
- `Cmd+Enter` on macOS or `Ctrl+Enter` elsewhere should send the browser comment directly when the editor owns focus or the shortcut is armed.
- Plain Enter can add the comment to the current draft when the UI distinguishes "Add" from "Send."
- The submit tooltip should show both actions when both are possible: Add with Enter, Send with the platform submit chord.
- New comment submit uses an icon-only primary button whose accessible label is "Comment"; edit mode uses visible Cancel and Save buttons.
- Delete should appear only when editing an existing comment, with an explicit "Delete" accessible label.
- Save should be disabled until the comment body or attached images differ from the original.
- Empty new comments with no images should not submit.
- If a light-dismiss target is not currently dismissible, outside click should produce a small shake affordance rather than silently losing the comment.

Browser find should be an in-panel overlay, not a global modal:

- The browser-focused find shortcut opens a compact find bar in the browser panel and focuses/selects the input.
- The find bar should be absolutely positioned within the browser surface, capped to the available width, and pointer-interactive even when the underlying browser frame owns pointer events.
- Input label and placeholder should say "Find in page" or equivalent; do not reuse chat-search copy.
- Enter moves to the next result; Shift+Enter moves to the previous result; Escape closes the find bar.
- Result text should show "0 results" when the query has no matches and "active / total results" when matches exist.
- Previous and next buttons should be disabled when there are zero matches.
- The main process should track the active find request ID so late find-in-page events cannot overwrite a newer search.
- Clearing find should call the browser engine's clear-selection behavior and reset query, active match, match count, and request ID.
- Browser find state should be sent back to the renderer as safe numeric/query state, not as page content.
- Global thread find should delegate to browser find only when the browser panel owns focus; otherwise chat/diff search should keep its own scope.

Browser device toolbar should behave like a real responsive test rig:

- Show the toolbar only when device-toolbar mode is enabled; otherwise the page should use normal responsive sizing.
- Presets should include Responsive plus desktop, tablet, foldable, and phone sizes. Labels should be recognizable device classes rather than raw dimensions only.
- A strong preset ladder is Responsive, 4K, large laptop, laptop, Surface Pro, iPad Air, iPad Mini, Surface Duo, iPhone 15 Pro Max, Pixel 8, iPhone 15 Pro, Samsung Galaxy S24 Ultra, and iPhone SE.
- If the current zoom value is not in the standard zoom list, include it in the select list and sort numeric values.
- Width and height inputs need aria labels, min/max constraints, tabular numeric styling, and Enter/blur commit behavior.
- While editing width or height, keep the user's raw input string separate from the committed numeric viewport size so partial values do not jitter the viewport.
- Ignore invalid or out-of-range values while typing; commit only valid numbers on blur/change.
- Rotate should swap viewport dimensions, update the current preset to Responsive when needed, blur the button after activation, and show a short visual click animation without changing layout.
- Zoom should be a select or compact control with an accessible "Browser zoom" label and percentage values.
- Exit-device-toolbar should be an icon button at the far edge with a clear accessible label.
- The toolbar itself should have fixed height and sit above the browser frame, with the frame layout accounting for that height.

Device toolbar sizing should feel deterministic:

- Responsive mode can default to a modern phone shape such as 390 x 844.
- Enforce practical bounds around 240 px minimum width, 160 px minimum height, and 4096 px maximum width/height.
- Keep a fixed browser-toolbar offset, around 34 px, out of the responsive viewport math.
- Leave stage padding around the responsive viewport, around 20 px on the horizontal edges, so resize handles are usable and the page does not collide with the panel border.
- Scale the visual viewport down to fit the panel, but do not scale above 100 percent.
- On narrow panels, hide only nonessential chrome: make the Dimensions label screen-reader-only below roughly 460 px and hide the zoom select below roughly 600 px.

Responsive viewport resize handles should be accessible even though they are mostly visual:

- Provide separate hit targets for left, right, bottom, bottom-left, and bottom-right resizing.
- Each handle needs an aria label that names the edge being resized.
- Resize handles can be pointer-first and skipped from normal tab order, because the numeric width/height inputs are the keyboard-editable control path.
- Pointer down should capture the pointer, record starting width/height and pointer location, and switch the current preset to Responsive.
- Pointer move should batch updates through animation frames so resizing feels smooth without flooding state updates.
- Pointer up or cancellation should release transient drag state and commit the final responsive size.
- Handles can live in a pointer-events-none overlay, but the handle elements themselves must re-enable pointer events.
- Fit calculations should account for current browser zoom scale so resizing maps to viewport pixels, not raw screen pixels.

Browser options should group page, viewport, zoom, and privacy cleanup:

- The options trigger needs an accessible label like Browser options and should not commit a pending address-bar edit when clicked.
- Hard reload belongs at the top because it is page-scoped and often fixes stale local dev builds.
- Show or hide device toolbar should be a toggle row whose label changes with state.
- Show or hide the floating composer should appear only in expanded browser surfaces where that composer can actually be hidden.
- Zoom controls should be a grouped row with zoom out, current percentage, zoom in, and reset.
- Reset zoom should be disabled at 100 percent.
- Clear cookies and clear cache should be separate menu items because they have different blast radii.
- While either cleanup is pending, disable both cleanup rows so repeated clicks do not race.
- Cleanup success and failure should produce operation-specific toasts: cookies cleared, cache cleared, unable to clear cookies, unable to clear cache.

Browser load failures should render inside the browser frame:

- Generate a local interstitial page instead of replacing the whole agent route or showing a blank webview.
- The interstitial should include heading, host-specific summary, reload button, optional error code, and a Try section.
- Classify common failures separately: DNS/name resolution, offline/internet disconnected, connection refused, timeout, certificate errors, and generic load failures.
- Use the failed URL host or pathname as the user-facing target label; if URL parsing fails, fall back to the original string.
- Ignore non-main-frame failures, aborted requests, blocked-by-client failures, and equivalent benign cancellations so subresource noise does not replace the page.
- The reload button should navigate back to the failed URL, not to the generated data URL.
- Details disclosure should list concrete troubleshooting groups such as internet connection, DNS, firewall/security access, and proxy settings.
- Opening details should update aria-expanded and focus the details region so keyboard and screen-reader users understand what changed.
- The generated interstitial should escape heading, summary, detail text, failed URL, and external action URLs before embedding them in HTML or script.
- Use the runtime locale and text direction for the interstitial, including RTL direction when the locale requires it.
- The error page should support light and dark color schemes and narrow panel widths because the browser often lives in a side panel.

Browser crashes need a different recovery story from network failures:

- A crash interstitial should say the page crashed unexpectedly and should not show ordinary network troubleshooting steps.
- Crash handling should hide raw process details unless a technical details surface is explicitly opened.
- Reload should attempt to reload the failed page inside the panel.
- If the failed URL is externally openable, show an Open in external browser action that uses a safe internal action URL, not raw button JavaScript with unsanitized data.
- The external-browser fallback is especially important after a renderer crash because the in-app webview may not be trustworthy for recovery.
- The browser tab and conversation identity should remain intact after a crash; recovering the page should not create a new chat or clear browser comments.

The strongest pattern here is visual grounding: the human can point at pixels, not only describe them.

## Diff, Review, And File HCI

Coding-agent products need first-class review tools:

- Diffs should support context menus for copy path, copy selection, open with/in editor, request changes, and toggle line wrapping.
- Diff git-action buttons should be scoped and labeled separately for file, hunk, and section actions: stage file, unstage file, revert file, stage hunk, unstage hunk, revert hunk, stage all, unstage all, and revert all.
- Scope-specific diff action buttons should be icon buttons wrapped in tooltips with matching aria labels; do not make the user infer whether an action affects one hunk or the whole file.
- Diff right-click menus should put review/request-changes first, then open-primary/open-with actions when a target exists, then copy/toggle actions.
- Copy selection can appear disabled when the surface cannot safely copy selection; copy path should be enabled only when the file identity is openable.
- Open-with submenus should use the host-provided app labels/icons and may remember a preferred target at the workspace scope when the user explicitly chooses persistence.
- Open-with target discovery should be keyed by host, cwd, and file path and can use a short cache window around one minute. Remembering a preferred target should be explicit; a casual one-off open should not silently alter future file-open behavior.
- Full-context diff expansion should lazy-load complete file contents, cache the result by file/object/workspace/host/wrap mode, and report `unavailable` separately from load `error`.
- Large/binary files need explicit placeholders.
- File trees should have searching/loading/no-match states.
- File search should integrate with the global command menu.
- File rows should expose "add to chat" and "open in" actions.
- Selected text, diff comments, and browser comments should become composer attachments with removable pills.
- Assistant file references should open the side panel or editor at the relevant path/line.

Diff summaries should be a shared stats object:

- Derive `fileCount` from the actual per-file rows.
- Sum additions and deletions from those rows rather than parsing a rendered diff string.
- Expose `linesAdded`, `linesDeleted`, and `hasChanges` under consistent names across sidebar summaries, standalone review pages, commit dialogs, and PR cards.
- Treat an empty stats array as no changes.
- Treat any file row as a meaningful change summary even when that file reports zero additions and zero deletions, because the backend may be representing rename, mode, binary, or metadata changes.
- Use the same helper for local diffs, staged/unstaged summaries, remote review handoffs, and generated commit/PR previews whenever the shape is compatible.
- Keep visual summaries compact, but preserve the structured numbers for tooltips, accessible labels, telemetry, and later workflow decisions.

Full-context diff expansion should be validated, not trusted blindly:

- Fetch old and new file content from git object IDs when available.
- For new files, treat the previous side as empty; for deleted files, treat the next side as empty.
- When the new object ID is missing, allow a disk fallback only when the surface explicitly permits it.
- Rebuild full hunk metadata by aligning collapsed context, deletion lines, addition lines, split-line starts, and unified-line starts against the fetched content.
- Respect the user's ignore-whitespace mode when validating expanded context.
- If leading, trailing, or hunk context does not match, reject full expansion as unavailable rather than rendering misleading surrounding lines.
- Distinguish backend load errors from metadata/context mismatches. An error means fetch failed; unavailable means the fetched content cannot safely reconstruct a full diff.
- Cache expansion by diff cache key, previous/new object IDs, workspace root, host config, disk-fallback mode, whitespace mode, and whether full loading is enabled.
- Do not refetch full content when metadata is already loaded, unavailable, or currently loading.
- Keep partial diff content visible while full-context loading or validation happens.

Diff action controls should encode scope in both text and structure:

- File-level actions should say "Stage file", "Unstage file", and "Revert file".
- Hunk-level actions can use shorter labels such as "Stage", "Unstage", and "Revert" only when the button sits inside the hunk context.
- Section-level actions should say "Stage all", "Unstage all", and "Revert all".
- The icon button `aria-label` and tooltip should match exactly so screen-reader and sighted users get the same scope.
- Diff stat text such as added/deleted line counts should use tabular, disambiguated digits and should be skipped by thread-find if it is purely decorative in a transcript row.

Patch-action feedback should be scoped:

- Stage/unstage hunk success can use concise toasts such as "Staged successfully" or "Unstaged successfully".
- Revert feedback should name the affected scope: section, file path, or hunk number plus path.
- Partial success is a first-class outcome. Say "Section partially reverted", "Partially reverted {path}", or "Partial success" rather than pretending the operation fully worked.
- Git-required actions should produce a specific not-a-git-repository message, not a generic failure.
- After any patch action, refresh fast path status for affected paths, refetch git changes, and invalidate stale working-tree summaries so review rows, sidebar summaries, and commit controls converge.

Unified diff text should be synthesized structurally:

- Build exportable unified diff text from typed add, update, delete, and move records, not from the visual diff DOM.
- Normalize paths against the relevant root so copied patches use user-recognizable repository paths.
- Preserve or synthesize `diff --git`, `---`, and `+++` headers when backend update hunks omit them.
- For new files, emit `new file mode 100644`, `/dev/null` as the old path, and a hunk containing `+` lines.
- For deleted files, emit `deleted file mode 100644`, `/dev/null` as the new path, and a hunk containing `-` lines.
- Normalize CRLF endings and avoid emitting a fake extra line when the source content ends with a final blank split.
- Merge multiple update hunks for the same cwd/path when possible so exported review material reads like one file diff.
- Keep blank-line separation between unrelated file changes and end the final export with a newline when it is non-empty.
- Map internal node-repl browser metadata to the user-facing `browser-use` source name rather than leaking implementation labels.
- Use this same structural diff text for copy, markdown transcript export, review summaries, and recovery paths so users can reconstruct what changed without trusting screenshot-like UI.

Review is a conversation with code. It should not require leaving the agent workspace.

## Standalone Diff Review Page UX

A diff can appear inside a side panel, but there should also be a full review surface for cases where the user needs space.

The standalone diff page should include:

- Route-state payload containing unified diff text, conversation ID, and optional cwd.
- File count summary.
- Lines-added and lines-deleted summary.
- Unified/split view segmented control.
- Persisted unified/split view preference so changing layout once affects the next review surface.
- Rich preview toggle with pressed state.
- Persisted rich-preview preference independent of unified/split layout.
- Sticky file headers.
- Per-file default-open logic: open manageable diffs by default, collapse very large diffs.
- Concrete default-open thresholds based on both file count and changed lines, for example only default-open when file count and total churn are below product-defined caps.
- Comment integration if the conversation supports review comments.
- Workspace cwd context so file references can open correctly.
- Cwd fallback to the route state first, then the first configured workspace root, so file open/comment actions still have a plausible project context.
- Empty/error state when no diff data is available or decoding fails.
- No-diff and decode-error states should be plain text in the review page, not a broken renderer.
- The route should not invent conversation identity; if conversation ID is missing, treat the diff payload as unavailable.

The review header should behave like an inspection toolbar, not like a static title:

- Put summary on the left and controls on the right. The summary should pluralize file count and show additions/deletions as separate green/red counters only when there is churn to report.
- Keep unified/split as a compact segmented icon toggle. Map one side to unified and the other to split, then store the selection as the same persisted diff-mode preference used elsewhere.
- Rich preview should be an icon-only toggle with tooltip text, `aria-label`, `aria-pressed`, and a selected visual state. It should be obvious that rendered previews are a reading preference, not a mutation.
- The standalone page can keep a minimal header, but the broader review surface needs the same option grammar: Refresh, word wrap, expand/collapse all diffs, load full files, rich preview, word diffs, hide whitespace, and copy a `git apply` command when a review patch is available.
- Review option menu items should close the menu after toggling, should carry disabled state when the underlying operation is unavailable, and should not leave the user guessing whether a click changed a view preference or performed a git operation.
- The copy-git-apply path should request a fresh review patch for the current cwd/source/base branch, wrap it in a command the user can run from the repository root, write it to the clipboard, and show a success toast. Disable the action when the review patch is unavailable.
- Expand/collapse all should dispatch a review-scoped action, not click arbitrary visible DOM. Per-file expansion should still be controllable by stable path, with missing-toggle errors treated as automation/test failures rather than silent no-ops.
- When the review surface is expanded or fullscreen, keep the controls available but adapt their shape: a dense toolbar can become a menu/floating action pill, while state and labels remain identical.

Diff body behavior should preserve code-review ergonomics:

- Render file diffs with line-info hunk separators, sticky file headers, normalized cwd, conversation ID, and comment props, so comments and file opens land in the right workspace.
- Standalone review should allow conversation-scoped comments while disabling PR-specific comment behavior unless the route actually carries PR review identity.
- Default-open logic needs concrete caps. A mature implementation can open manageable full review pages when the diff has no more than 25 files and no more than 2000 added-plus-deleted lines; larger diffs start collapsed.
- Word wrap, word diffs, hide-whitespace, load-full-files, and rich-preview are reading controls. They should not alter the patch payload, only the inspection lens.
- Full-file loading should be opt-in and explicitly labeled because it can be slower and can expose more file context than the minimal diff.
- Review automation hooks should be able to summarize visible review files by path, additions, deletions, expansion state, and visibility; if a file row is not mounted, report that rather than pretending it is visible.

Diff placeholders need the same quality bar as successful diffs:

- Loading diff rows should use skeleton content inside an `aria-live` status region, with a screen-reader-only "Loading diff" label.
- Files too large to display inline should use a single-line prompt, not an empty file row. Show "Open in editor" only when the host can actually open the file.
- Automatic retry exhaustion should say that the diff failed to load after retrying and should expose a Retry button only when retry is available.
- Full-file expansion failure should be distinct from base diff failure. Keep the partial diff visible and show a compact "Full file content failed to load" retry row.

Unified diff synthesis should be structured:

- Build add, delete, update, and move-file diff text from typed file-change records rather than copying visible DOM text.
- For updates, preserve backend-provided `diff --git`, `---`, and `+++` headers when present; synthesize them when absent.
- For adds and deletes, normalize CRLF to LF and synthesize standard new-file/deleted-file headers.
- When multiple update hunks target the same cwd/path, merge hunk bodies into one file diff where possible.
- Include cwd-relative path quoting so a change from a nested workspace opens in the right project.
- Treat internal implementation servers as source metadata, not as user-facing diff provenance, when mapping generated diffs into review surfaces.

The page should not be a raw patch dump. The header gives the review scope, the view toggle gives the layout mode, rich preview lets generated documents or rendered files participate in code review, and default-open behavior prevents large changes from overwhelming the page.

This surface is also a good clean-room pattern for products outside coding: every agent artifact with many structured changes needs a full-page inspection mode with summary, layout controls, inline comments, and resilient missing-data handling.

## Background Agents And Side Chats

Support parallel work without losing control:

- Mention existing/background agents from the composer.
- Show active background agent rows above the composer.
- Provide open-thread and stop-all actions.
- Use side chats for scoped exploration without derailing the main thread.
- Show unavailable states when side chat cannot be opened yet or is already inside a side chat.
- Keep agent identity visible in approval cards when a child agent requests permission.

Multi-agent UI must emphasize provenance: who is asking, what thread it belongs to, and what workspace it can touch.

Multi-agent transcript rows should be readable audit records:

- A completed spawn with instructions should say that the agent was created with those instructions, and the instruction text should be expandable rather than dumped inline at full length.
- A send-input action with prompt text should say that the agent was messaged and show the prompt as an expandable inline value.
- When agent IDs are not known yet, fall back to a generic action row instead of rendering a blank or broken child list.
- Agent names inside transcript rows should be clickable, colored consistently by child conversation ID, and stripped of leading `@`.
- If a spawned child has a specific model, expose "Uses {model}" in a tooltip on the agent name.
- Agent role suffixes should be parenthetical and omitted for blank or generic default roles.
- Per-agent state suffixes belong only on actions where they add useful information; close/resume rows should not repeat noisy state copy.

The background-agent panel should be an above-composer supervision surface:

- Render nothing when there are no visible background agents.
- Collapsed summary should say "{count} background agent(s)" with a compact agent/subagent icon.
- Expanded summary should add a hint such as "(@ to tag agents)" so the composer and panel teach each other.
- Use a disclosure control with distinct aria labels for expand and collapse.
- Keep the body bounded, for example a short max height with a vertical fade mask and scrolling.
- Aggregate child-agent diff stats into a compact added/removed count in the header when any child produced changes.
- Show "Stop all" only when descendants can actually be stopped.
- Stop-all should have an icon button, an accessible label, and a tooltip such as "Stop all subagents in this chat".
- Do not make Stop all appear if the backend cannot honor it for the current thread.

Background-agent visibility should be derived from child-thread provenance, not a flat boolean:

- Discover child agents from spawn-agent tool calls and their receiver thread IDs, then normalize each child thread into the local conversation ID shape used by navigation.
- Track the latest parent-turn reference for each child so the panel can tell whether a child is still relevant to the current turn.
- Treat a child as active when the child conversation itself is in progress, or when the latest agent state says it is running for the current parent turn.
- Treat a child as waiting when it is initialized or referenced by the current parent turn but is not actively producing work.
- Treat a child as done when the child agent completed or its child conversation is no longer in progress.
- Hide child rows for closed agents and terminal states such as interrupted, errored, shutdown, or not found; those belong in the transcript audit trail, not the live supervision panel.
- Suppress child conversations that were hidden after archive, and do not render the active conversation as its own background child row.
- Compute Stop all recursively across descendants, because a visible parent child may itself have running nested children.

Background-agent naming should survive partial metadata:

- Prefer the latest receiver-thread label, then the membership label, then the child conversation source nickname, then the conversation ID as a last-resort display name.
- Strip a leading `@` from display names in the panel; the row already communicates mentionability through the composer hint.
- Show a role only when it is non-empty and not the generic default role.
- Preserve the spawn model separately from the visible name, as a tooltip such as "Uses {model}".
- Derive active status summaries from the most recent reasoning summary in the child turn, but sanitize it before display: remove Markdown markers, list prefixes, blockquote prefixes, surrounding emphasis/code, excess whitespace, trailing punctuation, and first-person prefixes such as "I am".
- If the sanitized reasoning summary is empty, keep the sentence-like status label and do not invent progress copy.

Background-agent rows should communicate identity, state, and output scale:

- Show the display name as a clickable colored label that opens the child thread.
- If the agent has a role, append it in parentheses next to the name.
- If the agent was spawned with a specific model, expose "Uses {model}" in a tooltip on the name instead of permanently adding another chip.
- Status text should read like a sentence: "is working", "is awaiting instruction", or "is done".
- Active/working status can use a subtle shimmer on the status text.
- Include per-agent diff stats at the row end when available.
- Provide a separate "Open" action on each row with an aria label.
- Keep row titles truncated and actions visible on keyboard focus.

Above-composer supervision panels should reuse one collapsible shell:

- The left side of the header is a real disclosure button with `aria-expanded`, not just text.
- The right side can hold action buttons plus a small chevron button with a distinct expand/collapse aria label.
- Mouse clicks on the chevron should blur the icon button after activation so focus does not remain stranded on a tiny control; keyboard activation should keep focus behavior accessible.
- Expanded state should animate height and opacity together.
- Collapsed bodies should set pointer events to none and hide overflow so hidden Stop/Open controls cannot receive accidental clicks.
- Expanded bodies can switch overflow back to visible or local scroll depending on content height.
- Use the same shell for background agents and background terminals so users learn one supervision grammar.

Background terminal panels should use the same supervision grammar:

- Derive background terminals from older in-progress command executions, excluding the current streaming turn and interrupted command IDs.
- Collapsed summary should say how many terminals are running and use a terminal icon.
- The stop button should be distinct from stopping the main agent, have a "Stop background terminals" tooltip, expose a concise "Stop" aria label, and show loading while cleanup is running.
- Each terminal row should show the command as monospace text and, when available, a last non-empty output preview line.
- Long command/output details should live in an interactive tooltip or bounded overflow region, not expand the composer tray indefinitely.
- If there is no command text and no preview line, omit the tooltip instead of showing an empty hover surface.

Composer placeholder copy should reflect active agents:

- In ordinary local follow-up, use plain copy like "Ask for follow-up changes".
- When visible background agents exist, use copy like "Ask for follow up changes or @ to tag an agent".
- The placeholder should change because tagging an existing child agent is a different action from messaging the main thread.

Agent mentionability should use the same derived child-agent model as the panel:

- Mention menu rows should be built from visible child-agent rows, not from every historical child conversation.
- Include conversation ID, display name, optional role, status, and status summary in the mention item so `@agent` selection can explain what the agent is doing.
- Suppressed-after-archive child conversations should disappear from both the panel and mention menu.
- If a child agent has a pending approval or user-input request, surface that request as the first actionable child blocker instead of burying it in the child thread.
- Child-agent blockers should not duplicate parent-thread blockers; the parent composer should show one clear route to the pending child request.

Side-chat launch deserves its own contract:

- It should be available from the thread actions menu only when the current state supports forking.
- It should preserve source conversation ID, cwd, host, and collaboration mode.
- It should use an ephemeral right-panel or compact surface so exploration does not replace the main thread.
- If side-chat creation fails, show a clear toast and keep the user in the source thread.
- Disable fork/side-chat actions while a response is in progress or while the state makes the operation unsafe.
- The `/side` slash command should be available mid-draft because it can carry the current draft/context into the side conversation.
- If `/side` is invoked before the current conversation exists, show "'/side' is unavailable until the current conversation has started".
- If `/side` is invoked inside an existing side chat, show "'/side' is unavailable in side chats. Return to the main thread first".
- If side-chat creation succeeds and the draft is non-empty, submit that draft plus the current structured context into the side conversation.
- Side-chat submission should include the same context payload grammar as normal composer submit: prompt, collaboration mode, IDE/browser context, images, files, comments, selected text, PR checks, review findings, prior conversation, and workspace roots.
- If the target side conversation is still prewarmed or uninitialized, initialize it with workspace roots and inherited collaboration mode before sending.
- If the side conversation is already running, restore/steer with the packaged message rather than losing the user intent.

Side chats should be clearly guarded forks:

- Fork from the latest source conversation state as an ephemeral conversation, without adding a synthetic fork marker to the visible transcript.
- Append a side-conversation boundary instruction that tells the agent inherited history is reference-only, not active instruction.
- The boundary should explicitly prevent continuing inherited tasks, tool calls, approvals, edits, or plans unless the user asks for them in the side chat.
- Preserve collaboration mode by locking the side-chat surface to the inherited mode.
- Hide the external footer if the side-chat surface is embedded in a right-panel tab.
- Title the first tab "Side chat" and subsequent tabs "Side chat N" so multiple explorations remain distinguishable.
- On tab close, discard the ephemeral conversation from cache and log a warning if cleanup fails, but do not disturb the main thread.

Heartbeat automation is a related supervision affordance. When an automation is attached to a thread, the header should expose an open/edit action. Eligibility should be explicit: missing conversation, unsupported host, resuming, waiting on user input, waiting on approval, pending request, missing turn, or turn in progress are all different reasons. Treat "can automate this thread" as computed state, not a loose button.
