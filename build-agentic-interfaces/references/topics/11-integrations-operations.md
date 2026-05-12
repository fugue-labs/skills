# Remote Connections, Runtime Repair, Ambient Overlay, OS Permissions, Imports, Archives, Tasks, Artifacts, Remote Work, OAuth

## Remote Connection And App Server UX

Remote execution needs a visible connection model. Users should not have to infer host health from failed tool calls.

Remote connection status badges should include:

- Connecting.
- Connected.
- Disconnected.
- Error.
- Login required.
- Update required.
- Restart required.
- Restart now.
- See settings to connect.
- Non-action states should render as status icons with `role="img"` and aria labels.
- Action states should render as buttons with the same compact status icon, a tooltip message, and click behavior that does not trigger parent row navigation.
- Restart action should use warning/orange treatment, while login/update/connection errors use error treatment.
- Connected state should use a small green dot, disconnected gray, connecting spinner, and error icon.
- If the host has no current connection state, render no badge instead of an ambiguous inactive icon.
- Login-required should become an action only when the caller has supplied a login handler; otherwise it should route to settings like other repair actions.
- Update-required and restart-required should be treated as settings/repair actions unless the product has a safe in-place restart path for the exact host.
- Status badge buttons must prevent default and stop propagation so clicking a repair badge in a task row does not also open or select the row.
- Non-action badges should still expose `role="img"` and an accessible label, because the dot color is not enough.
- Badge containers inside draggable chrome should be explicitly no-drag so connection repair clicks are not interpreted as window movement.

Error and action copy should be state-specific:

- Logged-out remote host says login is required.
- Unsupported remote version says the minimum required version and the current version.
- Restart-required state says what version will be used after restart and what is currently running.
- Restart action warns that restarting kills the remote process and stops ongoing chats on that remote host.
- Login action launches the remote-host authentication flow.
- Settings action routes to the connection configuration surface.
- Connection-failed state displays the underlying failure message.
- Update-required status should not offer an in-place action if the only correct next step is external update or settings.
- Connection-failed status should preserve the raw failure message in the tooltip.

Remote authentication should support multiple paths:

- Login dialog with screen-reader title.
- Short description explaining that this remote connection must be authenticated.
- Account-provider login action that opens a browser.
- Streamlined login may request an external browser when that experiment is enabled.
- API key fallback mode.
- API key pending state.
- Back action from API key mode.
- Close action that aborts pending login.
- Dialog close from `onOpenChange(false)` should abort pending login, clear API-key text, reset pending state, and hide API-key mode.
- Explicit close button and footer Close do the same cleanup.
- Account-provider sign-in pending state becomes a cancel/abort action instead of launching duplicate browser sessions.
- API key submission trims whitespace and ignores empty values.
- API key submission is blocked while an API-key sign-in is already pending.
- API-key Back clears the typed key and returns to provider mode.
- Sign-in failed toast with specific message.
- Manager-unavailable error when no host manager exists.
- Auth dialog should hide the default dialog close button and provide its own close controls, so abort semantics are always explicit.

Remote connection rows should be operational resources, not passive labels:

- Row title and subtitle identify signed-in-device or SSH-backed connection.
- Availability label distinguishes online, offline, busy, disconnected, and error.
- Auto-connect toggle has its own aria label.
- Actions menu includes details.
- SSH rows can expose edit, delete, restart, and details.
- Signed-in-device rows can expose rename, logout, delete, and details where allowed.
- Online remote-control environments cannot be deleted; show a disabled action with tooltip.
- Logout or auth-required flows should route through explicit login-required state.
- Refresh action should report success and failure.
- Save action should report success and failure.
- Manually managed SSH rows can be edited and removed.
- Discovered SSH rows should show disabled edit/remove actions with explanatory tooltips.
- Manual refresh should refresh the SSH registry and signed-in-device source together when both are visible; users should not need two refresh buttons for one connection page.
- Background refresh can be periodic and quiet, but manual refresh should produce operation-specific success or failure feedback.
- Periodic background refresh should abort cleanly on unmount and should not show toasts for ordinary failures; reserve toasts for explicit manual refresh.
- Refresh should be disabled while save, toggle, rename, delete, logout, or another refresh mutation is already pending.
- Manual refresh telemetry can record connection count, online count, busy count, auto-connect count, and unsupported-version count without exposing hostnames or identities.
- SSH row display name should prefer the SSH alias when present, otherwise the trimmed display name.
- SSH row subtitle should be "SSH".
- SSH row can show an inline banner for login-required, update-required, restart-required, or connection errors.
- SSH restart action should appear only when a restart/update is actionable for that row.
- SSH logout should appear only when the host state is connected.
- Auto-connect writes should update the host registry state on success and show a failure toast on mutation error.
- Signed-in-device rows should distinguish online and offline in the subtitle.
- Signed-in-device status dot should be green for online, yellow for busy, and gray/offline when unsupported or disconnected.
- Signed-in-device rows with unsupported app-server versions should visually dim nonessential text.
- Signed-in-device rename should be inline with an autofocus input.
- Rename save should be disabled when trimmed name is empty or any rename/delete operation is already pending.
- Rename Enter saves and Escape cancels.
- Rename no-op should cancel editing without writing when the name is unchanged.
- Remote-control delete should require an explicit confirmation dialog and use a destructive confirm button.
- Remote-control delete dialog should explain that the environment and remote-control threads are removed and the action cannot be undone.
- Remote-control delete should close the dialog only after the delete mutation succeeds.
- Delete affordances should differ by source: unmanaged/discovered SSH entries should explain why removal is unavailable, while signed-in-device removal should use the remote-control delete confirmation path.
- Logout should be source-aware; remote-control logout and SSH auth/logout are different operations even if they share "Login required" repair copy.
- Details should open in a compact dialog and be available for every row type.
- Signed-in-device rows should sort online rows by display name, then offline rows by most recent last-seen timestamp, with never-seen rows last.
- Managed SSH rows should sort by display name after add/edit so list position remains predictable.

SSH connection editing should be a structured dialog:

- Add and edit modes have distinct titles.
- Display name field.
- Hostname field.
- Optional SSH port field.
- Authentication method segmented or radio control.
- No explicit identity option.
- Identity-file option with identity path field.
- Cancel and save actions.
- Save disabled until validation passes.
- Existing connection edits should initialize the draft from the saved connection, using SSH alias as the editable hostname when present.
- Saving trims display name, hostname, and identity path.
- Empty SSH port stores as no explicit port.
- Identity path stores only when Identity auth mode is selected.
- Editing preserves the old auto-connect setting unless the user changes it elsewhere.
- Add mode creates a new host ID from the trimmed display name.
- Edit mode replaces the old connection and resorts the managed SSH list by display name.
- If the saved connection has auto-connect enabled, saving should start connecting that host.
- Cancel should be disabled while save is pending.
- Save should show loading while the managed SSH connection list is being written.
- Validation errors should be shown in a bordered error block after submit/validation, not as ambiguous toasts.

Validation messages should be field-specific:

- Display name is required.
- Hostname is required.
- SSH port must be an integer.
- SSH port must be between 1 and 65535.
- Identity file path is required.
- Display name must not duplicate another connection.

Connection details should be inspectable:

- Host.
- Platform where available.
- Version.
- Last seen.
- SSH port.
- Identity.
- App-server version.
- Missing detail values should render as an em dash or other explicit empty-value token.
- Signed-in-device details should include host name, OS/arch, version, and last seen.
- SSH details should include host, port, identity, and connected app-server version when available.
- Details header should include a small source chip such as Signed in device or SSH.

Connection list page behavior should include:

- Page title and subtitle explaining remote agent connection management.
- Device connections group header.
- Add button for manual SSH connections.
- Refresh icon button with tooltip and aria label.
- Refresh disabled while any refresh/save/toggle/rename/delete mutation is pending.
- Create remote project action only after at least one usable connection exists.
- A create-remote-project action can route back to the main conversation page with a pending view action to open the project modal; settings does not need to own the modal when project creation belongs to the workbench.
- Loading row while remote connection data or remote-control connection data is unavailable.
- If remote-control environments require desktop ChatGPT auth, show an inline instruction row telling the user to sign in and refresh instead of replacing the connection list with an empty state.
- Empty state only when there are no connections and the remote-control source does not require auth.
- Auth-required explanatory row when remote-control data cannot load because auth is required.
- Combine managed SSH and signed-in-device connections into one visible list, but preserve source-specific actions.
- Sort managed SSH connections by display name.
- Sort remote-control environments so online/useful devices remain easy to scan.
- Periodic background refresh with abort on unmount and no disruptive toast on background failure.
- Manual refresh should refresh SSH and remote-control sources together when both are enabled.
- Manual refresh success and failure should use toasts; background refresh failure should be logged only.
- Save, rename, delete, logout, refresh, and toggle failures should have operation-specific toasts.

The product pattern: a remote host is a supervised worker endpoint. It needs health, auth, version, restart, validation, and deletion semantics just like any other production connection.

## Runtime, Dependencies, And Config Repair UX

Agent reliability depends on local runtime and configuration. These surfaces should be repair tools, not hidden logs.

Experimental and host capability controls should include:

- Remote-control-on-this-computer toggle.
- Plugins experimental toggle when the feature is gated.
- Experimental features group with beta label.
- Loading state.
- Empty state when no experimental features exist.
- Per-feature toggles.
- Restart-required notice after changing features that require it.
- Feature rows should use label, description, toggle, and aria label; do not expose raw feature keys.
- Remote-control copy should say it allows other signed-in clients to connect to this computer.
- Plugins copy should use server-provided feature description when available, with a local fallback.
- All experimental toggles should be disabled while any feature mutation is pending.
- A feature that requires restart should set a local restart-required notice immediately after successful mutation.
- Loading and empty rows should preserve the group layout so the settings page does not jump.

