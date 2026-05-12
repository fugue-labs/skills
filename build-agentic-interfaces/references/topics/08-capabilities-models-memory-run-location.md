# Capabilities, Browser/Computer Governance, Memory, Models, Run Location

## Browser Panel And Device Toolbar Details

The in-app browser is a work surface for visual validation, web tasks, screenshots, annotations, and local dev previews.

Browser empty state should include:

- Clear "start browsing" title.
- URL-entry instruction.
- Local server suggestions when detected.
- Server title or URL.
- Server status.
- Source metadata when available.
- Thumbnail preview when available.
- Fallback icon when preview is unavailable.

Empty/local-server behavior:

- If no usable local servers are detected, center a simple empty state with an icon, "Start browsing", and "Enter a URL to open a page."
- If local servers exist, show a "Local" section instead of the generic empty state.
- Limit the local server list to a small number of recent/relevant servers.
- Server rows should be full-width buttons.
- Clicking a server row navigates the in-app browser to that URL with manual source metadata.
- Show a thumbnail preview when available; otherwise show a browser/page fallback icon.
- Display title when available, falling back to a readable URL.
- Display a compact host/path URL label.
- Show a status dot with an aria label and title, such as Running or Offline.
- Dim offline rows but keep them visible, because a dev server can come back.
- Show a small "Current Chat" badge when the server was discovered from the current chat history.

Navigation toolbar should include:

- Back.
- Forward.
- Stop loading or reload, depending on load state.
- Address bar with URL normalization.
- Open in external browser.
- Screenshot capture.
- Annotation/comment mode when supported.
- Safe-area expand/collapse when the browser is constrained by the composer area.

Navigation behavior:

- The address bar should normalize URL input before navigation.
- If the user submits the same normalized URL, avoid redundant navigation unless the action explicitly means reload.
- Paste into the address bar should insert text at the current selection and mark the address as user-edited.
- Stop/reload should be one control whose action changes with loading state.
- External-open should no-op for an empty URL and should log the user action before opening through the host browser.
- Annotation mode needs disabled-site copy, not a dead icon.
- Safe-area controls should use explicit expand/collapse labels based on current state.

Screenshot capture should give feedback:

- Success toast when copied to clipboard.
- Error toast when capture fails.
- No silent failure.

Screenshot events should be keyed by conversation ID so a screenshot from one browser panel cannot show a toast in another conversation.

Browser find overlay:

- Browser find should be separate from transcript find.
- It should be a compact overlay inside the browser panel, not a global dialog.
- Include input, close button, result count, previous, and next controls.
- Input should have a stable ID and "Find in page" accessible label.
- Placeholder should read "Find in page..."
- Focus should select the current query.
- Enter moves to next result.
- Shift+Enter moves to previous result.
- Escape closes find.
- Show "0 results" when a non-empty query has no matches.
- Show "{active} / {matches} results" when matches exist.
- Disable previous/next when there are no matches.

Browser options menu should include:

- Hard reload.
- Show/hide device toolbar when device toolbar is supported.
- Show/hide floating composer when the expanded browser mode supports it.
- Zoom out.
- Current zoom percent.
- Zoom in.
- Reset zoom.
- Clear cookies.
- Clear cache.

Browser options behavior:

- The menu trigger needs an accessible label such as "Browser options."
- Hard reload should bypass cache.
- Zoom controls should be grouped and labeled.
- Reset zoom should be disabled at 100 percent.
- Clear cookies/cache should be disabled while a clear operation is pending.
- Clearing cookies/cache should show operation-specific success and failure toasts.

Device toolbar mode should include:

- Enable/disable control.
- Device preset selector.
- Responsive preset.
- Desktop/laptop/tablet/phone presets.
- Width input.
- Height input.
- Rotate viewport.
- Zoom selector.
- Edge and corner resize handles in responsive mode.
- Exit device toolbar mode.

Device toolbar behavior:

- Persist toolbar state per browser conversation/tab.
- When enabling responsive mode, restore the last responsive viewport size when available.
- Preset selection should set preset ID and dimensions together, except responsive keeps current responsive dimensions.
- Include concrete presets such as 4K, large laptop, laptop, Surface Pro, iPad, Surface Duo, iPhone, Pixel, Samsung Galaxy, and iPhone SE.
- If the current zoom value is not in the default zoom list, add it and sort the list.
- Width minimum should be around 240px.
- Height minimum should be around 160px.
- Width and height maximums should be large enough for 4K-class testing.
- Width and height inputs should validate practical bounds and commit on blur or Enter.
- Invalid live input should not immediately mutate the viewport.
- Rotate should swap dimensions and can play a small feedback animation.
- Exit device toolbar should disable the mode without losing the saved state.
- In narrow toolbar widths, hide nonessential labels but keep accessible labels.
- Responsive resize handles should have aria labels for left, right, bottom, bottom-left, and bottom-right.
- Resize handles can be pointer-only controls with `tabIndex=-1` if equivalent numeric inputs are available.
- Resize should use pointer capture and animation-frame throttling so resizing feels direct without over-rendering.
- Pointer cancel or lost pointer capture should end the drag and flush the final size.

Browser load-error pages should feel like browser UI, not app crashes:

- Use a dedicated interstitial page inside the browser webContents.
- Use a clear heading such as "This site can't be reached" for load failures.
- Summarize the failed host with specific categories: DNS/name not resolved, offline, connection refused, timeout, certificate verification, and generic load failure.
- Show an error code only for normal load failures, not for crashed-page summaries where the code is not useful to the user.
- Include a short "Try:" list for first-line recovery.
- Add a details disclosure for network troubleshooting rather than showing every paragraph by default.
- Details should cover internet connection, DNS settings, firewall/security network access, and proxy settings.
- The details link should toggle `aria-expanded` and move focus to the details content when expanded.
- The reload button should navigate back to the failed URL rather than a generic home page.
- Browser Back and app navigation should treat the interstitial as part of the browser panel history, not the main app route.

Browser crash pages need a different contract:

- Use a title such as "This page crashed".
- Summarize that the host crashed unexpectedly.
- Hide the normal network troubleshooting list because this is not a network problem.
- Keep Reload as the primary recovery.
- Offer Open in external browser only when the failed URL is safe and valid for external open.
- Align actions in a way that reads like a recovery page, not a form.
- Preserve conversation ID, browser tab identity, and last failed URL so the panel can recover without losing annotation/comment context.

Browser interstitial implementation details matter:

- Generate the error page as sanitized HTML/data URL and escape headings, summaries, details, failed URL, error code, and action URLs.
- Set the page language from the runtime locale/default locale and derive text direction from locale.
- Respect light/dark color scheme and small viewport breakpoints.
- Use an aria-hidden icon or animation only as decoration.
- Avoid putting raw URL strings into telemetry; log safe error kind/code and keep full URL sensitive.
- Do not show the external-browser button for internal or invalid URLs.
- Ignore aborted, blocked-by-client, and non-main-frame failures when they should not replace the visible page.
- If loading the interstitial itself fails, log that failure separately and keep the browser panel recoverable.

The HCI goal is that visual testing feels native to the agent workflow. A user should be able to ask for UI work, watch the browser, resize to phone/tablet/desktop, annotate an issue, take a screenshot, and send that context back without leaving the app.

## Status Menu And Resource Alerts

Status is a menu because users need both a compact indicator and an expanded diagnostic view.

Status should also be a slash command. A `status` command can be available while the composer has content, because it is diagnostic and should not require an empty composer. Its description should be plain, for example "Show chat id, context usage, and rate limits."

Status menu rows should cover:

- Overall status heading.
- Session/runtime status.
- Model or selected mode where relevant.
- Rate-limit rows.
- Context-window usage.
- Alert rows when a limit is near or reached.
- Reset timing.
- Fallback when usage data cannot be fetched.

Status panel behavior:

- Open as a compact panel above or near the composer rather than navigating away.
- Include a visible "Status" heading and a "Close" button.
- Use a two-column label/value grid for diagnostics, with a narrow fixed label column and a flexible truncating value column.
- Use compact monospace typography so IDs and rate metadata remain scannable.
- Keep the panel visually attached to the composer with input-surface background, top border, and compact padding.
- Section labels should span both grid columns.
- Insert spacer rows only where they separate alert groups from ordinary rows.
- Mark spacer rows `aria-hidden`.
- Hide low-value labels at very narrow widths but keep values visible.
- Register the same surface as a `/status` slash command with `requiresEmptyComposer: false`.
- The slash-command dependency set should include conversation ID, thread ID, and rate-limit state so the panel refreshes when the active diagnostic target changes.

Status panel rows should be a compact diagnostic grid, not a settings page:

- Keep the row builder declarative: append ordinary label/value rows, spacer rows, and section rows into one ordered list, then render that list through a single row renderer.
- Use a fixed-width label track around 70px so "Session:", "Context:", and duration labels visually line up.
- Let the value track own truncation; IDs and reset metadata should not force the panel wider.
- Use monospaced, small text for the diagnostic body so tokens, IDs, percentages, and reset times are visually comparable.
- Treat section rows as full-width group labels only when model-specific limits exist.
- Treat spacer rows as silent structural rows, spanning both columns and marked hidden from assistive technologies.
- Preserve a normal button for "Close" instead of making panel dismissal depend on outside-click knowledge.

The status slash command should remain available mid-draft:

- Mark `/status` as diagnostic rather than compositional; it should not require an empty composer.
- Opening the command should set an explicit open state and notify the surrounding composer that the status menu is open.
- Closing the panel should clear that same open state and notify the surrounding composer that the menu closed.
- Dependencies should include conversation ID, thread ID, and the current rate-limit snapshot so the command re-registers with fresh diagnostics when the target chat changes.
- The command title should be short ("Status") and the description should state the concrete payload: chat ID, context usage, and rate limits.

Session row behavior:

- Show the thread/session ID when available.
- Make the ID a copy button.
- Cursor should communicate copyability.
- Tooltip should say "Copy ID" before copy and "Copied ID" after success.
- Aria label should also change after copy.
- Reset copied state after a short timeout.
- Clear the timeout on unmount.

Session ID copy should be stateful but temporary:

- Render no session row when no thread/session ID is available; do not show an empty ID placeholder.
- Copy the raw ID, not a formatted label or surrounding row text.
- Keep the ID button visually plain so the panel still reads like diagnostics, but use `cursor-copy`, hover color, and tooltip copy to reveal affordance.
- Tooltip text should switch from "Copy ID" to "Copied ID" immediately after a successful copy.
- The accessible label should switch independently from "Copy session id" to "Copied session id" so screen-reader feedback matches visual feedback.
- Reset the copied state after about two seconds, and clear any pending reset timer when the status panel unmounts.

Context row behavior:

- Show context only when percent usage is available.
- Phrase as remaining percent plus metadata, for example "42% left (12345 used / 200K)."
- Format total context as K when large enough.
- Keep metadata visually quieter than the remaining-percent phrase.

Context diagnostics should emphasize remaining working room:

- Compute remaining percent as `100 - usedPercent`, rounded and clamped at zero.
- Do not render the context row if percent usage is missing; an unknown context budget is different from zero usage.
- Show the used token count with locale formatting.
- Abbreviate the total context window as thousands when possible, for example "200K" rather than a long raw token count.
- Put the metadata in parentheses after the primary remaining-percent phrase.
- Style parenthetical metadata as quieter description text so the user first sees whether they still have room to continue.

Rate-limit alerts should translate raw quota data into human language:

- Percent left.
- Affected window.
- Reset time when known.
- Unknown reset fallback when not known.
- Model-specific section labels when applicable.

Rate-limit row behavior:

- If detailed rows exist, show one row per valid bucket.
- Support model-specific section headers.
- Normalize model names by replacing underscores with hyphens.
- Label rate windows as minutes, hours, days, or generic "Rate limit" when duration is unknown.
- Show remaining percent and reset metadata together.
- If reset time is unknown, show "reset time unavailable."
- In wider status panels, include a compact proportional bar beside percent/reset text.
- If no detailed rows exist, show "Rate limit: Unavailable."
- If alert data exists but detailed rows do not, add an alert row such as "{remaining}% left on {window}."

Rate-limit diagnostics should normalize windows before rendering:

- Filter out buckets that do not have a usable duration; a missing or zero window cannot explain a quota constraint.
- Convert used percent to remaining percent at the last display step, clamping between 0 and 100.
- Label a day-aligned window as "{count}d limit", an hour-aligned window as "{count}h limit", and any other positive duration as "{count}m limit".
- Fall back to "Rate limit" only when there is no usable positive duration.
- If a reset timestamp formats successfully, show it as "resets {time}" inside parenthetical metadata.
- If a reset timestamp is missing or invalid, explicitly say "reset time unavailable" rather than leaving the metadata blank.
- Normalize model-specific section labels by replacing underscores with hyphens before rendering "{modelName} limit:".

Rate-limit diagnostics should adapt to panel width:

- On narrow widths, show a single compact string: remaining percent plus reset metadata.
- On wider widths, split the row into a proportional progress bar, a non-wrapping remaining-percent label, and truncating reset metadata.
- Measure the progress bar container and derive bar length from available width rather than hard-coding one bar size.
- Clamp the bar to a small readable range so it does not collapse in compact panels or dominate wide panels.
- Keep reset metadata visually quieter than the percent-left label.
- Avoid non-text-only dependence on the bar; the percent-left label remains the primary accessible value.

Rate-limit alert selection should prefer the most constrained window:

- Create alerts only once a relevant primary or secondary window reaches roughly 90 percent used.
- Treat 100 percent used or above as blocked, and below 100 percent as warning.
- If the secondary window has higher usage than the primary window, alert on the secondary window.
- If primary and secondary usage are tied, alert on the longer-lasting window so the warning is conservative.
- Keep remaining percent derived from the selected alert window, not from an aggregate of all windows.

Rate-limit detail rows should be curated, not exhaustive:

- Build detailed rows from primary and secondary windows after the status snapshot has been normalized.
- Prefer one short-window row closest to about five hours.
- Prefer one long-window row closest to about one week, using only day-or-longer buckets.
- Break equal-distance ties by choosing the longer window.
- Show default/core limits without a section header.
- Show named/model limits under their own section only when the selected model or active model-specific limit makes them relevant.
- Filter unrelated named limits out of the status panel so users do not see quotas for models they are not using.

Limit-reached banners should choose CTA based on account state:

- View usage for workspace/business limits.
- Request increase for member usage caps.
- Increase spend cap for owners.
- Notify owner for depleted member credits.
- Add credits when supported.
- Upgrade when plan-limited.
- No misleading CTA when the selected model itself is the limiting factor.

Limit-reached banner behavior:

- Classify the banner separately from the raw rate-limit status.
- Workspace member usage cap reached -> primary CTA "Request Increase."
- Workspace owner usage cap reached -> primary CTA "Increase spend cap."
- Workspace member credits depleted -> primary CTA "Notify owner."
- Workspace owner credits depleted -> primary CTA "Add Credits."
- Plus or Pro Lite usage limit -> primary CTA "Upgrade" and secondary CTA "Add Credits" when supported.
- Pro usage limit -> primary CTA "Add Credits."
- Free or Go usage limit -> primary CTA "Upgrade."
- Business, education, enterprise, and legacy workspace limits -> primary CTA "View Usage."
- Selected-model limit reached -> no CTA unless there is a real model/action recovery.
- Disable CTAs until banner classification is ready when the platform needs account/workspace data first.
- Disable request/notify CTAs while the request mutation is pending.
- Request-increase success should toast that the request was sent.
- Request-increase cooldown should toast that a limit increase was already requested recently.
- Request-increase failure should use a specific retryable error toast.
- Notify-owner success should toast that the workspace owner was notified.
- Notify-owner cooldown should toast that the workspace owner was already notified recently.
- Notify-owner failure should use a specific retryable error toast.
- Track a banner impression once per platform, banner type, and limit reason.
- Log analytics failures without blocking the UI.

The resource UI should distinguish "warning" from "hard stop." Near-limit warnings should help the user plan; hard limits should explain why submit or model selection cannot continue and offer the correct next action.

## Permission And Safety Settings UX

Agent permissions should be visible in two different places:

- A persistent settings surface that defines available capability modes.
- A composer surface that lets users choose or confirm the mode for the current chat.

Do not merge those two concerns. Settings answer "what modes can this app expose?" The composer answers "what is this chat allowed to do right now?"

Permission-mode visibility should behave like this:

- Default permissions are always visible and cannot be hidden.
- Default permissions can be represented by a checked disabled switch, because the user can see that this baseline exists but cannot accidentally remove the safety floor from the composer.
- Higher-risk modes such as auto-review and full access are independently visible or hidden in the composer.
- Each higher-risk row needs risk copy beside the switch, not behind a help page.
- Risk copy must be concrete: what can the agent read, edit, run, approve, or send over the network?
- Learn-more links are useful, but they should supplement local warnings rather than replace them.

Permission visibility row behavior:

- Group these rows under a clear "Permissions" heading.
- Use one row grammar: label, description, and switch/control.
- Default permissions row is checked, disabled, and has an aria label such as "Default permissions are always shown."
- Auto-review visibility can be feature-gated; hide the row when the product cannot expose the mode.
- Auto-review switch should persist a named visibility key rather than changing the active chat permission directly.
- Full-access switch should also persist visibility, not immediately grant full access to a chat.
- Switch labels should say what appears in the composer, for example "Show Auto-review in the composer" and "Show Full access in the composer."

Permission-mode resolution should be deterministic:

- Store default permission mode per host ID so local and remote hosts can have different safe defaults.
- Store a separate preferred non-full-access mode per host so hiding or disabling full access does not erase the user's ordinary preference.
- Treat `custom` as equivalent to read-only for compact display unless a custom config is actually available.
- If a configured mode is no longer available, clear it only after config loading is complete so loading does not erase preferences.
- If the workspace only exposes guardian/auto-review, allow that mode to stand alone rather than forcing a fake default.
- If guardian/auto-review is feature-disabled or not visible, remove it from visible modes before computing the selected mode.
- If full access or custom are hidden from the composer, they should remain unavailable for selection but still be configurable in settings when policy allows.
- Prefer a valid previously selected mode when it remains visible; otherwise fall back to the resolved non-full-access config mode.
- Choosing full access, guardian/auto-review, or custom should be recognized as a higher-risk selection and surfaced with stronger copy.
- Choosing an already selected mode can clear back to the resolved lower-risk mode only when the UI explicitly represents a toggle-style control.

Auto-review is a distinct safety concept, not just "more permissions." The user needs to understand that the agent may automatically evaluate extra-access requests and that those reviews can be wrong. This should be represented as a named mode with its own switch, description, and learn-more route.

Full access should be treated as a power-tool state:

- Explain that file writes can extend outside the workspace.
- Explain that commands and network can run without approval.
- Name the risks: data loss, data leaks, and unexpected behavior.
- Keep the control visually near other permission modes, not buried under generic developer settings.
- Require deliberate visibility before it appears in normal composer workflows.

Safety notifications are part of the permission system:

- Permission notifications alert the user when OS or app notification permissions are required.
- Question notifications alert the user when the agent needs input to continue.
- Both should be plain toggles with accessible labels.
- Loading or disabled states should block double toggles without hiding the row.
- The descriptions should say what event causes the notification, not just "turn notifications on."

Notification behavior:

- Permission notification default should be on when the setting is absent.
- Question notification default should be on when the setting is absent.
- Disable the switch while its setting is loading or being written.
- Persist changes through the settings store instead of local-only state.
- Reuse the visible label as the aria label so screen reader users hear the same concept.

