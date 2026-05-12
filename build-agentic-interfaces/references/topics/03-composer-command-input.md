# Composer, Input, Slash Commands, Command Menu, Thread Header

## Composer As Cockpit

The composer should concentrate task control without becoming cluttered.

Core controls:

- Text input with multiline and compact single-line variants.
- Submit button that becomes stop when the agent is running and no new content is present.
- Disabled-submit explanations with a dialog or tooltip.
- Attachments for images, files, context files, selected text, browser comments, diff comments, review findings, and prior conversation context.
- Drag-and-drop and paste handling for files/images.
- Mention menus for agents, files, plugins, skills, or context objects.
- Slash command entry.
- Voice/dictation/realtime controls where supported.
- Current project/workspace selector.
- Model selector.
- Reasoning effort selector.
- Speed/service-tier toggle.
- Plan mode toggle.
- Memory/use-context settings.
- IDE auto-context toggle.
- Status control for session, context, and rate limits.

Think of the composer as stacked control layers:

- Draft layer: text editor, prompt history, paste/drop handling, dictation, and submit hint.
- Context layer: image thumbnails, file/context chips, selected text, comments, checks, findings, and prior conversation.
- Mention/command layer: slash commands, skill/plugin/file mentions, side-chat commands, and command panels.
- Run-configuration layer: workspace/cwd, execution location, model, reasoning, service tier, plan mode, permissions, memory, and IDE context.
- Resource layer: context-window meter, rate-limit rows, auth/connection warnings, and setup banners.
- Action layer: submit, stop, steer, queue, start realtime, or blocked-submit reason.
- Above-composer layer: request cards, queued follow-ups, latest-turn preview, background terminals, background agents, suggestions, and setup nudges.

The composer should be context-preserving:

- Opening a menu should not clear the draft.
- Switching model or run location should not drop attachments.
- Adding comments, screenshots, or selected text should create visible chips before submit.
- Starting a side chat, fork, or queued follow-up should package the same structured payload as normal submit.
- A disabled state should name the blocker and preserve the user's draft until the blocker is resolved.
- A compact or hotkey composer can hide secondary controls, but it must keep the same payload semantics and recovery paths.
- Shared prefill text and cwd should be consumed only by a new-chat composer; once a real conversation exists, clear stale shared prefill cwd so future threads do not inherit the wrong workspace.
- Focus nonces should be explicit state, not incidental rerenders, so routes, compact windows, and native handoffs can request composer focus without mutating the draft.
- Prompt history should keep a small bounded stack, around the last 20 non-empty prompts, and ArrowUp should recall history only when the cursor is at the end and the current draft is empty or already inside history navigation.
- ArrowDown at the newest history item should clear the recalled draft and return to normal editing, so history navigation is reversible.
- If the user edits the recalled text, reset the history selection rather than continuing to cycle stale entries.
- Drag/drop overlays should be instructional and non-interactive: in an extension host, say to hold Shift before dropping when that is required; in the desktop host, say "Drop to attach"; do not let the overlay steal pointer or keyboard focus.

Important submit blocking states:

- Empty message.
- Missing workspace/project.
- Workspace/config still loading.
- Remote host disconnected.
- Remote host needs authentication.
- Missing remote project path.
- Missing cloud environment/config.
- Unsupported image inputs.
- Image uploads still pending.
- Follow-up cannot be sent for the selected cloud task/turn.
- Sandbox or permission mode still pending.

The composer should explain why it cannot send. A disabled button with no reason is unacceptable in an agent UI.

## Composer Submit Gate And Draft Lifecycle UX

The composer should treat the draft as a structured payload, not only textarea text. "Can submit" should become true when any meaningful user-provided context exists:

- Prompt text.
- Image attachments.
- File attachments.
- Added context files.
- Browser comments.
- Diff comments.
- Selected text snippets.
- Prior conversation attachment.
- Pull request check attachments.
- Review findings.

This is important because users often send context-only turns: selected code, a screenshot, a failing check, or a browser annotation with no extra prose. The UI should not force them to type filler text.

The submit button mode should follow the active state:

- If the agent is running and the draft is empty, the primary button becomes stop.
- If the agent is running and the draft has content, the primary action is send/queue/steer based on follow-up mode.
- If the agent is idle and the draft has content, the primary action is submit.
- If the agent is idle and the draft is empty, show the disabled-submit reason.
- If the draft is empty and realtime voice is available, the button can become Start realtime voice instead of a dead disabled send button.
- In cloud mode, use a cloud-submit icon or label variant so the user sees that the action starts or continues remote work rather than local execution.

This prevents the common ambiguity where the same button means "stop" and "send" at the same time. Draft content disambiguates the user's intent.

Submit and stop tooltips should be operational:

- Idle submit tooltip can simply say Send.
- Stop tooltip should say Stop and show `Esc` only when Escape can actually stop the run.
- During a running response with draft content, show Queue and Steer together with their current shortcuts, so the user learns both paths.
- The primary running-draft label should follow the queueing preference, but the alternate path should remain discoverable in the tooltip.
- Respect the user's Enter behavior setting: Enter-to-send and Cmd/Ctrl-modified submit hints should change when multiline behavior changes.
- The modified submit shortcut should invert the current running-follow-up default: if queueing is the default, the shortcut steers; if steering is the default, the shortcut queues.
- Keep the alternate shortcut out of Alt/Option-modified text editing paths, and use the multiline preference to decide whether the modified shortcut needs Shift.

The submit gate should compute a single block reason. Use a stable priority order so the user sees the most actionable blocker:

- Windows sandbox setup required.
- Local config still loading.
- Missing workspace.
- Remote connection disconnected.
- Remote connection needs authentication.
- Missing remote project path.
- Missing cloud environment or config.
- Unsupported image inputs.
- Image uploads still pending.
- Missing selected cloud turn for follow-up.
- Empty message/context.

Disabled submit should be explainable through a dialog or tooltip:

- Title: unable to send message.
- Body: the specific block reason.
- Primary close/OK button.
- No generic "disabled" copy.

Clicking a disabled send button can increment a nonce so the tooltip/dialog reopens even if the reason is unchanged. Repeated user attempts should get repeated feedback, not silence.

The composer should maintain prompt state in two places:

- Editor/controller text for immediate typing and keyboard behavior.
- Backing draft state for route persistence, prefill, and submit packaging.

Keep those states synchronized on edits. When route state or shared prefill applies, update both the visible editor and the backing draft state, then focus the composer.

Shared prefill consumption should be one-shot:

- Apply prompt text.
- Apply cwd/project if provided.
- Focus composer.
- Clear the shared prefill object.

If the prefill text is special prompt text with structured editor semantics, preserve those semantics instead of flattening it to raw plain text.

Draft clearing after successful submit should clear every visible context input:

- Prompt text.
- Image attachments.
- File attachments.
- Added context files.
- Browser and diff comment attachments when they were sent.
- Selected text attachments.
- Pull request checks.
- Review findings when they were sent.
- Prior conversation attachment.
- Upload generation token for stale image uploads.

Do not leave a sent attachment chip in the composer. That creates uncertainty about whether it will be sent again.

Submitted payloads should include:

- Prompt.
- Collaboration mode.
- IDE/context snapshot.
- Image attachments.
- File attachments.
- Added context files.
- Browser context.
- Comment attachments.
- Selected text attachments.
- Pull request checks.
- Review findings.
- Prior conversation reference.
- Workspace roots.
- Run target cwd/host.
- Service tier or speed mode.

If the product logs send telemetry, count context types instead of storing raw content:

- Image count.
- File count.
- Context-file count.
- Comment attachment count.
- Browser comment count.
- Selected-text count.
- Prior-conversation presence.
- Follow-up presence.
- In-progress response state.
- Run mode.
- Service tier.

This gives product observability without turning telemetry into a shadow transcript.

Prewarm local conversations when useful:

- Only when the user has begun typing or attaching context.
- Only when local workspace roots and host state are usable.
- Include cwd, workspace roots, collaboration mode, and agent mode.
- Avoid prewarming when the environment is disconnected, missing, or projectless in a way that would fail.

Prewarming is an HCI optimization: the first response feels faster, but it should never create visible confusing state.

Drag-and-drop and paste should be part of the draft lifecycle:

- Show a drag overlay while files are over the composer.
- Distinguish image files from other files.
- Upload images when the selected run mode requires uploaded pointers.
- Add local files as file attachments only where local file attachments are supported.
- For remote threads that cannot accept local non-image files, show a specific toast.
- Clear drag counters on drop/cancel so the overlay cannot get stuck.

Drag overlay details matter:

- Use a full composer/shell overlay with `pointer-events: none` so it communicates target state without intercepting unrelated pointer cleanup.
- Set the native drop effect to copy.
- Maintain a drag-enter depth counter, incrementing on dragenter and decrementing on dragleave, so child-element transitions do not flicker the overlay.
- Clear the counter and overlay state on successful drop.
- Show "Drop to attach" when the user can drop immediately.
- Show "Hold Shift to drop" with a visible Shift keycap when modifier gating is required.
- Keep the overlay visually above the composer content but below hard modals.
- Do not accept Alt-modified drops as composer attachments if Alt is reserved for another interaction.

Paste handling should follow the same content split:

- Extract image files from clipboard data and route them to image attachments.
- Extract non-image files and route them to file attachments.
- Prevent default paste only when files or images were actually found.
- Generate a stable pasted-image filename when the clipboard image has no filename, for example `pasted-image-{short-id}.png`.
- Infer a file extension from the MIME type and normalize `jpeg` to `jpg`.
- On desktop, preserve the local file path when the host shell can provide it.

Image attachment upload is generation-guarded:

- Each add/upload pass increments or captures an upload generation token.
- FileReader callbacks should ignore stale reads from a prior generation.
- Cloud-mode images enter `uploading` immediately and then become `ready` with an asset pointer after upload.
- Local-mode images can remain local/idle when the backend does not require an uploaded pointer.
- If upload fails, show "Failed to upload image" and remove the failed image chip rather than leaving a dead uploading tile.
- If the selected model does not support image inputs, rate-limit the error toast so repeated drops/pastes do not spam the user.
- Submit should remain blocked while images are uploading and should explain "Images uploading..." as the block reason.