Custom configuration should expose source and diagnostics:

- Custom `config.toml` section.
- Learn-more documentation link.
- User config row.
- Admin config row.
- Managed-by-admin policy label.
- Project config row.
- Global config row.
- Open `config.toml` action.
- Config-scope unavailable state.
- Cannot-edit-here state.
- Restart-required note after manual edits.
- File path, line, and column when validation produces diagnostics.
- Open-file action that jumps to the config source.
- Notices should support summary and optional details, rendered as Markdown so policy/config text can contain code or links.
- Notices should preserve severity through alert styling.
- File-context rows should show `File: path` and append line/column only when a diagnostic range exists.
- Open-file actions should pass host, path, and range so the editor can jump to the exact source.
- Scope picker should be in the section header, not buried inside the rows.
- Scope picker should group Project config separately from Global config.
- Project config labels should use the repository/folder name, with the full path in a tooltip.
- User config should show the user config path or a `~/.codex/config.toml` fallback tooltip.
- Admin config should be labeled as Admin config and use a managed-by-admin tooltip.
- Selected scope should prefer the workspace/project from route state when present, then user/global fallback.
- Scope picker should show a selected checkmark.
- Scope picker should be disabled when there are no editable/readable config scopes.
- Open `config.toml` should be disabled when the selected scope has no file path.
- Open `config.toml` should use the preferred editor/open target for that host and workspace.
- Selecting a different config scope should clear row-level save errors.
- Project config writes should go through the project config writer; global/user writes should go through host config writes with expected-version protection.
- Config writes should upsert the selected key path instead of overwriting the whole file.
- After writes, invalidate config, layer, and origin queries for the host.
- While a config key is being written, disable approval, sandbox, and network controls that could conflict.
- Write failures should appear inline on the affected row, not as a generic page-level toast.

Policy restrictions should be visible next to the locked control:

- Approval policy restricted by installation.
- Sandbox mode restricted by installation.
- Admin policy preventing direct edits.
- Host or project scope unavailable.
- Lock copy should appear inside the row description next to a warning icon.
- If a selected value originates from an admin-managed source, controls below that source should explain that the value is managed by admin policy.
- If installation requirements restrict allowed approval policies or sandbox modes, filter the menu options and show a restricted-message lock when no option can be changed.
- Approval policy menu should be wide enough for wrapped descriptions.
- Approval policy menu items should show selected checkmarks and descriptive subtext.
- Sandbox mode menu should mirror approval policy behavior, including selected checkmarks and wrapped subtext.
- Network access toggle should appear only when the effective sandbox mode is workspace-write or the default fallback would make workspace-write relevant.
- Network access should write `sandbox_workspace_write.network_access` rather than a vague network setting.
- Effective values should combine selected-scope values with default/current config so blank layer values still display a concrete current state.

Workspace dependency management should include:

- Workspace Dependencies section.
- Bundle version row.
- Checking/loading state.
- Current version state.
- Not installed state.
- Problem state.
- Toggle to allow bundled Node.js and Python tools.
- Diagnose issues action.
- Diagnostic description that says checks are recorded in logs.
- No-problem toast.
- Problem-found toast.
- Diagnostic failure toast.
- Reset and install Workspace action.
- Reinstall action when already installed.
- Cancel download action while downloading.
- Description that reset deletes the local bundle, downloads it again, and reloads tools.
- Success, failure, and canceled feedback.
- Bundle version should show current bundle version, Checking, Not installed, or a live install/download status when a host install state exists.
- Live install/download status should be host-scoped; never show another host's active download in the selected host's dependency row.
- Problem state should add row description that suggests diagnostics or reinstall when tool calls fail.
- Dependencies toggle should be disabled while settings are loading, feature mutation is pending, or the feature flag is unavailable.
- Enabling dependencies should trigger an immediate update/install run only after the setting mutation succeeds.
- Diagnose action should log structured duration, bundle version, problem count, and status.
- Diagnose success should refetch dependency state before showing health feedback.
- Healthy diagnostics should show a success toast; problem diagnostics should show a warning toast that points users toward feedback/support if repair does not stick; diagnostic failure should use a danger toast.
- Diagnose should be disabled while reset/reinstall is pending.
- Reset/reinstall should log structured duration, bundle version, and final status.
- Reset/reinstall success should refetch diagnostics and invalidate dependency-load queries.
- Reset/reinstall failure should distinguish user cancellation from actual failure.
- If a download is already in progress, the destructive Reinstall control should become Cancel download.
- Cancel download should clear install state, refetch diagnostics, and show a no-op message if no download is running.
- Reset and cancel toasts should share a stable toast ID for the install/download flow.
- Reset/reinstall button should be disabled when dependencies are disabled or when a conflicting operation is pending.
- Reset/reinstall should be labeled as a repair operation, but its button can say "Reinstall" once the row explains that reset deletes the local bundle, downloads it again, and reloads tools.
- Cancel download should not pretend success when nothing is running; use a no-op informational toast for that case.

Runtime install progress should also appear where work is blocked:

- If a local conversation cannot start until the runtime bundle is ready, show a thread-level status instead of a generic spinner.
- Checking, downloading, and error phases can share "setting up workspace" copy with a percent value.
- Download percent should be computed only when both downloaded and total bytes are available, clamped to 100 percent.
- Verifying, validating, installed, configuring, and ready phases should read as finalizing rather than still downloading.
- Extracting should read as preparing the workspace.
- Unknown or missing install phase should default to a safe 0 percent setup state, not a blank status row.

Runtime install commands should use one stable toast:

- Start with a long-duration, non-closeable "installing" toast keyed to the install operation.
- Replace the same toast with already-current, installed, canceled, or failed feedback.
- Treat user cancellation/abort as an informational result, not as a failure.
- Log install result metadata such as release, bundle version when known, duration, and final status.
- Keep sensitive error details out of telemetry while preserving them in diagnostics/logs.
- Close the long-running toast in a finally path so it cannot remain after success, failure, or cancellation.

Good HCI here reduces support load. When a tool call fails because Node, Python, sandbox, config, or policy is wrong, the user should see a path to diagnose and repair inside the app.

## Ambient Activity Overlay UX

A desktop agent can be useful even when the main window is not frontmost. An ambient activity overlay should summarize agent state without replacing the transcript.

Overlay availability should be explicitly gated:

- Feature flag controls whether the overlay renders at all.
- Overlay should read both local conversations and cloud/remote tasks.
- Local and remote sessions should be normalized into one notification model.
- Notifications should be deduplicated by stable source/id key.
- Local conversations should route to local conversation paths.
- Cloud tasks should route to remote task paths.
- Untitled threads and tasks should use a New chat fallback.

Overlay open state should be global and boring:

- Keep the avatar overlay's open/closed state in one route/global atom initialized to closed.
- Use that single state source for the avatar trigger, overlay body, outside-click close behavior, keyboard close behavior, and any menu item that toggles the overlay.
- Do not derive overlay visibility independently inside notification rows; rows should report activity while the shell owns whether the overlay is open.

Overlay status labels should be small and stateful:

- Running.
- Thinking fallback when no richer activity exists.
- Needs input.
- Ready.
- Blocked.
- Info.
- Running should use a spinner icon and a running mascot/avatar state.
- Needs-input should use warning color with a clock/waiting symbol rather than a generic error icon.
- Blocked should use error color and a warning icon so failures are distinguishable from waiting-for-human states.
- Ready should use success color and a check icon.
- Info should use neutral badge colors and an idle mascot/avatar state.
- Waiting status should cover approval/user-input blockers and active resumed threads waiting on input.
- Failed status should cover failed local turns, system errors, canceled cloud turns, and failed cloud turns.
- Running status should cover resuming, in-progress local turns, pending cloud turns, and in-progress cloud turns.
- Review status should cover unread completed work.
- Idle status should not create a notification.
- Waiting should sort ahead of failed, failed ahead of ready/review, and review ahead of running.
- Within the same priority, newer updates should appear first.
- Dismissal should be keyed by notification id plus turn key, so new activity in the same thread can reappear after an older notification was dismissed.
- Notifications should expire by state: running quickly, failed later, waiting later still, and unread review after a long window.
- Concrete defaults can be short and state-specific: running around 3 minutes, failed around 1 hour, waiting around 24 hours, and unread review around 7 days.
- The overlay should track the nearest expiration so stale ambient notifications disappear without requiring a full app refresh.
- The refresh loop should wake on the nearer of a normal polling interval or the next notification expiration.
- Running local and running cloud sessions should be detected separately, so the overlay only refetches the backends that can actually change before the next timer.
- Even when no backend refetch is needed, the overlay clock should advance so expired notifications disappear on time.

Activity summaries should compress work into human-readable status:

- Called or calling a tool.
- Edited or editing files.
- Listed or listing files.
- Ran or running command.
- Read or reading file.
- Searched or searching files.
- Searched or searching a query.
- Searched or searching web.
- New chat fallback when the source is a new conversation.
- Prefer the latest reasoning or assistant summary text when it exists.
- Strip lightweight Markdown syntax from generated summary text before showing it in the compact overlay.
- If no summary text exists, inspect recent command/file/MCP/web-search events from the end of the turn.
- File-change summaries should pluralize edited/editing file counts.
- MCP tool names should replace underscores and hyphens with spaces.
- Search summaries should include a query only when the sanitized query is non-empty.
- If no richer body exists, use the status-specific fallback body.

Tray and badge behavior should be compact but accessible:

- Collapsed tray button should show the notification count.
- Badge colors should come from the highest-priority/first notification.
- Open-tray button aria label should include the count.
- When the tray is closed, the tray content should be inert, aria-hidden, noninteractive, and visually hidden/faded rather than focusable offscreen.
- Open tray should show a collapse activity control with tooltip and aria label.
- Tray placement should follow the mascot placement, flipping origin based on top/bottom and start/end.
- Tray height and dimensions should be reported to the host shell when visibility or layout changes.
- Tray and avatar dimensions should be measured after layout using resize observation plus animation-frame batching, then reported only when the measured size actually changed.
- The tray measurement should include header height plus scroll-list content height, not only the clipped visible tray box, so the host can reserve enough click-through geometry.
- Reduced-motion preference should disable or shorten tray animations.