Safety banners near the composer should be treated as scoped attention surfaces:

- Render policy/risk banners above or within the composer control area, not as assistant prose.
- Use an info/banner component with icon, title, body, primary action, and dismiss button.
- Give dismiss its own accessible label that names the banner being dismissed.
- Key dismissal to a concrete safety event or repeated-event bucket so new safety events can still surface.
- First occurrence copy should say the current chat was flagged at a high level and offer a learn-more or feedback path.
- Repeated occurrence copy can explain degraded latency or extra review, but should still avoid raw classifier labels and hidden policy details.
- If a model switch is offered as remediation, the CTA should explicitly name the target model and set model plus compatible reasoning effort through the same visible model-control path.
- Disable the model-switch CTA when the target model is unavailable, and show loading while switching.
- Do not make a policy banner destructive. Closing it hides the notice; it should not approve, deny, stop, delete, or silently change permissions.
- External safety-program links should open through the host browser bridge and should not advance the conversation state.
- Rate-limit or repeated-banner throttling should be time-bucketed so a recurring warning does not appear on every render.

Suggested prompts and ambient suggestions should also be treated as a safety/privacy capability. If the app proactively suggests next steps by searching project files and connected apps, the setting must say so. A user should not discover later that "suggested prompts" meant background project or app scanning.

Ambient suggestion behavior:

- Gate the row by account/auth eligibility.
- Load account info only when the current auth method needs it.
- Disable the switch while the setting is loading.
- Use explicit label text such as "Suggested prompts."
- Use explicit description text such as "Suggest what to do next by searching project files and connected apps."
- Persist through the same settings store as other safety preferences.

Sandbox and network settings should be explicit enough that a user can predict tool behavior:

- Approval policy should be a separate row from sandbox mode.
- Approval policy answers "when does the agent ask?"
- Sandbox mode answers "what can commands do?"
- The sandbox row should be a dropdown or menu with option labels and wrapped descriptions.
- The current selected sandbox mode should be visible in the closed trigger.
- Selected options should have a checkmark or equivalent selected state.
- Locked or externally managed settings should disable both trigger and row action while still showing the reason.
- Error text should live in the row description area so the failed capability is easy to locate.
- Network access should be a separate switch because it is not the same mental model as file-system sandboxing.
- If network access only applies under a specific sandbox mode, state that directly in the row description.

Configuration row behavior:

- Use wide menus for approval and sandbox options so descriptions can wrap.
- Each option row should show label plus descriptive subtext.
- Selected option should show a right-side checkmark.
- Disable the trigger when a save is pending.
- Disable the trigger when an organization/config lock reason exists.
- Show lock reason inline with a warning icon in the row description.
- Show row-specific error text inline in a danger color.
- When the user selects an option, save by category and config key so errors can map back to the correct row.
- Network access should only appear when the relevant sandbox mode supports it.
- Network switch should save to the nested workspace-write network-access setting.

The key HCI principle: high-risk agent capabilities should never feel like ordinary preferences. They need local explanation, visible disabled/locked states, and a clear mapping from global setting to per-chat effect.

## Capability Configuration UX

Capability pages configure the agent's external reach: local tools, servers, browser/computer use, plugins, skills, shells, cloud environments, and connected apps. Treat these pages as operational dashboards, not forms.

Every capability detail page should provide:

- A stable title and subtitle that identify the configured capability.
- A visible loading overlay when the current detail is being saved, installed, removed, or refreshed.
- A destructive uninstall or disconnect action where removal is supported.
- Editable fields with field-specific labels and placeholders.
- A saved/dirty mental model, even if the app auto-saves on field edits.
- Clear pending state on every async action.
- Logged and user-visible errors for save, uninstall, auth, and refresh failures.

MCP server configuration is a good reference pattern:

- The detail page distinguishes installed servers from new server drafts.
- Installed servers can expose an uninstall button in the header action area.
- If changing server transport is not supported in place, the page says to uninstall first.
- New server setup uses a segmented control or tabs for transport type.
- STDIO setup asks for command, arguments, and environment-like values.
- HTTP setup should ask for URL, headers, and auth-related values when applicable.
- The chosen transport changes the visible fields without changing the surrounding page grammar.
- Save and uninstall operations update structured config by key path and expected version.
- After save or uninstall, affected queries/views are invalidated so the UI does not continue showing stale capability state.

MCP list behavior:

- Group user servers under a "Servers" header.
- If no servers exist, show "No MCP servers connected" and an "Add server" action in the empty row.
- The header should also expose "Add server" when adding is allowed.
- Each server row should show display name and compact controls.
- Show an enable switch when the server can be toggled.
- Disable enable/settings controls for read-only project-defined servers.
- Project-defined servers should still be visible in the list; disabling controls is better than hiding the source of an available capability.
- Disable toggles while server status is loading.
- Show a settings icon button only when the server has editable settings.
- Show an "Authenticate" button only when auth is needed and supported.
- Do not show authenticate for unsupported auth, bearer-token-only, or already OAuth-authenticated states.
- After MCP settings change, show a restart/restart-extension action when required by the host.
- The restart action label should match the shell: desktop can say "Restart"; extension hosts should say "Restart extension."

MCP detail page behavior:

- Existing server title should include the server name, for example "Update {name} MCP."
- New server title should say "Connect to a custom MCP."
- Include a back action to return to the list.
- Include a docs link in the detail header.
- Show a loading overlay while save/uninstall is pending.
- Disable destructive uninstall while another mutation is pending.
- Disable save when required transport fields are empty.
- Disable save while the server has no generated key, while there is no editable config target, while save is pending, or while uninstall is pending.
- Required STDIO field: command.
- Required HTTP field: URL.
- Name edits should update the generated config key unless the server is editing an existing key.
- Generate config keys from the label by trimming, lowercasing, converting whitespace to underscores, replacing invalid characters, collapsing dashes, and adding numeric suffixes when needed.
- Placeholder copy should be concrete enough to teach format: MCP server name for name, `openai-dev-mcp serve-sqlite` for STDIO command, `~/code` for working directory, `https://mcp.example.com/mcp` for HTTP URL, and `MCP_BEARER_TOKEN` for bearer token env var.

MCP transport fields:

- STDIO fields: command, arguments array, environment variables record, environment-variable passthrough list, and working directory.
- HTTP fields: URL, bearer-token environment variable, literal HTTP headers, and environment-backed HTTP headers.
- Array/record fields need explicit add buttons such as "Add argument", "Add environment variable", "Add variable", "Add header", and "Add env header."
- Saving should trim passthrough env names and arguments, omit empty optional fields, and preserve header/env records as structured objects.
- Saving HTTP settings should omit empty bearer-token env vars and omit empty header records rather than persisting blank config.
- Saving STDIO settings should preserve base timeout/tool allow/deny settings while updating command, args, env, env var passthrough, and cwd.
- Existing installed servers should not switch transport in place if the backend cannot safely migrate them; show the uninstall-first notice instead of an enabled transport selector.