Escape key behavior should respect focus and active surfaces:

- If terminal focus is active, do not hijack Escape.
- If the agent is running, the composer is focused, stopping is allowed, and mention menus are not active, Escape stops the run.
- If stopping is not appropriate, Escape can focus the composer or close overlays.
- After stopping, refocus the composer.

Prompt history should behave like shell history without hijacking ordinary text navigation:

- Store only non-empty submitted prompts.
- Keep a bounded history, for example 20 entries.
- ArrowUp should recall history only when the cursor is at the end, the current editor text is empty or blank, and history exists.
- ArrowDown should not start history navigation from scratch.
- Once history navigation is active, ArrowUp and ArrowDown cycle through entries.
- ArrowDown from the newest entry should clear the editor, exit history mode, and refocus the composer.
- Recalled entries should set editor text and focus the composer.
- If the user edits a recalled entry so it no longer matches the selected history item, clear the active history selection.
- Reset history selection after submit or explicit composer state changes.

Single-line and multiline composer variants should share the same submit gate. Single-line mode can measure text width and expand or switch behavior when content wraps or contains line breaks, but it should not use separate submission rules.

Footer layout should adapt without dropping controls:

- Measure available footer width and collapse secondary controls before overlapping the submit button.
- Single-line layout can move attachment, context, permissions, status, dictation, and submit controls into a denser three-column footer.
- Cloud mode can hide local-only permission/context controls and show cloud-specific status instead.
- Active realtime or dictation modes can replace the normal footer with a voice footer, but text send should still be available when there is text and realtime is active.

The clean-room rule is that the composer is a draft state machine. It collects visible context, explains every blocked state, packages an auditable payload, clears sent context, and separates stop from submit based on current work and draft content.

## Composer Editor Micro-HCI

The composer is not just a textarea. It is a structured editor wrapped by a draft controller, route-prefill logic, prompt history, paste/drop ingestion, slash/mention behavior, and mode-aware submit shortcuts. Small editor details decide whether the app feels trustworthy during real work.

Keep editor text and draft state separate but synchronized:

- The editor controller owns immediate typing, selection, keyboard handling, prompt semantics, paste handlers, and focus.
- The draft model owns submit packaging, route persistence, prefill state, attachments, comments, selected text, mode, and context chips.
- When draft text changes from route state, shared prefill, message edit, queued-message edit, or selected prompt, update both controller text and backing draft state.
- If the editor DOM is disconnected or stale, append/restore text through the draft model instead of mutating a dead editor.
- Reset active prompt-history selection when the visible editor text diverges from the selected history entry.
- Do not flatten structured prompt text when the editor supports richer prompt semantics.

Focus should be event-driven:

- New-chat and route-prefill flows should carry a focus nonce so focus can retrigger even on the same route.
- Applying a shared prefill should focus the composer after setting prompt/cwd.
- Window focus can refocus the composer in extension or compact surfaces where the composer is the primary point of the window.
- Closing slash menus, command menus, file pickers, selected-text overlays, and modals should return focus to the composer or invoking control.
- If an editor action fails because the controller is stale, preserve draft state and focus the nearest stable composer instance after remount.

Prompt history should behave like shell history, but only at the safe boundary:

- Store submitted non-empty prompts only.
- Keep a bounded history, such as the most recent 20 prompts.
- ArrowUp can enter history only when the cursor is at the end and the current text is empty or whitespace.
- ArrowDown should not enter history from a normal draft.
- Once history mode is active, ArrowUp and ArrowDown cycle through history entries.
- ArrowDown at the newest entry clears the editor and exits history mode.
- Recalled prompts should focus the editor and become editable drafts, not immediate resubmissions.
- Submitting, clearing, route-prefill, or typing a non-matching edit should clear the active history index.

Enter behavior is a user preference, not a hardcoded shortcut:

- Enter-to-send mode should show Enter as the submit hint.
- Multiline-default mode should show Cmd/Ctrl+Enter as the submit hint.
- Running-with-draft tooltips should show both Queue and Steer with the correct shortcut pairing.
- Shift-modified behavior should respect the current Enter setting rather than becoming a hidden alternate submit rule.
- Mention or slash menus should win Enter/Tab while they are active.
- IME/composition and multiline editing should not accidentally submit partial text.

Escape behavior should respect the active owner:

- If a terminal, browser webview, modal, command menu, or mention menu owns focus, the composer should not steal Escape.
- If the composer is focused, the agent is running, stopping is allowed, and no mention menu is active, Escape can stop.
- If stop is not available, Escape should blur/focus the composer, close the topmost overlay, or dismiss compact windows according to shell policy.
- Follower windows should not expose Escape-to-stop unless they can forward a real interrupt request to the owner.

Paste handling should split content by type:

- Clipboard images become image attachments.
- Clipboard files become file attachments where supported.
- Plain text inserts into the editor without disturbing attachments.
- Prevent default paste only when files/images were actually captured.
- Missing image filenames should be generated with a short stable ID and MIME-derived extension.
- `jpeg` should normalize to `jpg` in generated filenames.
- Desktop local file paths should be preserved when the host bridge can provide them.
- Unsupported local file attachments in remote contexts should show a specific toast and keep the draft intact.

Drag/drop should be explicit and non-sticky:

- Track drag-enter depth so child-element movement does not flicker the overlay.
- Set native `dropEffect` to copy.
- Use a pointer-events-none overlay so the drop target communicates state without intercepting unrelated pointer cleanup.
- Show "Drop to attach" when the current modifier state permits drop.
- Show "Hold Shift to drop" with a visible keycap when modifier gating is required.
- Reset drag counters and overlay state on drop, cancel, leave-window, and unmount.
- Keep drop overlays below hard modals and above the composer shell.

Image attachment uploads need generation guards:

- Each paste/drop/add pass should capture an upload generation token.
- FileReader callbacks should ignore stale generations.
- Cloud-mode images can appear immediately as uploading chips, then transition to ready with an asset pointer.
- Local-mode images can stay local/idle when no upload pointer is needed.
- Failed uploads should remove or mark the failed chip and show a specific failure.
- Submit should block with an "images uploading" reason while any image is unresolved.
- Repeated unsupported-image toasts should be deduped or rate-limited.

Composer placeholders should describe execution context:

- New cloud task.
- Local new task.
- Local follow-up.
- Cloud follow-up.
- Worktree follow-up.
- Projectless chat.
- Compact-window quick capture.
- Dictation/realtime voice active state.
- Background-agent mentionable state.

The placeholder should never be the only place that explains execution mode; it is reinforcement for visible project/run-location controls.

Editor microinteractions should preserve intent:

- Adding selected text should convert the current selection into a visible removable chip.
- Adding a browser/PDF annotation should preserve region, page, selected text, screenshot, and comment body in inspectable form.
- Opening a file picker should not clear typed text.
- Switching project or run location should not clear text unless the user confirms an incompatible state change.
- Changing model/reasoning/speed should not reset the editor.
- Voice dictation insert/send actions should route through the same draft/submit path as typed text.

The editor rule: keyboard shortcuts and paste/drop affordances should feel fast, but never faster than the user's understanding. Every non-text input must become visible draft context before it can be sent.

## Focus And Keyboard Behavior

Keyboard handling should be first-class:

- New chat focuses the composer.
- Window focus can refocus the composer in extension/hotkey contexts.
- Escape stops the agent when allowed; otherwise it focuses the composer or dismisses active overlays.
- Command/menu overlays should restore composer focus on close.
- Slash command selection should respond to Enter and close events from the editor.
- Prompt history should use ArrowUp and ArrowDown only in the end-of-input/empty-draft conditions described by the composer state machine.
- Request cards should support number keys, arrows, Enter, and Escape.
- Queued messages should have accessible edit/delete/send/retry/reorder controls.
- Global command menu should support search, highlighted selection, grouped results, and keyboard shortcuts on the right side.

Focus should follow ownership:

- The composer owns idle text entry.
- A modal owns focus until dismissed or submitted.
- A command menu owns focus while searching commands, chats, or files.
- A decision card owns focus while the agent is blocked on the human.
- The browser webview owns browser navigation/find shortcuts while focused.
- Diff/file viewers own scoped find, comment, and selection shortcuts while focused.

Keyboard shortcuts need collision rules:

- Text editing shortcuts win inside text inputs and textareas.
- Escape closes the topmost dismissible overlay before it is allowed to stop an agent.
- Stop-agent shortcuts should be disabled or confirmed when a modal text field has unsaved text.
- Command shortcuts should no-op when their target surface is unavailable rather than acting on stale state.
- Visible shortcut hints should match the current platform and input mode.

Hotkey infrastructure should be exact, not best-effort:

- Parse accelerators into required key plus exact modifier state; do not treat "contains Command" as close enough.
- `CmdOrCtrl` should resolve by platform before matching.
- Punctuation accelerators need code fallbacks for Period, Comma, Slash, Backslash, brackets, Semicolon, Quote, Minus, Equal, Backquote, Space, Plus, and numpad plus.
- Key labels should normalize Escape to Esc and arrow keys to Up/Down/Left/Right for compact display.
- Ignore repeat keydown events so holding a shortcut does not submit, stop, or open repeatedly.
- Support an `ignoreWithin` selector so global hotkeys skip editors, inputs, webviews, and scoped find fields.
- Attach key listeners in capture phase by default, but allow scoped targets for embedded surfaces.
- Optional keyup handlers should fire only if the matching keydown was captured first.
- When a shortcut becomes disabled, clear the pressed state and remove listeners.
- Command hotkeys should look up the active user keymap, not hard-code a single accelerator.
- If a command has multiple bindings, compact UI can show the first label while command surfaces can expose the full list.
- A command should be able to answer both "is this command bound?" and "what labels should I display?" so menus do not show stale hints.

Focus restoration should be explicit:

- Store the invoking control or fallback composer target before opening transient UI.
- Restore focus after slash command panels, command menu, find bar, file picker, modal, and popover close.
- If the invoking control unmounted, focus the composer or the nearest stable workbench container.
- Do not scroll the page merely to restore focus unless the focus target is part of the user's requested jump.
- Avoid focus traps for hover-only inspection popovers.

The app should be fast for keyboard-first users, not only mouse users.

## Queued Follow-Ups And Steering

While the agent is running, user input has multiple meanings. Make the difference explicit:

- **Stop:** interrupt current work.
- **Steer:** send a follow-up at the next safe tool boundary without fully restarting the run.
- **Queue:** place one or more follow-ups to be sent later.
- **Retry:** resend a failed queued message.
- **Edit queued:** move queued text back into the composer with its attachments/context.
- **Delete queued:** remove it.
- **Reorder queued:** drag queued follow-ups to change order.
- **Toggle queueing mode:** let the user switch default behavior.

Queued messages should show a compact two-line preview, warning icon when paused/failed, and hover actions. Failed queue items need clear remedy text: retry, edit, or delete.

Queued follow-ups should be durable per-thread state:

- Persist queued messages in global state keyed by conversation ID.
- Queue items should carry ID, text, full context payload, target cwd, and created timestamp.
- If the same thread is open in an owner/follower window relationship, synchronize local queue edits back to the owner window and broadcast owner changes to followers.
- If global queue state is still loading, buffer local mutations and replay them once the state is hydrated.

Queued row previews should be lossless enough to explain what will send:

- Use text when present.
- If text is empty but browser/PDF or diff comments are attached, show an annotation/comment count summary.
- If selected-text attachments exist with no text, show the selected-text count.
- Clamp the row preview to two lines.
- Put the list in a bounded above-composer region, such as 30dvh, with a vertical fade mask.

Queued row actions should be explicit:

- Drag handle for reorder, visible on hover or while dragging.
- Steer/Send now button for unpaused rows.
- Retry button for paused rows.
- Delete icon button.
- More menu with Edit message and Turn on/off queueing.
- Paused warning icon with tooltip explaining that retry, edit, or delete is required to continue the queue.
- Send-now tooltip should explain that it submits without interrupting the model and will run after the next model tool call.
- Do not render an empty queued-list wrapper. The above-composer list should disappear completely when there are no queued rows.

Editing a queued follow-up should remove it from the queue and restore the full composer state:

- Text or structured prompt text.
- Image attachments.
- File attachments.
- Added context files.
- Browser/PDF and diff comments.
- Selected text attachments.
- Pull request checks.
- Prior conversation attachment.

Retry/send-now should preserve the queued context. If retry fails again, keep the row and set a paused reason rather than silently deleting it.

## Above-Composer Suggestions And Setup Banners

The above-composer area is not only for blockers. It can teach the user about better modes and missing setup at the exact moment they are about to submit.

The above-composer region should be a shared portal, not ad hoc absolute positioning:

- Give the composer shell a boolean "has above-composer content" state so top-border and rounded-corner treatment changes when a tray is present.
- Render suggestions, slash autocomplete, command panels, setup banners, selected-text overlays, queued rows, latest-turn previews, and background-work rows into predictable composer-owned layers.
- Keep overlay containers `pointer-events: none` by default and re-enable pointer events only on the actual pill, row, menu, or button.
- Use a stable floating-ui marker or data attribute for composer overlays so focus, click-outside, tests, and telemetry can distinguish them from transcript content.
- The composer input card should visually attach to the above-composer row instead of looking like a separate floating card stack.
- First-row rounded corners should depend on whether there is above-composer content; do not double-round stacked rows.
- Hidden or inactive overlays should unmount or become inert rather than sitting invisibly above the text editor.
- Above-composer overlays should never cover the submit button, attachments, or footer controls without an explicit modal state.

Above-composer suggestions should be compact and dismissible:

- Render suggestions through the same portal region as queued rows, latest-turn preview, background terminals, and background agents.
- Use a centered pill with pointer events enabled so it can sit above the composer without breaking the surrounding layout.
- Include icon, title, optional metadata, action button, and dismiss button.
- Keep the title single-line and truncated.
- Hide optional metadata on narrow widths and show it only when the container is wide enough.
- Tag the suggestion container with a stable suggestion ID for testing, telemetry, and dismissal state.
- Dismiss button needs an accessible label such as "Dismiss suggestion".
- Dismiss should stop propagation so it does not focus/submit the composer by accident.
- Async actions should show loading and disable repeat clicks.
- If an async action succeeds and the suggestion is configured to dismiss on action, dismiss it after the promise resolves.
- If an async action fails, keep the suggestion available rather than pretending the action happened.

Plan keyword suggestions should be mode-aware:

- Detect the word "plan" in the composer text with word-boundary matching.
- Show the nudge only when plan mode exists, plan mode is not already active, the suggestion has not been dismissed for this thread, and the feature flag permits it.
- Title should describe the mode outcome, for example "Create a plan".
- Metadata can show the shortcut, such as "Shift + Tab", as a compact noninteractive hint.
- The primary action should say "Use plan mode" and switch the selected collaboration mode to plan.
- Dismissing the nudge should be remembered per conversation; use a new-thread sentinel for drafts before a conversation exists.

Recommended plugin suggestions should be conservative:

- Keep a curated allowlist of plugin domains or interface names eligible for proactive suggestions.
- Normalize plugin names, display names, interface display names, and keyword mappings before matching.
- Support match modes: off, exact plugin name, or broader keyword mapping.
- Query plugins only when the current composer text could match an eligible plugin; do not continuously load plugin data for every keystroke.
- Do not suggest a plugin that is already installed and enabled.
- Do not repeat a suggestion dismissed for the current conversation.
- If the plugin is installed but disabled, action label should be "Enable".
- If the plugin is not installed, action label should be "Install" and should open the plugin install flow.
- Use the plugin logo when available, with fallback icon and accessible alt text based on the plugin label.
- Disable plugin suggestion actions while another plugin enable/install action is pending.

Inline setup banners should behave like compact blockers:

- Use the same above-composer chrome as other setup rows so the banner is visually connected to the next submit.
- For Windows sandbox setup, show the banner only on Windows, outside WSL, when the setting is not already enabled and setup is required.
- Maintain a setup phase state, for example idle, starting elevated, waiting elevated, retry unelevated, starting unelevated, waiting unelevated, and failed.
- Pending phases should show a spinner and copy like "Setting up the sandbox..." with detail copy such as "This may take a few minutes".
- Success should show a green check and copy like "Sandbox is ready" plus the practical effect: the agent can safely edit files and execute commands.
- Elevated failure should not strand the user; offer a "Use backup sandbox" CTA that retries through the unelevated path.
- Idle state should explain the requirement, for example "Set up Agent sandbox to continue", with a "Set up" CTA.
- Pending state should hide CTAs that would start duplicate setup.
- Success state should offer a dismiss icon with screen-reader copy such as "Dismiss sandbox setup status".
- If setup cannot start, use a specific fallback error such as "Windows sandbox setup did not start."
- If setup fails without a useful error, use a generic but scoped message such as "Windows sandbox setup failed."
- After successful setup, save the sandbox mode, optionally switch agent mode to auto, clear stale WSL run flags when relevant, wait briefly, and restart the app server only when needed.

Selection overlays should preserve editor focus:

- A selected-text overlay can offer a compact "Add to chat" action near the selection, but the button should prevent mousedown from stealing focus before the click resolves.
- Once accepted, selected text must become a visible removable attachment chip; do not silently append it to hidden prompt text.
- The overlay action should use the same attachment pipeline as manual context additions so later queue, retry, side-chat, or submit paths preserve it.
- If the selected surface disappears before the click, fail closed and leave the draft untouched.

The design rule: above-composer suggestions must either improve the next action or unblock it. They should never become marketing banners or generic education.

## Home Starter Prompts And Ambient Suggestions UX

Home starter prompts are not landing-page content. They are a pre-task routing surface that helps a user convert fuzzy intent into a ready-to-edit prompt, capability setup, or new thread.

The home suggestion system should have multiple sources, but one row grammar:

- Default projectless prompts for first-use or no-project workflows.
- Generated project suggestions when the user has enabled ambient suggestions.
- Onboarding suggestions based on the user's role or selected work mode.
- Document/file suggestions when a project has recognizable local context.
- App and plugin suggestions when connected tools would make the next task better.
- Connect-apps row for broad capability discovery.
- Model or tier-aware suggestions when a chosen model unlocks or changes a useful pattern.
- Git-aware suggestions that depend on whether the current workspace has a git root, a head commit, a recent user commit, and a branch.

Onboarding inputs should be treated as prompt-routing state, not profile decoration:

- The first-run role picker can be multi-select; do not force the user into a single persona if their work spans roles.
- Supported role IDs should cover engineering, product management, finance, marketing, sales, operations, data science, design, student, and a fallback "something else" lane.
- If no role is chosen, normalize to a default role rather than blocking the user.
- Infer a coarse work mode from the selected roles: coding-oriented for engineering, data science, and default; non-coding for the rest.
- Persist only the chosen IDs, work mode, and personalized-suggestions preference; do not persist the generated prompt text as a hidden profile.
- The personalized-suggestions toggle needs both a switch and a clickable label, with an info tooltip that says project files and connected apps may be searched.
- The skip path should be meaningful: choose default role state, disable personalized suggestions, and continue without making the user visit settings.
- Role cards should be compact selectable buttons with `aria-pressed`, truncated labels, and a visible selected check mark.
- Work-mode selection should use a radiogroup, disable Continue until a mode is selected, and explain that it can be changed later in settings.
- Continue/skip telemetry should record role IDs and work mode, not raw prompt copy.

Onboarding prompts should be generated from a small, balanced catalog:

- Keep starter prompts capped, for example three visible suggestions, so the home surface stays a launchpad rather than a template gallery.
- When multiple roles or intent buckets are selected, round-robin across buckets before filling from later prompts so one selected role does not dominate the list.
- Keep prompt row IDs deterministic from the selected source and index, such as a role/source prefix plus a 1-based slot.
- Use `fill-composer` for onboarding starter prompts; first exposure should produce an editable draft, not an immediate agent run.
- Hide tooltips on role-derived prompt rows when the title and description are the same.
- Give each starter prompt an app/capability hint list so the renderer can show code-hosting, issue-tracker, chat, email, cloud-drive, design-tool, local document, spreadsheet, or presentation affordances.
- Prompt copy should follow a consistent HCI contract: name the user task, name likely context sources, ask a clarifying question when context is missing, and specify expected output shape.
- Role prompt examples should stay action-oriented: debug an issue, plan implementation, review a PR, prep a launch, summarize stakeholder asks, review a model, prep a customer meeting, map dependencies, investigate a metric, critique a design, or build a study plan.
- The connect-app row label can vary by bucket or role; do not always use generic "connect apps" copy when the selected work mode implies a more specific next integration.

The surface must be opt-in and context-gated:

- Wait until the ambient-suggestions setting has loaded; do not guess from a stale default.
- If suggestions search project files or connected apps, the settings copy must say that plainly.
- Only generate project suggestions when the project root and host are known.
- Treat `~` or projectless mode differently from a real project root.
- Do not show project git suggestions before the git-root/head/recent-commit checks settle.
- Do not show first-plugin or onboarding suggestions if the user already has installed and enabled plugins that make the prompt obsolete.
- Do not show projectless default prompts after projectless thread history proves the user has already passed that first-run moment.
- Keep dismissed default suggestions and dismissed generated suggestions in separate persistence lanes.
- If every onboarding plugin suggestion is already installed and enabled, clear the onboarding prompt group.
- Recompute suggestions after app/plugin accessibility changes, especially after the first connected app becomes available.

Suggestion rows should be quiet, compact, and individually dismissible:

- Use a single-column list that fits inside the home/task-start area rather than a marketing grid.
- Each row should have an icon, a title, optional tooltip detail, a primary click target, and an optional dismiss icon.
- Use app-specific icons when known, app logos when provided, and a neutral placeholder when neither exists.
- Use empty decorative alt text for logos/icons when the row label already names the action.
- Keep labels short enough to scan; move nuance into the tooltip.
- Tooltips should have a deliberate delay and a max width so descriptions do not cover the whole start surface.
- Tooltip text may preserve inline code spans for filenames, commands, or app names.
- Dismiss icons should be hidden until hover or focus but remain keyboard reachable.
- Dismiss buttons need action-specific accessible labels such as "Dismiss {title}" or "Dismiss connect apps row".
- Mark dismiss controls as no-drag in desktop windows so they do not conflict with draggable chrome.
- Disable the active row while it is launching; do not disable the whole page unless the underlying agent mode is changing.
- Track the active suggestion ID so duplicate clicks and dismisses cannot race.
- Keep row IDs stable for telemetry, persistence, and deterministic tests.

Suggestion row rendering should stay stable under mixed sources:

- Capitalize the displayed row title for readability, but keep the underlying suggestion ID and source unchanged.
- Resolve icons in priority order: known built-in app icon, connected-app light/dark logo, generic app placeholder, then neutral project/file placeholder.
- Use muted opacity for heavier app/file icons so chat, email, cloud-drive, design-tool, and document-type icons sit at the same visual weight as neutral icons.
- Show the trailing connect-app row only when there are real suggestions above it; otherwise it reads like a stray acquisition banner.
- Keep the row as a full-width button plus a separate dismiss target, not a nested button inside a link.
- Tooltip delay should be long enough to avoid accidental popovers while scanning rows, roughly three quarters of a second.
- Bound tooltip width to the available viewport with a hard comfortable maximum, about 420 pixels.
- Render inline backtick spans inside tooltip text as small code chips so filenames, commands, and app names remain visually parseable.
- The dismiss icon should become visible on hover and focus, but the hidden state must not remove it from keyboard navigation.
- While one row is active, disable that row and its dismiss button; leave unrelated rows and the rest of the home page usable unless the agent mode itself is pending.

Suggestion actions should preserve user agency:

- A fill-composer suggestion should prefill text and focus the composer; it should not auto-submit.
- If the target is a new chat, set the selected mode first when the suggestion specifies plan/default mode.
- If the target is an existing local chat, create or open the local conversation, focus the composer, prefill the prompt, and apply model/service-tier/reasoning/collaboration settings.
- A connect-plugin suggestion should mark the suggestion accepted, open the install flow, and route to the plugin detail or setup page.
- A connect-plugin onboarding suggestion may carry post-install composer prefill so the user returns with the intended prompt ready.
- A start-thread suggestion may install a plugin first, force plugin reload, refresh skills, append a skill mention to the prompt, and only then start the thread.
- If worktree launch is available and the workspace is a real project, route to a pending worktree setup page instead of hiding setup behind a spinner.
- If the workspace is projectless, preserve the projectless output directory and start as a projectless conversation.
- If continuing an existing thread, derive approval and sandbox settings from the current agent mode and conversation config before sending the input.
- Preserve service tier, reasoning effort, collaboration mode, selected plan mode, host, project root, and branch name across the handoff.

Suggestion launchers should preserve the exact run context:

- `fill-composer` plus a new thread should only set plan/default mode and composer prefill; it should not create a hidden conversation.
- `fill-composer` plus an existing thread should open the local conversation with a fresh focus nonce, prefill the prompt, then update run settings for that conversation.
- Existing-thread launch should update service tier, reasoning effort, workspace roots, and collaboration mode before focus returns to the composer.
- `start-thread` for an existing thread should resolve the conversation cwd, derive approval/sandbox policy from the current agent mode and local config, then submit the text input with explicit empty attachments.
- `start-thread` for a new project should build typed start-conversation params: text input, workspace roots, cwd, file attachments, added files, agent mode, model, service tier, reasoning effort, collaboration mode, and resolved config.
- Projectless launches must carry a projectless workspace kind and projectless output directory; if the directory cannot be resolved, fail visibly instead of silently starting in the wrong cwd.
- Worktree-capable project launches should route to a pending worktree setup page with source root, branch or HEAD, launch mode, original prompt, and the serialized start-conversation params.
- Plugin-backed launches should prefer not-yet-installed or not-yet-enabled plugins, prefer primary marketplace matches when multiple plugins match the name, install if needed, force reload plugins, refresh host skills, invalidate skills cache, and only then append a skill mention.
- If a requested skill is not found after reload, continue with the original prompt rather than inventing a skill mention.

Failures should be visible but not destructive:

- If launching a suggestion throws, show a stable failure toast such as "Unable to start this suggestion".
- Clear the active suggestion ID in a finally path so the row does not stay disabled.
- Do not mark a suggestion accepted until the action has reached the correct handoff point.
- If plugin install or skill reload fails, leave the suggestion recoverable rather than silently dropping it.
- If host/plugin/app state changes while rows are visible, reconcile the list instead of letting stale suggestions launch dead setup flows.
- If a suggestion depends on a missing project root, host, branch, app, or skill, suppress it or reroute to setup; do not let it fail as a generic start error.

Telemetry should describe the suggestion lifecycle without capturing sensitive prompt content:

- Log when a set of starter prompts is displayed with prompt IDs, prompt types, count, user, and workspace identifiers when available.
- Log selection with suggestion ID, index, type, composer mode, user, and workspace.
- Log ambient suggestion clicks separately from onboarding selection so product analysis can separate home UX from suggestion-source quality.
- Log dismissals with source/type metadata.
- Log tooltip-open events only as metadata, not tooltip text.
- Do not send raw generated prompt text, file contents, or connected-app payloads unless the product has a separate privacy contract for that data.

The HCI principle: a starter prompt should be an editable draft, a capability setup handoff, or an explicit thread launch. It should never feel like an ad, and it should never surprise the user by scanning context or submitting work without consent.

## Feature Education And NUX Banners

Feature education belongs in the task-start area only when it changes what the user can safely or effectively do next. Treat these banners as stateful product controls, not marketing decoration.

NUX and feature banners should share one compact grammar:

- Title.
- Short description.
- Leading visual or icon.
- Primary action when there is a real next step.
- Secondary action when consent or opt-out is needed.
- Dismiss action when the banner is optional.
- Accessible dismiss label that names the banner.
- Responsive action layout where very narrow containers can stretch action buttons to full row width.
- Decorative images use empty alt text when the title already names the subject.
- Ghost dismiss icon should be visually quiet but keyboard reachable.

Shared banner primitives should cover the common shapes:

- Render banners as semantic side notes, such as `aside`, not as fake chat messages.
- Support normal, info, info-accent, and error tone so setup, education, and validation banners do not invent separate palettes.
- Support horizontal, vertical, and vertical-icon layouts from one component.
- Let actions be declared as custom CTAs or as primary, secondary, and danger text buttons with independent disabled states.
- Keep title and icon in the same visual line when the layout is horizontal.
- Let vertical layouts put action buttons under the body and right-align them when there is enough room.
- Let narrow horizontal banners stack action buttons at very small widths.
- Hide the leading icon on very narrow horizontal banners if it would compete with title and action text.
- Keep body text `text-pretty` and flexible, with the action slot shrink-wrapped so copy wraps before buttons do.
- Use the same button component as the rest of the product; banner CTAs should not have special click semantics.

Eligibility should be gated before rendering:

- Auth method.
- Account plan or capability.
- Platform.
- Window/shell type.
- Remote versus local host.
- Feature flag or experiment assignment.
- Prior seen/dismissed state.
- Whether the feature is already enabled.
- Whether required settings have loaded.
- Whether required account/app/plugin data has loaded.
- Whether the user is currently submitting or changing the same setting.
- Do not flash a banner while eligibility inputs are still loading.

Banner arbitration should avoid clutter:

- Build a list of candidate banners with `isEligible`, `isLoading`, and content.
- Show the first eligible non-loading candidate in a deterministic order.
- If an earlier candidate is still loading, wait rather than letting a later banner flash and disappear.
- Do not show multiple optional education banners above the same composer.
- Persist dismissal per feature so the same banner does not return on every new chat.

Consent banners should change settings, not only hide copy:

- A personalization banner can offer OK and Disable.
- OK can mark the banner seen without changing the underlying preference.
- Disable should mark the banner seen and turn off the feature preference.
- The body must say what context is used, for example project files and connected apps.
- Disabling should be durable and immediately reflected in future suggestion eligibility.

Performance or speed-mode banners need operational action:

- Show only when the user is not already in that mode.
- Require the target model/tier to be available.
- If the CTA changes service tier and model together, set both before marking the banner complete.
- Disable primary and dismiss actions while the change is pending.
- Log viewed, CTA, and dismiss events once per banner instance.
- Personalized estimates should be fresh, thresholded, and rounded into human units; stale or tiny estimates should suppress the banner.
- Metric-fetch failures should have a cooldown so the home surface does not repeatedly retry in the background.

Capability-introduction banners should insert editable context:

- A multi-agent/subagent banner should only show when the capability exists but is not already enabled.
- Copy should mention material cost or resource impact when the capability can increase token or quota usage.
- Try-now should enable the feature first, then either call the provided callback or insert a visible editable prompt into the composer.
- Try-now should not auto-submit unless the banner explicitly says it will start work.
- Dismiss should persist and log without mutating the capability.

Remote/background-work banners should route to setup:

- The CTA should open the exact settings/setup route that can make the feature usable.
- Clicking the CTA can also mark the banner seen so the user is not nagged after choosing setup.
- Dismiss should mark only the banner state, not disable the underlying remote feature.
- The body should describe the practical workflow: run work somewhere else and resume later.

Desktop-app or external-surface banners need safe handoff:

- Gate on platform, plan/auth eligibility, and previous dismissal.
- Primary action opens the external download or setup URL through the host/browser bridge.
- Learn-more links use normal external-link safety such as `noopener noreferrer`.
- Dismissing should persist even if the external download is never completed.
- The banner should not appear on platforms where the external surface is unavailable.

First-run extension NUX should be a focused acceptance flow:

- Show only in the host shell where the NUX applies.
- If the user has already accepted the NUX, route normally.
- Choose the initial step from auth method: full account auth can show richer product education, while API-key or other auth paths can start closer to the acceptance/legal step.
- Product slides can explain IDE work, cloud handoff, and TODO-to-task flows, but the final step must explain autonomy and fallibility.
- Include Back only when there is a previous step; disable it on the first step.
- Use Next for multi-step education and Continue for direct acceptance paths.
- Persist both the overall accepted marker and variant-specific viewed marker before routing home.
- Decorative preview panels and ASCII/animated art should be `aria-hidden`; the real content is the title, subtitle, legal copy, and buttons.
- Hide large decorative art on short viewports and let the copy/decision area remain usable.
- External policy/docs links should open outside the flow without advancing it.
- Account-provider disclosure should say whose plan, billing, rate limits, terms, and data preferences govern the session.

The rule is that education should either grant consent, set a capability, or route to setup. If it only advertises a feature and cannot be dismissed forever, it will degrade trust in the agent workbench.

## Slash Commands

Slash commands are not only shortcuts. They are an in-composer settings and navigation layer.

Recommended commands:

- `/model`: choose model.
- `/reasoning`: choose effort level.
- `/fast` or `/speed`: toggle fast/service tier.
- `/project`: choose project or no-project mode.
- `/plan`: toggle plan mode.
- `/status`: show session ID, context usage, and rate limits.
- `/memories`: control memory use/generation.
- `/side`: create a side chat from the current conversation.
- `/fork`: continue from the current thread boundary in a new thread or worktree where supported.
- `/review`: open a review-start panel for uncommitted changes or a base-branch comparison.
- `/compact`: compact the current thread context only when a durable idle conversation exists.
- `/chat`: switch a new-chat composer into projectless/local chat state.
- `/mcp` or equivalent: open tool/server configuration or setup when the product exposes MCP-like capabilities.
- `/ide-context` or equivalent: toggle whether IDE/selection context is attached to the next send.
- `/autoreview` or equivalent: approve one recent automatic-review denial for retry while preserving review safeguards.
- `/personality` or equivalent: adjust assistant style if product supports it.
- `/feedback`: submit product feedback.

Command inventory should be organized by job, not by internal module:

- Runtime configuration: model, reasoning, speed/service tier, run location, project, cloud environment.
- Interaction mode: plan/default, queue/steer preference, IDE or auto-context capture, personality/style.
- Conversation lifecycle: new, resume, fork, side chat, compact, projectless chat.
- Audit and status: status, context usage, rate limits, session ID copy, recent auto-review denials.
- Capability setup: MCP/apps, skills, prompt library, browser/computer-use style tools when supported.
- Support: feedback, trace/report issue, help or docs entry points.

Slash UI patterns:

- Inline command menu appears above the composer while typing.
- Full dialog can open command content panels.
- Commands are grouped and searchable.
- No-results state is explicit.
- Command rows show icon, title, short description, current value/checkmark where useful.
- Some commands require an empty composer; others work mid-text.
- Selecting a command with a content panel opens that panel instead of immediately executing.

## Slash Command Inline And Dialog Modalities UX

Slash commands should have a registry shape rich enough to support both quick actions and small configuration panels:

- Stable command ID.
- Title.
- Description or current-value summary.
- Optional group label.
- Optional icon.
- Optional right-side icon or checkmark.
- Enabled state.
- Requires-empty-composer flag.
- Direct `onSelect` action.
- Optional inline-select action.
- Optional content panel.
- Dependencies list for efficient refresh.

The inline slash menu is for fast keyboard flow:

- Opens while the composer slash autocomplete state is active.
- Filters commands by query and composer text.
- Captures window keydown while active.
- Preserves highlighted index when items refresh.
- Supports Enter/submit to select highlighted command.
- Supports close events from the editor.
- Shows "No commands" when the filtered list is empty.
- Restores composer focus on close.

Inline rows should show:

- Icon.
- Title.
- Query match highlighting.
- Description when space permits.
- Right accessory/checkmark when relevant.

When any title characters match the query, dim nonmatching title segments. This gives users fuzzy-search confidence without turning command rows into a noisy search-results page.

Slash command row text should be compact but recoverable:

- Truncate long titles and descriptions in the row.
- Attach tooltips only when text actually overflows, so ordinary rows do not spawn unnecessary hover chrome.
- Cap tooltip source text to a reasonable length, around 100 characters, before adding an ellipsis.
- Keep the right accessory or checkmark in a separate shrink-proof slot so a long description cannot hide selection state.
- Scroll the highlighted row into view when keyboard navigation changes the selected value.

Group commands when the list crosses multiple conceptual areas:

- Model and reasoning.
- Memory and personalization.
- Run mode and plan mode.
- Status and limits.
- Side chats or review workflows.
- Feedback/help.

Group headings should appear only when they clarify the list. A tiny list does not need heavy section chrome.

Slash commands can have three selection outcomes:

- Execute immediately.
- Open a command content panel.
- Open a bare presentation command panel without the full search dialog.

Immediate commands should close the menu after completion and refocus the composer. Content-panel commands should keep the composer surface anchored while replacing the command list with the panel content.

Command-panel state should reset deliberately:

- Opening the full command layer should log/open telemetry once per menu-open session, not on every keystroke.
- Selecting a command should log the stable command ID and optional command group, not the user query text.
- Closing should clear active content panel ID, search value, highlighted value, and inline slash state.
- Content panels that change their option list should be able to request that search value reset, so stale filtering does not hide the new rows.
- Bare presentation panels should render in the same composer-anchored shell but without the full search dialog.
- Route-triggered command IDs should wait until registered commands are loaded, then open the matching content panel if it still exists.
- Unknown requested command IDs should no-op and leave the composer usable.

The full slash dialog should behave like an anchored command palette:

- It appears above the composer, not centered over the whole app.
- It can run with a transparent or hidden overlay so the composer still feels like the anchor.
- It has a screen-reader title.
- It has a screen-reader description such as "Search and run slash commands".
- It has a search input.
- It has grouped list rows.
- It has an empty state.
- It closes on outside close or command completion.
- Closing restores composer focus.

Content panels inside the slash dialog should support:

- `onClose`.
- `onItemsChanged` so search query can reset if the panel changes its options.
- Current selection checkmarks.
- Descriptions for risky choices.
- Loading/disabled states when the command depends on host data.
- No-results or unavailable states when backing data cannot load.

Commands that open settings-like controls should keep scope visible:

- New chat versus current chat.
- Current host versus global.
- Current model versus all models.
- Current project versus all projects.
- Current thread versus future threads.

This is especially important for memory, model, speed, permission, and run-location commands because their effects can be subtle.

Slash command placement should adapt to surface:

- Home/new-chat composer can use a larger top menu.
- Thread composer can use a compact above-composer panel.
- Hotkey/compact window can use the expanded top tray shell.
- Route-triggered slash command IDs can open a specific command panel automatically.

Do not make slash command panels steal the whole app. They are in-composer controls; their spatial origin should remain the composer.

Filtering should respect command availability:

- Hide disabled commands when they cannot help.
- Show disabled commands only when the row explains what is missing.
- Exclude commands requiring an empty composer once the draft has ordinary text, unless they can still apply safely.
- Keep commands that operate on the current draft, like memories or status, available mid-text when safe.

The empty-composer filter should distinguish a slash-query from real draft content. A composer containing only a slash command token, such as `/fo`, should still show commands that require an empty composer because the user is selecting that command. Once the draft contains ordinary text, a slash command plus arguments, or any non-slash content, hide commands marked `requiresEmptyComposer` so the user does not accidentally discard a real prompt.

Slash command registration should be live and deduplicated:

- Register each command by stable ID.
- Replace an existing command with the same ID when dependencies change.
- Drop commands whose `enabled` flag becomes false.
- Sort by group and then title so the list remains stable as commands refresh.
- Unregister the row when the owning component unmounts.

Special slash commands should behave like scoped tools, not magic strings:

- Recent resume in compact windows should be a command content panel, not a blind "last chat" action.
- Resume should merge local and cloud chats, exclude the current route, sort by most recent activity, and show small running/unread/read accessories.
- Resume with no available chats should show a disabled "No recent chats" row, not an empty panel.
- Custom prompt commands should use stable IDs such as `custom-prompt:{id}`, show prompt description when available, require an empty composer, and insert `/prompts:{id}` into the composer rather than auto-submit.
- If a custom prompt has an argument hint, insert it after the prompt command and leave the draft focused for editing.
- When custom prompts refresh, remove stale custom-prompt commands before appending the new set, then sort by title for stable scanning.
- Enabled skills should register slash commands in a Skills group, deduped by path and sorted by skill name.
- Skill slash rows should show a scope label on the right, such as repo/admin/global scope, because skills can come from different authority levels.
- Selecting a skill command from the dialog should insert a skill mention at the current selection; selecting it from inline slash autocomplete should preserve the slash-query context.
- Code review should require a git root and should open a content panel, not immediately submit a hidden prompt.
- Code review should first offer review uncommitted changes versus review against a base branch.
- Base-branch review should show default/recent branches with loading, retry, and per-branch submitting indicators.
- Starting a code review may deliver inline to the current thread or detached to a new thread, but the command should preserve target/diff-filter state either way.
- Code-review startup failure should toast a clear failure message and keep the user in the source composer.
- Auto-review retry approval should be available mid-draft because it approves surrounding thread state, not draft text.
- Auto-review retry approval should list only recent denied automatic approval reviews with pending action data, cap the list, hide already-approved denials, and disable rows while recording approval.
- Auto-review retry approval should show rationale when available and a no-rationale fallback when not.
- Auto-review retry approval success/failure should use toasts and should not silently mark the row approved if the backend call fails.
- A projectless Chat command should explicitly say "Don't work in a project", clear remote project selection, clear active workspace root, set cwd to `~`, and replace route state so the visible composer control agrees with navigation state.
- Manual Compact should require an existing conversation and an idle agent; it should require an empty composer so compaction cannot swallow an unsent draft.
- IDE context can remain available mid-draft because it toggles context capture for the next send, not the text itself.

The clean-room rule is that slash commands are an in-context control layer. They should combine keyboard-speed command execution with small scoped configuration panels, while keeping the composer as the mental anchor.

## Prompt Library And Skill Mention UX

Reusable prompts and skills are task-start accelerators. They should feel like structured composer inputs, not like separate products that bypass the user's draft.

Custom prompt command behavior:

- Load custom prompts into the slash-command registry as rows with stable IDs.
- Use a prefix that distinguishes custom prompt rows from built-in commands.
- Sort prompt rows by title so the list is stable across refreshes.
- Remove stale prompt rows before adding refreshed rows.
- Require an empty composer if the command inserts a whole prompt invocation.
- Insert the prompt invocation into the composer instead of auto-submitting it.
- If the prompt has an argument hint, insert the hint after the command and leave the cursor in the editable draft.
- Focus the composer after insertion.
- Keep prompt description as row subtext when available.
- Do not log prompt body text as telemetry.

Skill mention behavior:

- Only show enabled skills in composer mention/slash surfaces.
- Group skill rows under a clear Skills group.
- Use the skill name as the title and the skill summary/description as secondary text.
- Show a right-side scope label such as repository, admin, or workspace source when useful.
- Insert skill mentions at the current selection for normal command selection.
- Support inline slash selection that can replace the slash query with the mention.
- Preserve rich prompt semantics when the composer supports structured mentions.
- Use skill icon metadata when available, with a neutral fallback icon when not.
- Include enough dependency data that the command list refreshes when skills, roots, host, admin profile, or composer state changes.

Skill page behavior:

- Search input should have an accessible label and placeholder.
- Installed skills and recommended skills should be distinct sections.
- Loading, true-empty, filtered-empty, and recommended-load-error states should be separate.
- Recommended skill install should show per-skill pending state.
- Skill refresh should be explicit when newly installed skills are not yet usable in the composer.
- New skill should be a primary toolbar action when the skill-creator path exists.
- If the skill-creator template is missing, disable New skill rather than opening a broken composer.
- Creating a skill should prefill a new chat with an editable skill-creator prompt and focus the composer.

Plugin install and skill handoff behavior:

- If a plugin installs skills, list those skills in the install disclosure before install.
- After plugin install, refresh plugin and skill data before offering "try in chat."
- If a post-install flow wants to demonstrate a skill, append the skill mention to an editable composer draft instead of auto-running it.
- If install requires app connection first, preserve the intended post-install prompt until OAuth/setup completes.
- If skill reload fails, keep the setup or suggestion row recoverable and show operation-specific feedback.

The product rule: reusable prompts and skills should reduce typing without reducing agency. The user should see the exact invocation in the composer, edit it, add context, and then decide when to submit.

Code review slash commands deserve a two-stage flow:

- Enable the command only when a git root is known.
- First stage asks for target: review uncommitted changes or review against a base branch.
- Show a spinner on "Review against a base branch" while branch/default-target data is loading.
- If branch data fails, show "Unable to load branches" with a Retry action.
- Branch rows should show the branch name and a spinner only on the currently submitting branch.
- If git root disappears between opening and selection, show "Git root not found" rather than starting a broken review.
- Delivery can be inline in the current conversation when configured and host-compatible, or detached as a new conversation otherwise.
- After inline start, set the diff filter/base branch and open the review surface in the current thread.
- After detached start, navigate to the new review conversation.
- Failure should show a specific "Failed to start code review." toast.

Auto-review retry approval should be exposed as a small command panel:

- Command title should be "Auto-review" with copy like "Approve a recent auto-review denial".
- It should stay available mid-draft because it approves a blocked retry, not a draft edit.
- Show at most the most recent denials, for example 10.
- Do not show denials already approved in the current UI session.
- Empty state should say "No recent denials" and explain that future thread denials will appear there.
- Panel instructions should state that approval records one retry and that the retry still goes through auto-review.
- Rows should show the denied action in monospace and the rationale beneath it.
- If the denial has no rationale, show an explicit fallback.
- Disable the list while an approval mutation is pending and mark the pending row as loading.
- On success, close the panel if still in the same conversation and show "Approval recorded for one retry."
- On failure, keep the panel available and show "Could not record auto-review approval."

## Global Command Menu

Desktop agent apps need a global command palette separate from slash commands.

It should search:

- Commands.
- Recent and pinned chats.
- Files.
- Workspace/project actions.

Recommended command groups:

- Chat.
- Navigation.
- Panels.
- Project.
- Skills/plugins.
- Configure.
- App.

Useful defaults:

- Suggested commands when the search input is empty.
- Search chats mode with pinned and recent groups.
- Search files mode with workspace file results.
- Empty chat-search state with a "create chat" action.
- Shortcut labels aligned on the right of command rows.
- Dedicated "no matches" state.

The command menu is the power-user map of the app.

Global command menu modes should be explicit:

- Root mode searches app/thread commands and renders grouped command rows.
- Chat-search mode changes the placeholder to "Search chats" and renders pinned/recent chat results.
- File-search mode changes the placeholder to "Search files" and delegates result rendering to the workspace file provider.
- Opening the menu with a query should enter root mode, prefill the query, focus the input, and select the text.
- Opening chat search directly should enter chat-search mode, clear the query, focus the input, and select the text.
- If the command menu is already open and the user invokes its toggle again, close it rather than opening a second instance.

Root mode needs two layers of results:

- Suggested commands when there is no query and no exclusive provider is active.
- Full command groups when there is a query or when suggested commands are not enough.
- Suggested commands should be concrete defaults such as new chat, open folder, and settings.
- Command groups should appear in a stable order: chat, navigation, panels, project/workspace, skills, configure, app.
- A command without a group can render before or after groups based on its explicit order.
- Exclusive providers, such as chat search or file search, should take over the result list instead of mixing with unrelated commands.
- Provider-rendered rows should be filtered for null results before display so stale provider state does not create blank rows.

Command availability should be shell-aware:

- Electron-only, browser-only, and extension-only commands can share one registry, but only valid commands for the current shell should render.
- Feature flags and capability state should hide commands for unavailable surfaces such as browser panel, control window, avatar overlay, keyboard shortcuts, or runtime install.
- Shortcut-gated commands should disappear when their shortcut/action is unavailable unless the row can explain what is missing.
- Dynamic labels are allowed when state changes the action, for example an open avatar overlay command can become a tuck-away command.

Chat-search mode should be a first-class navigator:

- Empty query should show pinned chats first, then recent chats.
- Non-empty query should combine local fuzzy results with backend thread-search results, then split pinned and recent matches.
- Limit the result count so the command menu remains fast.
- Exclude duplicates when combining local and remote/search-backed results.
- Show an "Untitled chat" fallback when a conversation has no title.
- If there are no chats at all, show a centered empty state with "Create a chat" rather than "No matches".
- Expose direct go-to-visible-chat shortcuts for the first visible chat rows.

## Command Menu Action Catalog And Modes

The command menu should operate as a modal command surface with multiple search modes, not only a fuzzy list.

Root mode should include app and thread commands:

- New chat and new quick chat.
- Open current chat in a mini window.
- Archive chat and toggle pin.
- Open control or ambient activity windows.
- Previous and next chat.
- Settings, MCP, personality, keyboard shortcuts, automations, skills, and runtime install.
- Open folder or project.
- Toggle sidebar, terminal, browser panel, and diff panel.
- Find in current thread.
- Focus browser address bar and navigate browser back/forward.
- Log out and feedback.
- Direct "go to visible chat 1-9" commands.

Appearance commands should be keyboard-first too:

- Include a command-menu row that flips between light and dark based on the currently resolved theme.
- The row title should be dynamic, for example "Switch to dark theme" when the app is currently light and "Switch to light theme" when it is currently dark.
- Use a sun/moon or equivalent icon that matches the target state, not the current state.
- Search keywords should include theme, toggle, switch, appearance, dark, light, and night so users can find the action without knowing the exact label.
- Put appearance commands in the Configure group so the command menu teaches where the durable setting lives.
- Order the plain light/dark toggle before preset rows inside that group, so the simple binary action is the first thing keyboard users hit.
- Register a separate theme-preset contribution that appears only when the command query implies theme/preset intent, such as matching "theme", "appearance", or "preset".
- Keep the preset contribution hidden for an empty root query. Presets are valuable, but dumping every color scheme into the root command menu makes the command palette feel like settings search instead of an action launcher.
- Theme-preset rows should show the preset label, a light/dark preset description, and a right-side color preview swatch.
- Give preset rows searchable values that include the words "theme", "color", "appearance", and "preset" in addition to the preset label, so fuzzy matching works without expanding the visible title.
- Fetch color-preview seeds asynchronously with infinite/stable cache so opening the menu does not repaint every preset on every keystroke.
- If a preset preview is still loading, fall back to the current theme's accent/ink/surface colors so the row remains stable.
- Show a selected check icon on the active code/theme preset.
- Selecting a theme or preset should write the semantic setting and close the command menu; do not leave the menu open as if it were a multi-select panel.

The command catalog should be a single registry:

- Each command has a stable command ID that is not localized.
- Visible command title and command description should be separate localized messages so rows can show concise labels plus explanatory subtext.
- Command-menu grouping should be explicit, with groups such as thread, navigation, panels, workspace, configure, app, and skills.
- Electron-only commands and extension-only commands can live in the same registry, but availability helpers should keep the wrong shell from showing dead commands.
- Duplicate command IDs should fail loudly at startup or build time; command collisions create impossible shortcut behavior.
- Direct visible-chat slot commands should be generated as a numbered family, such as `thread1` through `thread9`, so shortcuts and row accessories stay deterministic.
- A command should expose whether it can appear in the command menu independently from whether it has an Electron menu item or a VS Code command contribution.

Default desktop shortcuts should be command-owned, not hard-coded at call sites:

- New chat: `CmdOrCtrl+N` and `CmdOrCtrl+Shift+O`.
- Quick chat: `CmdOrCtrl+Alt+N`.
- Open command menu: `CmdOrCtrl+K` and `CmdOrCtrl+Shift+P`.
- Search chats: `CmdOrCtrl+G`.
- Search files: `CmdOrCtrl+P`.
- Open settings: `CmdOrCtrl+,`.
- Open folder: `CmdOrCtrl+O`.
- Toggle sidebar: `CmdOrCtrl+B`.
- Toggle terminal: `CmdOrCtrl+J`.
- Open browser tab: `CmdOrCtrl+T`.
- Toggle browser panel: `CmdOrCtrl+Shift+B`.
- Toggle diff panel: `CmdOrCtrl+Alt+B`.
- Find in thread: platform-default `Command+F` on macOS and `Ctrl+F` elsewhere.
- Focus browser address bar: `CmdOrCtrl+L`.
- Browser/back navigation: `CmdOrCtrl+[` and `CmdOrCtrl+]`.
- Previous/next chat: `CmdOrCtrl+Shift+[` and `CmdOrCtrl+Shift+]`.
- Archive chat: `CmdOrCtrl+Shift+A`.
- Pin/unpin chat: `CmdOrCtrl+Alt+P`.
- Copy conversation path: `CmdOrCtrl+Alt+Shift+C`.
- Copy deeplink: `CmdOrCtrl+Alt+L`.
- Copy session ID: `CmdOrCtrl+Alt+C`.
- Copy working directory: `CmdOrCtrl+Shift+C`.
- Rename chat: `CmdOrCtrl+Alt+R`.
- Toggle file tree: `CmdOrCtrl+Shift+E`.
- Start trace recording: `CmdOrCtrl+Shift+S`.
- Close tab/window: `CmdOrCtrl+W`.
- Reload browser page: `CmdOrCtrl+R`.
- Hard reload browser page: `CmdOrCtrl+Shift+R`.
- New native window: `CmdOrCtrl+Shift+N`.
- Dictation: `Ctrl+M`.
- Visible chat slots: `CmdOrCtrl+1` through `CmdOrCtrl+9`.

Mode switching should be explicit:

- Root mode placeholder says to type a command.
- Chat-search mode uses a "Search chats" placeholder.
- File-search mode uses a "Search files" placeholder.
- Suggested commands appear when no query exists.
- Groups keep the menu scanable: chat, navigation, panels, project, configure, app, and skills.
- A no-results state must exist for ordinary command search.
- Chat search needs pinned and recent groups.
- Empty chat search should not be a dead end; show a create-chat empty state.

Command availability should be capability-aware. Hide or disable commands that do not make sense for the current host, browser availability, control-window availability, keyboard-shortcut feature gate, or installed runtime state. Command menus become confusing when they list actions that cannot work.

Project rows are a good pattern for agent apps: a command can start a new chat directly in a local or remote project, show an icon for local/git/worktree/remote state, and include the host/path as the description. This turns project selection into a keyboard-first workflow.

Opening behavior should be deterministic:

- A command-menu open event with a query should force root mode, set the query, open the dialog, focus the input, and select the query text.
- A plain command-menu open event should toggle: close if already open, otherwise open root mode with an empty query and focused input.
- A chat-search command should open directly into chat mode with an empty focused query.
- A file-search command should open the same dialog but switch the shared mode to file search.
- If the dialog is already open, focus and select the search input after mode switches so keyboard flow continues.

Root mode has provider rules:

- Hide unavailable platform commands rather than exposing dead rows.
- Feature-gate ambient overlay, browser panel, control window, keyboard shortcuts, and runtime install commands.
- Suppress runtime install unless runtime installation is supported and account data proves it is meaningful.
- Hide commands whose registered shortcut/action availability count is zero unless the command is a core action that can run without a shortcut.
- Suggested commands should appear only when the search query is empty and no exclusive provider owns the menu.
- Default suggested commands can include New chat, Open folder, and Settings, then merge provider-suggested rows.
- Extension/provider rows with an exclusive mode should replace normal root groups while active.
- Provider rows with negative order should appear before grouped commands; nonnegative ungrouped rows can appear after grouped commands.

Chat-search mode should act like navigation, not command execution:

- Empty query shows Pinned chats first, then Recent chats.
- If no chats exist, show a centered empty state with "Create a chat" and a button that closes the menu before starting a new chat.
- Non-empty query should debounce/defer search so typing remains responsive.
- Combine host-backed thread search with local indexed results, dedupe by thread ID, and cap visible results to the shortcut-index budget.
- Split search results into pinned and recent groups after dedupe.
- Exclude pinned chats from the recent group when the query is empty.
- Row search value should include title, thread ID, cwd, and the query so users can find chats by hidden metadata.
- Chat rows should show title, project/folder description, a chat icon, and right-side numeric shortcut accessory when available.
- Projectless rows should omit path description instead of showing meaningless workspace text.
- Long titles and descriptions should truncate in the row but remain available by tooltip.
- Selecting a chat should navigate and close the menu in one action.

File-search mode should be a workspace-scoped command menu state:

- Show a "Search files" command row in root/suggested mode only when a file root is available.
- Switching to files should clear the prior command query and set the command menu mode to file search.
- File search placeholder should say "Search files".
- Use the current git root when available; otherwise fall back to the plain workspace root/cwd for local plain projects.
- Do not offer file search when the current host/project has no usable local file root.
- File result rows should show file label, detail/path, and file-type icon.
- Keep the first file result force-mounted with a stable value so keyboard selection has a predictable target.
- Selecting a file should strip provider prefixes such as `file:` and open it in the side panel/file viewer, then close the menu.
- Empty/loading file-provider state should render as an inert command row rather than collapsing the group and making the menu jump.

Empty and no-results states must be mode-aware:

- Root command search with no matches should say "No matches".
- Chat mode with an empty query and existing chats should not show "No matches"; it should show pinned/recent lists.
- Chat mode with zero chats should show the create-chat empty state.
- File mode should suppress generic "No matches" when the file provider already has rows or its own empty state.
- The command menu should keep accessible title and description text even when mode-specific rows replace the normal command list.

## Thread Header Actions

Treat conversations as durable work artifacts. Header actions should include:

- Copy working directory/project path.
- Copy session ID.
- Copy deeplink.
- Copy conversation as markdown.
- Open in mini window.
- Rename chat.
- Archive chat.
- Mark unread.
- Add/edit automation.
- Fork into local workspace.
- Fork into same worktree.
- Fork into new worktree.

The overflow menu needs an accessible label such as "Chat actions". It should be a predictable home for durable conversation operations, not a random collection of icons.

On desktop, the header is also a window-drag surface. Keep the title area draggable, but make the title hover-card, automation badge, and action menu explicitly pointer-interactive/no-drag so clicking, focusing, and keyboard navigation never fight the OS window chrome.

The more-actions trigger itself should be icon-only but fully named to assistive technology. Give it the "Chat actions" aria label, keep it in the no-drag interaction zone, and keep its hit area stable even when the title truncates or the automation badge appears.

Thread header layout should separate identity from operations:

- Use a two-column grid: flexible identity on the left, fixed trailing controls on the right.
- Keep the whole header draggable in desktop shells except for explicit interactive controls.
- Constrain the primary title/start label to a reasonable max width and truncate rather than pushing action buttons out.
- Show the environment icon beside the primary label: remote host, worktree, cloud, or local.
- Render secondary text in muted color with truncation, not as another large title.
- Keep trailing controls right-aligned with small stable gaps.
- Insert a thin divider only when both trailing content and action groups are present.
- In extension shells, use row padding instead of desktop toolbar height.
- The header should be able to render the same thread identity across local, remote, worktree, cloud, and projectless contexts without changing the location of durable actions.
- The title hover-card should open from the title text, not from the whole header, so ordinary window dragging still works.
- Request expensive hover details, such as branch metadata, only when the hover-card actually opens.
- Keep the action group in a no-drag flex row with a small gap so pointer targets do not overlap with the draggable toolbar region.

The local-thread menu should be ordered by job:

- Pin or unpin, when pinning is supported.
- Rename chat.
- Archive chat.
- Separator.
- Copy working directory.
- Copy session ID.
- Copy deeplink.
- Copy as Markdown.
- Separator only when at least one continuation/action group exists.
- Open side chat, when side chat is available.
- Fork into local or fork into same worktree, depending on the thread environment.
- Fork into new worktree.
- Add automation or edit automation.
- Separator only when mini-window/open-overlay actions exist.
- Open in mini window.