Notification tray behavior should include:

- Open activity tray button with count.
- Notification badge.
- Scrollable notification list with aria label.
- Latest activity control.
- Older activity count/control.
- The tray should be tuned around the latest few items, for example two visible items before edge controls summarize hidden older work.
- The latest control should appear only after the user scrolls away from the newest items.
- The older control can show compact `+N` text normally and a fuller "{count} more" label on hover/focus.
- Hidden counts should be measured from actual row offsets and the tray viewport, not inferred only from array length.
- Scroll controls should use smooth scrolling when motion is allowed and instant scrolling when reduced motion is requested.
- Open notification row action.
- Dismiss notification action.
- Dismiss tooltip.
- Expand and collapse notification row actions with `aria-expanded`.
- Collapse activity tray action.
- Reply action for notifications that require input.
- One-line reply input.
- Send reply action with accessible label.
- Reply error state.
- Notification rows should use `role="listitem"`.
- Actionable notification rows should use button semantics with Enter and Space activation.
- Actionable row aria label should include title, status/body summary, and open-notification affordance.
- Long notification bodies should clamp to two lines until expanded.
- Overflow should be measured with a hidden full-height copy so expand controls appear only when needed.
- Expanded bodies should still have a max height, so one verbose notification cannot swallow the whole ambient tray.
- Expand/collapse control should expose `aria-expanded` and rotate the chevron.
- Dismiss, expand, and reply controls should be revealed on hover/focus and hidden from pointer interaction otherwise.
- Dismiss should never be the row click target; it needs its own icon button and tooltip.
- Reply affordance should appear only when the notification has a reply target and the host can submit replies.
- Opening reply should clear old text and errors and focus the input.
- Reply submit should trim text, block empty/pending submits, show loading, clear on success, and close reply mode.
- Reply submit failure should keep the text and show an inline alert.
- Escape should close reply mode only when a reply is not pending.
- Reply form clicks and pointer-down events should stop propagation so they do not open the main notification.
- Running follow-up replies should call the same send-follow-up-message path as a visible thread.
- Row entrance animation can stagger only the first few notifications; long trays should not cascade slowly item by item.
- Tap/press scale and chevron rotation should be disabled or shortened under reduced-motion preference.

Pointer and keyboard interaction must be explicit:

- Hit regions should prevent dragging from controls.
- Drag start, move, release, and end states should be modeled.
- Pointer capture should be used so dragging remains stable.
- Keyboard-interaction-ready and pointer-interaction-changed states should be represented.
- The overlay should know when a click opens the main window versus when a drag only repositions the overlay.
- Reduced-motion preference should affect overlay movement.
- Drag should start only from the primary pointer button.
- Drag should not start from elements marked `no-drag`.
- Drag should capture the pointer so movement remains stable outside the overlay bounds.
- Movement below a small threshold should still count as a click, not a reposition.
- Releasing without movement on the mascot should open the current main window.
- Releasing after movement should report release velocity to the host shell.
- Pointer cancel and lost pointer capture should end drag without opening the main window.
- Window-level pointerup and pointercancel listeners should act as a backup path so drag state is released even if the pointer leaves the overlay surface.
- Horizontal drag movement can update a directional drag state after the same small movement threshold used to distinguish click from drag.
- Pointer interactions and reply/editor focus should notify the host shell so click-through and keyboard routing stay correct.
- The mascot should have an accessible label that includes the selected pet/avatar name.
- Context/menu actions should remain separate from drag regions.
- Context-menu actions should include an explicit close/hide action for the overlay, implemented as a host command rather than a local visual-only hide.

Design boundary: ambient activity is for awareness and quick response. The full transcript remains the canonical audit trail.

## OS Permission And Setup Flow UX

Desktop agent features often require operating-system permissions. These flows should be task-specific setup flows with explicit state, not generic permission errors.

Permission setup state should include:

- Preparing.
- Starting.
- Screen Recording permission needed.
- Accessibility permission needed.
- Ready.
- Failed.
- Restricted by macOS or organization policy.
- Sidecar-missing failure state.
- Granted versus denied/restricted permission status for each OS permission.
- Running process state plus permission state; ready requires running process and granted permissions.

Permission setup UI should include:

- Specific permission name.
- Title that explains which feature needs the permission.
- Description of why the permission is needed.
- Open System Settings action.
- Try-it-out action once ready.
- Close action.
- Failed state with failure message.
- Ready state with completion message.
- Ready state should also name the later pause/disable path, for example a menu-bar Pause action, so permission setup does not feel irreversible.
- Waiting state while the app observes permission changes.
- Dialog screen-reader title.
- Dialog that ignores outside clicks while setup is in progress.
- Escape key prevention so users do not accidentally dismiss a required setup flow.
- Default dialog close hidden until the setup is ready, failed, or blocked on an actionable permission state.
- Button row shown only for ready, failed, or permission-needed states.
- Primary Open System Settings action for Screen Recording and Accessibility permission-needed states.
- Primary Try it out action only in ready state.
- Ghost Close action in failed state.
- App/bundle display name from host metadata with a product-name fallback.

macOS-specific guidance should be concrete:

- Tell the user to open System Settings -> Privacy & Security -> Screen Recording when screen recording is denied.
- Tell the user to open System Settings -> Privacy & Security -> Accessibility when accessibility is denied.
- Explain that organization or macOS policy can restrict either permission.
- Explain that setup can continue automatically if restrictions are removed and permission is granted.
- Explain that restart may be required for Screen Recording changes to apply.
- If the app does not appear in the permission list, show a draggable app icon with instruction to drag it into the relevant permission settings page.
- Draggable app icon should have a role and aria label naming the destination permission page.
- Decorative icon image should be `aria-hidden`.
- Drag start should prevent default browser drag behavior and dispatch a host-shell drag action.
- The app-icon drag hint should appear only when the permission status is denied and the destination settings page is known.
- Use separate host messages for opening Accessibility and Screen Recording settings.

Windows sandbox setup is a permission-like blocker and needs a staged UI:

- Show the Windows sandbox setup row only when the platform is Windows, the app is not running inside WSL, the sandbox setting is not enabled, and setup is required for the selected agent mode.
- Model phases explicitly: `idle`, `startingElevated`, `waitingElevated`, `retryUnelevated`, `startingUnelevated`, `waitingUnelevated`, and `failed`.
- Treat `starting*` and `waiting*` phases as pending; repeated clicks during those phases should no-op.
- The initial CTA should be "Set up" and should attempt the elevated/admin sandbox path.
- If the elevated path does not start or completes unsuccessfully, move to a retry phase and change the CTA to "Use backup sandbox."
- Pending copy should be clear and patient, for example "Setting up the sandbox..." plus "This may take a few minutes."
- Failure copy should distinguish "Couldn't set up admin sandbox", "Windows sandbox setup did not start.", and a generic "Windows sandbox setup failed." fallback.
- Success should be a compact status row with "Sandbox is ready" and secondary copy that the agent can safely edit files and execute commands.
- Success should include a dismiss control with a screen-reader label such as "Dismiss sandbox setup status."
- Dismiss/reset should be blocked while setup is pending; only idle, retry, failed, or success states should allow reset.
- After setup succeeds, persist the selected sandbox mode, optionally switch the agent mode to auto, and clear any WSL-run setting that conflicts with local Windows sandbox behavior.
- Delay briefly before restarting the app server so persisted config has time to settle.
- Restart the app server after enabling local sandbox mode, except when the flow intentionally stays in the WSL runtime.
- The row should use icon state, title, detail, and CTA/dismiss grammar like other above-composer setup blockers so it feels like a task gate, not a settings page detour.

The HCI rule is to name the permission, name the feature, name the system page, and show the next action. Do not leave the user with an opaque "permission denied" error after a tool call fails.

## Import And Migration Status UX

Migration and import flows should expose status because they often run in the background and affect trust in the first session.

A minimal import status state machine should include:

- Idle.
- Importing with start timestamp.
- Success with completion timestamp.
- Error with completion timestamp.
- Import status should be held in shared app state so background UI can observe it.
- Starting an import should set status synchronously before the import promise runs.
- Synchronous import exceptions should become error status with completion timestamp.
- Promise rejection should become error status with completion timestamp.
- Promise resolution should become success status with completion timestamp.

Import UI should use that state machine to provide:

- Disabled duplicate-import actions while importing.
- Time-aware progress or "started" copy when the operation is slow.
- Success feedback that does not force the user to leave the current flow.
- Error feedback with retry where the import source still exists.
- Durable record of whether the import finished, failed, or has not started.
- Import should not rely on the originating page still being mounted.
- A later import attempt should overwrite the previous status with a new start timestamp.

External-agent import selection should be a real setup flow:

- Detect importable items before rendering the step, and keep a loading state while home and project scans run.
- Detect home-level config with `includeHome: true`; when project roots are unknown, derive project candidates from detected items and scan them separately.
- When workspace roots are provided, filter to project-scoped items so the dialog stays relevant to the current setup.
- Sort item types in a predictable order: settings, instructions, skills, commands, agents, hooks, plugins, MCP servers, then sessions.
- Exclude session items from the tools/setup customization list unless the UI has a dedicated recent-chat choice.
- Group setup items into a `Tools & Setup` row whose checkbox can be checked, unchecked, or indeterminate.
- Use a separate `Projects ({count})` row for imported project roots.
- Use a separate toggle for "Include last 30 days of chats" so chat history import does not hide inside a generic checkbox.
- Default every detected setup item and available project/chat option to selected.
- Disable Continue when nothing is selected.
- Keep Skip/Cancel available while not importing so the user can avoid a risky first-run migration.
- The onboarding variant can show a visual handoff from the source agent icon to the product icon, but the dialog variant should use normal dialog title/subtitle/actions.
- The customize dialog should snapshot current selection on open and reset local checkbox state when reopened.
- Customize rows should include an icon, title, sanitized description, and checkbox.
- Sanitize temp/staged/user paths in descriptions to stable forms such as `~/.claude`, `~/.codex`, `~/.agents`, or `~`.
- For plugin imports, summarize by plugin count when available rather than a vague "plugins" row.
- Track shown, customized, continued, and skipped events with selected item counts, project count, chat count, and per-type selected counts.
- Import mutation should be followed by query invalidation for import status, agents/instructions, config, workspace roots, and active workspace roots.
- Add imported project roots before refreshing project navigation.
- Refresh recent conversations only when the recent-chat option was selected.
- Collapse or group newly imported project roots so the sidebar does not explode open after migration.
- Use an alert role for import failure copy, and phrase failure as retry-or-skip rather than catastrophic data loss.
- Keep the progress state outside the mounted import step so the status survives route changes, onboarding transitions, and delayed promise resolution.

External-agent import should include a post-import handoff for leftovers:

- Settings should expose both first import and later import states: "Import other agent setup" before success and "Imported agent setup" after success.
- The settings row should show "Checking", "Importing", "Import", "Import again", "Continue with the agent", "View imported files", or "No detected setup" based on detection, import, completed-import, and remaining-artifact state.
- Use a compact count badge on the settings row, choosing the most relevant count from projects, tools/setup, chats, or remaining artifacts.
- After a successful import, show relative "Last imported" copy rather than only a static success label.
- Starting import should close open import/remaining/completed dialogs, store running progress separately, and show a long-duration no-close toast such as "Importing agent setup."
- Duplicate import actions should be disabled while import or remaining-artifact migration is pending.
- Success should toast "Agent setup imported", store the completed progress, update the latest-import timestamp, and call any onboarding/settings success callback.
- Failure should set dialog status to error and toast "Unable to import agent setup" without dropping the user's selection.
- Import success should invalidate imported config, instructions/agents, active workspace roots, workspace-root options, and recent conversations when chat sessions were selected.
- Imported project roots should be added or collapsed in navigation before refresh so migration does not explode the sidebar open.
- After import, re-detect external-agent config and compute any artifacts that still cannot be imported automatically.
- Remaining artifacts should be grouped by scope, with section headers such as "User config" and "Current project."
- Remaining artifact rows should name the artifact kind, show a friendly path, and explain that the artifact will be migrated with the agent product.
- Supported remaining kinds should include slash commands, hooks, MCP, plugins, and subagents; settings, instructions, skills, and sessions should not be forced into this leftover path unless the app has a real migration plan for them.
- Each remaining artifact needs an independent checkbox so users can hand off only the items they still care about.
- Show a summary row such as "{count} selected" and disable "Continue in the agent" when nothing is selected.
- The remaining-artifacts dialog should ignore outside clicks while running but allow close after completion.
- Long progress dialogs should have a scroll-fade mask and a "Scroll to bottom" button that appears only when the user is away from the newest content.
- A completed import dialog with leftover artifacts should offer Close and a primary "Continue with the agent" action.
- The handoff should install or reference a `migrate-to-agent` skill, prefill a new agent chat with the selected artifacts, and choose the first artifact cwd as the starting workspace when available.
- This turns migration gaps into an agentic continuation instead of a dead end: automatic import handles deterministic files, and the agent handles ambiguous remaining setup with the user in the loop.

For agentic products, migration is not only data transfer. It establishes whether previous context, projects, preferences, and external-agent habits can be trusted in the new workbench.

## Archived Chats And Data Controls UX

Archived chats are recoverability infrastructure. They should be searchable or visible from settings, and restoring them should feel reversible and low-risk.

Archived-chat settings should include:

- Dedicated Archived chats navigation item.
- Host-scoped archived list using the selected host ID.
- Query key scoped by host so local and remote archives do not blend.
- Short stale time so settings can reflect recent archive/unarchive actions without aggressive polling.
- Loading state.
- Load-error state.
- Empty state.
- Untitled-chat fallback title.
- Date and time metadata.
- Repo/workspace metadata when available.
- Unarchive action per row.
- Loading/pending state while unarchiving.
- Optimistic removal from the archived list.
- Rollback on unarchive failure.
- Error toast when unarchive fails.
- Success toast when unarchive succeeds.
- View-now action in the success toast.
- Scrollable list with a viewport cap so settings navigation remains usable with many archived chats.
- Row hover background so archived items read as actionable settings rows.
- Title derived from trimmed saved name, then preview text, then Untitled chat fallback.
- Date should prefer updated timestamp, fall back to created timestamp, and hide when neither parses.
- Date/time formatting should use localized date and time formatting.
- Repo/workspace label should derive from cwd first, then path.
- Unarchive mutation key should include operation, host, and thread ID.
- Before optimistic removal, cancel in-flight archived-list queries for the same host.
- On mutation error, restore the previous archived list snapshot before showing the error toast.
- On mutation settled, invalidate the archived-list query for the same host.
- Success toast should use a stable per-thread toast ID to avoid duplicate success rows.
- Unarchive button should be disabled and show loading while that row's mutation is pending.

Archived-chat microcopy should be direct:

- Loading row: `Loading archived chats...`
- Error row: `Could not load archived chats.`
- Empty row: `No archived chats.`
- Fallback title: `Untitled chat`.
- Action button: `Unarchive`.
- Error toast: `Failed to unarchive chat`.
- Success receipt: `Unarchived chat` with inline `View now` action.
- Keep the success toast action pointer-interactive so it can be clicked even inside a toast container that otherwise ignores pointer events.

Archived chat routing should respect environment:

- Local/electron conversations route to local conversation paths.
- Remote conversations route through remote host paths.
- Host ID remains part of the unarchive request.
- Extension/local conversations should use the host-provided local conversation navigator instead of assuming an Electron route.
- View-now from the success toast should route through the same environment-aware path.

The HCI rule: archive should remove clutter without becoming deletion. Users need an obvious place to find archived work and a clear way to bring it back.

## Task Rows, Environment Badges, And Resume UX

Task rows are compact state machines. They should communicate where work ran, whether it needs attention, and what action is safe next.

Row status should reduce to a small set of visual states:

- Running when the latest turn is in progress or pending.
- Unread when completed work has not been seen.
- Read when no attention state exists.
- Loading when worktree creation, resume, or task update is pending.
- Error when the latest turn failed, system error exists, or worktree initialization failed.
- Idle when the row is actionable but not active.
- Local row error should also detect system-error items inside the latest rendered turn.
- `needs_resume` with active runtime should show loading; `needs_resume` without active runtime should show idle.
- Pending worktree queued/creating phases should show loading and pulse the environment icon.
- Pending worktree failed phase should show error and replace the title with a worktree-init-failed label.
- Cloud task `pending` and `in_progress` should show loading; cloud task `failed` should show error.
- Status indicator can replace metadata in compact contexts where date/time would be less useful.

Status precedence should be deterministic:

- Runtime system error wins first and renders the row as error.
- A needs-resume thread with an active runtime renders loading; needs-resume without an active runtime renders idle.
- The latest rendered turn should be scanned for system-error items after resume state is handled.
- Active response-in-progress state renders loading only when no stronger error state exists.
- The default reachable state is idle, not read/unread; read/unread is an attention overlay on top of the operational row state.
- Force-loading props from parent surfaces should be able to override derived status when a surrounding operation, such as worktree creation or refresh, owns the pending state.
- Child/subagent unread should be suppressed when the parent context is the attention owner, so users do not see duplicated unread dots for the same work.
- Keep error, loading, idle, unread, and selected as separate data states in tests; do not infer one from CSS color.

Environment identity belongs in the row and hover card:

- Worktree.
- Cloud task.
- Remote.
- Remote worktree.
- Local grouped chat.
- Projectless chat fallback.
- Environment label from the task when available.
- Host-specific home/path handling for remote rows.
- Project short name or workspace path.
- Local grouped rows should distinguish grouped chats from ordinary projectless chats.
- Remote host icon should be hidden only when the row explicitly requests a local-looking grouped presentation.
- Remote and remote-worktree hover labels should avoid showing a local filesystem path when that path would be misleading.
- Worktree detection should compare cwd against the host's agent app home/worktree area.
- Pending worktree hover details should use starting branch, source workspace, and worktree path/root when available.
- Cloud rows should use the cloud task environment label as secondary project text.
- Row title should prefer generated/derived chat title, then explicit title override, then New chat fallback.
- Project icons inside hover cards should distinguish local worktree, remote project, git repository, open folder, and generic/projectless chat instead of using one folder glyph for every environment.

Environment icons should have exact semantic tooltips:

- Local icon tooltip should say the conversation is running locally.
- Worktree icon tooltip should say the conversation is running in a local git worktree.
- Cloud icon tooltip should say the conversation is running in cloud.
- Remote icon tooltip should use the remote host display name rather than a generic "remote" label.
- Remote worktree should combine the worktree glyph with the host-colored remote glyph so the user can see both execution model and machine.
- Remote host colors should be assigned from the known host ID set so the same host remains visually stable across rows.
- Icons in draggable chrome or sidebars should be no-drag and shrink-wrapped so they do not disturb title truncation.
- Tooltips can be disabled only when an adjacent visible label already communicates the same environment.

Hover cards should expose the context that the compact row cannot:

- Thread title.
- Project label.
- Environment section.
- Workspace path.
- Branch name.
- Branch mismatch tooltip when the checked-out branch differs from the chat branch.
- Warning that sending a message updates the chat branch when mismatch exists.
- Automation section when the row is an automation run.
- Heartbeat automation badge and tooltip when attached.
- Hover cards should be deferred until open to avoid mounting heavy branch/workspace queries for every row.
- Task-row hover cards can use a short intentional delay, around 250ms, so they appear quickly during inspection but do not flash during fast sidebar travel.
- Hover cards should cap width to available viewport.
- Branch lookup should be enabled only for rows where the cwd is a workspace-like local path.
- Hover-card sections with no rows should be omitted.
- Automation and environment should be separate sections so automation does not look like a project path.

Hover-card data should be fetched lazily and bounded:

- Track hover-card open state and enable branch lookup only while the hover card is open.
- Use a projectless or hidden-metadata fallback label such as Chat instead of leaking stale or irrelevant workspace text.
- For remote and remote-worktree rows, avoid showing local cwd as an environment path when it would imply the work is running locally.
- Build hover-card sections from non-empty row arrays and filter empty sections before rendering.
- Mount hover cards only when opened and cap them to the available viewport so a long cwd, branch, or host name cannot cover the sidebar.
- Branch mismatch should show both a concise tooltip and a separate warning row explaining that sending a message can update the chat branch.
- Automation rows should use the same automation icon/badge language as the task row so a user can connect the sidebar indicator to the detail view.
- The hover card should be inspection-only: no archive, edit, branch-switch, or automation mutation controls inside the metadata card.

Attention chips should be distinct from running/unread state:

- Awaiting approval.
- Awaiting response.
- Pending child approval.
- Automation chat.
- Heartbeat automation attached.
- Awaiting approval should be used for pending approval requests and pending child approvals.
- Awaiting response should be used for active resumed threads waiting on user input and explicit user-input requests.
- Heartbeat automation should be an icon badge with tooltip rather than another unread state.
- Automation chat should remain visible even when the row is not unread or running.

Pending-human chips should come from request state, not from transcript text:

- Awaiting approval appears when the request state says an approval is pending or a child thread has pending approval.
- Awaiting response appears when a resumed active runtime is waiting on user input.
- Awaiting response also appears for explicit user-input request types even when the latest visible transcript item is not a plain question.
- Pending-human chips should be text chips because they are actionable attention labels, not decorative dots.
- Keep these chips independent from the spinner; a running row can still need user input if the runtime is active but blocked.
- Hide inline chips on hover/focus only when row actions need the same space; keep the state available through hover card, tooltip, or accessible label.

Archive behavior should be recoverable:

- Archive chat action for local conversations.
- Archive task action for cloud tasks.
- Confirmation button before archiving.
- Archive action hidden or disabled when the row cannot be archived.
- Optimistic archived state when the archive starts.
- Success toast.
- Failure toast.
- For desktop, success copy links to archived-chat settings.
- For extension-like environments, success copy says where archived chats can be found.
- Query invalidation/refetch after cloud-task archive.
- Local archive should call the same archive-conversation host command used elsewhere.
- Cloud archive should call the cloud task archive endpoint.
- Cloud archive success should invalidate both task list and individual task queries.
- Local archive success should suppress the archived-settings toast for child/subagent rows where external archive handling owns the UX.
- Archive row should disappear after local optimistic archive unless an external archive handler owns removal.
- Archive confirmation should use a small Confirm button near the row action rather than a large modal.
- Archive failure should restore row visibility and show operation-specific error copy.

Rows should have precise pointer behavior:

- Single click selects or opens the row.
- Double click can use a stronger open behavior when present.
- Context menu exposes secondary actions like mark unread or archive.
- Disabled rows should not look interactive.
- Hover card mounting should be deferred until open.
- Disabled rows should suppress click, double-click, context menu, archive, and hover affordances that imply action.
- Row click should be able to blur the current input when requested, so navigation does not leave a stale focus ring in compact surfaces.
- Context-menu archive action should be added only when archive is currently possible.

Row chrome should stay stable under hover, focus, and attention state changes:

- Treat the whole row as a keyboard-reachable button with `aria-current="page"` on the selected conversation.
- Support Enter and Space activation when focus is on the row itself.
- Use `tabIndex=-1` for disabled rows so they do not enter the keyboard path.
- Keep the title non-draggable and non-selectable so sidebar drag/window gestures do not accidentally select text.
- Use a single-row height and truncate the title; put full context in the hover card rather than expanding the row.
- Let metadata, status, and archive controls share one right-hand slot so the row does not widen or reflow on hover.
- When the row is loading or unread, allow the status indicator to replace timestamp metadata in tight contexts.
- Show loading with an activity spinner and unread with a small dot; show error with an error icon that hides on hover/focus if an action replaces it.
- Hide the archive button until hover or keyboard focus, but reserve enough right-side space to avoid layout jump.
- When archive confirmation is active, mask/fade the title side before the confirm button so the destructive action is visually isolated.
- If a row has custom action rendering, pass `requestArchive`, `confirmArchive`, `confirmingArchive`, and `canArchive` into that renderer instead of duplicating archive state.
- Pointer-leave should cancel inline archive confirmation so a stale Confirm button does not linger.
- Archive click handlers must stop propagation so the row is not opened while asking for confirmation.

Badges and chips need separate jobs:

- Chips are text labels for attention such as "Awaiting approval" or "Awaiting response".
- Icon badges are compact provenance/automation indicators.
- If chips would collide with hover actions, hide inline chips on hover/focus instead of wrapping the row.
- Text chips should cap width and truncate.
- Icon badges with actions need their own accessible label and must stop row click propagation.
- Icon badges with explanatory content should use deferred tooltips, not always-mounted popovers.

Quick-resume in compact capture surfaces should use the same row semantics:

- Resume slash command.
- Empty state when there are no recent chats.
- Merge local and cloud recent work.
- Exclude the current route from resume choices.
- Sort by last updated.
- Deduplicate by stable key.
- Show running/unread/read indicator.
- Use cloud, worktree, and local icons.
- Show project short name as secondary text.
- Open the selected chat in the compact window.
- Resume command should require an empty composer.
- Resume command should be enabled only when the compact window/home surface supports it.
- Local recent chats should exclude projectless hidden/current-route entries where appropriate.
- Local recent status should be running when the thread is active, unread when it has unread turns, otherwise read.
- Cloud recent status should be running for pending/in-progress, unread for unread completed, otherwise read.
- Recent items should store a stable `local:id` or `cloud:id` key before deduplication.
- The current route should be filtered after local/cloud merge.
- Running accessory should use an activity icon; unread accessory should use a small dot; read should have no accessory.
- Cloud rows use the cloud icon, worktree rows use the worktree icon, and ordinary local rows use the local chat icon.

Task rows are the app's operational inbox. They should answer: where is this work, is it active, is it waiting for me, and can I safely resume or archive it?

## Artifact Preview And Document Review UX

Generated artifacts need richer treatment than chat attachments. If the agent creates a PDF, DOCX, image, website, or binary file, the product should give the user an inspectable preview surface with recovery states.

Generic preview status should include:

- Preparing preview.
- Could not load preview.
- Ready state where controls become active.
- Error state that does not remove the transcript resource card.
- Loading and error states should center compact text in the preview area.
- Loading text can shimmer, but should not look like a blank preview.
- Ready state should render no status overlay.

Preview headers should include:

- Artifact type label.
- Title.
- Center controls such as page navigation.
- Right-side controls such as zoom, open, present, or annotate.
- Options menu with an accessible label when source/preview actions exist.
- View source action for generated artifacts where preview is not the only useful representation.
- Previous page action with tooltip and aria label.
- Next page action with tooltip and aria label.
- Current/total page indicator.
- Disabled previous/next when at boundaries.
- Page controls should use tabular numbers so the header does not shift.
- Previous/next buttons should hide at very narrow container widths rather than crowding the title.
- Page indicator width should shrink at narrow container widths but stay tabular and centered, rather than wrapping or pushing title/actions aside.
- Header controls should be container-responsive, not only viewport-responsive.
- Artifact preview headers should reserve three zones: flexible identity on the left, centered navigation in the middle, and action controls on the right.
- When header width shrinks, hide secondary artifact-type text before hiding the primary title; on extremely narrow headers, keep navigation and core actions rather than forcing title text to overlap them.
- At very narrow widths, collapse the left identity column to zero and reduce padding/gaps before removing the center navigation.
- Artifact title should strip known preview extensions where useful, for example `.docx`.

Embedded generated-document previews should coordinate with the composer:

- Document and spreadsheet previews should receive bottom scroll reserve space so composer overlays do not cover the last rows/pages.
- Presentation previews should reduce main-panel height by the right-panel composer overlay reserve when the right panel is present.
- Lazy-loaded document, presentation, spreadsheet, PDF, and file preview renderers should share the same loading fallback so switching artifact kinds does not feel like a different product.
- The preview shell should preserve title and header actions while the heavy renderer is loading.
- Too-large previews should show a typed "too large to preview in the side panel" state rather than failing silently or opening a blank panel.

Office-style generated artifact editors should feel like editable work products, not screenshots:

- Documents, presentations, and spreadsheets should share a header shell with artifact icon, compact title, close action, center navigation or sheet tabs, and right-side editing/review controls.
- Generated document headers should identify the artifact as "Document" and use "Close document" as the close label.
- Generated presentation headers should use "Close presentation" and keep slide navigation centered rather than hiding it in a menu.
- Generated spreadsheet headers should use "Close spreadsheet", keep sheet tabs in the center slot, and keep zoom/review actions in the right slot.
- Compact shell variants should reduce title pressure without removing the artifact type, navigation, or safe close affordance.
- Header action slots should accept extra host/app controls, but those controls should not displace core navigation or edit-state controls.

Shared page and slide navigation should be reusable:

- Keep the internal index zero-based, but display a one-based `current/total` indicator.
- Display `0/0` when the artifact has no pages or slides.
- Use the item label to produce exact accessible names such as "Go to previous page", "Go to next page", "Go to previous slide", and "Go to next slide".
- Previous and next controls should be small icon buttons, not text buttons.
- A 32px square hit target with an 18px icon is enough for a dense artifact header.
- On ultra-narrow artifact headers, hide previous/next chevrons before hiding the `current/total` indicator so the user still knows where they are in the document.
- Disable previous when the current index is the first item.
- Disable next when the current index is the last item.
- Disable both controls when the navigation is globally disabled or total count is zero.
- The page or slide indicator should use tabular numbers and a stable minimum width so changing `9/10` to `10/10` does not move neighboring controls.
- The control should receive a stable test ID per artifact type, for example `popcorn-document-page-navigation` or `popcorn-presentation-page-navigation`.

Generated document editors need local edit-state controls:

- Show a zoom selector in the header, constrained to zoom levels the renderer actually supports.
- Show Undo and Redo buttons, disabled from the document controller's `canUndo` and `canRedo` state.
- Show an Add paragraph action only when the document is editable; disabled controls should be visibly disabled rather than silently hidden when the affordance is relevant.
- Add paragraph should create a concrete editable block such as `New paragraph`, not put the user into an abstract command mode.
- Expose a compact selection status pill when there is meaningful selection state.
- Distinguish text selection by character count, active text editing as "Editing text", object selection as "`kind` selected", and selected text blocks as "Text block selected".
- Selection status should live near editing controls in the header so the user can understand why Undo, Redo, or Add paragraph is available.
- If artifact search capability is disabled while find is open, close find automatically rather than leaving a dead overlay.
- Find overlays should own query, result summary, focus token, previous, next, and close behavior.
- The document renderer should receive bottom scroll reserve space so the last page content is not trapped behind the composer or side-panel overlay.

Generated presentation editors need mutually exclusive review modes:

- Slide navigation should use the same centered page-number control with the item label `slide`.
- Annotation mode should be gated by review-tool capability, not always rendered.
- Drawing mode should also be gated by review-tool capability.
- Annotation and drawing modes should be mutually exclusive: turning one on should turn the other off.
- Turning drawing off should commit the current drawing gesture or bump a commit token so transient strokes do not remain ambiguous.
- Presentation annotations should mount into the editor shell or stage portal container so comment markers, drawing, and slide coordinates stay aligned.
- The main slide stage should remain inside an overflow-hidden, isolated editor panel so overlays cannot drift outside the artifact.
- Speaker notes should be part of the editor shell, with preserved height and editing state, instead of a separate unrelated transcript panel.
- Responsive presentation layouts should switch between stacked and side-by-side arrangements based on the editor container, not only the window width.

Generated spreadsheet editors need spreadsheet-native affordances:

- The formula bar should show the selected address, or the current dragged selection dimensions such as rows by columns.
- The formula input must have an accessible label like "Formula bar" and a stable test ID.
- Formula input changes should update draft formula state; submit or blur should commit through the workbook controller.
- A formula/function icon button should focus the formula input and should be disabled when the workbook is read-only.
- Formula reference highlighting should parse formulas only while input is focused and should clear on reset, sheet change, or invalid parse.
- Sheet tabs should be ordinary buttons with truncation, active styling, double-click rename, and stable per-sheet test IDs.
- Sheet tab menus should include View page, Rename, a separator, and Delete.
- Delete must be disabled when only one sheet remains.
- Sheet rename should be inline, auto-focused, selected, committed on Enter or blur, and cancelled on Escape.
- Sheet tabs should support horizontal overflow without visible scrollbar churn.
- Editable sheet tabs should support drag reorder with a small activation threshold, a drag overlay, and no accidental reorder on click.
- Add sheet should be an icon button with the accessible label "Add sheet" and should be hidden or disabled when editing is off.
- The workbook viewport host should be a presentation region with no accidental focus outline and touch gestures owned by the spreadsheet.
- The primary canvas should carry the accessible label "Spreadsheet canvas".
- Selection/text overlay canvases should use `pointer-events: none` so they do not steal cell interactions.
- Workbook overlays should include find controls, table filter/sort controls when tables exist, scroll handling with bottom reserve, and a cell editor overlay.
- Cell editor overlays should receive focus, change, commit, cancel, viewport, zoom, camera, freeze-pane, active sheet, and accent-color state.
- Workbook state should initialize with `Sheet1`, selected address `A1`, zoom 1, empty find query, no undo/redo, and no table/filter/comment overlays.
- The controller should expose explicit methods for selected address, formula input, cell editor open/commit/cancel, active sheet, move/rename/add/delete sheet, zoom, row/column sizing, comments, and export/snapshot requests.
- Spreadsheet artifacts should mount a restore/recovery state component because a worker-backed canvas editor can fail independently of the transcript.

Zoom controls should include:

- Current zoom percentage.
- Zoom menu trigger.
- Preset zoom options where supported.
- Zoom to fit for PDFs.
- Zoom in action.
- Zoom out action.
- Compact "Fit" label when space is constrained.
- Stable page-width mode that recomputes scale when the preview container changes.
- Zoom percentages should be rounded for display but preserve internal scale precision.
- Selected zoom presets should show a checkmark.
- PDF zoom menu should include fit, zoom in, zoom out, a separator, and fixed percentage presets.
- DOCX zoom menu can use simpler percentage presets.
- DOCX zoom should also support wheel/pinch gestures and map the result to a CSS zoom variable.

Open and presentation actions should be explicit:

- Open action that opens the artifact in the system file manager or native target.
- Present action for PDF artifacts.
- Present action label can collapse at narrow container widths, but the icon button must retain the full "Present" aria label.
- Presentation mode with previous/next page controls.
- Page indicator in presentation mode.
- Exit action.
- External-link handling in presentation mode.
- Open should call the host file-open command with `target: fileManager`, host ID, path, and null cwd.
- Present action should enter fullscreen when possible and gracefully reset if fullscreen request fails.
- Exiting presentation should exit fullscreen only if the preview owns the fullscreen element.
- External PDF links in presentation should exit fullscreen before opening the browser.
- Presentation should autofocus the presentation region.
- Presentation keyboard controls should support Escape to exit, ArrowLeft/PageUp previous, ArrowRight/PageDown/Space next, Home first page, and End last page.
- Presentation click target should navigate previous/next by left/right half, ignoring clicks on links, buttons, inputs, selects, textareas, or role=button elements.
- Presentation controls should be pointer-events isolated so the overlay controls work while the page remains clickable.

PDF review should support visual annotations:

- Annotate toggle.
- Annotating state.
- PDF annotation comment input with aria label.
- Region annotations.
- Point annotations.
- Draft annotation preview.
- Comment markers with accessible labels.
- Selected marker state.
- Comment preview on hover/focus.
- Page number and page size included in annotation context.
- Cropped screenshot/canvas extraction for selected PDF regions where the agent needs local visual context.
- Annotation layer should become pointer-events-none when annotation mode is off.
- Region selection should start only on primary pointer button and only when not already editing or selecting.
- Region selection should use pointer capture and release it on pointer up.
- Pointer cancel should clear transient selection state.
- Draft region should render while dragging before the final comment is created.
- Point and region annotations should both produce a marker, but region annotations should also draw the rectangle.
- Existing annotation markers should filter to the current page.
- Marker accessible labels should include the PDF annotation number.
- Hover/focus preview should show a compact single-line text preview near the marker.
- Selecting an existing marker should open the comment for editing.
- Editing an existing comment should update local comment content and close edit mode without creating a duplicate.
- Empty comment bodies should not submit.
- Submitting a new comment should record telemetry with comment type and submit mode.
- Direct-submit comments should go through the host message path with a session ID; saved comments should append to local comment state.
- If screenshot capture fails, still save the annotation without the screenshot.

PDF annotation editing should reuse the product's normal comment composer grammar:

- Anchor the comment editor near the selected point or region, not in a distant side form.
- Give the editor a bounded width/height so it cannot cover the whole page.
- Disable image attachments inside PDF annotation comments unless the product explicitly supports nested media.
- Escape and light dismiss should cancel the draft or close edit mode.
- The editor should stop pointer propagation so selecting text or clicking controls does not start a new region drag.
- Existing comments should support edit and delete from the same anchored editor.
- Deleting an existing comment should remove the local marker and close selection state.
- Editing an existing comment should update the existing comment ID and content rather than creating a second marker.
- Direct submit should include the generated session ID, body, comment payload, and conversation ID.
- Saved-only submit should update local comment state without pretending it has already been sent to the agent.

DOCX preview should handle render lifecycle:

- Lazy-load the document renderer.
- Render bytes into a preview container.
- Count rendered pages.
- Set ready only after pages exist.
- Use a CSS zoom variable or equivalent stable scaling.
- Preserve page navigation and zoom state.
- Renderer import failure should put the preview directly into error state.
- Each render should use a generation counter so stale renders cannot overwrite newer bytes.
- Before each render, clear body and style containers.
- Render errors should clear containers and set error state.
- Ready state should require at least one rendered page.
- Inject preview-specific style after render so DOCX pages use stable zoom and layout rules.
- DOCX page navigation should be derived from rendered page elements, not guessed from document metadata.

Binary or unsupported files need a graceful fallback:

- Show that a binary file is not displayed.
- Keep open/reveal actions available elsewhere.
- Do not pretend an empty preview is a successful render.
- Text previews should normalize CRLF line endings, wrap code when appropriate, and hide file-level action bars inside embedded preview pages.

The preview principle: artifacts are work products. Users need page navigation, zoom, external open, annotation, loading/error, and unsupported-file states before they can review agent output seriously.

## Cloud Task Apply, Revert, And PR UX

Cloud or remote task results often need to be brought back into a local workspace. That is a high-risk workflow because it can affect files and branches, so it needs explicit apply/revert HCI.