MCP save/uninstall behavior:

- Save should write to a structured key path such as `mcp_servers.{serverKey}` with replace semantics.
- Uninstall should write `null` to the same key path with replace semantics.
- Include file path and expected config version in the mutation to prevent stale overwrites.
- On save success, invalidate MCP settings, server lists, and auth/status queries affected by the changed server.
- On uninstall success, invalidate the same surfaces and clear the edit draft.
- On failure, log a safe target key and keep sensitive error details out of the normal UI.

Capability auth should feel like a first-class flow:

- If a server already has an authorization URL, choosing login should open it directly.
- If no URL exists, the app starts a login operation and stores the pending authorization URL once returned.
- Browser-based auth should dispatch to an external browser or trusted browser surface instead of burying OAuth in a small inline frame.
- Login failures should remove pending state and log the server name separately from sensitive error detail.
- Successful auth should update the capability row without requiring a full app restart.

MCP auth behavior:

- If auth status is not logged in and no pending URL exists, start a `login-mcp-server` operation.
- Store pending authorization URL by server name when the host returns it.
- Open the authorization URL in the browser immediately.
- If the user clicks authenticate again while a pending URL exists, reopen the same URL.
- If a login callback reports success, clear pending state and refresh MCP auth/list queries.
- If a login callback reports failure, clear only the pending state for that server.

The most important pattern is that capabilities are edited as structured resources. Avoid raw JSON as the primary UX when a small number of fields can explain the real decision. Raw config can exist as an advanced escape hatch, but the default path should preserve labels, descriptions, validation, disabled states, and undo/retry options.

Capability configuration should also connect back to chat-time visibility:

- If a tool is installed but disabled, the composer should not imply it is available.
- If a tool requires auth, the composer or command menu should surface that requirement at point of use.
- If a server is removed, old transcript events remain readable, but new invocations should not appear as selectable actions.
- If a capability is locked by organization policy, settings should show the lock reason and in-chat controls should show the derived limitation.

## Memory And Personalization UX

Memory is not a single toggle. A serious agent UI needs at least three separate concepts:

- Whether the product globally supports memory.
- Whether a new chat may use existing memories as context.
- Whether a chat may generate new memories later.
- Whether ambient screen or app context may be converted into memories.

Global memory settings should explain both collection and reuse. The user needs to know whether the system generates new memories from chats, retains them, consolidates them, and brings them into future chats.

The global memory page should include:

- A section header such as "Memory (experimental)" with a learn-more link.
- A top-level "Enable memories" switch.
- A description that covers both generation and future reuse.
- A loading or disabled state while config, feature flags, or reset mutations are pending.
- A privacy/safety switch that skips memory generation from tool-assisted chats.
- A reset action for deleting stored memories.
- A compact destructive confirmation dialog before reset.
- Separate cancel and destructive confirm buttons.
- Pending disabled/loading states while reset is running.
- Success and failure toasts after reset.

The "skip tool-assisted chats" control is important because agentic products often pull information from MCP tools, web search, browsers, files, calendars, email, and connected apps. Memory generation from those contexts has a different privacy profile from a normal text-only chat. The UI should name the condition directly instead of hiding it under generic personalization text.

Global memory persistence should behave like settings infrastructure, not an ad hoc preference:

- Treat global memory as enabled only when the memory feature is available and both `generate memories` and `use memories` config values are enabled.
- Enabling memories should update both the memory feature flag and the config booleans for generating and using memories.
- Disabling memories should also disable dependent ambient-memory features when they cannot function safely without memories, especially local screen-context capture.
- The skip-tool-assisted switch should be disabled while memory is off or while a related mutation is pending.
- The skip-tool-assisted switch should write a current structured config key and clear any older compatibility key that would conflict.
- Settings mutations should optimistically update the visible config, invalidate saved-config queries after settlement, and roll back on failure.
- Failure logging should keep the safe user-facing error separate from sensitive exception detail.
- Reset should call a dedicated reset operation for the selected host, not just flip the enable switch.

Chat-level memory controls should be available from the composer because memory policy is part of starting and steering a task. A slash command or composer menu entry works well when it opens a small dialog scoped to the current composition context.

The composer memory command should behave as a command, not a settings deep link:

- Command ID: stable, short, and searchable, such as `memories`.
- Title: "Memories".
- Icon: a memory/brain-like glyph.
- It should not require an empty composer; users may inspect or change memory policy while drafting.
- It should be hidden or disabled when the host/account does not support memories.
- The closed command description should summarize the active state.
- Selecting the command should open a feature-sized dialog and keep the composer context intact.

For new chats, the memory dialog should expose two independent switches:

- Use memories: allow existing memories to enter this chat's context.
- Generate memories: allow this chat to contribute to new memories later.

For a new chat, both switches can be local draft state. Toggling either one should update the pending composer start configuration without making a host call for a non-existent thread. This lets the user choose "use memories off, generate memories on" before the first prompt if that is the right privacy posture.

For existing chats, "use memories" should become read-only or disabled if the conversation has already started. Once a chat has begun, the context boundary has already been set; changing whether old memories were used would be misleading unless the system can fully re-run or fork the conversation.

"Generate memories" can remain editable on existing chats because it governs future memory extraction. When the user toggles it:

- Update local UI state immediately enough to feel responsive.
- Mark the switch pending while the host update runs.
- Roll back to the previous value on failure.
- Log the failure with sensitive error detail kept out of normal UI text.

The dialog itself should make scope impossible to miss:

- Dialog title: "Chat memories".
- New-chat subtitle: these switches apply to the chat started from this composer.
- Existing-chat subtitle: these switches apply to the current chat.
- "Use memories" description before a chat starts: existing memories may enter this chat's context.
- "Use memories" description after a chat starts: cannot be changed after conversation has started.
- "Generate memories" description: this chat may be used when creating new memories later.
- Switches need accessible labels that repeat the visible labels.
- The footer needs a simple "Done" button; this is a configuration dialog, not a wizard.

Memory summaries in menus should match the user's current scope:

- New chat summary: show both "Use on/off" and "generate on/off" state.
- Existing chat summary: show only "Generate on/off" state if use-state is immutable.
- Dialog subtitle should say whether switches apply to the chat started from this composer or the current chat.

