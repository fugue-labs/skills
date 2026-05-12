# Popouts, Settings, Automation, Feedback, Recovery, Native Shell

## Generated Resource Cards

Agent outputs are often files, previews, websites, images, reports, or other resources. Rendering them as plain links undersells their importance and makes them harder to act on.

A generated resource card should include:

- Icon or safe preview thumbnail.
- Title.
- Subtitle describing type or target.
- Primary open action.
- Accessible "open" label that names the resource.
- Optional split-button dropdown for alternate open targets.
- Reveal in folder or file manager when the resource is local.
- Open externally or in side panel when the resource is a URL or preview.

The primary click target should be broad enough to feel natural, but the dropdown should remain separately operable. This lets novices click the card and power users choose a target app.

Resource cards should appear near the end of the relevant turn or in a result/resource area. They are durable outputs, not transient logs.

Interaction mechanics matter:

- Put an invisible full-card button over the card body with an aria label like "Open {filename}" or "Open {title}".
- Keep the card contents visually above the hit target while preventing nested text/icons from stealing the primary click.
- Add a focus-visible ring on the full-card hit target so keyboard users can see what Enter will open.
- Use a split button for the primary "Open" action plus alternate targets; do not hide primary open inside a menu.
- Disable the dropdown portion when no alternate app target or file-manager reveal target exists.
- Show alternate app targets with their native icons when available.
- Separate alternate open targets from "Open in folder" with a menu divider.
- Do not mutate the user's preferred open target from a one-off resource-card dropdown choice unless the UI explicitly says it will.
- Warm open-target discovery on focus, hover, and dropdown-open so the first explicit click does not feel dead.
- Treat `Open` and dropdown-open as separate interactions. The large card hit target should open the default/side-panel path; the dropdown should expose alternate apps and reveal-in-folder only.
- Local resource-card one-off open-with choices should use `persistPreferred: false` unless the menu item explicitly says it will remember the choice.
- Keep the file-manager target separate from app targets. If both exist, insert a divider before "Open in folder"; if only file-manager exists, do not create an empty app-target group.

For website previews:

- Use a real title when available.
- Fall back to a generic preview title.
- Show a website subtitle.
- Use favicon or safe small preview when available.
- Fall back to a generic icon when preview loading fails.
- If the website target is a URL, open it in the browser surface; if it is a local preview target, route it through the host/file-open path.
- Treat favicons as decorative in the card; give the card itself the accessible open label.
- Resolve website preview metadata by parsing the generated HTML for title and icon links, not by scraping the browser DOM after render.
- Prefer `rel=icon`, then `rel=apple-touch-icon`, and trim the href before resolving it.
- Accept data-image favicons only when the URL is a `data:image/` URL. Reject protocol-relative URLs and non-image URL protocols for preview images.
- Resolve relative favicon paths against the generated HTML file, strip query/hash, decode URI when possible, reject absolute/path-traversal paths, and require an image MIME type before reading the file.
- Cap local favicon binary reads. A mature implementation can use a small-file cap of 256 KiB before turning the favicon into a data URL.
- If favicon image loading fails, remember the failed source for that render path and fall back to the generic website icon instead of showing a broken image.
- Mark favicon images decorative with empty alt text and `draggable=false`; the resource card title and open label carry the semantics.

For local files:

- Prefer opening in the app's side panel if it preserves workflow.
- Offer system open-with choices when available.
- Offer reveal/open-in-folder as a secondary action.
- Derive the title from the basename, not the full absolute path.
- Use a type subtitle when extension is known: document, spreadsheet, slides, or image plus extension.
- Fall back to the parent directory as the subtitle when the file type is not classifiable.
- Keep the reveal/open-in-folder target available only when the host reports a file-manager target.
- Derive the default open path from the resource target and cwd. Plain relative targets resolve against cwd; `file:` URLs normalize through URL pathname decoding; non-file URLs should not become local file opens.
- Use the basename for the title, but keep enough path context in the subtitle or tooltip so similarly named generated files can be distinguished.
- Route default local opens through the app/file-preview path when possible, with side-panel opening enabled, before falling back to external app targets.

The HCI goal is to make "the agent created something" feel concrete and recoverable.

## Popout And Quick Capture

A SOTA agent app benefits from a compact capture surface separate from the main workbench. The popout window pattern exists for quick thoughts, immediate steering, and lightweight task starts.

The popout surface should have:

- A draggable header.
- Dismiss button.
- Start-new-chat or collapse-to-home button.
- Open-in-main-window button.
- Safe-area offsets for native window controls.
- Tooltips and `aria-label`s for icon buttons.
- A header title centered between left and right action reserves, not visually centered over native controls.
- Left and right header insets that include the host window-control safe-area values.
- A configurable dismiss affordance so overlay windows can omit it when native chrome already provides close.
- Right actions separated from dismiss so "new chat" and "open main" do not crowd the title.
- A detail-layout provider that lets nested pages set their current title, main-window path, and collapse-to-home capability.
- A `newThread` command binding that collapses to the hotkey home page only when the active detail page allows it.
- Escape-to-dismiss only for bare Escape, not when modifier keys are held or the event is already handled.
- Dismiss/collapse/open-main actions dispatched to the host shell rather than faked inside the renderer.

The compact-window header should use explicit host commands:

- Dismiss dispatches `hotkey-window-dismiss`.
- Collapse/new-chat dispatches `hotkey-window-collapse-to-home`.
- Open in main window dispatches `open-in-main-window` with the current compact page path.
- Do not route the compact page to main-window paths directly; the host owns which native window receives the route.
- The detail-layout provider should let each compact page set title, main-window path, and collapse-to-home support, then clear that header context on unmount.
- The `newThread` command binding should be enabled only when the current compact detail page has not opted out of collapse-to-home.
- Header reserve math should treat left dismiss and right action clusters as fixed title exclusion zones, so title centering is based on usable space rather than the full native window width.

The popout home composer should still expose real task setup:

- Project selector.
- Start-in mode.
- Environment selector when relevant.
- Branch or worktree selector when relevant.
- Permissions row when relevant.
- Local, cloud, worktree, and projectless placeholder variants.
- Composer focus should be retriggered from a focus nonce, not only on initial mount.
- Local conversations created from the compact composer should reopen inside the hotkey window.
- The compact surface should hide the normal workspace dropdown in the composer footer when space is constrained.
- Task settings should move into a compact overflow menu above the composer.
- The task settings menu should include rows for project, start-in mode, environment, branch, and permissions.
- Project selection should update route state with the selected cwd instead of forcing a full navigation.
- Project selection in compact capture should replace the current route state while preserving pathname, search, and hash; choosing a project should feel like changing task context, not leaving the quick-capture surface.
- Remote projects can be excluded from the compact project picker if the surface is scoped to local quick capture.
- Projectless chats should disable start-in switching and explain that projectless chats run locally.
- Non-git projects should disable cloud/worktree start modes with an "initialize a git repo" explanation.
- Worktree mode should expose local environment selection plus branch/starting-state controls.
- Local mode should expose branch selection when a git root exists.
- Cloud mode should hide local permission controls when they do not apply.
- Placeholders should name the actual execution context: local, cloud, worktree, projectless, or unknown project fallback.
- A compact new-thread page may hide the footer workspace dropdown because the page header/task-settings shell owns the workspace choice. That is acceptable only if project choice remains available somewhere else in the compact surface.
- Decorative compact new-thread hero icons should be `aria-hidden`; the accessible title should be the page header and composer controls, not the illustration.

Compact hotkey home state should be resolved in this order:

- Read `prefillCwd` from route state first, then fall back to the active workspace root.
- Treat selected remote project as separate from local cwd; when a remote project is selected, the local quick-capture project selector should not pretend it owns that project.
- Treat `~` with no remote project as projectless mode.
- Resolve git metadata for the selected local project before deciding whether cloud or worktree starts are available.
- If no git root exists, mark the composer local-only and show the non-git disabled tooltip for cloud/worktree.
- If a git root exists and the project is not inside the product home, allow worktree mode.
- Query local environments only for worktree mode, because local/cloud starts do not need local-environment selection in the compact task menu.
- Keep the compact composer footer uncluttered by hiding the workspace dropdown and placing project/mode/environment/branch/permissions inside the task settings menu.
- When pointer interaction enters or leaves the compact home shell, notify the host so the native overlay can switch between drag/click-through and interactive behavior.

Compact task-settings rows should be conditional:

- Always show Project.
- Always show Start in, but disable it for projectless or non-git states with a specific tooltip.
- Show Environment only in worktree mode, and include an action that opens the full Local Environments settings section.
- Show Branch for worktree mode through the worktree starting-state control.
- Show Branch for local mode only when a git root exists.
- Hide Permissions in cloud mode, because those local execution permissions do not apply.
- Render the compact task-settings menu above the composer, center-aligned, with a stable minimum width; the menu should never resize around individual row controls.
- Mark the compact composer wrapper and its task menu as non-draggable regions, because these controls live inside a draggable overlay window but still need normal text-field, popover, and button behavior.
- On local conversation creation, dispatch an `open-in-hotkey-window` route to the new conversation instead of leaving the compact home route active.

This is the key lesson: quick capture must not become a low-quality mode. It can be visually smaller, but it should preserve the important launch controls that affect where the agent runs and what it can do.

The global hotkey setting should be explicit:

- Show current shortcut or off state.
- Provide set/change and clear actions.
- Capture shortcut in a focused read-only input.
- Cancel with Escape.
- Show errors inline.
- Hide the setting when unsupported by the host platform.
- Load hotkey support state only in the Electron shell.
- Hide the setting when the host reports unsupported hotkeys.
- Save by sending a host command with either a hotkey value or null.
- Update local query cache immediately from the host response on success.
- Show a generic failure only when the thrown error lacks a message.
- Ignore repeated keydown events while capturing.
- Blur should exit capture mode.
- The cancel button should prevent mouse down from stealing focus before cancel runs.
- Set/change/clear buttons should be disabled while the mutation is pending.

The popout window should send pointer-interaction state to the host when the host needs to decide whether background clicks should pass through, focus the window, or dismiss it.

Pointer-interaction detection should be concrete:

- Track the composer shell as the primary interactive region.
- Include composer floating UI, above-composer portals, and popper menus as interactive even when they render outside the shell.
- Use mousemove, resize, scroll, mutation observation, and animation-frame checks to recompute interactivity.
- Ignore hidden, zero-size, visibility-hidden, display-none, and pointer-events-none elements.
- Treat leaving the window as non-interactive unless detection is paused.
- Reset the host to interactive on cleanup so stale non-interactive state cannot strand the window.
- Use a `no-drag` class or equivalent while the pointer is over interactive content so text fields and menus remain usable.

Pointer state should be reported as a host-level fact:

- Send `hotkey-window-home-pointer-interaction-changed` when the compact home shell enters or leaves an interactive region.
- Include selectors for `[data-composer-overlay-floating-ui]`, `#above-composer-portal > *`, and `[data-radix-popper-content-wrapper] > *` so menus and autocomplete remain clickable even when portaled.
- Recompute after DOM attribute changes such as `aria-hidden`, `class`, `hidden`, and `style`, because overlay libraries often hide or reveal popovers without remounting them.
- If detection is paused, preserve the last safe interactive state instead of telling the host to pass clicks through during a transient menu operation.

Compact-window Escape dismissal should be shell-owned:

- Only plain unmodified Escape should dismiss the hotkey window; Command/Control/Alt/Shift combinations remain available to the OS and focused controls.
- If Escape dismisses the compact window, prevent default and stop propagation before dispatching the host dismissal command.
- Dismissal should be a host message such as `hotkey-window-dismiss`, not a local route change, because the native overlay owns the window lifecycle.

## Thread Overlay And Compact Window Details

Compact thread windows and overlays are supervision surfaces. They should let users keep one agent run nearby without losing the full app's state model.

Thread overlay details should include:

- Fallback title when the thread has no title.
- Thread title truncated safely.
- Environment or project label next to the title when available.
- Header that reserves native window-control safe area.
- No redundant dismiss button when the window chrome already provides close behavior.
- Right-side header actions should reserve enough width for icon controls even before labels/tooltips render, so title centering never collides with action buttons.
- Thread body reuses the same conversation renderer as the main app.
- Missing-conversation tolerance for cases where the compact window opens before the thread data is hydrated.
- External footer when the overlay is not the primary app window.
- A heartbeat/automation bridge or equivalent should still mount so automation affordances remain accurate.
- If no conversation ID exists, render an empty full-height shell rather than a broken transcript.
- Wrap the whole overlay in a bounded rounded shell with border/background so it remains readable over other windows.
- Use min-width/truncation behavior that lets the title shrink before the environment label.
- Never let the title/environment row overlap the always-on-top button.

Always-on-top should be a visible toggle:

- Toolbar button.
- Tooltip and aria label.
- Distinct selected state.
- Dispatch to the host shell to change floating behavior.
- Local UI state updates immediately after toggle.
- Use the same label for tooltip and accessible name.
- Use a distinct button color or selected style when floating.
- Dispatch the inverse of current state as `shouldFloat`.
- Keep the toggle in the header's right actions so it is discoverable without opening a menu.

Hotkey/new-thread window details should include:

- Header title.
- Main-window path so users can expand to the full app.
- Standard header actions: optional dismiss on the left, optional collapse-to-home/new-chat action on the right, and open-in-main-window on the right.
- Header title layout should reserve the worst-case right action width even when the collapse-to-home action is hidden, so the title does not recenter when navigating between home, thread, and worktree-init states.
- Optional dismiss controls should change the left reserve deliberately; hiding the dismiss button should not leave an invisible clickable slot.
- The collapse-to-home action should dispatch a host command for the compact shell rather than routing the main app.
- The open-in-main action should dispatch a host command with the exact target path, not rebuild work identity locally.
- Empty/home content that focuses the composer rather than marketing content.
- Workspace dropdown can be hidden in the compact footer when space is constrained, but context must still be determined by the same start-conversation contract.
- New local conversation should reopen inside the hotkey window.
- The new-chat page should opt out of collapse-to-home because it already is the home state.
- The content can be visually simple, but the footer composer should still be the real start-conversation composer.
- The home page should show a small product mark and short prompt, not a landing-page tour.
- Start-conversation route builders should produce the same conversation paths used by the main app.

Hotkey thread details should include:

- Header title from thread title with fallback.
- Environment/project label.
- Main-window path for the same conversation.
- Redirect home if no conversation is available.
- Redirect target should depend on hotkey configuration: configured hotkey home when available, otherwise the normal home route.
- Detail layout should clear its header context on unmount.
- The compact thread page should mount the same conversation renderer with `allowMissingConversation`.
- The compact thread page should show an external footer so controls do not imply this is the primary window.
- Missing or unloaded thread data should not throw away the window.

Hotkey worktree-init details should include:

- Creating-worktree title.
- Main-window path to the worktree initialization page.
- Redirect home when the pending worktree ID is missing.
- Reuse the full worktree-init page logic, but pass compact-specific home and conversation path builders.
- When the worktree conversation becomes ready, reopen the resulting conversation inside the hotkey window.
- If the pending worktree ID disappears, replace navigation to home rather than leaving a dead worktree page in history.

The HCI rule: compact windows should be smaller entry points into the same workbench, not alternate apps with different semantics.

## Settings And Capability Surfaces

Agent settings should be organized around the real capability model of the app, not a generic preferences list.

At minimum, a mature coding-agent app needs settings sections for:

- Account.
- Appearance.
- General behavior.
- Keyboard shortcuts.
- Agent configuration.
- Git.
- Archived chats.
- Personalization and memory.
- Usage and limits.
- Computer use.
- Browser use.
- Local environments.
- Worktrees.
- Cloud environments.
- MCP servers.
- Connections.
- Plugins.
- Skills.

Each section should have a stable route or slug so command-menu navigation, deeplinks, and host messages can open exact settings screens.

Use canonical settings slugs that are stable even when labels are localized:

- `account`.
- `appearance`.
- `general-settings`.
- `keyboard-shortcuts`.
- `agent`.
- `git-settings`.
- `data-controls`.
- `personalization`.
- `usage`.
- `computer-use`.
- `browser-use`.
- `local-environments`.
- `worktrees`.
- `environments`.
- `mcp-settings`.
- `connections`.
- `plugins-settings`.
- `skills-settings`.

Settings titles and nav labels can be translated, but settings route slugs should not be translated. Host messages, command-menu entries, deeplinks, plugin setup flows, and settings-row CTAs should all target these slugs rather than matching visible strings.

The HCI rule is to group by user mental model:

- "How does the app look?"
- "How does the agent behave?"
- "Where can it run?"
- "What external capabilities can it use?"
- "What data/history exists?"
- "What shortcuts and controls do I have?"

Avoid burying high-risk controls inside generic advanced panels. Sandbox, computer use, browser use, MCP servers, plugins, skills, memory, and environments all deserve first-class surfaces because they change the agent's power and context.

## Automations And Scheduled Agent Work

Automations convert agent work from interactive chat into scheduled or recurring background labor. That makes them powerful and risky, so the UI needs more structure than a normal prompt box.

Automation creation should include:

- Automation title.
- Prompt or task body.
- Template picker for common recurring jobs.
- Schedule controls.
- Execution environment controls.
- Sandbox or permission explanation.
- Save.
- Save and run.
- A create-vs-template mode toggle.
- Template groups for common recurring work.
- Template selection that preloads title, prompt, and schedule.
- Template sections labeled "Status reports", "Release prep", "Incidents & triage", "Code quality", "Repo maintenance", and "Growth & exploration".
- Status-report templates for daily standup, weekly engineering summary, and weekly PR summary style work.
- Release-prep templates for weekly release notes, pre-release checks, and changelog updates.
- Incident/triage templates for nightly CI reports, CI monitoring, and issue triage.
- Code-quality templates for daily bug scans, test-gap detection, and performance-regression watching.
- Repo-maintenance templates for dependency/API drift, dependency sweeps, and AGENTS/docs synchronization.
- Growth/exploration templates for skill progression mapping and performance audits.
- Template cards that are ordinary local prompt cards, not a separate wizard, so selecting a template fills the same title, prompt, and schedule draft the user can continue editing.
- Template cards arranged in a two-column grid in the modal and a responsive grid in the larger overview surface.
- An accessible "Automation sections" section model for template groups even when the visual section navigation is hidden.
- Template mode implemented as an overlay inside the create modal, not as a separate route. The button should read like "Use template" in composer mode and "Create new" in template mode.
- Template overlay header should name the surface plainly, for example "Automation templates", while the base composer fades behind it.
- Selecting a template should close the overlay first, then apply the template title, prompt, and schedule to the same draft. That makes the user land back in the composer with editable prefilled fields instead of feeling like they left the flow.
- The overlay transition should reserve close-button space and animate height/opacity, so toggling templates does not snap the modal or hide the close affordance.
- A clear action when the draft has title or prompt content.
- A new automation fallback title before the user names it.
- Autofocus on the title input when the dialog opens in normal edit mode.
- Inline title editing in expanded/detail mode.
- A create modal and a detail editor that share the same draft contract.
- A draft shape that preserves status, schedule, execution environment, selected project roots, target thread, model, reasoning effort, and local environment config.
- Save disabled until title, prompt, target, model, schedule, and execution environment requirements are met.
- Disabled-save tooltip that composes multiple missing requirements into one readable sentence.
- Disabled-save tooltip requirements with user-action verbs: "Create title", "Add prompt", "Select project", "Select chat", "Choose where to run it", "Choose a model", and "Fix the schedule".
- Disabled-save tooltip grammar that capitalizes only the first requirement and lowercases continuation requirements before joining them as a natural-language conjunction.
- Different disabled-save suffixes for create and edit modes, so the sentence ends with "to create" or "to save".
- A create modal that reserves close-button space but prevents outside-pointer dismissal, so an accidental click outside the dialog does not destroy a draft.
- Escape should not close the create modal while a mention/autocomplete menu is active; the active menu gets first chance to consume Escape.
- Pointer-down outside the create modal should be prevented in create mode, while edit/detail contexts can use normal dialog behavior.
- The automation prompt composer should support the same high-value composition tools as chat: file mentions, skill mentions, app/plugin/native-app mention metadata, and autocomplete portals that render above the modal.
- Automation prompt Enter behavior should default to newline, with explicit submit buttons carrying the save/create intent. Scheduled jobs are prompts users will edit, not quick chat replies.
- A compact create footer that repeats execution environment, target project or chat, schedule, model, reasoning, Cancel, and Create controls near the submit action.
- Retry-save CTA when optimistic save failed and there is a pending draft to resend.
- Route state or URL query state for selected automation ID and create/edit mode.

Schedule controls should be explicit enough for recurrence:

- Schedule type.
- Interval.
- Daily, weekdays, weekly, hourly, or custom modes as product needs require.
- Cron-like schedule mode labels should be "Hourly", "Daily", "Weekdays", "Weekly", and "Custom".
- Heartbeat schedule mode should rename hourly to "Interval" while preserving daily, weekdays, weekly, and custom options.
- Human-readable summary of the resulting schedule.
- Distinct schedule option sets for cron-like automations and heartbeat automations.
- Heartbeat interval measured in minutes when appropriate.
- Normal hourly interval measured in hours.
- Numeric interval input that strips non-digits.
- Empty interval blur behavior that restores the previous valid value.
- Weekday picker for weekly schedules.
- Time picker for daily, weekdays, and weekly schedules.
- Time options generated at fixed 15-minute increments across the day.
- Time input should combine a native `type="time"` field with a custom list picker, so keyboard entry and predictable menu selection both work.
- Time picker button with `aria-expanded`.
- Scrollable time list with the selected/rounded time centered.
- Time options using tabular numbers and pressed state.
- Schedule popover width should expand for custom RRULE input, use a smaller width for ordinary hourly/daily controls, and use an intermediate width for heartbeat minute intervals.
- The time list should stop wheel propagation so scrolling the time picker does not accidentally scroll the surrounding dialog or rail.
- Clicking a time option should use mouse-down prevention to avoid stealing focus in ways that close the picker before the selection applies.
- Custom RRULE editor with monospace input and example placeholder.
- Custom RRULE placeholder can be concrete, for example `RRULE:FREQ=MONTHLY;BYMONTHDAY=1;BYHOUR=9;BYMINUTE=0`.
- RRULE summary fallback when the custom schedule cannot be summarized.

Execution controls should answer "where will this run?":

- Local project.
- Worktree or cloud environment when supported.
- Specific environment selector.
- Branch or base context where relevant.
- A compact "Run in" dropdown with selected checks.
- Tooltips for each execution environment option.
- Local execution when the automation runs in the selected local project.
- Worktree execution when the automation should create/use a worktree.
- Thread destination when heartbeat automations target an existing chat.
- Execution choices should be compact but explicit: "Local", "Worktree", and, when heartbeat/thread delivery is available, "Chat".
- "Local" help text should say the job runs directly in the selected project directory without creating a worktree.
- "Worktree" help text should say the job runs in a dedicated Git worktree created from the selected project, keeping the current checkout untouched.
- "Chat" help text should say messages go directly into the selected chat instead of running in a project folder or worktree.
- Execution option filtering based on the selected automation kind and existing automation.
- Local-project picker that only allows local projects when remote hosts exist.
- Worktree local-environment selector only when the selected execution mode is worktree and one project root is selected.
- Open-local-environments action that deep-links with workspace root and selected config path.
- Host row when host selection matters.
- Model dropdown disabled while model options are loading.
- Default model and reasoning effort derived from the first available model profile, with the automation draft treated as loading until profiles arrive.
- Model trigger fallback text "Loading model" when model options have not arrived or no selected model label can be shown.
- Reasoning trigger fallback text "Loading reasoning" when the selected model profile cannot yet provide supported reasoning efforts.
- Model menu items should show model display names, selected checkmarks, and optional descriptions as tooltips only when the locale/profile data supports them.
- Compact reasoning triggers can hide their text label and use a tooltip such as "{reasoning} reasoning" when space is tight.
- Reasoning dropdown constrained to the selected model's supported reasoning efforts.
- Reasoning effort reset when changing models would make the previous effort invalid.

Heartbeat target-chat HCI should be stricter than ordinary project selection:

- Only pinned local chats should be offered for new heartbeat automations.
- If the currently selected heartbeat chat is no longer pinned, keep it visible at the top and label it "unpinned" instead of silently dropping the selection.
- If another active heartbeat automation already targets a chat, show that chat option as unavailable rather than letting two background jobs race inside the same conversation.
- If no pinned local chats exist, disable the selector and show a direct empty-state note such as "Pin a local chat first to use heartbeat automations".
- Target-chat menu rows should include the chat title and, when available, the chat creation date so similarly named chats can be distinguished.

Sandbox warnings must be visible at creation time:

- Full-access automations are high risk because they can modify files, run commands, and access network in the background.
- Read-only automations may fail when tool calls require writing, network, or apps.
- Workspace-write automations may still need allow rules for commands outside the workspace.
- Sandbox details should appear as a compact icon tooltip in the create/edit header and details rail.
- Full-access warning should be visually dangerous and explain that background work may run commands and access network without asking.
- Read-only copy should explain likely tool-call failures.
- Workspace-write copy should explain failures outside the workspace and point to command rules.
- Rule links inside risk copy should open documentation in a new external surface.

Automation list HCI should include:

- Run now.
- Pause.
- Resume.
- Delete.
- Edit.
- Selected automation detail.
- "Automation not found" state.
- "Automation started" confirmation.
- Loading and pending states per automation, not just global spinners.
- Empty state with suggested automation templates and learn-more link.
- Empty-state template selection should open create mode with the selected title, prompt, and schedule already in the draft, instead of creating the automation immediately.
- Empty-state loading should use the same automation-specific animation language as automation rows, paired with a short "Loading..." label.
- Loading state with automation-specific loading animation.
- Current and paused sections only when each section has rows.
- Section headers that are also represented in an accessible sections model, even when side nav is hidden.
- Row icon changes for active, paused, and in-progress states.
- Workspace label fallback when no project label can be derived.
- Heartbeat row summaries should replace project text with a heartbeat/thread summary, so users know the job targets a chat rather than a folder.
- Schedule label hidden while row actions are visible on hover/focus.
- Row actions revealed on hover or while the row action menu is open.
- Run-now button disabled globally while any run-now mutation is pending.
- Run-now pending spinner only on the row being run.
- Run-now, edit, and more-options controls should have tooltips; the more-options trigger should expose an "Automation actions" style aria label.
- Keep the right-side schedule/status slot width stable, right aligned, and hidden with opacity while actions appear so hovering a row does not reflow the list.
- Row click selection should not fire after selecting pause/resume/delete from the menu.
- More menu should contain pause for active rows, resume for paused rows, and destructive delete.
- Header breadcrumb should show "Automations > automation name" in detail mode.
- Detail header actions should include pause/resume, delete, run now, and retry save when needed.
- Detail header pause/resume/delete can be icon-only when each has an aria label, while "Run now" should stay a primary text action because it is high-impact and time-sensitive.
- The retry-save action should appear as a primary "Save" button only after an optimistic update failed and the outgoing draft is still available to resend.
- Delete confirmation should name the automation and explain that future runs stop permanently.
- Missing automation detail page should explain that it may have been deleted or unavailable on this machine.
- Missing automation detail page should include a direct "Back to automations" action rather than leaving the user to use browser or shell navigation.
- Missing and empty states should live within the same thread-content max width as normal automation content, so the page does not visually jump between states.

For recurring work, users need confidence that the agent will not surprise them. That confidence comes from schedule clarity, sandbox clarity, and obvious pause/delete controls.

## Automation Inbox And Previous Runs UX

Automations need both a management list and a run history. The management list answers "what will run next?" The history answers "what already happened?"

Automation rows should expose:

- Current and paused sections.
- Icon state for normal, paused, and in-progress runs.
- Automation name.
- Workspace/project label, with a fallback when unavailable.
- Schedule summary or status label.
- Run-now action with per-row pending spinner.
- Edit action.
- More menu with pause/resume/delete.
- Disabled run-now while another run-now request is pending.
- Selected-row state.

Create/update/delete/run-now flows need optimistic feedback and rollback:

- Create success should refresh list state and close create mode.
- Create failure should keep the draft and show a toast.
- Create from an empty-state/template suggestion should still use the manual-page source in telemetry, with optional directive/template linkage recorded separately.
- Update can optimistically patch the list, but it must restore previous automations and draft status on failure.
- Delete should require confirmation and remove the row only after success.
- Run now should show "started" on success and a distinct failure toast on error.
- Create should record telemetry with source and automation metadata.
- Create success should support directive/template linkage when the automation came from a suggested task.
- Update should preserve server-owned last-run, next-run, created-at, and updated-at fields while optimistic state is pending.
- Pausing should clear next-run in optimistic list state.
- Update failure should mark the outgoing draft as retryable.
- If update fails because the automation is missing, the telemetry failure reason should distinguish missing automation from host errors.
- Delete should handle bridge-level `success: false` separately from thrown host errors.
- Delete success should clear the selected automation and return to the list route.
- Run-now for heartbeat automations should include target-thread collaboration mode and permission payload.
- Run-now for cron automations should use null collaboration/permission payloads.
- Run-now for heartbeat automations should first resolve target-thread state. If the target thread cannot produce collaboration mode or permissions, the UI should not fire a partial run.
- Run-now success should use low-friction positive feedback such as "Automation started"; failure should name the failed action, for example "Could not start automation".

The details rail for a selected automation should include:

- Status.
- Next run.
- Last ran.
- Runs in: local project, worktree, or heartbeat target thread.
- Host when host selection matters.
- Target chat for heartbeat automations.
- Project/folder picker for normal automations.
- Local environment selector for worktree runs.
- Repeat/interval schedule control.
- Model and reasoning controls for normal scheduled work.
- Previous runs list.
- Active, paused, and deleted status pills.
- Next-run pill and last-ran pill with "-" fallback when the automation has never run.
- Status pills should combine a colored dot with text, not rely on color alone.
- Last-ran labels should be relative and local: "Today at", "Yesterday at", weekday-at-time for the past week, and medium date plus time after that.
- Separate "Status" and "Details" labels so metadata does not blend into controls.
- The details rail should remain a fixed-width side rail with compact rows and end-aligned controls, so the editable prompt remains the main surface.
- Runs-in row with sandbox details for non-heartbeat automations.
- Chat row for heartbeat automations.
- Project row for cron automations.
- Environment row only for worktree cron automations.
- Host dropdown when host selection matters.
- Repeats label for cron schedule and interval label for heartbeat schedule.
- Hide model/reasoning rows for heartbeat automations when they are not user-selectable.
- Previous runs hidden for heartbeat automations if the product's history model only applies to cron runs.

Previous-run rows should be an inbox:

- Filter by automation ID.
- Sort newest first.
- Show loading, empty, and disabled archived states.
- Show title, project label, timestamp, unread dot, in-progress spinner, archived icon, or normal completed icon.
- Clicking a live row opens its thread.
- Archived runs should be non-clickable and explain why on hover.
- Context menu should toggle read/unread state.
- Use cached thread titles when thread IDs can be resolved.
- Fallback title order should be conversation title, run title, automation name, then untitled.
- Show source project/folder label when available.
- Show relative timestamp with exact ISO-backed timestamp available internally.
- Use content-visibility or equivalent row virtualization hints for long histories.
- In-progress rows should prioritize a spinner icon over unread or archived indicators.
- Openable unread rows should use the normal attention color; unread archived rows can use error color because they cannot be opened.
- Empty previous-run history can reuse a terse chat-history label such as "No chats"; do not invent a large empty state inside the metadata rail.
- Archived rows should still allow the read/unread context menu even when the row itself is disabled, because inbox state and openability are separate concerns.
- Previous-run row clickability should be derived from both thread ID presence and archived state; missing thread ID and archived status should produce the same non-openable cursor/opacity treatment.
- Right-side timestamps should have a stable minimum width, tabular numbers, and no wrapping.
- Loading with no rows should show a spinner instead of an empty state.
- Empty non-loading history should show a quiet "No chats" style row.
- Unread archived runs can use an error-colored dot because the user cannot open them.
- Archived rows should have disabled cursor/opacity and no open handler.
- Context-menu mark-read/mark-unread should remain available regardless of archived/open state when the row has read state.

Heartbeat automations need tighter eligibility than cron automations. They target an existing pinned/local thread and should be blocked when the thread is resuming, missing, unsupported, waiting on approval, waiting on user input, already in progress, or otherwise holding a pending request.

Heartbeat automation controls should additionally:

- Offer only pinned local chats as target options.
- Show an empty state telling the user to pin a local chat first.
- Preserve a selected target even when it is no longer pinned, but label it as unpinned.
- Target-chat menu rows should show title, an "unpinned" secondary label when applicable, and a created-date secondary label when available.
- Disable the target-chat selector when there are no eligible pinned chats, but keep the empty-state explanation visible inside the menu contract.
- Use interval scheduling rather than full cron controls.
- Hide project/model/reasoning controls when the target thread determines execution context.
- Block run-now when the target thread is waiting for human action or already running.

## Detailed Interaction State Machines

These state machines are useful when handing the doc to an implementation agent. They translate observed UI behavior into product contracts.

New chat state machine:

- User triggers new chat from sidebar, command menu, native command, project page, browser context, or popout.
- UI clears draft-scoped permission overrides.
- UI resolves project/workspace context.
- Route state receives focus nonce and optional prefill.
- Native-host paths dispatch the sidebar or full-panel command and use shared prefill when needed.
- Composer mounts or updates.
- Focus is applied even if route path did not change.
- Project, mode, model, memory, and sandbox controls render in their starting state.
- User submits or attaches context.

Turn rendering state machine:

- Raw protocol events stream in.
- Renderer classifies events into semantic units.
- Adjacent compatible units are grouped.
- Active units render expanded.
- Waiting-for-human units render above the composer or as prominent cards.
- When final answer begins, completed tool chatter becomes eligible for auto-collapse.
- Manual expand/collapse choices override automatic defaults.
- Errors remain inspectable.

Run-configuration marker state machine:

- User or policy changes model, reasoning, style, execution venue, or safety routing.
- UI records a typed synthetic event with stable ID, source, target, reason category, and affected turn boundary.
- Renderer chooses divider treatment rather than message bubble treatment.
- Marker resolves display labels from metadata, with safe fallbacks for unknown/custom values.
- Warning/help tooltip appears only when it explains a meaningful consequence or recovery path.
- Marker enters the transcript at the ordering point where the change takes effect.
- Search, export, and copy-as-Markdown preserve the marker as audit context without adding hidden policy or private prompt text.

Approval state machine:

- Agent requests permission or decision.
- UI renders a typed card with reason, body, and available choices.
- Keyboard shortcuts are active only while the card is focused or clearly current.
- User chooses approve, deny, allow with scope, or provide feedback depending on card type.
- Button enters loading state.
- Decision payload is sent.
- Card resolves to accepted, denied, expired, superseded, or failed state.
- Transcript preserves what was asked and what was chosen.

Composer submit state machine:

- User edits text or context.
- Composer derives submit eligibility.
- If disabled, the UI exposes the reason.
- Submit packages prompt, attachments, selected context, mode, model, cwd, and relevant settings.
- While running, the composer switches from submit to stop/queue/steer affordances depending on allowed interaction.
- If the user types during running, the message is queued, sent at an explicit boundary, or submitted as steering according to mode.

Attachment state machine:

- User adds file, image, selection, comment, failing check, review finding, or previous context.
- Composer creates a visible chip/tile immediately.
- If upload or metadata extraction is needed, chip enters loading state.
- User may open, preview, or remove the attachment before submit.
- Submit includes only visible, non-removed attachments.
- Failed attachment upload blocks submit or shows a clear retry/remove path.

Side-panel state machine:

- Timeline event or resource requests a visual/file/diff/browser surface.
- Side panel opens to the appropriate tab.
- Existing panel state is preserved when switching back to timeline.
- Tabs can be changed without losing loaded artifact state.
- Closing the panel should not destroy agent work or running processes.

Popout state machine:

- Global hotkey or menu opens compact composer.
- Pointer/focus interaction is reported to host.
- User selects project and start mode, or uses defaults.
- Local conversation creation opens the new thread inside the popout.
- User can collapse back to popout home, dismiss, or promote the thread to main window.

## Control Modality Taxonomy

Use different controls for different kinds of human-agent interaction. A strong agentic interface feels coherent because the same kind of decision always uses the same kind of UI.

Use primary buttons for:

- Submit.
- Stop.
- Approve current blocking action.
- Run now.
- Save.
- Save and run.
- Open a generated artifact.

Use secondary or ghost icon buttons for:

- Copy.
- Collapse/expand.
- Fork.
- Rate.
- Reveal details.
- Open side panel.
- Dismiss non-blocking surfaces.
- Header and toolbar actions.

Use split buttons when there is one obvious default action plus alternate targets:

- Open file.
- Open website preview.
- Open generated resource.
- Run in default environment with alternate environments available.

Use context menus for object-specific management:

- Thread pinning and section membership.
- Sidebar project management.
- Resource open-with actions.
- File actions.
- Message-level actions that are not part of the common hover row.

Use command palette entries for global or cross-surface actions:

- Search chats.
- Navigate to settings.
- Toggle panels.
- Start new chat.
- Open files.
- Switch threads.
- Run app-level commands.

Use slash commands for in-composer intent changes:

- Model.
- Reasoning.
- Status.
- Project.
- Plan mode.
- Memory behavior.
- Personality or instruction style.

Use cards for blocking agent-human decisions:

- Permission request.
- Command approval.
- Network approval.
- Patch approval.
- User input request.
- MCP/app elicitation.
- Implement-plan prompt.

Use chips and tiles for attached context:

- Files.
- Images.
- Selected text.
- Browser comments.
- Diff comments.
- Review findings.
- Pull request checks.
- Prior conversation context.

Use tabs for persistent parallel work surfaces:

- Transcript.
- Review/diff.
- Browser/preview.
- File browser.
- Terminal.
- Generated artifacts.

Use disclosure controls for detail that is real but not always needed:

- Completed tool calls.
- Reasoning summaries.
- Memory citations.
- Long command output.
- Long todo sections.
- Status diagnostics.

Use dialogs for destructive, high-risk, or setup-heavy flows:

- Archive many chats.
- Delete automation.
- Configure automation.
- Configure hotkey.
- Edit section/project names.
- Resolve disabled-submit reasons that need more than a tooltip.

Use toasts only for non-blocking feedback:

- Copied.
- Automation started.
- Settings saved.
- Archive completed.
- Background action failed when the user does not need to decide immediately.

The design rule is simple: the control modality should communicate the interaction's risk, scope, and persistence.

## Operation Feedback And Toast Taxonomy UX

Agentic products need a feedback taxonomy because the same app can copy text, mutate files, archive chats, request more quota, resume tasks, change models, connect apps, and start background work. A toast is useful only when the user does not need to stop and make a decision.

Use feedback surfaces by consequence:

- **Inline field error:** invalid form input, missing required config, unsupported auth parameters, or validation that the user can fix in place.
- **Inline row error:** setting write failure, failed capability row, failed file preview, failed automation row, or recoverable resource state.
- **Decision card/dialog:** destructive action, approval, permission, blocked checkout, archive confirmation, delete confirmation, or setup-heavy OAuth/config repair.
- **Transcript/tool row:** anything the agent did or tried to do as part of the task audit trail.
- **Toast:** non-blocking confirmation, copy result, retryable mutation failure, background operation feedback, or a status change the user can acknowledge without choosing.

Toast copy must be operation-specific:

- Say "Failed to archive chat", not "Something went wrong."
- Say "Failed to stop chat", not "Action failed."
- Say "Failed to rename chat", not "Could not update."
- Say "Copied working directory" and "Failed to copy working directory" as separate outcomes.
- Say "Copied conversation as Markdown" and "Failed to copy conversation as Markdown" as separate outcomes.
- For usage or credit actions, distinguish "Limit increase requested", "A limit increase was already requested recently", and "Could not request a limit increase."
- For owner notification, distinguish "Workspace owner notified", "Workspace owner was already notified recently", and "Could not notify your workspace owner."

Severity should match meaning, not emotion:

- Success toast for completed copy, save, request sent, owner notified, install complete, restore complete, or archive complete.
- Info/warning toast for model changes, cooldowns, stale-but-usable states, or behavior changes such as changing models mid-conversation.
- Danger/error toast for failed mutations, failed copy, failed resume, failed connection, failed setup, failed delete, or failed background cleanup.
- Avoid danger styling for cooldowns that are expected and harmless; they are informational success/notice feedback.

Use stable toast IDs when repeated events are likely:

- Resume errors should key by conversation so repeated retry loops update one toast instead of stacking.
- Model-change warnings should key by conversation or selection so repeated menu navigation does not spam.
- Apply/revert or connector-callback flows should key by operation or app.
- Long-running install/reset flows should update a single toast for pending, canceled, failed, and done states.

Toast primitives should make receipts predictable:

- Default toast duration can be short, around five seconds, and should include a close button unless the operation intentionally owns the toast lifecycle.
- Provide info, success, warning, danger, and custom levels, but keep the copy more important than the color.
- A toast call should return a close handle so long-running operations can close or replace their own receipt.
- Newer toasts should appear before older toasts in the stack.
- `customId`-style de-duplication should hide prior toasts for the same operation before showing the next state.
- Dismissing a toast should mark it hidden first; removal cleanup can happen after the exit transition.
- If a toast registers cleanup work, run it when the toast is removed, not merely when it starts hiding.
- `closeAll` is useful for shell or route transitions, but product flows should prefer operation-specific close handles.
- Toast content may be custom when it needs a link or richer inline action, but it should still obey the same level, duration, and close rules.
- Custom toast content should receive its own close handle and semantic level, so inline retry/open/dismiss actions can close the receipt without coupling to global toast state.

Do not use toasts as the only durable record:

- If the event affects the agent transcript, render a transcript item or tool row.
- If the event affects a resource, reflect the new state in that row/card/sidebar.
- If failure leaves a draft, queued item, annotation, setup form, or pending worktree intact, keep that object visible.
- If the user may need stderr, diff output, validation details, or conflict paths, put those details inline or in a dialog, not only in a toast.

Feedback should preserve user work:

- Copy failures should not clear menus or state.
- Prefill failures should still open a blank chat and toast the prefill problem.
- Automation create/update failure should keep the draft.
- OAuth callback failure should return to the setup surface with pending state cleared.
- Queued follow-up, browser/PDF comment, selected text, and attachment failures should restore the source composer/overlay.

Suppress noisy background feedback:

- Periodic refresh failures should be logged or shown inline on manual refresh, not sprayed as background toasts.
- Repeated unsupported paste/drop errors should be rate-limited.
- Screenshot or browser feedback should be keyed to the active conversation so one panel cannot toast into another.
- Idle status should not create notifications.

The HCI rule: toasts are receipts, not interfaces. They confirm, warn, or report a retryable failure, while the real control remains in the row, card, dialog, transcript, or settings surface that owns the state.

## Reversibility, Rollback, And Destructive-Action UX

Agentic interfaces mutate valuable work: chats, branches, worktrees, files, plugins, settings, OAuth state, automation schedules, and pending drafts. Users should be able to predict which actions can be undone, which actions can be recovered elsewhere, and which actions require confirmation before the system proceeds.

Classify mutations by reversibility:

- **Instantly reversible:** expand/collapse, pin/unpin, mark read/unread, side-panel tab changes, local filters, search scope, copied text, and non-persistent view preferences.
- **Recoverable elsewhere:** archive chat/task, unarchive chat, restore missing worktree, reopen generated resource, reopen a compact thread in main, reconnect an app, re-enable a plugin, retry import/setup, and restore a queued draft.
- **Rollback-managed:** optimistic rename, unarchive, reorder, pin, setting toggle, automation update, plugin enablement, and list-row removal.
- **Confirmation-required:** archive with attached automation, delete worktree, uninstall/remove plugin, clear browsing data, reset memory, reset local runtime, discard setup draft, switch branch with uncommitted changes, full-access enablement, logout, and destructive account/data actions.
- **Irreversible or external:** git push, force push, PR merge, cloud apply/revert, marketplace removal with external side effects, deleting local files/worktrees, and OS permission changes.

Every mutation should declare its recovery path:

- If undo is available, put undo near the receipt or inside the changed row.
- If recovery lives in settings, link to that settings section from the success receipt.
- If recovery is not possible, say so before the user confirms.
- If recovery depends on a snapshot, say whether the snapshot exists.
- If recovery may be partial, name partial success as a first-class outcome.
- If recovery is external, open the external system or show exact commands only when useful.

Destructive confirmation dialogs need concrete copy:

- Title names the object and action.
- Body names what will change and what will remain.
- Destructive button repeats the destructive verb.
- Cancel stays visually available and never becomes ambiguous.
- Pending state disables duplicate confirms.
- Errors keep the dialog or resource row recoverable.
- If the action archives related conversations before deleting a worktree, say that ordering.
- If uninstalling a plugin does not uninstall bundled apps, say that boundary.

Rollback-managed optimistic UI needs a transaction contract:

- Capture the previous list/order/row state before mutation.
- Update the UI only after the mutation starts.
- Disable only the affected target, not the entire page.
- On success, invalidate the precise queries that can now be stale.
- On failure, restore the previous snapshot before showing the error.
- Use a stable toast ID when repeated retries are possible.
- Never mark a suggestion accepted or clear a draft until the handoff is durable enough to recover.

Archive is not delete:

- Archive rows should hide or suppress the archived item only after the archive mutation starts.
- Archive success should tell the user where archived chats can be viewed.
- Archive failure should restore the row and show a specific error.
- Unarchive should optimistically remove the item from archived settings, rollback on failure, invalidate archived lists on settle, and offer "view now" or equivalent from the receipt.
- Archived threads should retain enough metadata to show title fallback, date/time, repository, host, and routing destination.
- Child/subagent archive behavior should not create misleading duplicate archived rows when parent handling owns the UX.

Delete is stronger than archive:

- Deleting a worktree should show linked conversations before deletion.
- If linked conversations must be archived first, archive them without cleaning the worktree, then delete the worktree.
- A delete failure should preserve the worktree row, linked-conversation list, and error receipt.
- Destructive cleanup settings should explain retention count, cleanup scope, restorable vs permanent cleanup, and disabled reasons.
- Do not hide a worktree row merely because delete was clicked; hide only after success or keep a visible pending state.

File and git mutations need higher-integrity recovery:

- Applying remote/cloud changes should require a local git root and should expose apply, revert, reapply, partial success, conflict, skipped, and not-git-repo outcomes.
- Revert is not generic undo; label it as reverting applied changes and key feedback to the same operation.
- Partial apply/revert should open an inspectable result dialog with applied, conflicted, and skipped paths.
- Branch switch blocked by uncommitted changes should open a recovery dialog, list blocking files, show diff stats when available, and offer commit-and-switch instead of failing from a menu.
- Force-push recovery should preserve upstream/refspec context and make retry/cancel consequences explicit.
- PR merge recovery should preserve backend-specific reasons such as merge-method policy, failing checks, or permissions.

Settings and capability mutations should be reversible in place:

- Switches show pending on the row being saved.
- Failed toggles rollback to the server value and show row-level or operation-specific error copy.
- Lock/admin policy should be visible before the user tries the mutation.
- Auth/connect flows should leave a pending state that can resume after browser return.
- Remove/uninstall flows should refresh capability lists after success and keep the user on a meaningful route if the current detail route disappears.

Drafts and human-authored content deserve special protection:

- Route prefills should not overwrite a dirty draft without warning.
- Edit-message failures should preserve the restored intent packet in the composer.
- Queued follow-up edits should preserve attachments, comments, selected text, browser/PDF context, and ordering.
- Setup/import/OAuth failures should preserve form drafts when correction is possible.
- Model/run-location changes should not erase prompt text or context chips.

Use confirmations sparingly but seriously:

- Do not confirm harmless reversible view changes.
- Do not confirm every mutation; use pending state plus rollback for low-risk settings.
- Do confirm irreversible, external, broad-scope, destructive, security-sensitive, or agent-autonomy-expanding actions.
- Confirmation copy should not shame the user or dramatize the action; it should name scope, consequence, recovery, and next state.

The reversibility rule: every action should answer, before or immediately after execution, "Can I undo this, where do I recover it, what changed, and what still exists?"

## Desktop Notifications And External Attention UX

Desktop notifications are not enlarged toasts. They are an external supervision channel for moments when the human may be away from the app: a turn completes, an approval is needed, or the agent asks a question. Because they cross the app boundary, they need stricter rules for suppression, routing, actions, and preference control.

Notification kinds should map to agent-state ownership:

- **Turn complete:** the agent finished a foreground or background turn and the user may want to inspect the result or reply.
- **Approval required:** the agent is blocked on a command, file edit, permission, or equivalent approval decision.
- **Question required:** the agent is blocked on structured user input.
- **Heartbeat/automation completion:** a scheduled or background run produced a completion that may or may not deserve attention.

Do not collapse these into one "agent notification" setting. Completion, approval, and question events interrupt the user for different reasons and should have separate copy, settings, and suppression behavior.

Turn-completion notifications should behave like this:

- Use the conversation title as the notification title when available.
- Use the last useful assistant message as the body after whitespace normalization.
- If a structured code-review result is recognized, summarize it as no findings, one finding, or N findings instead of dumping raw JSON.
- If a heartbeat/automation message explicitly says not to notify, suppress the notification.
- If a heartbeat/automation message explicitly provides notification text, prefer that text over visible transcript text.
- If no useful body exists, use a bland completion fallback rather than exposing an empty notification.
- Use a stable turn-derived notification ID when a turn ID exists, and fall back to a generated ID only when no turn ID is available.
- Include conversation ID and navigation path so clicking the notification opens the exact thread.
- Include a reply placeholder only when reply actions are supported and can route back to the thread safely.

Approval notifications should behave like blocking decision surfaces:

- Use stable IDs based on request ID so repeated updates replace the same notification.
- Title the notification by approval kind, such as command approval or file edit approval.
- Body should use the approval reason when present and a clear fallback when not.
- Include action buttons for approve, approve for session, and decline only when the backend can translate those actions into the same approval payload used by the in-app card.
- Keep notification action types semantic, such as approve, approve-for-session, and decline, rather than leaking UI button labels into the runtime.
- Notification decisions must round-trip through the same conversation/request ID as the transcript card. They are not a parallel permission system.
- Suppress approval notifications when the active focused window is already showing the same conversation; the in-app approval card owns attention in that case.
- Respect the permission-notification setting before showing these alerts.
- When an OS approval action arrives, route to the conversation first if it is local and owned by this host, then find the pending request by normalized request ID before making any decision.
- Map OS actions to domain decisions, not button text: approve -> accept, approve for session -> acceptForSession, decline -> decline.
- Dispatch command-execution and file-change decisions through their distinct approval handlers so notification actions preserve the same audit semantics as transcript cards.
- If the request ID is missing, no longer pending, or uses an unknown approval method, log the problem and do not manufacture a local decision.

Question notifications should behave like request-input cards:

- Use the conversation title when available; otherwise use a "need input" fallback.
- Body should say whether the user needs to answer one question, multiple questions, or an unknown question count.
- Use stable IDs based on request ID.
- Open the exact conversation when clicked.
- Suppress when the active focused window is already on that conversation.
- Respect the question-notification setting before showing these alerts.

External reply behavior should be conservative:

- Accept notification replies only when the payload has a conversation ID, host ID, non-empty text, and the active host still owns that conversation.
- Route replies through the normal conversation input path with cwd, approval policy, sandbox policy, collaboration mode, workspace roots, and other required run context.
- Notification replies should not smuggle model or reasoning changes; use the conversation's existing runtime configuration unless the user opens the full thread and changes settings visibly.
- Log reply failures, but do not pretend the reply was sent if the host rejects it.
- If the product cannot guarantee full context restoration from a notification reply, click should open the thread with the reply text prefilled instead of sending immediately.
- Native notification action payloads should include notification ID, action ID, action type, host ID, conversation ID, request ID, and reply text when present.
- Open actions should focus the origin window before routing when possible, because the notification belongs to the window that produced it.
- Local-vs-remote routing must be recomputed from conversation ownership at action time; do not trust that an old notification still belongs to the route it was created with.

Suppression rules matter more than volume:

- A user who is focused on the active conversation should not get duplicate OS alerts for the same blocker.
- "Only when unfocused" should mean the app window is not focused, not merely that the conversation is scrolled out of view.
- "Always" can notify even when focused, but should still avoid heartbeat events that explicitly choose not to notify.
- "Never" should suppress turn-complete notifications without disabling in-app unread or attention chips.
- Approval/question settings should suppress only those blocker notifications; they should not hide the in-app cards or task-row chips.
- Notification API permission requests should happen through a guarded service path with logging for missing APIs, default permission prompts, and request failures.
- Navigating to a local or remote conversation should hide notifications for that conversation so stale OS banners do not contradict the active route.
- Remote-task completion notifications should seed their previous unread map on first fetch, then notify only on false-to-true unread transitions. Startup should not replay notifications for every already-unread remote task.
- Remote unread turn notifications should use the remote conversation route, stable task ID, title fallback, and latest turn ID when available, with a generated suffix only as a last resort.
- Focused-window suppression should still skip the currently active conversation even when the remote task appears in a global current-task query.
- Remove missing task IDs from the unread tracking map as task query results change, so deleted or archived remote tasks do not keep stale notification state.

Notification preferences should be implemented as durable settings:

- Turn-completion mode: never, only when unfocused, always.
- Default turn-completion mode should be only when unfocused when no stored value exists.
- Permission notifications default on when no stored value exists.
- Question notifications default on when no stored value exists.
- Each setting row disables only while that setting is loading or saving.
- Menu items and toggles should have accessible labels that match visible copy.
- Notification rows should appear only in desktop shells that can actually deliver OS notifications.
- The native app badge count should be derived from unread/attention-worthy thread state, not from notification delivery success. A suppressed OS notification can still contribute to in-app unread state.

The HCI rule: external notifications are attention loans. Borrow attention only when the agent has completed meaningful work or needs the human to unblock progress, then route the user back to the exact stateful surface that owns the event.

## Attention And Priority Rules

Agentic UIs are fundamentally attention-routing systems. The app should decide what deserves the user's eye now, what can wait, and what should be recoverable later.

Priority order:

- Blocking human decisions.
- Active safety or permission state.
- Current running agent activity.
- User-composed unsent input.
- Latest assistant answer.
- Generated artifacts.
- Errors and failed tool calls.
- Completed tool chatter.
- Old messages.

Priority is not only visual stacking. It decides which surface owns interaction:

- A blocking approval owns the approval card, task-row chip, notification, and composer gating until answered or cancelled.
- A structured user-input request owns the request card and awaiting-response chip; ordinary composer text should not look like the primary answer unless the request supports freeform chat response.
- A running agent owns latest-turn preview and stop/queue/steer controls; old transcript work should not compete for primary attention.
- A dirty composer draft owns local visual priority over completed old work, because losing a draft is more damaging than hiding an old tool row.
- A generated artifact owns a resource card and side-panel/open action, but not the entire transcript unless it is the main answer.
- A recoverable infrastructure issue owns the surface that can fix it: missing worktree banner, disabled-submit dialog, remote settings row, capability setup row, or billing/status panel.
- An OS notification owns attention only while the app is unfocused or while the event is outside the active route; once the user opens the exact conversation, the in-app surface owns the event and stale notifications should hide.

Attention should escalate through surfaces:

- **Inline:** validation, small row failure, unavailable file preview, disabled local control.
- **Above composer:** immediate next-action blockers, queued follow-ups, latest-turn preview, background terminal cleanup, setup banners.
- **Transcript:** audit events, tool output, assistant answer, durable errors, approvals that belong to a specific turn.
- **Header/sidebar:** coarse lifecycle state, active/running/unread/awaiting approval/awaiting response, archive or resume state.
- **Side panel:** inspectable artifacts, review diff, browser, files, resource previews.
- **Desktop notification or overlay:** off-window completion, blocker, or background activity that needs human awareness.
- **Modal/dialog:** destructive, high-risk, setup-heavy, or conflict-resolution choices.

Attention should also decay:

- Running items can expire from ambient overlays after a short window if they are no longer active.
- Failed or waiting items can remain longer because they need correction.
- Review-ready/completed items can remain long enough to be noticed, but should not permanently crowd out newer blockers.
- Dismissals should be keyed to the specific turn or notification key so new work can reappear.
- Read state should update when the user opens the conversation, not only when a notification is dismissed.
- Old completed tool chatter should collapse after final answer starts, but should remain searchable and expandable.
- Stale OS notifications should be hidden when navigating into their thread.

Priority conflicts should resolve predictably:

- Blocking decision beats latest answer.
- Safety banner beats suggestion.
- Dirty draft beats route prefill.
- User-opened artifact beats automatic side-panel refresh.
- Active browser/diff/file focus beats global find only when that surface owns search.
- Current focused conversation beats OS notification.
- Explicit user expansion beats auto-collapse.
- Explicit user scroll position beats auto-scroll to bottom until the user returns near the bottom.

The above-composer area should be reserved for things that affect the next action:

- Pending approvals.
- Queued follow-ups.
- Latest-turn preview.
- Background terminal cleanup.
- Active subagent or background-agent status.
- Safety banners.

The transcript should carry audit and narrative:

- What the user asked.
- What the agent did.
- What tools ran.
- What changed.
- What the agent concluded.
- What decisions were made.

The side panel should carry spatial artifacts:

- Diffs.
- Files.
- Browser previews.
- Screenshots.
- Review findings.
- Resource previews.

The status/control surfaces should carry operating conditions:

- Model.
- Reasoning.
- Rate limits.
- Context usage.
- Project.
- Branch.
- Sandbox.
- Mode.

Old work should collapse once it stops being decision-relevant. Active blockers should never collapse automatically.

The attention rule: there should be one clear answer to "what needs me now?" across the header, transcript, composer, task row, side panel, overlay, and OS notification. If two surfaces disagree, the state model is leaking.

## Loading, Error, And Pending States

Every async action needs its own state. A single app-wide spinner is not enough for agentic work because several things can be happening at once.

Per-control loading states:

- Submit message.
- Stop run.
- Approval decision.
- Copy action.
- Upload attachment.
- Open file.
- Create chat.
- Create automation.
- Run automation now.
- Save sidebar order.
- Archive chats.

Per-surface loading states:

- Timeline initial load.
- Thread continuation load.
- Side-panel artifact load.
- Browser preview load.
- File metadata load.
- Settings section load.
- Automation list load.
- Attachment metadata extraction.

Full-page and overlay loading shells should be quiet but intentional:

- Center the loading mark in the available surface instead of pinning it to a corner.
- Support overlay mode for loading above existing content with a translucent primary background.
- Support fill-parent mode for panels where the loading state should occupy the current container, not the whole app.
- For standalone full-page loads, preserve the draggable desktop toolbar strip so the window remains movable.
- Treat the loading logo or shimmer as decorative with `aria-hidden`.
- Allow logo-less loading states when the surface already has enough visible context.
- Do not make the loading shell clickable unless there is an explicit debug or retry behavior.
- Keep debug labels out of normal production loading unless a dedicated debug flag is active.

Recoverable error states:

- Retry failed tool output fetch.
- Remove failed attachment.
- Re-run failed automation.
- Reopen failed resource in external app.
- Retry save of sidebar order.
- Retry settings mutation.
- Re-submit queued follow-up.

Irrecoverable or policy errors should still be inspectable:

- Permission denied.
- Tool unavailable.
- Sandbox blocked.
- Network blocked.
- File not found.
- Automation target missing.
- Project removed.
- Host disconnected.

Errors should preserve context: what action failed, what target was involved, what the user can do next, and whether agent work can continue.

Pending states need ownership:

- Key pending state by operation and target, such as conversation ID, request ID, app ID, file path, automation ID, branch name, or marketplace ID.
- A row-level operation should not freeze the whole page.
- A page-level operation should not erase stable controls that can still be inspected.
- A submit operation should preserve the draft until the backend accepts it.
- An upload operation should keep the attachment chip visible with per-chip progress/error/removal.
- A resume operation should use a stable toast ID or inline status so retry loops do not stack identical errors.
- A modal operation should disable conflicting choices but keep Cancel available unless cancel would corrupt the transaction.
- A destructive operation should show pending inside the destructive control, not only as a spinner elsewhere.

Loading states should preserve last usable content:

- Refreshing a PR body, diff, file tree, browser status, app list, marketplace list, usage data, or archived-chat list should keep the previous content visible when it is still usable.
- Add a subtle refreshing indicator or row-level shimmer instead of replacing content with a blank panel.
- Initial empty load can show a skeleton or centered loading message.
- Reload failure should keep stale-but-usable content with a visible retry or stale-state note.
- If content is too large, unsupported, or unavailable, show that as a typed state rather than indefinite loading.
- If a preview is being prepared, use preview-specific copy such as preparing preview, not a generic app spinner.

Error states should name the layer:

- **User-fixable:** invalid input, missing required field, unsupported local file, missing remote path, invalid branch name.
- **Environment-fixable:** host disconnected, auth expired, runtime unavailable, sandbox setup needed, worktree missing.
- **Policy-fixable:** permission denied, network blocked, approval denied, unsafe mode hidden.
- **Backend/transient:** failed refresh, failed archive, failed resume, failed install, failed copy.
- **Irrecoverable for this object:** file deleted, automation target missing, remote task archived, no rollout/session found.

Every error should answer:

- What was the user trying to do?
- Which object failed?
- Was anything already changed?
- Can the user retry?
- Should the user go to settings, sign in, restore a workspace, choose another target, or continue without this object?
- Did the agent continue, pause, or stop?

Disabled states should explain themselves:

- Buttons that cannot act should expose a tooltip, inline reason, or disabled-submit dialog.
- Disabled menu items should remain visible when their presence teaches capability and the reason is actionable.
- Hide controls only when the product or host truly cannot support the capability.
- Loading-disabled controls should retain their label so the user knows which operation is pending.
- Retry controls should be disabled only while the retry itself is pending.

Optimistic updates need rollback rules:

- Snapshot previous sidebar/order/archive/settings state before optimistic mutation.
- Cancel or pause conflicting in-flight queries before mutating visible lists.
- On error, restore the previous visible state and show operation-specific feedback.
- On settle, invalidate or refresh the exact query keys affected by the operation.
- If rollback is impossible, do not use optimistic UI; show pending until the durable state is known.

Optimistic UI is appropriate for low-risk local organization:

- Reordering sidebar items.
- Expanding/collapsing groups.
- Selecting tabs.
- Opening panels.
- Editing local draft fields.

Optimistic UI is risky for:

- Approvals.
- File writes.
- Sandbox changes.
- Deletes.
- Automation schedule changes.
- External app or network operations.

The loading rule: a serious agent UI can have dozens of simultaneous async operations, but each one must have a named owner, visible target, cancellation/retry behavior where possible, and a clear effect on the conversation state.

## Crash Boundaries And Fatal Error UX

A desktop agent app needs more than retry buttons for ordinary async failures. Renderer crashes, boot failures, terminal renderer failures, and diff renderer crashes need explicit boundaries so one broken subsystem does not make the whole product feel unrecoverable.

Fatal app errors should be honest and action-oriented:

- Show a clear page title such as "An error has occurred".
- State that the app or extension crashed before showing technical details.
- Render the error message and stack/details in monospace, whitespace-preserving blocks.
- Keep the page centered and readable rather than dumping raw logs into the full viewport.
- Add a short "some things to try" recovery list instead of leaving the user to infer next steps.
- Suggested fixes should name likely configuration/environment causes, such as invalid `config.toml`, IDE settings, WSL compatibility settings, or downloading a different extension/app version.
- Show actions for documentation, opening config, and reload/restart.
- Reload should restart the failed renderer/app surface, not silently create a new empty conversation.
- Open Config should go through the host bridge so the right file opens in the right environment.

Fatal error copy should separate public and private detail:

- Error and stack blocks are useful for local debugging, but should not be sent to telemetry as raw text without explicit diagnostic consent.
- User prompts, file contents, OAuth data, connector payloads, and browser snapshots should not be interpolated into fatal page headings or action labels.
- If logs can be included in a feedback flow, make that a separate explicit checkbox or trace-recording flow.
- Link to docs as a recovery path, not as a substitute for the local error message.

Subsurface crash boundaries should be scoped:

- A diff renderer crash should show a bounded "Diff failed to render" fallback inside the diff/file surface.
- A terminal renderer crash should keep the panel frame alive, state that the terminal encountered an error, explain that reloading the terminal can continue, and provide a Reload button.
- A failed PDF/document/image/artifact preview should show preview-specific error copy and keep external-open/download/copy-path fallbacks when possible.
- A crashed side panel should not collapse the whole transcript or clear the composer draft.
- A crashed app frame or tool iframe should tear down that frame and show reload/open-raw-output options rather than breaking the surrounding conversation.

Native renderer diagnostics should be quiet but decisive:

- Listen for renderer process disappearance on every managed window, not only on the primary transcript window.
- Ignore clean exits and app-quitting shutdowns so normal close/restart paths do not create scary crash reports.
- Fatal-report non-clean renderer exits with safe tags such as error type and reason, plus safe window/webContents IDs and exit code.
- Attempt automatic reload for a crashed window only when the window and webContents still exist.
- Guard automatic reload by webContents ID so a crash loop does not schedule endless reloads.
- Clear the recovery-attempt guard after a successful load finishes, not immediately after scheduling reload.
- Delay reload briefly so Electron can settle the crashed webContents before reloading it.
- Log reload failure as a warning with separated sensitive error detail.
- Report renderer unresponsive separately from renderer gone; unresponsive means the work identity may still exist but the UI needs recovery pressure.
- Main-frame load failures should be reported, but aborted loads should not become fatal noise.
- Validated URLs should be sanitized before telemetry; full URLs, local paths, query strings, and fragments can contain private work.
- Crash recovery should preserve the same window identity when possible instead of creating a duplicate owner window.

Crash recovery should preserve work identity:

- Reloading a crash boundary should target the failed subsystem when possible.
- If full app reload is required, preserve route, conversation ID, host ID, cwd, selected side-panel tab, pending approval state, and draft text when the host can recover them.
- If state cannot be preserved, say what may be lost before reload.
- A terminal reload should not imply the underlying shell process survived unless the host confirms it.
- A diff reload should reuse the same file/diff key instead of recomputing from current workspace state without warning.
- After app reload, resumable running work should show needs-resume or reconnect state rather than pretending it completed.

Crash boundaries need test-only visibility without user noise:

- Component boundaries should log safe component names, route IDs, and version/build metadata.
- Include stable boundary names such as terminal, diff, artifact preview, app frame, or loading page.
- Do not show internal React component names to ordinary users when a product label is available.
- Give support workflows a copyable report ID only after an explicit upload or feedback submission.
- Avoid repeating the same crash toast in loops; prefer one persistent fallback surface per crashed subsystem.

The crash-boundary rule: a fatal error page is a recovery surface, not a punishment screen. Preserve the user's work identity, show the technical detail that helps them or support debug, and provide concrete local actions without leaking private work.

## Empty, No-Results, And Unavailable State UX

Empty states are product states, not absences of UI. A SOTA agentic interface should distinguish "nothing has happened", "nothing matches", "nothing is available in this context", "data is loading", "data failed", and "the thing used to exist but is gone".

Classify empty states before rendering:

- **True empty:** the user has not created or selected anything yet.
- **Filtered empty:** data exists, but the current filter/search hides it.
- **No-results:** a search or command query produced no matches.
- **Unavailable:** the current host/account/workspace/platform cannot provide the surface.
- **Not configured:** a capability exists but needs setup, auth, install, or permission.
- **Unsupported:** the object exists but cannot be rendered in this surface.
- **Too large:** the object exists but exceeds safe display limits.
- **Missing/deleted:** the route or selection points at an object that no longer exists.
- **Loading initial:** data is not ready and no prior content exists.
- **Refreshing stale:** prior content exists and should remain visible while updating.

Each type needs different copy and action:

- True empty should suggest the first useful action.
- Filtered empty should mention the filter and offer clear/reset when useful.
- No-results should say no matches and keep the search input focused.
- Unavailable should explain the missing capability or host/account condition.
- Not configured should link to setup, install, connect, or settings.
- Unsupported should explain that the data exists but cannot be previewed here.
- Too-large should offer external open, download, or raw/copy paths when safe.
- Missing/deleted should route to recovery, archived data, home, or a parent list.
- Loading initial can use a skeleton or centered loading row.
- Refreshing stale should keep the last useful content visible with subtle pending copy.

Command menu empty states are mode-specific:

- Root mode with no matches should say "No matches", not show a blank list.
- Chat mode with an empty query and existing chats should show pinned and recent groups.
- Chat mode with no chats should show a create-chat empty state and action.
- Chat mode with a non-empty query and no matches can show no matches without replacing the query.
- File mode should defer to the file provider's loading/empty state instead of adding a generic no-results row on top.
- Suggested commands should appear only when the query is empty and no exclusive provider owns the menu.
- Commands requiring an empty composer should disappear or disable when a dirty draft would make them unsafe.

Side panels should have legitimate empty shells:

- A side panel opened with no selected tab should say "Nothing here yet" or equivalent.
- A browser tab with no URL should offer start-browsing copy, URL entry, and local server suggestions when known.
- A review/diff tab with no git repo should offer initialize/open/setup paths when supported.
- A review/diff tab with no changes should say no changes rather than showing an empty diff.
- A file browser with no provider rows should show the provider's empty row, not an empty menu.
- A resource preview that cannot load should preserve the resource card and offer open externally or reveal.

Sidebar and inbox empty states should preserve navigation:

- No tasks in a connection/project should say no chats or no tasks for that scope.
- Filtered task lists should say no tasks match the filter.
- Custom sections with no visible chats should still show the section if the section itself is user-authored.
- Archived-chat pages should distinguish empty archive from failed archive query.
- Automation inbox should distinguish no current automations, no previous runs, paused-only state, and missing detail.
- Pull request boards should distinguish no repositories, no PRs for this filter, loading PRs, and code-hosting CLI/auth unavailable.

Transcript empty states should not lie:

- New chat is a prepared composer state, not an empty transcript pretending a conversation exists.
- Missing conversation should not silently become a blank new chat.
- Context-only user messages should render their attachments/chips rather than an empty bubble.
- Empty assistant/tool wrappers should be omitted unless they carry status, error, or audit value.
- Empty generated content should say no content or unavailable content, not leave a blank gap.

Settings empty states should be scoped:

- A host-scoped settings page with no rows should say whether the host lacks that capability or whether data is still loading.
- MCP/server pages should show no servers plus add-server action when editable.
- Plugin/marketplace pages should distinguish loading, no plugins, marketplace unavailable, and partial-error states.
- Worktree settings should distinguish no worktrees, metadata loading, linked-conversation loading, and deletion failure.
- Local environment pages should distinguish no projects, no environments for a project, parse/read errors, and unavailable host runtime.

Avoid these empty-state mistakes:

- Blank white panel.
- Spinner forever after the first load has failed.
- "No results" while the real provider is still loading.
- "No matches" for chat mode when pinned/recent rows should be visible.
- Disabled row with no reason.
- Empty transcript where the route is missing or archived.
- Empty side panel that looks like a rendering bug.
- Empty resource card with only an icon and no recovery action.
- Generic setup CTA that does not name the missing capability.

Empty states should be keyboard- and screen-reader-friendly:

- Keep the search input focused after no-results rendering.
- Empty-state action buttons should be reachable in normal tab order.
- Decorative empty icons should be hidden from assistive tech.
- The empty title should be concise and specific.
- The empty description should say why the state exists and what action is available.
- Do not use only color or illustration to communicate unavailable/missing state.

The empty-state rule: never make the user infer whether a surface is blank because there is no work, no match, no permission, no configuration, a failed load, or a bug. Name the absence and give the next truthful action.

## Capability Gating And Eligibility UX

Agentic products have many conditional capabilities: local vs remote, projectless vs workspace, git vs non-git, desktop vs extension, account plan, host availability, installed runtime, connected app, enabled plugin, supported model, OS permission, feature flag, and organization policy. The UI needs one coherent eligibility model or every surface will feel arbitrary.

Classify why a capability is unavailable:

- Product not supported in this shell.
- Host disconnected.
- Host needs authentication.
- Host version too old.
- Runtime not installed.
- Workspace root missing.
- Projectless chat.
- No git repository.
- No remote project path.
- Cloud environment missing.
- Model does not support the mode.
- Account/plan lacks access.
- Organization/admin policy locked it.
- Plugin/app/skill not installed.
- Plugin/app/skill installed but disabled.
- OAuth or connector auth incomplete.
- OS permission missing.
- Operation in progress.
- Current draft would be unsafe to preserve.
- Current turn is running or blocked.

Then choose the presentation:

- Hide when the capability is impossible in this shell or would only create noise.
- Disable with a reason when seeing the option teaches the user what prerequisite is missing.
- Show a setup row when the user can fix the missing prerequisite from here.
- Show a route redirect when the current route is no longer visible after capability loading resolves.
- Show a read-only row when the object exists but cannot be edited at this scope.
- Show a loading row when capability data is not loaded yet.
- Keep a command available mid-draft when it only changes metadata for the next send.
- Require an empty composer when the command would replace or reinterpret the current draft.

Hide-vs-disable rules:

- Hide local-only actions in remote/cloud threads when there is no meaningful local equivalent.
- Hide platform-only controls outside supported desktop shells.
- Hide dangerous/power modes from the composer until visibility settings intentionally expose them.
- Disable a command when the user can satisfy the prerequisite and the disabled reason is useful.
- Disable a route/tab/menu item while data is loading if disappearance would make the UI jump.
- Show setup/connect/install when the capability is discoverable and recoverable.
- Do not show dead rows merely to advertise unavailable features.

Settings routes need capability-aware navigation:

- Filter visible settings sections by shell, host, account, feature flag, and selected host type.
- Wait for capability loading to resolve before redirecting hidden routes.
- Replace hidden settings routes with the first visible section so Back does not land on a dead section.
- Preserve route state such as selected host/app/tab during redirect when still meaningful.
- Host-scoped settings should remount or refresh when the selected host changes.
- Host selection needs a stale-selection fallback: if the selected remote host disappears or is no longer connected, fall back to Local instead of rendering broken host-scoped controls.
- Filter host-scoped project lists by the selected host: Local should show local projects only, while a remote host should show remote projects for that host ID only.
- Put Local first in the host dropdown, then connected remote hosts, with a checkmark on the selected host, stable truncation for long display names, and remote-host color cues.
- Disable the host dropdown, hide its chevron, and leave the selected host label visible when a page cannot safely switch host scope.
- If a host-scoped setting is locked by admin/project/global config, keep the row visible with lock reason and disabled control.
- If a config source cannot be edited here, say that directly instead of exposing a failing Save button.

Usage settings should be account-provider scoped:

- Show usage settings only for ChatGPT/account-provider authentication, not API-key, Bedrock, Copilot, or other auth methods.
- Enable the account-info query only when account-provider auth is active.
- Treat auth loading as usage-access loading.
- Treat account-info loading as usage-access loading only for account-provider auth.
- Show the Usage section only for plans that support it, such as Plus, Pro, and Pro Lite.
- Do not fetch live account-plan data for non-account-provider auth just to decide whether a settings row exists.
- While access is loading, keep navigation stable with a loading state instead of briefly showing and removing the section.
- When access is false, hide or redirect the route rather than showing an empty billing page that cannot work for the current auth method.

Command surfaces need eligibility filtering:

- Root command lists should filter by platform, host, browser availability, control-window availability, keyboard shortcut support, and runtime install support.
- Slash commands should honor `requires-empty-composer` when a draft has text.
- Commands that change context metadata, such as memory or status, can remain available mid-draft.
- Commands that would submit, compact, fork, or replace context should require idle/empty/supported state.
- Suggested command groups should only contain commands that can actually run or teach a recoverable setup path.
- Search should not surface hidden commands as broken rows.
- Disabled command rows need a human reason, not a boolean.

Composer run-location eligibility is especially important:

- Local mode requires a usable local workspace or projectless fallback.
- Remote mode requires a connected/authenticated remote host and mapped project path.
- Worktree mode requires a git root, desktop/runtime support, and worktree availability.
- Cloud mode requires cloud account access and a selected environment/config.
- Local permission controls should hide in cloud-only contexts where they do not apply.
- Worktree/environment controls should remain visible when they explain the selected launch target.
- If switching run location would invalidate current draft context, require confirmation or preserve the draft in a compatible form.

Side-panel eligibility should be capability-aware:

- File browser requires a workspace root or provider.
- Review/diff requires git/diff state or a remote review surface.
- Browser requires browser capability or setup.
- Terminal requires local runtime/terminal support and should remain separate from the side panel.
- The open-tab menu should omit impossible tabs and disable recoverable setup tabs with copy.
- Existing open tabs can remain visible after capability changes, but should show unavailable/stale state rather than crashing.

Tool/app capability gating should be visible at point of use:

- A tool call blocked by missing plugin/app setup should render a setup suggestion near the tool context.
- Installed-but-disabled should offer Enable when policy allows it.
- Auth-required should offer Connect/Login.
- Admin-disabled should explain that the user cannot enable it here.
- Not-installed should offer Install only if install is allowed in the current marketplace/account.
- Unsupported transport/config should route to settings or docs instead of a dead tool card.

Model and mode eligibility should avoid impossible combinations:

- Only show reasoning efforts supported by the selected model.
- Clamp custom/unknown model values to known safe choices or show fallback copy.
- Warn before mid-conversation model changes when behavior may shift.
- Disable image input when the selected model or route cannot accept images.
- Disable realtime/voice when microphone, browser APIs, account, or shell support is missing.
- Show plan/default mode switches only when both modes are available.

Eligibility decisions must stay synchronized across surfaces:

- Sidebar row.
- Thread header.
- Composer footer.
- Slash command.
- Global command menu.
- Settings route.
- Side-panel open menu.
- Notification action.
- Tool card setup suggestion.

If the composer says cloud is unavailable, the slash command and command menu should not offer a working cloud shortcut. If settings hides a capability, the thread header should not show a dead button for it.

The capability rule: show the user either a working action, a truthful setup path, or nothing. Never show an affordance whose only outcome is a generic failure.

## Version, Upgrade, And Compatibility UX

Agent products depend on moving pieces: model availability, model migrations, service tiers, desktop app versions, remote host versions, dependency bundles, plugins, and runtime sidecars. Version changes should be product states, not surprise behavior changes or generic failures.

Model availability and upgrade announcements:

- Show model announcements only on surfaces where the user can understand and act on them, such as home/new chat or an active local thread.
- Track seen models with stable persisted IDs so the same announcement does not reappear every launch.
- Distinguish new model availability from an upgrade path for the currently selected model.
- If the user is already on the new model, omit the secondary "continue current model" action.
- If the announcement promotes switching models, the primary action should set both model and default reasoning effort together.
- If switching fails, leave the announcement or visible model control recoverable rather than silently dismissing.
- Include a Learn more link only when there is a safe public announcement URL.
- External links should open in the browser with `noreferrer`-style behavior and no private workspace context in the URL.
- Log viewed, dismissed, and CTA clicked events with source and model metadata, not prompt or transcript content.
- Dismissal should persist immediately so a user who chose not to switch is not nagged.
- If the user later manually switches to the model, mark the relevant announcement as seen.

Capability announcement modals:

- Use feature/announcement modals sparingly; they should explain a behavior change or new work mode, not act as generic marketing.
- Include a clear title, short body, optional media, close affordance, secondary dismiss action, and primary action.
- Primary actions should perform a concrete state transition, such as enabling Fast mode, opening Plugins, or setting a model.
- Secondary actions should keep the current behavior, not hide a setting the user needed.
- Announcement copy should say what changes in future tasks, not only that something is new.
- If the announcement depends on plugin availability, refresh capability state before deciding where the primary CTA routes.
- Track viewed/dismissed/CTA clicked with stable announcement IDs.
- Do not show announcement modals over blocking approvals, OS permission setup, OAuth return, or destructive confirmations.

App sunset and update-required screens:

- When the app version is no longer supported, render a blocking full-screen update-required state instead of letting the user start broken work.
- The screen should say Update required and explain that this version is no longer supported.
- If the desktop updater is expected to run, show a visible updater/progress affordance.
- Provide a manual download fallback link.
- Choose manual download URL by platform and release channel.
- Open manual download through the host/browser bridge rather than relying on an in-webview navigation.
- Do not show the normal composer, sidebar, or command menu behind a hard sunset state.
- Keep copy short and operational; this is a recovery screen, not an announcement.

The update recovery action should be a state machine:

- Idle before the first update check should show a primary or outline action such as "Check for updates".
- Idle after a check found nothing should switch to "Check again for updates" so the user understands a check already ran.
- Checking should disable the action, show a spinner, and say "Checking for updates".
- Downloading should disable the action, show a spinner, and say "Downloading update".
- Ready-to-install should show an enabled action such as "Update app" and dispatch an install-update host command.
- Installing should disable the action, show a spinner, and say "Installing update".
- The action label should never imply that clicking will continue a task; it is app recovery, not agent continuation.
- The update flow should not expose partial internal updater state as raw codes; map lifecycle states to user-visible verbs.
- If the updater cannot recover automatically, keep the manual download link visible and platform/channel specific.
- If the page was opened with an initial update-check request already in flight, initialize the local button state so it does not briefly claim no check has happened.

Architecture mismatch warnings should run before the app shell starts:

- Gate the warning narrowly. Check packaged x64 builds on ARM-based systems only, then ask the OS whether the process is running through an architecture translation layer.
- Show a native warning dialog before initializing the updater or main app bundle.
- The title should name the app and the mismatch: the x64 build is running on an ARM-based machine.
- Detail copy should explain that the x64 build still works through translation, but the native architecture build launches faster and performs better.
- The primary/default/cancel path should be Quit so the safest action is selected by Return, Escape, or dialog close.
- Continue Anyway should be an explicit secondary choice; continuing returns to ordinary app startup without creating an in-app warning state.
- Localize the dialog through the same native-intl path as startup strings, but fail open if localization or dialog display crashes. A warning that cannot be rendered should not brick app startup.
- Do not render this inside the chat shell, composer, or settings page. The problem is the native binary architecture, not the agent, account, model, or workspace.
- Do not persist the choice as a product preference unless the app has a clear "do not warn again" affordance. This source path presents a startup decision, not a durable setting.

Remote host compatibility:

- A remote host can be connected, connecting, disconnected, login required, update required, restart required, or restart now.
- Badges should use those exact semantic labels and tooltips.
- Update-required copy should name the minimum required version and current version when known.
- Restart-required copy should name installed version and currently running version when known.
- Restart now is an action, not a passive status. It needs a warning that restarting can kill the current remote agent process and stop ongoing chats on that host.
- If exact versions are unavailable, fall back to generic restart/update copy rather than blank labels.
- Remote compatibility problems should show both in settings/connection lists and at point of use in threads.
- Login-required and update-required are different; do not send the user to auth when the real blocker is old software.

Remote connection badges should carry status without stealing layout:

- If there is no remote state yet, render nothing rather than a fake disconnected badge.
- Connecting should use a spinner with motion-safe animation only.
- Connected should be a small green dot; disconnected should be a muted dot; error should use a red alert icon.
- The visual mark should be icon-sized, self-contained, and stable so thread headers do not resize when the connection changes.
- Passive states should be spans with `role="img"` and an accessible label.
- Actionable states should become icon buttons with `aria-label`, tooltip text, `no-drag`, and event propagation stopped so clicking the badge does not activate the surrounding thread row or title bar.
- Login-required should route to a login action if the current surface supplied one; otherwise it should route to Settings > Connections when settings are available.
- Update-required should route to connection settings when settings are available, because the fix is software update, not authentication.
- Restart-required should offer Restart now and attach warning tooltip copy that this can kill the running remote agent process and stop ongoing chats on that host.
- Connection-failed should display the specific message in the tooltip while keeping the compact badge label as Error.
- Tooltip copy should be the long-form truth; the badge label should stay short enough for assistive tech and compact headers.

Dependency bundle compatibility:

- Show current dependency bundle version when known.
- Use Checking, Not installed, problem, install progress, and current states instead of raw missing-binary errors.
- Diagnose should be an explicit action that records structured diagnostic logs.
- Repair/reinstall/reset should be visible operations with progress, cancel where supported, success/failure/canceled/no-op feedback, and query refresh.
- If diagnostics find problems, route the user to repair or feedback rather than leaving a console error.

The compatibility rule: when the platform changes under the user, tell them what changed, what version/state they are on, what action is available, and whether the change affects the current task or future tasks.

## State Persistence, Sync, And Recovery UX

Agentic interfaces feel trustworthy when their local state survives reloads, window switches, compact overlays, route changes, and host reconnects. Persistence should be designed as product behavior, not as incidental storage.

Persist state that represents user-authored organization or explicit viewing choices:

- Sidebar section membership and ordering.
- Pinned threads.
- Collapsed sidebar groups.
- Sidebar scroll position.
- Per-conversation turn collapse/expand choices.
- Conversation scroll offset or bottom-distance where needed.
- Side-panel active tab and open tab identity.
- File viewer reading preferences such as wrap/rich preview/git blame.
- Selected repository or board filters when they are working context.
- Model/reasoning/speed/project defaults when the user deliberately changed them.
- Notification preferences, permission-mode visibility, ambient-suggestion preferences, and memory settings.
- Worktree setup/pending-worktree metadata that represents real work in progress.

Keep state local or ephemeral when persistence would be harmful:

- A draft prefill that should be consumed once.
- A focus nonce whose only job is to re-trigger focus.
- Hover state.
- Open tooltip state.
- Unsaved modal input unless the modal is an explicit draft surface.
- A one-off approval choice that the backend did not promise to persist.
- A stale disabled reason after the underlying condition has changed.
- Temporary drag/drop overlay state.
- Transient notification reply text after the reply is sent or cancelled.

Cross-window and host sync need a reconciliation model:

- Register persisted state keys centrally so the host can sync known keys rather than scraping arbitrary component state.
- While the initial persisted-state sync is unresolved, render a lightweight loading shell for the app provider rather than flashing default sidebar, setting, or collapse state.
- On initial host sync, merge host state with legacy/local state and pending external updates.
- After a successful initial host sync, migrate legacy-only keys into the host-backed store so older renderer state is not stranded in local fallback storage.
- If the host does not respond within a bounded timeout, continue with legacy state and log the fallback instead of blocking the whole app shell forever.
- After initial sync, host updates should update local state and local writes should dispatch host updates.
- If local writes happen before host sync completes, keep them as pending external updates and merge them once host state arrives.
- Deleted persisted values should be represented explicitly, not confused with absent initial values.
- Persistence writes should be debounced or serialized when the user is dragging/reordering/scrolling.
- Scroll persistence should flush on unmount so the last visible position is not lost.
- Persisted keys should be stable across renames, route aliases, and host shell variants.

Recovery rules:

- A failed persistence write should not silently lie. Either rollback visible state, keep the visible state and show a targeted error, or retry in the background with logging if the state is non-critical.
- User-authored organization such as sidebar sections needs rollback or reconciliation if persistence fails.
- Draft-affecting persistence failures should preserve the draft and explain what did not save.
- A stale persisted selection should fall back to the nearest valid option: first available repo, current host, default model, open tab empty state, or home route.
- If a thread is forked, migrated, archived, or deleted, persisted references to its old ID should be updated or pruned without duplicating membership.
- If a workspace path disappears, persisted cwd/root state should become a missing-workspace banner rather than crashing navigation.
- If host sync returns state older than a local pending write, the pending write should win until the host confirms or rejects it.

Persistence should not erase intent:

- Route changes should not wipe dirty composer drafts.
- Opening a side panel should not reset transcript scroll.
- Switching tabs should not destroy loaded preview/search/comment state.
- Starting a new chat should clear one-off draft permission overrides but preserve global/default permission settings.
- Editing a queued follow-up should restore the whole intent packet into the composer before removing the queued row.
- A failed submit/edit/queue should keep the user's text, attachments, comments, selected text, and context chips visible.
- A host reconnect should mark resumable threads as needing resume without deleting their transcript or row metadata.

The persistence rule: store the user's workspace memory, not accidental UI noise. Anything that encodes organization, orientation, or unrecoverable intent deserves a durable model; anything that represents hover, animation, or one-off consumption should stay ephemeral.

## Native Shell Bridge And Desktop Boundary UX

A desktop agent UI is not only a React surface. It is a renderer cooperating with a native shell that owns windows, drag regions, OS notifications, global shortcuts, persisted state, external browsers, and sometimes filesystem context. The HCI contract should say which side owns each responsibility.

Renderer responsibilities:

- Render task state, transcript, cards, panels, menus, and settings.
- Keep component state accessible and keyboard-operable.
- Decide which in-app surface owns the current attention.
- Package structured payloads for chat, approvals, notification replies, comments, and file opens.
- Use stable host message names and typed payloads for shell requests.
- Keep fallbacks visible if a host capability is missing.
- Avoid pretending a host-only action succeeded before the host confirms it.

Host shell responsibilities:

- Open, focus, dismiss, collapse, and promote windows.
- Manage draggable regions, safe-area insets, always-on-top, pointer pass-through, and floating overlay placement.
- Deliver OS notifications and notification actions.
- Open external browsers, native file managers, and editor targets.
- Persist cross-window state and broadcast updates.
- Report app/window focus, active route, host availability, and native permission state.
- Provide local filesystem paths and active workspace roots when the renderer cannot safely infer them.

Bridge actions should be auditable:

- `open-in-main-window` style actions should carry the exact route/path.
- Compact-window dismiss/collapse actions should dispatch to the host shell, not fake route changes inside the renderer.
- Always-on-top toggles should dispatch desired float state and reflect selected state in the button.
- Desktop notification actions should include notification ID, conversation ID, request ID, host ID, and action type.
- Persisted state updates should include key, value, and explicit deletion.
- Drag start/move/end should report pointer coordinates or velocity only to the shell layer that needs them.
- External-open actions should use a trusted host path and log failures where the user can see a retry path.

Native window-context shortcuts should respect the bridge boundary:

- The host owns global registration, focused-window lookup, and active/inactive registration state.
- The renderer owns consent, permission setup, and the decision to attach any visible context.
- The host event should be a typed intent, such as `native-window-context-shortcut`, not a payload containing screen contents.
- If no focused live window exists, the host should no-op with a safe reason rather than synthesizing context from stale state.
- Settings should display host-returned supported/configured/active state instead of guessing from the saved accelerator string.
- Shortcut mutation should be transactional: validate, register, persist, or roll back and leave the previous user-visible value intact.

Window identity should be host-scoped:

- Track primary windows by execution host, not only as one global main window.
- Keep both a last-active primary window per host and a global last-active primary window.
- When a command targets a host, prefer that host's last active primary window, then fall back to another non-destroyed primary window for the same host.
- When no suitable primary window exists, create a new primary window for the requested host and route it with the same initial route packet used by existing windows.
- Opening a local task, remote task, or host settings route must not accidentally focus a stale primary window for a different host.
- Register every window with both window ID and webContents ID so later renderer messages, host lookups, crash reports, and focus changes can be attributed to the right host.
- On close, remove destroyed windows from host maps and clear last-active references that point at the closed window.

Renderer messages should survive window readiness:

- If a window's webContents is not ready, queue route, focus, notification, or host-state messages instead of dropping them.
- Flush queued messages only after the renderer has marked the webContents ready.
- If the webContents is destroyed before readiness, delete the queue rather than delivering stale commands to a replacement surface.
- Do not assume a window is ready just because the BrowserWindow object exists; the renderer may not yet have installed route handlers, shortcut state, or persisted-state listeners.
- Use this queue for native commands that arrive during startup, deep-link flush, compact-window creation, and remote-host window creation.

Renderer readiness should be a host handshake, not a timing guess:

- The renderer should send one explicit `ready` message after installing its route, persisted-state, shortcut, and shell-message handlers.
- The host should mark that webContents ready, then rehydrate shell-owned services in one place: file preview readiness, thread overlay readiness, activity overlay readiness, terminal tracking, custom prompts, persisted atom state, app-update state, install-progress state on platforms that need it, and sampling/diagnostic state.
- Pending shell messages should be keyed by webContents ID, appended while not ready, flushed in insertion order after readiness, and deleted before sending so a reentrant message cannot duplicate the same queue.
- Forgetting or destroying a webContents should clear ready state, pending messages, app-shell shortcut state, and debug-window references for that webContents.
- Broadcast helpers should target registered windows or windows for the requested host. Do not send host-scoped shell commands to every BrowserWindow just because it exists.
- Readiness is only a transport contract. The renderer must still handle missing conversations, hidden capability routes, stale settings, and unloaded data as visible product states after the message arrives.

Primary-window bounds are product state:

- Persist normal bounds on close and app-quit, scoped by host when the app supports multiple hosts.
- Clamp restored width and height to the product's minimum usable size before applying them.
- Restore saved bounds only when they intersect an available display work area; offscreen saved positions should fall back to a fresh centered/default placement.
- Persist maximized state separately from normal bounds and maximize after the window is ready to show.
- When the minimum usable size changes, resize non-maximized, non-fullscreen windows up to the new minimum without disturbing fullscreen or maximized windows.
- Window restore should make the app recoverable after display changes, unplugged monitors, or old tiny bounds; it should not strand the user's active agent work offscreen.

Focus and visibility should report back to the renderer:

- Showing a minimized window should restore it before focusing.
- If a platform requires a special focus path, keep it host-owned; for example, a host may briefly use always-on-top on Windows or explicit app focus on macOS to satisfy a user-triggered open.
- After focus, blur, show, and hide events, send a renderer event so notification suppression, keyboard scope, composer focus, and compact-window controls can update from real window state.
- Do not let renderer code guess whether the app is focused by tracking clicks; the native shell is the source of truth.
- Focus stealing should be tied to user-initiated events such as notification action, deep link, tray click, or explicit open-main command.

Navigation inside the app shell should be locked down:

- Main-frame navigation should stay inside the trusted renderer origin or packaged file route.
- Same-origin development navigation may be allowed, but cross-origin HTTP(S) navigation should be prevented and opened externally instead.
- Packaged file navigation should allow only the same packaged route, not arbitrary file URLs.
- Popup windows should be denied by default; allow only explicitly owned internal windows such as a browser-comment popup with the expected frame name, owner, and URL.
- External `window.open` and main-frame navigation attempts should go through the host external-open path with nonfatal error reporting.
- Subframe `app:` navigation and redirects should be prevented so embedded content cannot replace or manipulate the app route.
- This rule turns the app frame into a stable workbench rather than a normal web page where any link can take over the shell.

Window appearances should be separate contracts:

- Primary windows, secondary windows, HUD windows, compact hotkey windows, avatar overlays, global dictation overlays, and comment popups should not share one generic BrowserWindow preset.
- Define size, minimum size, resizability, focusability, taskbar behavior, shadow, transparency, always-on-top, and webview permission per appearance.
- Enable embedded webviews only for appearances that actually need them, such as primary workbench surfaces, hotkey thread mirrors, or HUD surfaces.
- Small overlay appearances can skip minimum-size constraints because their geometry is controlled by content and host placement.
- Global dictation and ambient overlays should be always-on-top and non-disruptive; they should not look or behave like normal primary work windows.
- Browser comment popups should be parented to the owning primary window, hidden until positioned, and closed when their owner is destroyed.
- Auxiliary windows should be one-per-owner for each owner webContents, mapped by owner and by webContents ID, and cleaned up when either side closes.

Native chrome should follow platform materials without changing behavior:

- On macOS, primary windows can use hidden inset title bars and vibrancy when translucent chrome is enabled; opaque mode should switch materials without changing route or ownership.
- On Windows, primary windows can use a hidden title bar overlay with theme-aware symbol color and Mica when appropriate.
- Floating overlay windows should usually be frameless, transparent, skip the taskbar, and disable minimize/maximize/fullscreen affordances.
- Updating the OS theme should refresh window backdrops and title-bar overlay colors for existing windows, not only for newly created windows.
- Page title changes from renderer content should be suppressed for primary, HUD, and compact hotkey windows so the native title remains app-controlled and route-stable.
- On Windows, remove or hide native menus where renderer chrome owns the interaction, while keeping application menu commands available through the proper native command registry.

Desktop chrome needs separate layout rules:

- A draggable title bar is not a normal header. Interactive controls need no-drag treatment.
- Header titles should reserve left/right safe-area space for native window controls and action buttons.
- Compact windows should use icon buttons with tooltips and aria labels because text labels often do not fit.
- If native window chrome already provides close, do not duplicate close inside the renderer.
- If a compact or overlay window can be promoted to the main app, the route should preserve the same conversation or pending worktree.
- If a thread is not hydrated yet, compact/thread overlays should tolerate missing data and show a recoverable shell instead of closing.

Bridge fallbacks:

- If native new-chat command exists, dispatch it; otherwise route to the normal new-chat surface with equivalent state.
- If OS notifications are unavailable, keep in-app chips/cards/rows fully functional.
- If host persisted-state sync times out, continue with legacy renderer state and log the fallback.
- If external browser auth cannot open directly, show browser-fallback copy and keep the connection/setup surface pending.
- If a host capability is unsupported on the current platform, hide or disable the control with capability-specific copy.
- If an open-in target list is still loading, show a disabled loading row rather than omitting the action group.

Security and trust rules:

- Do not let web content or embedded apps send arbitrary host commands; validate bridge calls against allowed methods and payload schemas.
- Separate renderer display labels from sensitive host payloads in logs.
- Host commands that mutate files, permissions, windows, or external apps need operation-specific feedback.
- Bridge-level `success: false` should be handled differently from thrown transport errors.
- Every host action that changes durable work should update the same visible state model as the in-app action.

The bridge rule: the renderer should feel native without hiding native boundaries. Users should never have to know about IPC, but they should see accurate state when a window opens, a notification replies, a file launches externally, or host sync falls back.

## External Opens, Native Handoffs, And Return UX

External handoffs are part of the core interaction model in a desktop agent. The app frequently sends the user to a browser, code-hosting provider, an editor, a file manager, system settings, OAuth, marketplace setup, or another native app. Those transitions must be visible, reversible when possible, and tied back to the originating task.

Classify external handoffs by destination:

- **In-app browser:** opens a URL inside the agent workbench, preserving current conversation ownership.
- **External browser:** opens a URL outside the app through the host shell.
- **Editor/file target:** opens a file, path, line, or column in the user's preferred editor or alternate target.
- **File manager/reveal:** opens the containing folder or reveals a generated artifact.
- **System settings:** opens OS permission pages such as Screen Recording or Accessibility.
- **Provider web page:** opens code-hosting provider checks, PRs, connector settings, account pages, docs, billing, marketplace, or external admin pages.
- **OAuth/browser setup:** opens an auth flow and expects a callback or pending external finish.
- **Native app target:** opens or allows a computer-use target app.

Labels should disclose boundary crossing:

- Use "Open in browser" for in-app browser when that is the product's embedded browser.
- Use "Open in external browser" when the system/default browser will open.
- Use "Advanced settings (opens ...)" when a settings action leaves the app.
- Use "Open System Settings" for OS permission handoff; do not call it "Continue" or "Allow" when the user still has to act in the OS.
- Use "Open in {target}" for the preferred editor/app and "Open with" for alternate targets.
- Add an external-link icon when a CTA leaves the app, especially in compact settings rows or connector modals.
- Tooltips should say when a section opens externally during alpha/beta rather than making a dead-looking settings row.

Menus should separate open actions by consequence:

- Primary open target first.
- Alternate "Open with" submenu next.
- Utility actions such as copy path/copy link after a separator.
- Destructive or mutation actions away from external-open actions.
- Loading row when open targets are still being discovered.
- Disabled reason when a target cannot be resolved.

Markdown and transcript links need a safer context menu than a raw anchor:

- Normalize bare `www.` URLs before opening.
- Offer open in product browser when the URL can safely load there.
- Offer open in external browser when the user needs their normal browser/session.
- Offer copy link.
- If the route/window cannot host the in-app browser, fall back to host browser open.
- Prevent default navigation so a webview click does not replace the app route.

File/editor handoff rules:

- Resolve cwd, host ID, path, line, and column before enabling open.
- Query available open targets before showing target-specific rows.
- Show a disabled "loading available apps" row while target discovery runs.
- Remember the preferred target when the user chooses one with persistence enabled.
- Keep side-panel tab state and current conversation intact after external open.
- If the target list fails, preserve copy path and side-panel open options.
- Do not silently switch host or workspace just because a file path looks similar.

Browser external-open behavior:

- Do not open an empty URL.
- Normalize the URL visible in the address bar before dispatch.
- Log the semantic external-open event with safe metadata before opening.
- Dispatch through the host shell with an explicit external-browser flag.
- Keep the in-app browser tab open and unchanged after launching the external browser.
- External open should not count as navigation in the in-app browser history.

OAuth and connector setup need durable pending state:

- Clear stale pending state before starting a new external auth flow.
- Store app ID, app name, host, OAuth state, return route, and resume target.
- Close or park the current modal so the user sees that work has moved to the browser.
- Show waiting-for-callback, finishing connection, browser fallback, missing URL, unsupported auth, and load-error states.
- Refresh connector/app/plugin queries after callback success or failure.
- Clear pending state in a finally path so stale setup does not poison future installs.
- Route back with replace so the callback does not become a confusing back-stack page.

System-settings handoffs require stronger guidance:

- Name the exact OS permission needed.
- Provide a primary Open System Settings action only for states where that is the next useful step.
- Include restart or try-again guidance after permission changes.
- Keep the setup dialog guarded against outside-click/Escape dismissal while the OS state is being checked.
- Refetch permission state when the user returns to the app.
- If the sidecar or permission helper is missing, show that state instead of repeatedly opening settings.

Settings rows that open externally should still feel like settings:

- They need keyboard activation with Enter/Space.
- Collapsed settings sidebars still need accessible labels or tooltips.
- External sections should show an external cue and use `noopener,noreferrer` when opened with a direct window call.
- If a section is hidden by capability gating, redirect only after loading resolves.
- If an external section is not available in the current shell, hide or disable it with a reason.

Failure and recovery rules:

- Missing URL should show a specific toast or inline error.
- Failed external open should keep the originating control visible and retryable.
- Failed file open should preserve copy path and open-with alternatives.
- Failed OAuth callback should return to the relevant app/plugin/settings surface with a failure state.
- If the external system owns recovery, say that directly and link to the external target.
- Never leave a modal spinner running after the user has been sent to an external flow.

The handoff rule: leaving the app is not leaving the workflow. Every external open should name the destination, preserve the originating task, keep a return or retry path, avoid leaking private payloads into labels/telemetry, and update the in-app state when the external action completes or fails.

## Native App Chrome, Menu Bar, And Power UX

Desktop agent apps need native-app behavior that is more deliberate than a webview in a window. Long-running work, compact overlays, global capture, OS menu-bar presence, and power management all affect whether the human trusts the agent to keep working while they move between tasks.

Menu-bar and tray presence should be explicit:

- Show platform-specific menu-bar settings only on platforms where they apply.
- The setting copy should say what happens when the main window closes.
- Default behavior should be recoverable: if the app stays in the menu bar, the user needs a visible way back to active work.
- Toggling menu-bar presence should dispatch a host-level change, not only update renderer state.
- Loading should disable the toggle without hiding the row.
- The toggle needs an aria label that matches visible copy.
- If the platform lacks a menu bar or tray equivalent, hide the setting rather than exposing dead chrome.

Window close, dismiss, collapse, and quit are different actions:

- Close/dismiss a compact surface means remove this view, not stop the conversation.
- Collapse-to-home means keep the compact shell alive but return it to the launch/home state.
- Open in main means promote the same route/work identity into the main window.
- Quit means end the app process or background presence and should follow platform conventions.
- Archive/delete/stop should never be triggered by closing a window unless the user explicitly chose that action.
- A compact window with an active run should still let the run continue after the compact view closes, unless the product clearly says otherwise.

Native chrome should reserve space for OS controls:

- Header title layout should reserve left and right safe-area space for traffic-light controls, notch/safe-area insets, and right-side action buttons.
- Do not center a title by accident if the left/right chrome widths differ.
- Compact titles should truncate rather than overlap the always-on-top, dismiss, new-chat, or open-main buttons.
- If native chrome already provides close, omit redundant close buttons inside the renderer.
- Interactive controls inside draggable chrome must be no-drag and remain pointer/keyboard operable.
- Tooltips and aria labels are required because compact chrome often uses icon-only buttons.

Always-on-top is a stateful window mode:

- The button should look selected when the window is floating.
- The click should dispatch the desired float state to the host.
- The UI should not assume success if the host rejects or ignores the request.
- The tooltip should name the mode, not the implementation.
- Always-on-top should not change conversation ownership, route, archive state, or notification behavior.
- If always-on-top is unavailable on a platform, hide or disable it with platform-specific copy.

Power management should be opt-in and scoped:

- Prevent-sleep controls should only appear in desktop shells where the host can actually block sleep.
- The description should say the machine is kept awake while a chat is running.
- The setting should not imply it runs commands, prevents logout, changes OS energy settings permanently, or keeps the app awake when no agent work is active.
- The host should receive the combined truth of user preference and current running state.
- Turning the setting off while work is active should release the power blocker promptly.
- If the host cannot set the blocker, show a settings-row error or safe log rather than pretending sleep prevention works.

Global hotkey and quick-capture chrome should preserve work controls:

- Compact capture windows still need project, run location, branch/worktree/environment, model, and permission controls.
- New-chat hotkey windows should consume prefills once and focus the composer.
- Thread hotkey windows should keep the same conversation identity when promoted to main.
- Worktree-init hotkey windows should route to pending setup rather than showing a fake empty chat.
- Dismiss-on-Escape should apply only to the compact shell layer, not to modal setup or approval decisions inside it.
- Pointer pass-through or floating-window interactivity should have visible enabled/disabled behavior.

Native lifecycle events should reconcile with agent state:

- App focus/unfocus should drive notification suppression and completion behavior.
- Window restore should not create a second owner for a running thread.
- Reopening from menu bar/tray should route to the most useful active or recent work, not an arbitrary blank surface.
- Host restart/reconnect should mark conversations as needs-resume rather than deleting their controls.
- Page visibility changes should not stop streaming work unless the runtime actually disconnected.
- Local settings such as menu-bar presence, prevent-sleep, font smoothing, and hotkeys should persist through app relaunch.

Menu-bar/tray notifications should not replace the audit trail:

- Badges and activity rows can summarize attention, but approvals and user questions still need in-app cards.
- A notification reply or action should open the owning conversation when direct mutation is unsafe.
- Dismissal from an overlay or tray should be keyed narrowly enough that new activity can reappear.
- Background activity summaries should stay inert when hidden, not focusable offscreen.

The native-chrome rule: platform affordances should make long-running agent work easier to supervise, never easier to lose. Closing, hiding, floating, sleeping, reopening, and promoting windows must preserve work identity and human control.

## Native Menu, Dock Menu, And Tray Command UX

The native application menu is not just a platform courtesy. In a desktop agent app, it is a parallel command surface that must stay synchronized with the renderer, global command menu, keyboard shortcuts, compact windows, Dock, and tray.

Native command definitions should be centralized:

- Use one command registry for menu titles, command IDs, default keybindings, command-menu visibility, and platform-specific bindings.
- Do not define a keyboard shortcut in the native menu that cannot be discovered or changed in the in-app shortcut settings when the product exposes shortcut customization.
- Keep command IDs stable across native menu, command menu, shortcut table, telemetry, tests, and host messages.
- Mark host-only commands and renderer commands differently so unavailable commands can be hidden or disabled intentionally.
- Treat hidden menu items with accelerators as real commands, not dead metadata. They still need correct routing, focus handling, and capability checks.
- If a command can work while the window is hidden, explicitly define that behavior; otherwise route it through a visible/focused window first.

Native application menu groups should map to product jobs:

- App menu: About, Settings, updates when supported, services/hide/unhide, log out, quit.
- File menu: Close, New Window, New Chat, Quick Chat, secondary New Chat accelerator, Open Folder.
- View menu: command menu, chat search, file search, numbered chat slots, copy/debuggable context, pin/rename/archive, copy working directory/session/deeplink/conversation path, panel toggles, browser tab/reload commands, diff panel, find, thread navigation, browser navigation, window reload when allowed, zoom, and fullscreen.
- Help menu: documentation, feature-specific docs, troubleshooting, feedback, trace recording, and keyboard shortcuts.
- Debug/developer entries should be gated and separated so ordinary users do not encounter internal tooling accidentally.

Focused-window routing needs careful fallbacks:

- Commands that need a renderer should first choose the focused non-destroyed window; if none exists, ensure the primary window is visible.
- A native New Chat command in a compact thread window can collapse that compact surface to home instead of opening an unrelated main-window route.
- Quick Chat should message the focused window and let the renderer use the same new-chat handoff packet as every other entry point.
- Open Folder should call the same host/renderer workspace-root picker used by onboarding and project setup.
- Settings should route to the same settings path that the profile dropdown and command menu use.
- Feedback, copy, pin, rename, archive, find, panel toggles, and thread navigation should dispatch typed messages to the active renderer rather than reimplementing state in native code.

The Close command should be contextual:

- If the focused area is a bottom panel with a closable active tab, close that tab first.
- If the focused area is a right panel with a closable active tab, close that tab first.
- If a visible in-app browser tab owns focus and can close, close the browser tab.
- Only close the native window after more specific app-shell targets decline the close.
- The menu label can stay plain "Close", but the behavior should preserve work and avoid surprising full-window closure.

Native menu accelerators need HCI treatment:

- Multiple shortcuts can map to the same command, such as command menu alternatives or New Chat alternatives.
- Hidden accelerator-only items should not clutter menus, but must be testable and documented in shortcut settings.
- Numbered chat slots should work as navigation accelerators, and unavailable slots should no-op or route predictably rather than throwing.
- Browser reload and hard reload should be enabled only when a reloadable browser surface exists.
- Platform-specific fullscreen, zoom, edit, app, window, and services roles should follow OS conventions.
- Menu refresh should react to capability changes such as multi-window support, browser-pane availability, window-reload support, updater availability, and debug-menu gates.

Dock menu and tray menu are attention surfaces:

- Dock menu can expose completed and recent threads for quick return on macOS.
- Tray menu can expose running, unread, pinned, and recent threads because these are different attention modes.
- Groups should be omitted when empty instead of showing dead headings.
- Thread titles should be truncated by grapheme count, not raw bytes, and should trim trailing whitespace before the truncation marker.
- Thread rows need sublabels for project names; projectless rows should use an explicit "Chats" or projectless label rather than a blank project.
- Long groups should show the first few rows and move the rest into a More submenu.
- Thread row clicks should route by durable path or route, not by mutable title text.
- Keep Dock and tray grouping intentionally asymmetric: Dock is a macOS quick-return menu, while tray is an always-available attention and supervision surface.
- Limit the top-level visible thread rows per group and move the overflow into More; this preserves muscle memory for New Chat, Open App, and Quit.

Tray menus should include app and supervision actions:

- New Chat should be available even if no thread group exists.
- Open App should restore the main app rather than opening an arbitrary blank duplicate.
- Quit should use the OS-provided quit label when possible.
- Usage labels can appear as disabled rows when useful. In the inspected app, tray usage rows are macOS-only and appear only when there is live usage data.
- If a sidecar/background watcher is controllable from the tray, its item should say Pause/Resume/Starting/Stopping based on real state and disable itself during transitions.
- Tray icons can reflect background sidecar running state, but the transcript remains the audit trail.
- Suppress accidental duplicate tray clicks when opening or closing native context menus so a click does not immediately reopen or close the wrong surface.
- On macOS, tray mouse-down should open the native menu directly; click and right-click handlers need suppression so the synthetic click generated during menu open/close does not reopen the menu.
- On non-macOS platforms, primary tray click should restore or focus the app, while right-click should open the tray menu.
- Refresh the sidecar-running tray icon when the menu opens and on a bounded interval while the tray exists; clear that interval when the tray is destroyed.
- If tray setup fails, report a nonfatal diagnostic and fall back to ensuring the main window is visible. A missing tray should not strand the user outside the app.

Native help and update entries should be durable handoffs:

- Documentation links should open externally and be grouped by the actual product area: app overview, changelog, automations, local environments, worktrees, skills, MCP, and troubleshooting.
- Feedback from the Help menu should open the same feedback workflow as slash commands and message actions.
- Trace recording should use the same confirmation/details/upload/correlation-ID flow regardless of whether it starts from menu, slash command, or diagnostic UI.
- Check for Updates should show a truthful unavailable dialog when the updater is not initialized, not fail silently.
- Help entries should not log prompt, file, browser, connector, or transcript payloads.

The native-menu rule: every native command must be a doorway into the same product state machine as the visible UI. Menus, Dock, tray, and accelerators are allowed to be compact, but they cannot bypass context, ownership, safety, or recovery.

## Native Context Menu And Clipboard UX

Native context menus sit between the OS, embedded webviews, and the agent workbench. They are not the same as in-app overflow menus: they need OS editing behavior, browser-page behavior, media/link behavior, and agent-specific context actions without leaking work context or fighting the focused surface.

Generic native context menus should be state-derived:

- Show the menu only when the target surface opts in.
- Use the webContents context-menu params as the source of truth for selection, edit flags, link URL, media type, misspelled word, dictionary suggestions, x/y position, and editable state.
- Hide actions that are impossible for the target instead of showing disabled noise.
- Disable actions such as Cut, Copy, Paste, Back, Forward, or Reload only when their existence helps explain the current surface.
- Remove duplicate separators after visibility filtering so the native menu never looks mechanically assembled.
- Keep labels platform-native where appropriate, including mnemonics on platforms that use them.
- Sanitize dynamic labels such as selected text so ampersands, long strings, or markup cannot corrupt the menu label.

Context-menu construction should have a predictable pipeline:

- Begin with a target-level `shouldShowMenu` or ownership check so unprepared surfaces never receive a generic OS menu by accident.
- Build item factories from the raw event payload first, then let product surfaces prepend, replace, or append product-specific actions.
- Filter invisible items before separator cleanup, because the final menu shape should be based on what the user can actually do now.
- Clean leading, trailing, and repeated separators after all custom items have been merged.
- Apply final label substitutions after filtering so dynamic labels can use the final selection text and platform language.
- Attach menu show/close hooks at the native menu boundary, not inside individual actions, so tooltip dismissal, focus restoration, and row-click suppression are centralized.
- Pop the native menu against the owning BrowserWindow/webContents, not an arbitrary global window, so keyboard focus and OS Services target the correct surface.

Context-menu payloads should be typed, not guessed:

- `isEditable` decides whether mutation commands are allowed; selection alone should not unlock Cut or Paste.
- `editFlags` decide whether Cut, Copy, and Paste are enabled; do not infer availability from DOM tag names.
- `selectionText` decides copy/search/lookup visibility and should be treated as private user data.
- `misspelledWord` plus dictionary suggestions decide spelling rows; do not run a second spellcheck pass in the renderer.
- `linkURL`, `linkText`, `srcURL`, and `mediaType` must stay separate so Copy Link, Copy Image Address, Copy Video Address, and Save As do not collapse into one ambiguous URL action.
- `x` and `y` are part of the command payload for Copy Image, Inspect Element, and browser Comment, because the clicked point can matter more than the current selection.

Text editing context menus should preserve native expectations:

- Editable fields can expose Cut, Copy, Paste, Select All, spelling suggestions, Learn Spelling, and Services.
- Non-editable selected text can expose Copy, lookup, search, and Services without pretending the user can mutate the document.
- Paste should read from the system clipboard only when the target is editable and paste is allowed.
- Copy should use the native webContents copy path when possible and fall back to explicit clipboard write only when the command is transformed or synthetic.
- Spellcheck suggestions should appear before editing actions and include a disabled no-guesses row when a misspelling exists but no suggestions are available.
- Look Up selection should be platform-gated.
- Search-with-web-provider should open externally and treat the selected text as user-provided context that must not be logged as ordinary telemetry.

Spellcheck and selection details matter:

- Dictionary suggestions should appear as direct replacement rows, not hidden behind a submenu, because spelling correction is a high-frequency native text action.
- Learn Spelling should be visible only for editable misspellings; selected read-only transcript text should not mutate the user dictionary accidentally.
- A no-guesses state should be disabled and adjacent to spelling actions so users understand that spellcheck ran but found no replacement.
- Lookup labels that embed selected text should trim and truncate the selection, then escape accelerator markers such as ampersands.
- Non-editable selected text can still support Search with Google or the configured search provider, but that action should be an explicit external handoff.
- Select All should follow platform convention; if a platform already has strong native menu behavior, avoid redundant Select All rows unless the target opts in.

Editing commands should preserve the focused draft:

- Cut and Paste should call the focused webContents edit methods when possible so IME state, undo stacks, rich text semantics, and selection ranges remain native.
- Synthetic transformed copy/paste actions should be rare and visibly scoped, because they bypass the browser's native edit stack.
- A disabled Copy row inside an editable field is useful when there is no selection; a hidden Paste row is better when the target is not editable at all.
- Context-menu actions inside the composer must not submit the prompt, clear queued follow-up text, attach selected text, or trigger global shortcuts.
- Context-menu actions inside assistant output must not expose hidden reasoning, hidden tool payloads, or full transcript content under a generic Copy label.

Link and media context menus need separate scopes:

- Copy Link writes the link URL as link/bookmark data, not the visible anchor text.
- Save Link As, Save Image, Save Image As, Save Video, and Save Video As should be gated by media/link type and use the host download/save flow.
- Copy Image copies image pixels from the page at the click point; Copy Image Address copies the source URL. Those are different actions with different privacy implications.
- Copy Video Address should not appear for non-video targets.
- External browser actions should normalize and validate URLs before opening.
- Media and link actions should not attach content to the agent unless the user chose an agent-specific action.

Link/media menus should avoid misleading affordances:

- Copy Link should appear for link targets without media; image/video targets need their own address actions because users distinguish "the page this links to" from "the asset I clicked."
- Copy Image should copy pixels from the clicked image position, which can differ from copying a remote URL and can work for generated or blob-backed images.
- Save Image and Save Video should use a host download path that can show the native save sheet and respect browser/session permissions.
- Save Link As should be absent unless the app has a real host-mediated download flow; a broken save dialog is worse than no row.
- External-open rows should use the user-facing "browser" language only when the system/default browser will open; provider setup, editor open, and file reveal need different labels.
- URL-bearing menu actions should avoid raw URL logging; record safe action names and coarse target type unless the user explicitly submits diagnostics.

Browser-side context menus should combine browser actions with agent actions:

- Comment should appear only when the browser page belongs to a conversation whose mode supports comments/annotations.
- Comment should start an annotation at the click point and preserve x/y position, route, conversation ID, and browser page identity.
- Text edit actions should appear when the clicked browser node is editable or when browser selection supports copy.
- Back and Forward should reflect the embedded page history state.
- Reload should be enabled for loaded, pending, or error pages, not only successful pages.
- Open in External Browser should appear for valid link URLs and route through the same external-open/privacy contract as toolbar actions.
- Inspect should be available only in developer-capable shells and should inspect the clicked point in the embedded webContents.
- Native browser context menu actions should guard destroyed window/webContents state before acting.

Browser right-click menus should be ordered by intent:

- Agent-specific Comment should come first when available because it is the unique product action for turning browser observation into agent instruction.
- Browser text-edit commands should come before page navigation when the clicked node is an input or selection target.
- Back, Forward, and Reload should be grouped together and separated from link-specific actions.
- Open in External Browser should be adjacent to link/browser actions, not mixed with clipboard or inspect rows.
- Inspect should be last because it is a developer action and should never be mistaken for a user workflow.
- Empty browser/error pages should still offer Reload when a pending, failed, or previous URL exists.

Browser context actions should route through the owner:

- Back, Forward, Reload, Find, zoom, device toolbar, and external open should use the same browser-sidebar command path as toolbar buttons and keyboard shortcuts.
- Comment-at-point should call a conversation-aware host action with conversation ID and coordinates, not inject a comment widget directly from the webview.
- A destroyed or missing browser webContents should no-op before the native menu action touches history, inspect, copy, or comment state.
- Browser context menus should preserve browser focus unless an action intentionally moves focus to DevTools, a save sheet, or the main transcript.
- If the clicked URL is unsafe or invalid for external open, omit the row instead of opening a malformed handoff or showing a late error.
- When a browser page crashes or renders an interstitial, right-click recovery should still operate on the browser frame and not fall through to transcript context actions.

Context menu ownership should follow focus:

- A right-click inside an embedded browser should act on the embedded browser, not the main transcript.
- A right-click inside a diff/file viewer should use diff/file context actions, not generic browser actions.
- A right-click inside a composer/editor should preserve text editing semantics and not accidentally submit, attach, or route.
- Menus should close before opening modal dialogs, external browsers, file save sheets, or system actions.
- On close, restore focus to the originating surface when possible.
- Native menu items should not steal ownership from a running conversation; actions that mutate conversation state need typed owner requests.

Right-click should not be treated as a weak click:

- The row under the pointer should not archive, select, expand, route, or mark itself read while its context menu is opening.
- Control-click on macOS should follow the same context-menu path as right-click.
- Context-menu opening should cancel hover tooltip timers and delayed hovercard timers for the same target.
- Context-menu closing should not trigger synthetic tray/sidebar clicks that immediately reopen or dismiss another menu.
- Drag handles, no-drag window controls, row buttons, and side-panel tabs need their own context rules so right-click does not pierce through to the nearest parent row.
- Keyboard-opened context menus need the same command set and disabled reasons as pointer-opened menus, even when x/y-specific actions such as Copy Image or Inspect are unavailable.

Clipboard safety rules:

- Distinguish copy selection, copy visible answer, copy link, copy image pixels, copy image URL, copy video URL, copy path, copy command, copy output, copy transcript, copy session ID, and copy deeplink.
- A context-menu copy action should copy exactly what the label says, not a larger hidden object.
- Clipboard writes should not be logged with copied text or URLs unless explicitly safe and necessary.
- Clipboard failures need feedback only when the initiating menu closes or no visible source remains.
- Copy actions should leave original selection and draft text intact.

Clipboard feedback should be scoped:

- Native menu copy actions often close the initiating surface immediately, so use a toast only when success is otherwise invisible or failure needs recovery.
- Visible inline copied states are better for persistent buttons; menus should not leave permanent success badges on unrelated controls.
- Copy Link, Copy Image Address, and Copy Video Address should write bookmark/text metadata when the platform supports it, but labels should still communicate the plain user result.
- Copy visible answer and copy Markdown transcript should be separate transcript actions, not generic right-click Copy rows.
- Copying from a browser page should not automatically add the copied value as agent context; context attachment needs a separate explicit "add to chat" style action.
- Copy actions on generated resources should copy the visible resource handle, image, or link according to the label, not an internal artifact ID unless the row says so.

The native-context-menu rule: right-click should feel native, but it must still respect agent ownership, privacy, and workflow recovery. Treat context menus as compact command routers, not shortcuts around the app's state model.

## Multi-Window Ownership And Mirror UX

high-quality agentic desktop HCI treats multiple windows as multiple views of one durable work item, not as independent copies of a chat. A main thread, compact window, floating overlay, browser side surface, notification action, and side chat can all point at related work, but each surface needs an explicit role.

Define window roles:

- **Owner:** the renderer/window that owns the live stream, local mutations, queued follow-up state, and direct runtime controls for a conversation.
- **Follower:** a secondary view of the same conversation that can inspect work and request actions, but should not pretend to own the runtime directly.
- **Read-only snapshot:** a route or restored state that can inspect transcript data but cannot reliably submit, stop, approve, or edit.
- **Needs resume:** a durable conversation whose stream owner was lost or whose runtime needs reattachment before controls become truthful again.
- **Mirror:** a compact or overlay view that intentionally reuses the same conversation renderer while changing chrome, size, and host commands.
- **Side chat:** a related child/exploration surface that may preserve source context but is a distinct conversation, not another mirror of the same thread.

Role must drive visible behavior:

- Owner windows can submit, stop, steer, queue, answer approvals, answer user-input requests, edit eligible messages, change model/reasoning, and change collaboration mode.
- Follower windows can show the same buttons only if those buttons forward to the owner and return success/error through an explicit request/response path.
- Read-only snapshots should suppress or disable runtime controls rather than letting a late backend failure teach the user the surface is not live.
- Needs-resume state should show a resume/reattach affordance or row status before exposing live controls.
- Side chats should label themselves as side chats or child threads so users do not confuse exploratory work with the main thread.
- Compact mirrors should keep work identity and runtime state but compress layout and route paths.

Use role indicators in navigational surfaces:

- Sidebar/task rows can show active, follower, inactive, needs-resume, and read-only status.
- Each status needs a tooltip or accessible label, not just color.
- A follower indicator should communicate "subscribed/following" rather than "running" so users do not think this window owns execution.
- Needs-resume should be visually stronger than inactive because it requires recovery before the run can continue.
- Read-only should be distinct from follower: follower may be able to forward actions; read-only is inspect-only.

Follower action forwarding should be comprehensive and explicit. If the product allows secondary windows to act on the live thread, forward these actions through a typed host/owner request:

- Start turn.
- Steer turn.
- Interrupt turn.
- Compact/open thread in a compact window.
- Set model and reasoning.
- Set collaboration mode.
- Edit the last user turn.
- Submit command approval.
- Submit file/patch approval.
- Submit permission approval.
- Submit structured user input.
- Submit MCP/server elicitation response.
- Update queued follow-up state.

Every follower request needs:

- Request ID.
- Host ID.
- Conversation ID.
- Target owner/client ID when known.
- Structured params rather than serialized UI state.
- Success response with result.
- Error response with string or typed failure.
- UI loading state on the follower while the owner handles the request.
- Operation-specific failure copy if the owner rejects or disappears.

Do not build follower controls as local optimistic mutations unless the mutation is purely local to that follower. A follower that edits a queue, submits an approval, or stops a run is asking the owner to mutate shared work. If that request fails, the follower must rollback or explain the failed handoff.

Queued follow-ups are the clearest example of multi-window ownership:

- Queue state is stored globally by conversation ID.
- Local owner edits write the global queue state.
- Owner edits broadcast queue changes to follower windows.
- Follower local edits update the follower's local view immediately enough to feel responsive, then send the full queue state to the owner.
- The owner validates ownership, writes durable state, broadcasts the updated messages, and returns a response.
- If global queue state is still loading, local queue mutations should buffer and replay after hydration.
- If the owner sync fails, keep the user's queued message visible and show a warning rather than silently losing it.

Follower stop behavior needs extra honesty:

- Escape-to-stop should usually belong to the owner.
- A follower can expose Stop only when the follower request path can interrupt the owner stream.
- If follower stop is not supported, Escape should focus the composer or close overlays, not imply it stopped the agent.
- Stop, steer, queue, and approval buttons should all use the same owner-forwarding pattern so secondary windows do not have one-off behavior.

Compact windows are mirrors, not clipped screenshots:

- The compact window should mount the same conversation renderer with missing-conversation tolerance.
- Header actions should dispatch host commands for dismiss, collapse-to-home, open-in-main, and always-on-top.
- Opening in the main window should carry the exact path/route for the same work item.
- Compact-specific route builders can change the path prefix, but they should preserve conversation ID, pending worktree ID, host ID, and return target.
- Native chrome/safe-area constraints should change layout, not capability truth.
- If the compact window lacks room for full footer controls, move controls into compact menus rather than dropping project/mode/permission decisions.

Thread overlays are supervision mirrors:

- They should show fallback title, truncated thread title, environment label, and always-on-top control.
- If native chrome already provides close, do not render a duplicate dismiss control.
- The transcript body should still be the real conversation renderer.
- Missing or not-yet-hydrated conversation data should produce an empty/recoverable shell, not a crash or silent close.
- Always-on-top state should be a visible selected toggle that dispatches desired float state to the host.
- The overlay should remain an audit/supervision layer; the main transcript remains the durable source of truth.

Browser and side surfaces need owner synchronization too:

- A browser sidebar or visual preview should know which conversation owns it.
- When the route changes, dispatch a browser-owner sync with the active conversation ID.
- If no conversation owns the browser context, browser controls should fall back to an empty/setup state instead of using stale context.
- Browser comments, screenshots, and annotations should package source conversation and host/cwd context when they flow back into composer state.
- Moving a browser session between contexts should be explicit enough that screenshots and comments do not land in the wrong thread.

Open-main and promote flows should preserve mental state:

- Opening a compact thread in the main window should not create a duplicate chat.
- Promoting should preserve route path, route state, host, selected conversation, pending worktree, and focused inspection target when possible.
- If the main app already has that conversation open, promotion can focus the existing surface instead of pushing redundant history.
- Compact window state such as open-home/collapse-home can be local, but work identity should remain shared.
- Close/dismiss of a mirror should never archive, stop, delete, or clear the underlying thread.

Multi-window draft rules:

- Drafts in different windows must not overwrite each other silently.
- New-chat prefills are one-shot and should be consumed only before a conversation exists.
- Queued follow-ups are shared per conversation; ordinary unsent composer drafts can remain local per window unless the product explicitly syncs drafts.
- Editing a sent message from a follower must restore the intent packet through owner mediation or route to the owner/main surface.
- If a modal, file picker, or setup flow opens from a follower window, return focus and result to the invoking window unless the action explicitly promotes to main.

Notification actions are temporary followers:

- A notification reply or approval click is an out-of-window action on a conversation.
- It should carry conversation ID, request ID, host ID, action type, and response payload.
- If the action cannot be safely applied from the notification channel, open the owning thread and prefill or focus the relevant card instead.
- After a notification routes to the exact conversation/request, hide only the stale notification for that request.
- Do not mark a thread read or a request answered merely because a notification was clicked; wait for route or owner action confirmation.

Error handling for multi-window control should name the broken link:

- Owner unavailable.
- Thread no longer exists.
- Host disconnected.
- Conversation needs resume.
- Request already answered.
- Follower permission denied.
- Compact window cannot open.
- Main window could not focus.
- Queued state could not sync.

The multi-window rule: only one surface owns live mutation at a time, but many surfaces may inspect or request action. Every mirror must say what it can really do, forward shared mutations through a typed owner path, and preserve the user's mental model that there is one durable conversation underneath.

## Copy, Export, And Recoverability

A coding-agent app should assume users will need to carry work across tools, conversations, terminals, documents, and teammates.

Copy surfaces should include:

- Assistant response text.
- User message text where editing/reuse is allowed.
- Shell command.
- Shell output.
- Combined shell transcript.
- Session ID.
- Working directory.
- Deep link.
- Markdown transcript.
- File path.
- File selection.
- Link URL.
- Diff or patch.
- Generated resource path or URL.

Each copy action needs a precise scope. A user should be able to tell what will land on the clipboard before clicking:

- Copy response: visible assistant answer text only.
- Copy code: one code block only.
- Copy shell command: command text without output.
- Copy shell output: stdout/stderr text without the command header.
- Copy shell contents: command plus output, formatted as a terminal transcript.
- Copy working directory: current cwd string only.
- Copy session ID: stable conversation/session identifier only.
- Copy deeplink: app route or app-protocol URL for reopening the thread.
- Copy as Markdown: transcript export according to explicit export rules.
- Copy file path: path string only, preferably relative when the current surface is relative.
- Copy selection: selected text only.
- Copy link: normalized URL only.

Do not overload one copy button with multiple scopes. If users need both the command and output, provide a combined shell-copy button in addition to command-only and output-only copy. If users need both a session ID and a deeplink, provide two separate menu rows.

Copy success and failure feedback should be operation-specific:

- Show "copied" state locally on icon buttons when the source control remains visible.
- Use toasts when the source menu closes or the operation is in a header menu.
- Use different success/failure strings for working directory, Markdown transcript, user ID, shell contents, screenshot, file path, and generated resources.
- On failure, keep the source row/menu recoverable; do not clear draft or close a dialog that contains the only source.
- Do not show a success toast when the value is empty or unavailable.
- If the Clipboard API is unavailable, disable or explain the action instead of making a dead button.

Markdown transcript export is a separate product surface:

- It should include user-visible transcript content and typed lifecycle markers according to the export policy.
- It should not include hidden chain of thought.
- It should not include raw private telemetry, OAuth URLs, credentials, cookies, or hidden connector payloads.
- It should preserve enough structure to reconstruct user intent, assistant answers, approvals, tool summaries, files, generated artifacts, and important markers.
- It should handle empty or unavailable transcripts gracefully without claiming success.
- Export should be safe to paste into another coding agent as context.

Markdown transcript rendering should preserve audit shape without copying renderer internals:

- Start with a single escaped Markdown H1 title, falling back to a generic conversation title when the title is blank.
- Render turns in transcript order and skip empty turns.
- Group non-user, non-final-assistant operational content inside collapsible details blocks so exports stay readable.
- Do not export hidden reasoning text.
- Export plans as task-list style items with completed and pending states.
- Export shell commands as fenced bash blocks and aggregated output as fenced text when output exists.
- Export patches and turn diffs as fenced diff blocks.
- Convert patch add/update/delete items into human summaries with additions and deletions when collapsed.
- Export permission requests, user-input requests, MCP elicitations, automatic approval review summaries, automation updates, model changes, model reroutes, fork provenance, remote task creation, and context compaction as typed text markers.
- Export subagent actions as typed markers with action, status, receiver-thread count, and prompt only when prompt text is intentionally part of the visible action.
- Export automatic approval review as a compact audit marker with status, risk level when known, and rationale when available.
- Export tool resources with titles/URIs and structured content as JSON where appropriate.
- For tool-result media, export safe placeholders such as image or audio MIME type unless the product has an explicit generated-resource handle; do not inline raw pixels, audio, screenshots, or private binary payloads into a generic transcript export.
- Escape any existing details tags in transcript content so generated content cannot break the export's disclosure structure.
- Strip internal git-action markers from Markdown before export.
- Normalize CRLF and excessive blank lines.
- Rewrite Markdown links and file references relative to cwd where possible, `~` relative to home where possible, and preserve line suffixes.
- Wrap paths in code ticks using enough backticks to avoid breaking paths that contain backticks.
- Generate fenced code, diff, text, and JSON blocks with a fence length longer than any backtick run in the content, so exported tool output cannot accidentally terminate its own block.
- Include user context such as attachments, images, comments, prior-conversation references, review mode, pull-request-fix mode, auto-resolve mode, and PR check counts.

Session ID and deeplink are different recovery handles:

- Session ID helps support, debugging, and status diagnostics.
- Deeplink reopens the thread in the app.
- Copying a deeplink should not expose a full local path unless the route contract explicitly requires it.
- Copying a session ID should not imply that the session can be reopened from outside the app.
- Status menus can show the session ID inline with a small copy affordance and a temporary copied state.

Path and selection copy should respect workspace context:

- File tree context menus can copy path, add file to chat, or open in a target.
- Diff context menus can copy selected text or copy path, but disabled copy-selection should be visibly disabled until a selection exists.
- If a path is absolute and sensitive, prefer a visible copy-path action over silently embedding it into telemetry or labels.
- For remote/cloud work, copy path should clarify whether the path belongs to local workspace, remote workspace, or generated artifact storage.

Copy actions are recoverability infrastructure, not convenience sugar. A coding-agent UI should let the user extract the exact object needed for support, audit, handoff, or reuse without screen-scraping the transcript.

Recoverability requirements:

- Every generated artifact should be reopenable after the turn completes.
- Every side-panel artifact should have an equivalent transcript handle.
- Every approval should leave an audit trace.
- Every fork should know its source point.
- Every queued follow-up should remain editable until sent.
- Every attachment should be removable before submit.
- Every automation should be pausable or deletable.

The app should not require the user to remember which tool produced which file. The UI should keep a durable handle attached to the relevant turn.