The apply affordance should be based on real local eligibility:

- Resolve the cloud task repository to a local git root before enabling mutation.
- Treat missing repository mapping or missing local clone as "cannot apply."
- Keep "has applied locally" keyed to the specific assistant turn, not just the task.
- Keep the diff turn, selected assistant turn, and current task turn distinct.
- Use the current diff turn when it is the latest relevant code-producing turn.
- Fall back to the selected assistant turn only when it has a code diff.
- Derive the local branch label from host/workspace metadata when available.
- Fall back to the git-root basename if the branch name is unavailable.
- Use the cloud task environment label as a warning input, not as the local target.
- Mark the task as a different environment when the cloud environment is not present in local environment metadata.
- Disable all apply/revert actions while the mutation is pending.

Apply/revert banner states should include:

- Apply changes and continue locally.
- Revert applied changes.
- Reapply after revert.
- Loading while applying or reverting.
- Disabled state when apply is unavailable.
- Warning when the task was made in a different environment and may not apply cleanly.
- Tooltip explaining environment mismatch.
- Not-a-git-repository error state.
- Warning icon substitution when the task environment differs from the local target.
- A compact warning line beneath the main banner copy, not only a passive tooltip.
- The same result dialog available from both banner and header/dropdown flows.

Apply/revert feedback should distinguish outcomes:

- Changes applied.
- Changes reverted.
- Changes partially applied.
- Changes partially reverted.
- Failed to apply changes.
- Failed to revert changes.
- Apply requires a Git repository.
- Revert requires a Git repository.
- One stable toast ID for apply/revert operations so repeated retries update rather than stack.
- Full success should mark or unmark the local-applied state.
- Partial success should not silently mark the whole task as cleanly applied.
- Any mutation completion should refresh git/workspace metadata for the affected cwd.

Apply result dialogs should show file-level detail:

- Dialog title.
- Applied cleanly count and path list.
- Conflicted count and path list.
- Skipped count and path list.
- Not-git-repo explanation when applicable.
- No file details available fallback.
- Close action.
- Separate visual treatment for conflicted paths.
- Separate visual treatment for skipped paths.
- Scrollable body when many paths are present.
- Auto-open the result dialog for partial success and error results.
- Avoid auto-opening the result dialog for clean success when a toast is enough.
- Result summaries should still say something when every path list is empty, for example "No files were copied"; an empty dialog body reads like a rendering bug.
- Result path lists should have a bounded scroll area so one large patch cannot push the close action offscreen.

Apply dropdowns should summarize the patch before mutation:

- Title explaining changes will be applied to a local branch.
- File count.
- Added and removed row totals.
- Project/workspace target list.
- Branch name or git-root fallback label.
- Apply changes CTA.
- Revert changes CTA when already applied.
- Reapply secondary action when already applied.
- Warning text when the cloud task environment differs from the local target.
- Use a wide dropdown or panel, not a tiny menu, because the user is choosing a risky mutation target.
- Show the summary header only when the task has not already been applied and no previous non-success result is being reviewed.
- Label the target section as project/workspace rather than making the branch name look like the only target.
- Pass the current applied/conflicted/skipped result into the target list context when present.
- Keep the trigger button loading while the mutation is pending.
- Keep the dropdown itself disabled while the same mutation is pending.
- Use the same primary action label as the current state: "Apply" before mutation, "Revert" after mutation.
- Provide "Reapply" as a secondary action only after changes are already applied.

Pull request actions should be stateful:

- Create PR.
- Create draft PR.
- Creating PR.
- Creating draft PR.
- Existing PR button with status icon and PR number.
- Failed-to-create-PR toast.
- Disable PR creation when required task/turn/branch metadata is missing.
- Select the PR action turn from the newest relevant code-producing turn in the selected attempt lineage.
- Recognize a PR item in either the selected assistant turn or the current diff task turn.
- Hide the PR button entirely when there is no task ID, no action turn ID, or no output diff.
- Disable PR creation until the action turn has completed.
- Respect a draft-PR default or feature flag by switching both CTA copy and loading copy.
- Show "Creating a PR" or "Creating a draft PR" while the create mutation or poll is pending.
- Poll the action turn while the backend reports PR creation is in progress.
- Stop polling when a URL exists, creation failed, or the backend reports a terminal created/updated/external state.
- Open the new PR in the browser automatically after successful creation.
- If a PR already exists, replace the create button with a PR-number button.
- Use PR status iconography for existing PRs when status metadata is available.
- Derive a PR number from the URL if board metadata is not available.
- Show failure feedback once per action turn so repeated polling failures do not spam the user.

Remote/cloud task pages should provide escape hatches:

- Open in web action.
- Label explaining the user is viewing a cloud task.
- Attempt tabs for previous task turns.
- Error card when a task turn fails.
- Open-in-web CTA on remote task errors.
- A top banner/link that says the user is viewing a cloud task, not a local chat.
- Header actions grouped with apply/revert, open-in-web, and PR actions.
- Browser dispatch for open-in-web rather than replacing the embedded transcript route.
- A page-level loading state while task metadata or turns are still loading.
- A page-level error string when task loading fails before a transcript can render.
- Automatic larger-surface diff opening in constrained extension views when a remote diff is available.

Remote image attachments should support preview:

- User attachment alt text.
- Loading image aria label.
- Loading placeholder.
- Image preview dialog.
- Close image preview action.
- Error state should avoid rendering a broken thumbnail.
- Normalize file-service and sediment asset pointers before download.
- Fetch a temporary download URL before fetching image bytes.
- Create a blob URL for image display and revoke old blob URLs on change or unmount.
- Cache the fetched image source for a short bounded window, such as five minutes, so route changes do not refetch immediately while still avoiding long-lived temporary asset URLs.
- Use no-referrer image loading for both thumbnail and preview.
- Render a fixed thumbnail box so loading images do not shift message layout.
- Make the thumbnail a keyboard-focusable button.
- Open preview on click, Enter, or Space.
- Refetch image bytes if the rendered image emits an error.
- Use a max-width preview dialog that respects the thread width and viewport width.

The HCI principle: "apply cloud work locally" is a deployment-like action. It deserves summaries, target selection, environment warnings, result detail, and reversible/reapply paths.

## Remote Task Attempts And Streaming UX

Cloud tasks are not single immutable answers. A task can have sibling attempts, streaming updates, a selected assistant turn, a current diff turn, and a separate web task page. The UI should make those relationships legible.

Remote timeline state should be assembled from both stored and live sources:

- Parse stored thread events from the assistant turn payload first.
- Subscribe to the live thread-event stream only while the turn is not terminal.
- Cache streamed events by turn ID so route changes do not erase the visible stream.
- Ignore duplicate streamed event IDs.
- Cancel the stream when the user leaves the turn.
- Invalidate task, task-turn, and task-list queries after stream completion.
- Initialize timeline status from the assistant turn status before live events arrive.
- Convert backend timestamps into timeline timestamps.
- Include the fallback unified diff when the selected assistant turn is the focused diff turn.
- If no agent-message event is present, synthesize an assistant message from final output text.
- If final output text is empty, keep the tool/timeline content without inventing a message.
- When the remote task is opened and it has unread remote turns, mark the task read from the page lifecycle rather than requiring the user to click a separate read control.
- Show a slim banner that explicitly says the user is viewing a cloud task, links to the web task, and provides an "Open in web" tooltip so execution location is never ambiguous.

Remote timelines should normalize streaming backend events into the same typed timeline grammar as local chats:

- Turn started.
- Turn completed.
- Diff updated.
- Plan updated.
- Item started.
- Item completed.
- Assistant-message delta.
- Plan delta.
- Reasoning summary/text deltas.
- Command-output deltas.
- Error with retry metadata and additional details.
- User-message events from the backend should be skipped when the local remote user renderer is already responsible for the user prompt.
- Image-generation items should be normalized into the same generated-image item shape as local chats.
- Delegated/collaboration tool calls should preserve receiver thread IDs even when full receiver thread objects are not loaded.
- Agent-message deltas append to existing message text instead of creating a new card for every chunk.
- Plan deltas append to existing plan text.
- Reasoning summary deltas write into the correct summary index.
- Reasoning text deltas write into the correct content index.
- Command-output deltas append to bounded command output.

Sibling attempts should be shown as attempt tabs:

- Sort attempts consistently.
- Label them "Attempt 1", "Attempt 2", and so on.
- Show placeholder attempt tabs while sibling turns are loading.
- Highlight the selected attempt.
- Selecting an attempt should route the assistant renderer to that turn, not mutate the underlying task.
- Sort by explicit attempt placement when present, otherwise by creation time.
- Compute expected count from loaded assistant turns and sibling-turn metadata.
- Keep placeholder tabs disabled but visibly loading.
- Put attempt tabs directly between the user prompt and the assistant renderer.
- Make the tab row horizontally scrollable so many attempts do not crush message content.
- Preserve the selected assistant turn ID as a view state.
- Route transcript search and scroll-to-turn behavior to the selected attempt.
- Use stable user and assistant turn keys so search, scrolling, and collapse do not jump.
- Expected attempt count should come from both loaded turns and sibling metadata; placeholder tabs should reserve future positions so the row does not reshuffle when the network completes.
- Placeholder attempt tabs should be disabled but visibly loading, not hidden, because they explain why a missing attempt number is not selectable yet.

Remote error UX should be action-oriented:

- If the current turn failed, show an error banner in the conversation area.
- Provide "Open in web" as the primary escape hatch.
- Keep the rest of the transcript visible so failure context is still inspectable.
- If the renderer is in an extension or constrained surface, opening the diff or task in a larger surface should be automatic when appropriate.
- Show a compact inline "Error: ..." message when task metadata loading itself fails.
- Distinguish failed turn status from page-level task load failure.
- Do not hide completed sibling attempts just because the selected attempt failed.
- Keep open-in-web available in both header actions and failure banners.