Memory citations in assistant messages are a different surface from memory settings. Citations answer "why did this answer know that?" Settings answer "what may this product remember or reuse?" Both are necessary. A product that has memory settings without citations feels opaque; a product that has citations without controls feels unsafe.

Ambient memory features need an even stricter pattern. One mature implementation pattern is a screen-context feature under memory settings. The important HCI pattern is not the brand name; it is that screen observation is treated as a consented, inspectable, permission-gated extension of memory.

Ambient screen-context controls should include:

- A row label that identifies the feature as a research preview or similarly high-risk mode.
- A description that says it augments memories with screen context.
- A learn-more link next to the description.
- Visibility gating: show the row only in a local host context where the feature is enabled and the native sidecar is present.
- A disabled tooltip when memories are off, such as "Enable memories to use screen-context feature".
- A switch that is disabled while enable/disable/config/consent work is pending.
- A status summary shown only when the feature is enabled.
- A setup link when required OS permissions are missing.
- Polling or refetch behavior for native permission/process state so status does not go stale.
- Permission polling should refetch on mount, window focus, and in the background while setup is active; a one-second cadence is reasonable for setup dialogs.

The ambient-memory consent dialog should be more explicit than ordinary settings copy:

- Use a modal dialog before first enable.
- Make the title specific, such as "Enable screen-context feature research preview".
- Explain that screen context helps prompts like "finish what I was doing" or "update this dashboard" without overselling safety.
- List rate-limit cost because background image inputs can consume quota.
- List privacy risk because screen captures can include sensitive visible information.
- Say whether microphone or system audio is included.
- Warn against recording meetings or communications without consent.
- Tell users to pause the feature when viewing content they do not want remembered.
- List prompt-injection risk from screen content.
- Explain server processing and deletion for generated memories.
- Explain local temporary storage, memory storage, and whether local data is encrypted.
- Include a learn-more link.
- Provide ghost/cancel and primary/continue buttons, with the primary button loading while enablement runs.

Ambient setup should be a state machine rather than a dead-end preference:

- Query required OS permissions such as Screen Recording and Accessibility.
- Show "Checking", "Granted", "Not requested", "Denied", "Restricted", and "Unknown" as distinct states.
- Show process state separately as "Paused", "Starting", "Stopping", or "Running".
- Use positive color only when the process is running and required permissions are granted.
- If Screen Recording is denied, show a red status link that opens setup.
- If Screen Recording is granted but Accessibility is denied, show the running status plus an inline Accessibility setup link.
- Remember when setup completion is pending so the user can return to the right dialog.
- Include an "ask the agent" or guided setup route only if it carries a clear prefilled prompt and closes the setup state cleanly.
- When enabling fails, clear setup-completion pending state, keep the consent/setup UI recoverable, show a local error message, and log sensitive exception detail separately.

Native window-context shortcuts should be treated as point-of-use capture affordances:

- Gate the shortcut to the desktop platform where the host can implement it reliably; the product's native window-context shortcut is macOS-only.
- Provide a default that matches the platform idiom, such as double Command, but still make it inspectable and changeable through the same host-state path as other shortcuts.
- Use the same shortcut validation rules as global shortcuts before saving a configured value.
- Register bare-modifier shortcuts through the native monitor path with immediate-press behavior instead of pretending they are normal Electron accelerators.
- If the feature is disabled, unsupported, unconfigured, or running on the wrong platform, unregister the shortcut and report inactive state rather than leaving a dead hotkey in settings.
- On press, dispatch only to the currently focused agent window. If no window is focused or the focused window is destroyed, log a safe skipped reason and do nothing.
- The host event should be typed, such as `native-window-context-shortcut`, and should not include screen contents, window titles, local paths, or selected text.
- Registration failure should roll back to the previous shortcut and return the visible error to the settings row.
- If rollback registration also fails, log that as a host warning with sensitive error details separated from UI.
- Settings state should include supported, configured shortcut, and active registration so the row can distinguish Off, unsupported, configured-but-inactive, and active.
- The renderer should treat the shortcut as a request to begin an existing visible context flow, not as implicit consent to capture arbitrary screens.
- The shortcut should not bypass screen-context consent, OS permission checks, memory enablement, or pause/disable state.

Native window-context reliability should be visible in the same privacy surface:

- Register the host message type in the renderer's known-message switch so the event is accepted only as a typed signal, not as arbitrary IPC.
- Invalidate or refetch screen-context permission state when the app-server connection changes; sidecar and OS permission state can change outside the active settings page.
- Poll permission/process state while setup is active, including in the background, and refetch on mount and window focus.
- Keep setup-completion-pending state separate from the enabled switch so closing and reopening settings returns to the correct recovery dialog.
- The focused-window shortcut should only wake a visible context flow; if the user still needs consent or OS permissions, the next UI should be setup/permission state, not hidden capture.

Personalization controls should follow these rules:

- Keep irreversible operations behind confirmations.
- Keep privacy-affecting operations close to their explanation.
- Avoid vague labels like "smart suggestions" when the product searches project files or connected apps.
- Explain scope: global default, new chat, current chat, or organization-managed.
- Preserve accessibility labels on switches even when the visible label seems obvious.
- Never silently change the memory policy of a running chat.
- Treat ambient screen/app context as opt-in with consent, permission status, disable/pause affordances, and clear storage rules.

## Model, Reasoning, Speed, And Context Controls UX

Model and reasoning controls are not advanced settings. They are part of the live task contract and belong in the composer or an adjacent command surface.

The composer should expose these controls as separate concepts:

- Project or workspace selection.
- Model selection.
- Reasoning effort.
- Speed or service tier.
- Start mode, such as default versus plan.
- Personality or response style when the selected host/model supports it.
- Auto-context or IDE-context inclusion.
- Manual context compaction.
- Status and limits.
- Forking or worktree start actions when the current thread can branch.

The primary model control should be a compact composer-footer dropdown, not only a slash command. A good pattern is an "Intelligence" dropdown that shows the current model and reasoning effort in one trigger:

- Tooltip: "Select model".
- Trigger label: current model display name, with provider-specific prefixes stripped when space is tight.
- Accessory: current reasoning effort chip or icon.
- Loading state: shimmer plus "Loading model".
- Fast-mode marker when the selected model is currently accelerated.
- Disabled state while model settings are loading.
- Stable keyboard shortcut support and focus restoration after close.

The dropdown content should separate related choices without merging their meanings:

- Title: "Intelligence".
- Top section: reasoning effort options.
- Separator.
- Model submenu with a "Model" title.
- Optional "Other models" submenu for less prominent models.
- Optional speed submenu with "Standard" and "Fast".
- Bounded scroll regions for long reasoning/model lists so the menu remains attached to the composer.
- Auto-focus the selected reasoning row when reopening from keyboard so repeated adjustments are low-friction.
- Disable the model submenu when model loading failed or the model list is unavailable, rather than leaving inert rows.