The menu separators should be data-driven. Always separate identity mutations from copy actions, but only insert later separators when the following group has at least one visible row. This prevents orphan dividers in remote, cloud, extension, projectless, and fork-suppressed variants.

Remote/cloud thread menus are intentionally narrower. They can expose pin/unpin, disabled rename/archive placeholders when those operations are not supported, and copy session/deeplink actions. Do not show local-only controls such as working directory, local fork targets, side chat, or mini-window unless the backing runtime can actually perform them.

Local menu items should also register matching command bindings where possible. The visible rows and keyboard commands should cover pin/unpin, rename, archive, copy working directory, copy session ID, and copy deeplink. A command should not expose an operation that the menu hides for the current thread state.

Copy actions need explicit feedback:

- Copy working directory success toast.
- Copy working directory failure toast.
- Copy session ID action.
- Copy deeplink action.
- Copy conversation as Markdown success toast.
- Copy conversation as Markdown failure toast.

Copy-as-Markdown should handle empty or unavailable transcripts gracefully. If there is nothing meaningful to copy, do not claim success.

Copy affordance details:

- Disable copy-working-directory when the thread has no current working directory.
- Copy session ID should copy the raw conversation/session identifier, not a formatted label.
- Copy deeplink should use a stable app link shaped like `codex://threads/{conversationId}`.
- Copy as Markdown should ask the transcript view for generated markdown, copy only non-empty output, then show success.
- Copy failures should be non-destructive and recoverable; leave the menu usable after the toast.

Mutation actions need operation-specific failure copy:

- Failed to archive chat.
- Failed to stop chat.
- Failed to rename chat.
- Failed to fork chat.
- Failed to open side chat.

Do not use a generic "Something went wrong" toast for header actions. These are recoverability operations; the user needs to know which one failed.

Rename should be a lightweight title edit, but it still needs backend persistence and failure recovery. If saving fails, keep the prior title or visibly return to edit state; do not leave a title that only exists locally.

Archive should remove the thread from active navigation only after the archive mutation succeeds or after the app has a clear optimistic rollback path. If archive fails, keep the thread available and show the archive-specific failure.

Archive should not be a silent one-click destructive move. Use a compact confirmation dialog:

- Normal title: "Archive chat?"
- Normal subtitle: "You can find it later in your archived chats."
- If an active heartbeat automation is attached, title: "Archive chat and remove automation?"
- If the automation has a name, include that name in the subtitle.
- Explain that archiving will remove the automation and stop future runs.
- Focus the danger confirm button on dialog open, but keep Cancel available.
- Use "Archive" for the normal confirm button and "Archive and remove" for the automation case.
- Allow Escape to close the confirmation.

Archive should check for attached heartbeat automation before calling the archive mutation. Include paused automations in that check; a paused automation is still a durable future behavior attached to the thread. If automation exists, open the confirmation first and call archive only from the confirm action.

Mark unread is an attention-management action. It should update the sidebar/task row state without changing the transcript contents.

Mini-window open should preserve:

- Thread ID.
- Current host.
- Current route to the thread.
- Environment/project metadata.
- Running state.

The mini window should be another view of the same conversation, not a copied transcript.

Open side chat is different from mini-window open. It is an ephemeral side-panel fork of the current local thread, so its copy and telemetry should describe it as a side chat, not as a second window or a normal thread navigation.

Automation actions should be context-sensitive:

- Show add automation when no heartbeat automation is attached.
- Show edit automation when one exists.
- Use automation-chat badges or hover-card rows so automated threads are identifiable later.
- Keep automation actions near thread actions because they change how the conversation continues without the user present.
- Disable add/edit automation if there is neither an attached automation nor eligibility to create one.
- If a heartbeat automation is attached, show a small header icon with an accessible label such as "Open heartbeat automation" and a tooltip containing the next-run label.
- Opening that icon should launch the automation dialog in view mode with the exact automation ID, kind, name, prompt, schedule, model, reasoning effort, target thread, and status.
- The overflow automation row should stay visible but disabled when automation creation is blocked only because a turn is in progress. Hiding it would make the feature feel unavailable rather than temporarily blocked.
- Existing automation should open the automation dialog in view/edit mode with the persisted automation fields, including ID, kind, prompt, schedule, model, reasoning effort, target thread, and status.
- New automation should start as a heartbeat automation draft targeted to the current conversation, with the current chat title as its initial name, empty prompt and schedule fields, and ACTIVE status.
- Header automation icon and overflow automation item should use different directive keys or stable instance identifiers so opening one dialog does not confuse state with the other.

Fork actions should name their target:

- Fork into local workspace.
- Fork into same worktree.
- Fork into new worktree.

Fork actions have availability rules:

- Hide the whole fork group when the surface explicitly suppresses fork actions.
- Disable fork actions while a response is in progress.
- Use a local-workspace icon for local forks and a worktree icon for same-worktree/new-worktree forks.
- Show "Fork into same worktree" only when the current thread is already a worktree thread.
- Show "Fork into local" for normal local threads.
- Show new-worktree before local in slash-command palettes for normal local threads, but show same-worktree before new-worktree for worktree threads.
- Hide new-worktree for projectless chats; projectless fork should be a new local chat.
- Require the desktop/Electron runtime for new-worktree creation.
- Forking into a new worktree needs a git repository. Disable it or show "Fork into new worktree requires a git repository" instead of offering a broken path.
- The pending worktree should get a clear title such as "Forked conversation" and a prompt that says "Fork this conversation into a new worktree."
- If forking fails because cloud requirements cannot be loaded, use an auth-refresh-oriented message rather than the generic fork failure.

The fork group should follow runtime reality. In a normal local thread, the first fork row should create a local fork. In a worktree thread, that row should fork into the same worktree. New-worktree fork remains separate because it changes setup flow, may require git repository eligibility, and can create a pending worktree route before the actual conversation is resumed.

Thread header metadata should include environment identity:

- Local workspace.
- Remote workspace.
- Worktree.
- Remote worktree.
- Grouped local workspace.
- Projectless chat fallback.

When the chat branch differs from the currently checked-out branch, show a branch mismatch warning. Explain that the chat branch reflects the branch active when the chat was last used, and that sending a message may update the chat branch.

Thread status indicators should reflect operational state:

- Idle.
- Loading/running.
- Error.
- Waiting for approval.
- Waiting for user response.
- Needs resume.

If a system error is present in the latest turn or runtime status, use an error indicator even if the thread otherwise looks idle. If an approval or user-input request is pending, represent that as an attention state in the header/sidebar, not only inside the transcript.

Forking matters because agent work is often exploratory. Users need cheap branch points without losing context.

The title itself is an interaction surface, not just text. Keep it truncated within the toolbar, attach environment/project hover details, request branch data only when the hover-card opens, and reserve a stable inline slot for automation/status icons so the title does not shift when a badge appears.

Header command handlers should be a shared control plane, not menu-only callbacks:

- Register keyboard/native commands for the same durable operations that appear in the menu.
- Keep command availability keyed to current thread state: no conversation ID, no command; no cwd, no working-directory copy; fork hidden means fork command hidden.
- Treat old command aliases as compatibility shims when necessary, for example copy-conversation-path and copy-working-directory can both reach the same copy path handler.
- Bind pin, rename, archive, copy path, copy session ID, and copy deeplink to the exact same closures the visible menu uses so shortcuts and pointer actions cannot drift.
- If a menu action opens a modal or route, close the menu first and let the modal/route own focus.
- Make hidden command execution impossible rather than merely invisible; command palette, menu, and native shortcut state must agree.

Header dialogs should be siblings of the menu, not nested menu content:

- The overflow menu trigger renders beside rename and archive-confirmation dialogs, but the dialogs own their own open state.
- Rename state can be a nullable initial-title string; opening rename seeds the current title, closing returns it to null.
- Rename save should call the durable conversation rename operation with conversation ID and title, then settle through backend state rather than patching only local text.
- Archive confirmation state should be boolean and independent of the menu's open state, so keyboard shortcut archive and menu archive use the same confirmation path.
- If archive needs heartbeat-automation confirmation, the first archive action opens the dialog; only confirm calls the real archive handler.
- Confirming an archive should close the dialog before starting the mutation, while failure keeps the thread recoverable and visible through rollback.
- The confirmation dialog should receive the attached heartbeat automation name, not raw automation payloads, so the copy can be specific without leaking prompt or schedule details.
- Action dialogs should restore focus to the invoking area or the thread header after close whenever the thread remains mounted.

Header continuation actions should separate mirror, fork, and child-work semantics:

- Mini window opens another view of the same conversation.
- Side chat creates a side surface for related work and should be available only when the shell/runtime can actually create that surface.
- Fork into local creates a new durable local conversation from the latest state.
- Fork into same worktree keeps the current worktree environment and is shown only for worktree threads.
- Fork into new worktree creates a pending worktree route before the resumed chat exists, so it needs git-root and desktop capability checks.
- Disable fork rows while the source conversation is responding; do not let a stale snapshot fork while the run is still mutating.
- A side-chat failure should use side-chat-specific copy; a fork failure should use fork-specific copy; a worktree-eligibility failure should explain the missing git repository.
- Thread continuation controls should preserve host ID, cwd/workspace root, collaboration mode, source conversation ID, and local environment config where applicable.

Heartbeat automation in the header should be both visible and auditable:

- The inline automation icon is an action, not just a status badge; it opens the attached automation in view/edit mode.
- Its tooltip should summarize next run using a localized next-run label, not a raw recurrence rule.
- The accessible name should say that it opens the heartbeat automation.
- The overflow row should also expose add/edit automation so mouse users do not have to discover the tiny badge.
- Existing automation opens with persisted ID, kind, name, prompt, schedule, model, reasoning effort, target thread, and status.
- New heartbeat automation drafts should be targeted to the current thread, seeded with the chat title as the draft name, and remain editable before creation.
- Paused automations still count as attached for archive confirmation because they are durable future behavior.