Remote user-message rendering must preserve non-text inputs:

- Image assets appear before the user message.
- Comment counts remain visible.
- Prior-conversation references are represented.
- User text is still rendered as the primary message body.
- Join multiple text input items in order.
- Render context-only user turns without pretending there was ordinary typed text.
- Count comment input items and surface that count on the user message.
- Mark prior-conversation context explicitly so the transcript explains why the agent had old context.
- Keep image thumbnails grouped above the prompt and aligned with the user's side of the conversation.
- Keep host-aware reference opening behavior for user-message attachments.

Remote transcript ergonomics should match local chat where possible:

- Register the remote conversation as a searchable transcript source.
- Support scroll-to-turn for both user and assistant keys.
- When the remote transcript receives mouse or focus capture, register it as the active thread-find conversation scope so global find routes to the selected remote attempt instead of a stale local surface.
- Share the same conversation renderer for typed agent items.
- Preserve conversation detail level so compact/expanded modes behave consistently.
- Hide code blocks in compact surfaces when the larger diff/review panel owns the code view.
- Show an empty/loading transcript placeholder when groupings are not yet available.
- Keep the footer branch/status renderer visible when a composer is shown for remote follow-up or completion.

The clean-room rule is that remote tasks should feel like supervised work, not like a fragile embedded web page. Attempts, streaming, diffs, errors, images, and web fallback all need explicit UI.

## Connected App OAuth Callback UX

Connected-app OAuth is a multi-surface flow: a settings or plugin page launches the browser, the browser returns to a callback route, and the app must resume the right setup context.

The initiation surface should make connection state durable before the browser opens:

- Clear stale pending state for the same app before starting a new connection.
- Record the current route as the return-to target before leaving the app.
- Record the host ID so callbacks refresh the correct local or remote host.
- Record whether the callback should resume an apps tab or plugin-install flow.
- Store pending state by OAuth `state`, not just by app ID.
- Keep a claimed flag so a callback URL cannot be processed twice.
- Expose "is app connect pending" to app cards, plugin detail pages, and plugin install dialogs.
- Show a "continue connecting app" affordance on app cards while the OAuth callback is still completing.
- Stop click propagation from tiny app-card install buttons so the card itself does not navigate accidentally.

OAuth pending state should track:

- App ID.
- App name.
- Host ID.
- OAuth state.
- Redirect URL.
- Return-to path.
- Resume target, such as apps tab or plugin install.
- Claimed/unclaimed callback state to prevent duplicate handling.
- The normalized OAuth state parsed from the redirect URL query string.
- A fallback host when the original pending record is missing.
- A fallback app name when connector metadata is not available.
- Clearing by OAuth state when possible and by app ID when canceling/restarting from a card.

App inventory and connector detail loading should be capability-gated:

- Only enable the apps list when the `apps` feature is enabled, the caller requested loading, authentication has produced a user ID, and the app shell has finished auth loading.
- Page through app inventory with a high limit and explicit force refresh so management screens are not capped by a small first page.
- Disable automatic retries for app inventory failures when a visible failure state is more useful than a long silent spinner.
- Cache app and connector detail data for a few minutes, but include connector ID and whether actions are requested in the query key.
- Filter management lists, ambient-suggestion sources, and app-connect affordances to apps that are both accessible and enabled.
- Treat inaccessible apps as disabled management surfaces rather than connectable action targets.

Connection helpers should separate direct connect, native OAuth, and browser fallback:

- If connector metadata is missing, fetch it before deciding which flow to use.
- On connector-load failure, log safe app ID metadata separately from sensitive error details and fall back to the browser install URL when one exists.
- Treat connectors with required link parameters or link-parameter schemas as browser-only setup, because the native modal does not own those extra fields.
- Treat unsupported auth methods as browser-only setup; native flows should handle only no-auth and OAuth connectors.
- For no-auth connectors, submit connector ID, connector name, requested action names, and tool settings directly, then show connected feedback.
- For OAuth connectors, build a callback URL for either native-app return or browser return, request an OAuth link, require a redirect URL, open that redirect, and move the UI into a waiting-for-callback state.
- If OAuth cannot produce a redirect URL, fail visibly instead of leaving the button in pending state.
- When native connection fails and an install URL exists, recover through the browser fallback rather than dead-ending the setup flow.
- Toast copy should distinguish "finish in browser", "connected", "failed", and "missing install URL" outcomes.

App action disclosure badges should be generated from action metadata:

- Hide actions whose metadata says `is_enabled === false`.
- Sort visible actions by display name so permission review is stable across renders.
- Show read, write, open-world, and destructive badges when action metadata declares those access classes.
- Normalize visibility labels by replacing separators with spaces and uppercasing them, so backend enum names become readable badges.
- Use these badges in app cards, connect modals, plugin-required-app rows, and detail views so users see the same capability vocabulary everywhere.

Connector logos are part of trust, but they need resilient loading:

- Support `connectors://` logo URLs that encode connector ID and theme.
- Resolve light and dark connector logos as data URLs through a shared fetcher.
- Cache logos by connector ID plus theme so lists do not repeatedly fetch the same asset.
- Fall back to a generic app icon when a logo is missing, inaccessible, or still loading.
- Keep alt text tied to the app or connector name rather than a generic "logo" label.

The app-connect modal should guide the user before OAuth starts:

- Show the two-party connection visual: product mark, connector mark, and a connector indicator between them.
- Include connector name and developer subtitle when available.
- Include an admin-approved stamp when relevant.
- Load connector details and terms/blurbs separately with a skeleton while pending.
- Prefer connector-provided permission/data/risk blurbs.
- Fall back to generic permission, data-use, and risk blurbs when connector blurbs are missing.
- Show a personalization toggle only when the connector provides a personalization blurb.
- Disable the personalization toggle while the connect mutation or callback completion is pending.
- Use connector logo and dark-logo URLs when available.
- Provide logo alt text that names the app.
- Treat inaccessible apps as already installed/managed surfaces rather than connectable surfaces.

The app-connect modal should have explicit fallback modes:

- Loading connection details.
- Could-not-load connection details, with "continue in browser" guidance.
- Connector requires extra setup fields, so connection continues in browser.
- Unsupported auth method, so connection opens in browser.
- Existing connected app, with manage-on-web CTA.
- Missing install URL, with a missing-URL toast.
- Browser fallback helper text.
- Advanced settings action that opens the web management URL when OAuth is available but extra browser settings exist.
- Close the modal after opening a browser fallback so the app does not look stuck.
- Keep a full-width primary CTA because connection is the only sensible next step.
- Show an external/browser icon on CTAs that leave the app.
- Keep the primary CTA disabled while details are loading or callback completion is in progress.
- Use "Finishing connection..." both as body status and primary button label during callback completion.

OAuth start outcomes need distinct UI:

- Connected directly, with success toast and query refresh.
- OAuth started, with waiting-for-callback status and "check browser" style feedback.
- Browser fallback, returning the visible state to pending.
- Failed, with a connection failure toast.
- Failed with no install URL, with a missing URL toast instead of a generic failure.
- Required-app rows in plugin install should move to `launching`, then `waitingForCallback`, then `connected`.
- Plugin install modals should not close while plugin install or required-app connection is pending.
- If all required apps become connected, close the install flow, prefill the composer when post-install prompt text exists, show ready feedback, and refresh plugins.

Callback UX should include:

- Pending toast while finishing connector setup.
- Fallback app name when the app is unknown.
- Missing callback data error.
- Request-failed error with backend message when available.
- Generic failed-to-finish message when no backend message exists.
- Success toast naming the connected app.
- Query refresh for app lists and MCP/app-connect settings.
- Clear pending callback state in a finally path.
- One stable toast ID per app, with a generic ID when the app is unknown.
- Pending toast only when returning from plugin-install setup, where a background finish would otherwise be invisible.
- Pending plugin-install callback toasts can be durationless/loading-style, then replaced in place by success or failure using the same toast ID.
- A centered spinner page while the callback route resolves and navigates away.
- Trimming of the full redirect URL before callback submission.
- Missing-callback-data handling when the route state lacks a usable redirect URL.
- Route state should be parsed defensively: accept only an object with a string `fullRedirectUrl` and optional string `returnTo`; treat everything else as missing callback data.
- The callback route should process each navigation key only once, so React rerenders, browser back/forward behavior, or duplicate callback route mounting do not submit the same OAuth callback twice.
- Server-provided error text when callback completion fails.
- Log callback completion failures for diagnostics without exposing sensitive details in the UI.
- Always refresh app lists after callback completion because connector accessibility can change.
- Refresh MCP settings and app-connect settings even on callback failure so stale setup state does not linger.
- Trigger first-plugin ambient suggestion refresh when the first accessible enabled app appears.

Route resume should be deterministic:

- If a return-to route is valid, replace navigation with that route.
- Plugin-install callbacks should return to the plugin/settings surface with the plugins tab and host preselected.
- Apps-tab callbacks should return to the apps tab with the app ID and host selected.
- Extension and desktop route defaults can differ, but both should return to a capability-management surface.
- Use navigation replace, not push, so the callback page is not left in history as a dead route.
- Prefer the pending-store return-to path, then callback route state return-to, then shell-specific defaults.
- Validate candidate return-to paths before navigating directly.
- For plugin-install resumes, include `initialHostId` and `initialTab: plugins`.
- For app-tab resumes, include `connectAppId`, `initialHostId`, and `initialTab: apps`.
- In extension surfaces, default to plugin settings when no return route exists.
- In desktop surfaces, default to the skills/apps management surface when no return route exists.
- Guard callback handling by location key so React effects do not process the same callback twice.

This avoids a common connected-app failure mode: the user completes OAuth in the browser, returns to the app, and cannot tell whether setup finished or where to continue.