Model rows should include:

- Display name rather than raw model ID when available.
- Description as tooltip or row subtext.
- Selected checkmark.
- Fast-mode icon only for models affected by the current fast mode.
- Fallback label such as "Custom" when config names a model outside the fetched list.

Selecting a model should:

- Log an explicit model-change event.
- Show a warning toast when changing models mid-conversation can degrade performance.
- Preserve the current reasoning effort only if the target model supports it.
- Fall back to the target model's default reasoning effort otherwise.
- Close the dropdown after the selection action starts or completes.
- Keep the visible closed control synchronized with the saved model settings.

Reasoning effort should be a first-class slash command or menu entry:

- Show the current effort as the command summary.
- List only efforts supported by the selected model.
- Mark the selected effort with a checkmark or equivalent selected state.
- Use human labels such as none, minimal, low, medium, high, and extra high.
- Log the change as a user-intended model-control event.
- Close the menu after the async update resolves.
- When model metadata is missing for a custom model, show the known effort set and clamp the selected value to a valid option instead of blanking the command.
- Disable the reasoning slash command while host auth/model data is unavailable and on host types where reasoning is controlled elsewhere, such as Copilot-style defaults.

Changing reasoning without respecting model support is bad HCI. If a target model does not support the user's current effort, fall back to that model's default effort or a compatible effort and make the result visible in the closed control.

Speed controls should be distinct from reasoning controls and appear in both the intelligence dropdown and the slash-command registry:

- Reasoning changes the depth of model work.
- Speed changes the service tier or inference speed.
- Speed can affect plan usage and should explicitly say when it applies across chats, subagents, and compaction.
- Standard should be described as default speed with normal usage.
- Fast should be described as faster inference with increased usage.
- Selected speed should have a checkmark.
- Speed rows should be disabled while service-tier settings are loading.
- If speed mode is already enabled, the same command should explain that selecting it will turn speed mode off or return to standard speed.
- If speed is unavailable for the current account or host, disable the command rather than showing a dead action.

Service-tier changes need their own mutation contract:

- Normalize raw service-tier values before comparing, displaying, or persisting them.
- Treat missing/null tier as standard in user-facing fallback copy and safe telemetry metadata.
- If the selected tier is already current, do not log a user-change event or show a fake saved state.
- If the tier change comes from an enterprise-default/system source, do not log it as a user-driven change.
- If the user changes tier before settings are fully loaded, show loading/pending state for the service-tier settings rather than letting the control look idle.
- Optimistically update the visible tier only after the local setter accepts the normalized value.
- On setter failure, keep the previous visible tier and show/log a failure path instead of claiming the change succeeded.
- Telemetry for service-tier changes should include previous tier, next tier, and source, but never prompt, transcript, file path, or workspace contents.
- Service-tier controls should refresh any dependent command labels and selected states after mutation so `/fast`, intelligence dropdown, and composer footer stay synchronized.

Model changes need optimistic UI with rollback:

- Cancel in-flight queries for the relevant model settings.
- Optimistically update local model and reasoning state.
- Persist either as a next-turn thread setting or as a default host/workspace setting depending on whether a conversation exists.
- Refresh model settings after save so the composer does not show stale state.
- On failure, restore the previous cached settings.
- Show a user-visible error, not only a console log.

Model settings persistence should distinguish three storage targets:

- Existing conversation with a next-turn override: call a thread-scoped update for the next turn.
- Copilot-style host default: store the provider-specific default model locally.
- Normal host/workspace default: write host default model and reasoning effort, then refresh the active config/model query.

Error copy should distinguish:

- Authentication/session expiry, with a sign-out/sign-in remedy.
- Config validation failure, with config-specific detail and a path to inspect config.
- Generic model update failure.

This distinction matters because users respond differently to "your session expired" versus "your config is invalid" versus "the app could not save." A single generic toast makes the control feel unreliable.

Project selection should also be a slash command or composer control:

- It should be enabled for new chats or contexts where project changes are safe.
- On Electron, enable it only before a local conversation exists; after a thread starts, project changes need fork or handoff semantics.
- Include a projectless row such as "None" with "Don't work in a project" copy.
- It should list projects with selected-state indicators.
- Project rows should include project label, path, and host display name when useful, plus icons that distinguish git repositories, worktrees, and remote projects.
- Include a disabled "No projects available" row when the project list is empty.
- It should preserve project choice into the new chat start payload.
- Selecting a local project should update the active workspace root in the host shell; selecting projectless should clear the active workspace root.
- It should not imply that an existing thread can safely move projects without fork or explicit migration.

Plan mode should be a normal mode toggle, not a separate product:

- Command ID should be stable, such as `plan-mode`.
- Title should be "Plan mode".
- Description should say "Turn plan mode on" or "Turn plan mode off" based on current state.
- The command should be enabled only after available modes load and plan mode is supported.
- Toggling off should return to default mode when default mode exists; otherwise it should clear the selected mode.
- A visible plan-mode indicator should also exist in the composer footer so users know the next submit will create or refine a plan.

Personality controls are another run-configuration surface, but they need model-awareness:

- Show a "Personality" command only when the host/account enables it.
- Offer a small finite set of named styles, such as Friendly and Pragmatic.
- Each style row needs a short behavioral description.
- Mark the selected personality.
- If the current model ignores personality, the command summary should say it does not apply to the current model.
- Changing personality during a conversation should add a synthetic transcript item so the timeline records the behavior change.

Auto-context controls should be small but explicit. Users need to know whether IDE context, selected files, open files, or ambient project context will be attached automatically. Auto-context should be toggleable from the composer because it changes what the agent sees on the next turn.

IDE context behavior should be concrete:

- Command title: "IDE context".
- Enabled only when the IDE context bridge is connected.
- Off-state description should say it will include current selection, open files, and other IDE context.
- On-state description should say it will turn IDE context off.
- Toggling should update the local composer state immediately.

Manual context compaction should be exposed as a command with narrow availability:

- Command title: "Compact".
- Description: compact this thread's context.
- Requires an empty composer so a draft is not accidentally submitted under changing context.
- Enabled only for an existing conversation.
- Disabled while a response is in progress.
- It should call a dedicated compact-thread operation, not simulate compaction by deleting transcript UI.
- The transcript should render distinct synthetic items for manual versus automatic compaction, with in-progress labels such as "Compacting context" and "Automatically compacting context".

Forking is also part of run configuration, but it must respect conversation state:

- Provide a `fork` slash command only where local forking is meaningful.
- Require an empty composer.
- Disable it while a response or compaction is in progress.
- Offer "Fork into local" or "Fork into same worktree" based on the current thread.
- Offer "Fork into new worktree" only when worktree launch is available, and disable that row with a git-repository requirement when needed.
- Close the command panel only after the selected fork action settles.

Command availability should be mode-aware:

- Cloud mode should suppress local-only model, reasoning, compact, auto-review, and fork commands when the backend path owns those choices.
- New-chat/projectless commands should exist only before a local conversation has started.
- Commands should carry dependency arrays or equivalent invalidation keys so labels, selected states, and enabled states refresh when the active host, model, service tier, project, or conversation changes.

The model-control mental model should be: "this is the run configuration for the agent's next action." Do not scatter it across profile settings, hidden preferences, and cryptic model IDs. Put the current values where the user is about to submit work.

## Run Location And Cloud Environment Selector UX

Where the agent will run is as important as which model will run. The composer should make the runtime destination visible at the point of submission instead of burying it in project settings.

The run-location control should support distinct modes:

- Work locally against the current local project and branch.
- Work in a remote host when the selected workspace is remote.
- Start in a new worktree when parallel local work is available.
- Send work to a cloud environment when cloud access and a git repository are available.

Expose these modes through both a composer footer dropdown and slash-command registry entries:

- `local`: work locally or in the selected remote host, depending on workspace state.
- `worktree`: start in a new worktree when worktrees are allowed and the feature is enabled.
- `cloud`: run in cloud when cloud access and git metadata are available.
- `cloud-environment`: select the cloud environment, enabled only while cloud mode is active.

None of these commands should require an empty composer. Runtime choice is draft metadata, not a message body, and users should be able to change it while drafting.

Each mode needs a label, icon, selected checkmark, tooltip, and disabled reason. The label should answer "where will this task execute?" The tooltip can answer "what state will it use?"

Local and remote labels should be context-aware:

- Local mode can say it will work on the current branch.
- Remote mode can name the remote host display name.
- If the branch cannot be detected, use a human fallback such as "your branch."
- If the path is available, expose it in a tooltip that can wrap long monospaced paths.
- The menu title should be "Start in" for a fresh task and "Continue in" when attached to a started task.
- The trigger tooltip should say it selects where to run the task.

Cloud mode should be capability-gated:

- Hide or disable cloud actions when the workspace is not a git repository.
- If cloud access is enabled, allow selecting "Cloud" from the run-location menu.
- If cloud access is not connected, show a "connect" action and a disabled send-to-cloud row.
- The disabled row should explain that an environment must be set up before tasks can be sent to cloud.
- Do not make the user guess whether the block is auth, access, repo state, or environment setup.

The cloud environment selector should exist both as a submenu from the run-location menu and as a compact adjacent composer control when cloud mode is active. Users should be able to change environments without reopening a settings page.

Cloud environment state needs careful data handling:

- Fetch environments only when cloud mode is relevant.
- Refetch environments when the run-location menu or adjacent environment selector opens and the current cloud list is missing.
- Merge recent/available environment sources and deduplicate by stable environment ID.
- If the current selected environment disappears, automatically fall back to the first available environment.
- If there are no environments and the zero-environment experiment/path is active, show a setup-via-web row instead of an empty dead list.
- In command-menu form, cap long result lists to a reasonable count such as 100 so typing stays responsive.
- Keep selected environment in local composer state until submit.

Environment selection needs these states:

- Search input with a clear placeholder.
- Loading state while environments are fetched.
- Error state when environments cannot be loaded.
- Empty state when no environments exist.
- No-results state when the search query filters everything out.
- Selected checkmark on the active environment.
- "Create new" or setup action that opens the environment settings surface.
- Zero-environment state that sends the user to web/environment setup.

Environment selector microcopy should be literal:

- Trigger tooltip: "Select a cloud environment".
- Dropdown title: "Select environment".
- Empty search/result message: "No environments found".
- Error message: "Error loading environments".
- Search placeholder: "Search environments".
- Setup row: "Set up an environment via web environment".
- Create row: "Create new".

Environment ordering should be useful, not arbitrary. Prefer:

- The currently selected environment first.
- Pinned or recently used environments before rarely used ones.
- Higher task-count or more active environments before dormant ones.
- Alphabetical fallback for stable scanning.

The run-location menu is also a good place for resource awareness:

- Show account/model rate-limit rows when rate-limit data is available.
- In local mode, a compact remaining-percent label can appear only when near a limit.
- In cloud mode, rate-limit information should stay visible because choosing cloud can affect quota.
- Suppress upgrade or upsell affordances when account state says they do not apply.

Worktree mode needs its own warning grammar. If the repository has submodules or other known worktree hazards, show a small warning icon next to the worktree label with a tooltip that names the specific risk. Keep the warning visible in both the menu row and the compact mode chip.

The compact trigger should adapt to the selected mode:

- Cloud mode: cloud icon plus "Cloud" in the desktop footer, with a separate adjacent environment selector when active.
- Extension cloud mode can combine the mode and environment into one label such as "Cloud - environment" when space or architecture makes a separate selector less useful.
- Worktree mode: worktree icon plus "New worktree" and any warning icon.
- Remote mode: remote icon plus "Remote".
- Local mode: local/worktree icon plus "Work locally" and optional remaining-rate percent.
- Always include a chevron when interactive.
- Show a noninteractive label-only chip for contexts where changing mode is not allowed but the current worktree identity still matters.
- Use a tooltip for long current workspace paths and keep the chip pointer-inert when it is label-only and no handoff action is available.

Run-location changes should be logged as user-intended runtime changes and should not silently mutate the current thread if the thread is already attached to a started task. When a current task is attached, the menu title should shift from "Start in" to "Continue in" or an equivalent continuation label.

If a thread can be moved between branch and worktree contexts, the run-location menu can include a handoff action:

- Label the action as handoff to branch or handoff to worktree depending on the current context.
- Disable it while a turn is in progress.
- If a handoff operation is already queued or running, reopen progress with a "View progress" affordance instead of starting a duplicate operation.
- Use spinner, warning, error, and normal arrow icons in the menu row so the control doubles as a status entry point.
- Show warning styling only when the operation has unseen terminal warning state; otherwise avoid alarming users about already-seen warnings.
- In label-only worktree mode, the same handoff action should remain available through the chip menu if a handoff is possible.

The clean-room rule is that runtime destination is a compositional control, not a hidden deployment detail. The user should know whether the next agent turn touches local files, remote files, a new worktree, or a cloud environment before pressing submit.
