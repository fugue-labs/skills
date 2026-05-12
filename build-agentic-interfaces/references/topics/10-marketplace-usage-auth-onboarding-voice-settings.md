# Tool Governance, Marketplace, Usage, Auth, Onboarding, Appearance, Voice, Settings Scope

## Browser And Computer Tool Governance UX

Browser and computer-use capabilities are special because they operate outside the text transcript. They can open sites, preserve cookies, use cached data, click in foreground apps, and touch account-bound surfaces. Their settings should feel like a safety console.

Browser-use governance should cover:

- Plugin availability and installation.
- A try-in-chat action that prefills the app/tool mention into a new or sidebar-started chat.
- Approval mode for opening websites.
- Separate approval mode for browser history access when the product supports it.
- Allowed domains that open without asking.
- Blocked domains that the agent will not open.
- Browsing-data controls for all data, cookies, site data, and cache.

The plugin install card should be compact and actionable:

- Loading placeholder while plugin metadata loads.
- Compact empty state when the browser plugin is unavailable.
- Install button with pending plugin ID.
- Installed status action when already installed.
- Open plugin details action.
- Try-in-chat action that starts a sidebar chat with a visible app mention prefilled.
- Required-app install/setup modal when the plugin needs additional app connections.

Browser plugin discovery should be deterministic:

- Look for browser-use, Chrome, and internal Chrome plugin candidates by plugin name or the plugin ID prefix before `@`.
- Prefer `openai-bundled` over `openai-curated`, and prefer curated over local when multiple candidates represent the same capability.
- Include internal Chrome only in internal builds; ordinary users should not see internal capability entries.
- Try-in-chat should prefill a visible app mention and start in the sidebar chat surface rather than immediately dispatching a hidden tool call.

Approval mode needs descriptive options:

- Always ask: ask before opening websites.
- Always allow: open websites without asking.
- Closed trigger shows the current mode.
- Selected menu item has a checkmark.
- Saving disables the menu.
- Save failure produces a visible error toast.

Browser history access should have its own approval row:

- Label it separately from website opening.
- Always ask means ask before accessing history.
- Always allow means access history without asking.
- Selecting the already-active option should be a no-op.
- Loading or saving should disable the trigger and menu items.

Allowed and blocked domain lists should behave like policy lists:

- Separate sections with separate titles and subtitles.
- Add button in the section header.
- Loading state while origins are fetched.
- Empty state for no allowed or blocked domains.
- Add dialog with domain input, placeholder, autofocus, cancel, and submit.
- Add submit disabled when the input is empty or save is pending.
- Duplicate or blank entries should be no-ops.
- Remove action per origin with accessible label.
- Remove confirmation dialog that explains the consequence of removing from allowed or blocked.
- Destructive remove button with pending state.
- Success and error toasts for add/remove.

Domain dialogs should reset cleanly:

- Closing the add dialog clears the input.
- Successful add clears the input and closes the dialog.
- Failed add keeps the dialog open for correction.
- Remove dialog stores the specific origin being removed.
- Cancel clears the pending origin without changing the list.
- While saving, remove buttons and dialog actions should be disabled except for the active destructive action's loading state.

The consequence text matters:

- Adding an allowed domain means the agent can open that URL without asking first.
- Adding a blocked domain means the agent will not open that URL.
- Removing from allowed means the agent will ask again.
- Removing from blocked means the agent may ask again.

Browser domain microcopy should be consequence-first:

- Allowed-domain section title: `Allowed domains`.
- Allowed-domain subtitle: `Domains that open without asking`.
- Blocked-domain section title: `Blocked domains`.
- Blocked-domain subtitle: `The agent will never open these sites`.
- Domain add button: `Add`.
- Add dialog placeholder: `example.com`.
- Domain input accessible label: `Domain`.
- Empty allowed list: `No allowed domains`.
- Empty blocked list: `No blocked domains`.
- Remove button accessible label should include the origin, for example `Remove {origin}`.
- Removing an allowed domain should say The agent will ask before opening this domain.
- Removing a blocked domain should say the app can ask again before opening this domain.

Browsing data controls should support both broad and narrow cleanup:

- Primary clear-all button.
- Disclosure button to show individual data types.
- Individual rows for cookies, site data, and cached files.
- Per-row loading state so clearing cookies does not make cache look like it is being cleared.
- Disable unrelated clear buttons while a clear operation is pending.
- Success and error toasts scoped to the exact data type.
- `aria-controls` and expanded/collapsed state for the disclosure.

Browsing-data pending state should be per data type:

- Clearing all should show loading only on the clear-all button.
- Clearing cookies should show loading only on the cookies row.
- Other cleanup buttons should disable while another cleanup runs.
- Individual data rows should use labels a user recognizes: Cookies, Site data, Cached images and files.

Browsing-data cleanup copy should distinguish data classes:

- Row label: `Browsing data`.
- Description: `Clear site data and cache from the in-app browser`.
- Primary action: `Clear all browsing data`.
- Disclosure labels should alternate between `Show individual browsing data options` and `Hide individual browsing data options`.
- Individual labels: `Cookies`, `Site data`, and `Cached images and files`.
- Individual actions: `Delete cookies`, `Delete site data`, and `Delete cached images and files`.
- Success toasts should distinguish all data, cookies, site data, and cache.
- Error toasts should distinguish all data, cookies, site data, and cache.

Browser-use runtime should be visible supervision, not invisible automation:

- Treat browser-use as an active controller of a specific conversation route, not as a global browser daemon.
- Capture the browser-use route when a turn starts controlling the browser, keyed by conversation ID and turn ID.
- Release that route when the turn completes so later browser state does not keep looking agent-controlled.
- If the route window disappears, report a scoped warning and fail the browser-use operation rather than silently opening a random browser panel.
- Opening a page for browser-use should prefer the owning conversation window; if the browser panel is hidden, open it through a typed browser-use source message.
- If the target conversation is not active in the window, open its browser panel without the normal user-facing animation so the control target is ready without distracting the current layout.
- When a browser-use turn is active, sync a browser-use active state into the sidebar so the panel can show that the agent, not the human, is steering.
- Include the active turn ID in that state; a stale cursor or active banner from a previous turn should disappear when the turn releases.
- Clearing active state should also clear the browser-use cursor.

Browser-use cursor feedback should be tied to real visibility:

- Render the browser-use cursor as a pointer-events-none overlay above the browser viewport so it never steals clicks from the webview or controls.
- Animate cursor movement only when the owner window is focused, the conversation is active, the browser panel is visible with bounds, and the current tab is a real web page.
- If those conditions are not true, show the cursor position without movement animation or hide it entirely; do not imply the user is watching an action they cannot see.
- Dispatch cursor-arrived acknowledgements with conversation ID, turn ID, and move sequence so the controller can coordinate visual movements without guessing.
- Scope cursor state by conversation so switching chats cannot leave a cursor overlay in the wrong browser panel.

Browser-use navigation policy should be enforced at runtime too:

- Settings allowed/blocked domains are not enough; the browser runtime should still activate a navigation restriction while the agent is controlling a page.
- Non-local navigation should be blocked by default unless the runtime setting explicitly allows non-local browser-use navigation.
- Blocked navigation should notify a listener with page key and URL so the UI can show an inspectable blocked state near the browser panel or tool call.
- The app should log safe routing identifiers separately from sensitive URL/error details.
- A blocked browser-use navigation should not crash the browser panel, clear the transcript, or convert into a generic tool failure with no browser context.
- Pending browser-use navigations should be tracked and cleared so a denied or redirected page cannot leave the agent waiting forever.

The native browser-use pipe is a security boundary:

- Use length-prefixed JSON-RPC style frames so partial socket reads cannot corrupt messages.
- Reject frames above a hard maximum size and close that socket.
- On startup, create a unique pipe/socket path and remove stale unused paths; if another live server owns the path, fail startup rather than sharing it.
- On macOS packaged builds that include peer authorization, authorize socket peers before accepting browser-use control messages.
- If peer authorization is missing when required, reject the socket and report a nonfatal diagnostic instead of accepting arbitrary local clients.
- Keep pipe paths, raw errors, and URLs in sensitive logs; safe logs should contain only reason, route IDs, window IDs, webContents IDs, and turn IDs.
- A native-pipe startup failure should be surfaced as a browser-use capability failure, not as a broken app shell.

Computer-use governance should cover:

- Plugin availability and installation.
- Try-in-chat action with a tool mention prefilled.
- Sound mode for foreground/background click feedback.
- Allowed apps list.
- Loading state for allowed apps.
- Load-error state for allowed apps.
- Empty state when no apps are always allowed.
- Removal flow for allowed apps.

Allowed-app queries should separate visibility from policy data:

- Visibility answers whether the allowed-app settings surface should exist at all.
- The read query answers which bundle identifiers or apps are currently always allowed.
- Visibility should use a shorter stale window than the allowed-app list because it controls whether entry points render.
- Both visibility and read queries should refetch when the window regains focus, since OS/app state can change outside the current settings panel.
- Removal should target the app's bundle identifier and keep loading/error feedback scoped to that row.

The computer-use plugin card should mirror browser-use:

- Loading placeholder while metadata loads.
- Compact empty state when the plugin is unavailable.
- Install button with pending state.
- Installed status action.
- Plugin details action.
- Try-in-chat action that starts a sidebar chat with a visible app mention prefilled.
- Required app setup modal when installation needs app connections.

Sound mode is not cosmetic. It is a supervision aid. If the agent can click foreground or background windows, audible feedback helps the user notice off-transcript action. The setting should be a dropdown with selected-state indicator and disabled/pending state while saving.

Sound mode should hide itself when the backend cannot read the setting. If a stored value is invalid or missing, fall back to the default sound mode rather than showing an unknown option. After saving, update the local query cache so the trigger changes immediately.

Computer-use settings should name the policy surface plainly:

- Plugin section title: `Plugin`.
- Allowed-apps section title: `Always-allowed apps`.
- Allowed-apps loading state: `Loading allowed apps`.
- Allowed-apps load error: `Unable to load allowed apps.`
- Empty allowed-apps state: `None yet`.
- Sound-mode options: `Play sounds for foreground clicks`, `Play sounds for foreground and background clicks`, and `Don't play sounds`.
- If the saved sound mode is unknown, fall back to foreground-click sounds rather than showing raw config.

Allowed-app removal should be conservative:

- Show app icon and display name when available.
- Remove action must have an accessible label.
- Confirmation title names the app.
- Confirmation subtitle explains the next computer-use session will ask again.
- Cancel and destructive remove actions are separate.
- Remove action shows loading while pending.
- Save errors produce visible feedback.

Allowed-app rows should show the app icon when available and a stable app display name. The remove button should use an aria label that names the app. The confirmation copy should explicitly say the next computer-use session will ask again, because the user is changing a future permission policy rather than stopping an active session.

Browser and computer-use settings must connect to transcript behavior:

- If a domain is blocked, a browser tool call should fail as an inspectable policy event, not vanish.
- If a domain requires approval, the transcript should show an approval card with the target origin.
- If an app is not allowed, the computer-use session should ask before acting.
- If the plugin is unavailable, command menus and composer mentions should show the unavailable state rather than silently omitting the capability.
- If the user tries the plugin in chat from settings, the composer should preserve the mention as visible context.

The broader HCI rule: non-text capabilities need persistent policy lists, per-use approval cards, inspectable failures, and cleanup controls. A chat transcript alone cannot make browser and computer control safe.

## Plugin, Skill, And Marketplace UX

Plugins and skills are not just settings entries. They are capability packages that change what the agent can see, call, and suggest. Their UI needs the same rigor as permission settings.

Plugin cards should expose:

- Loading state for the plugin list.
- Failed-load state with retry where possible.
- Installed versus not installed state.
- Enabled versus disabled state.
- Install action.
- Uninstall action.
- Toggle action for enabled state.
- Try-in-chat action.
- Details action.
- Accessible labels for toggles and action menus.
- Pending state for enable, disable, install, and uninstall.

Cards can use several action modes depending on density:

- Toggle mode: direct enable switch plus quiet uninstall button.
- Menu mode: action menu with enable, disable, and uninstall.
- Status mode: enabled/disabled status and try-in-chat.
- Install mode: install button for uninstalled plugins.

Card actions should protect the larger card click target:

- Toggle, menu, uninstall, and try actions should stop propagation so they do not accidentally open details.
- Quiet destructive actions can be hidden until hover or focus, while primary enable/disable state remains visible.
- Enablement switches should have explicit accessible labels and tooltips, not only color or position.
- Installed-but-disabled should show a status label and an enable action, not only a greyed card.
- Updating and uninstalling should disable conflicting actions and show loading where the action was started.
- Try-in-chat should be treated as an execution affordance, so it should only be available when the plugin is installed and enabled.

The important HCI point is that a plugin card should never leave the user guessing whether the plugin is merely installed, actually enabled, waiting for setup, blocked by admin, or unavailable.

Plugin detail pages should provide more than marketing copy:

- Loading state.
- Failed-load state with error description when available.
- Missing-plugin state when marketplace metadata cannot be loaded.
- Deep-link state when the plugin is not available in the user's current marketplaces.
- Header with logo or fallback icon, display name, summary text, and action cluster.
- Primary install/remove/enable/try controls.
- Copy-link action with a short copied confirmation state.
- Description section.
- Information section with category, developer, website, privacy policy, and terms.
- Includes section listing bundled apps, skills, and MCP servers.
- Disabled-by-admin badges on included app rows.
- MCP server rows with enable/disable toggle and settings/setup action.
- Prompt examples or default prompts when the plugin supplies them.
- Disabled prompt examples when install is blocked, with tooltip explaining the blocked reason.
- Copy-link should be a compact icon action with tooltip and `aria-label`; after success it should flip to a copied/check state, then reset after a short dwell such as two seconds.
- For uninstalled plugins, the primary action should be "Add" or "Adding" with admin-disabled and connector-unavailable variants in the same button position.
- For installed plugins, the destructive remove action and the constructive action should stay side by side: if the plugin is enabled, the constructive action is "Try in chat"; if disabled, it becomes "Enable".
- Remove should disable while enablement is updating; enable/try should disable while removal is pending.
- Connector-unavailable blocked installs should still show the action surface, but with a tooltip that says the app is unavailable instead of implying a permissions failure.

The includes section is central to clean HCI. A plugin is often a bundle of multiple things. Users need to know if installing it adds apps, skills, MCP servers, auth surfaces, or all of the above.

Plugin detail routes should reject ambiguous query state:

- Build detail links from the plugin's stable ID plus host/source metadata, not from visible card text.
- Accept a direct plugin-ID route only when the route parameter is valid.
- Support marketplace detail queries that include either a local marketplace path or a remote marketplace name, but not both.
- Require `pluginName` when a marketplace path or remote marketplace name is present.
- Reject `pluginName` when no marketplace or remote marketplace is present.
- Trim `hostId` and convert blank host IDs to null.
- Treat the route source as `manage` only when the source query exactly requests management; unknown source strings should not create new modes.
- Render missing/deep-link states for valid-but-unavailable plugins, and route-repair or no-op invalid query combinations instead of showing the wrong plugin.

MCP entries need special resolution rules:

- A plugin-declared MCP server may correspond to an already installed app.
- A plugin-declared MCP server may correspond to an existing MCP config entry.
- Matching should normalize connector/MCP prefixes, whitespace, hyphens, and underscores.
- Installed configured servers should show their current enabled state.
- Missing configured servers should show setup affordances instead of pretending they are disabled.
- Settings buttons should distinguish "open existing settings" from "set up this server".

Plugin installation should be a modal flow with capability disclosure:

- Title changes between "install" and "finish setup" depending on whether app connections are required.
- Developer attribution appears near the title.
- About section explains what the plugin is.
- Capabilities are shown as chips or compact labels.
- Includes section groups apps, skills, and MCP servers.
- If install-time app auth is required, shift the modal toward auth and data-disclosure controls instead of only showing about/capabilities copy.
- Show disclosure blurbs from the required apps when available.
- Show app-personalization toggles when the app exposes them.
- Personalization toggles should be per app, use explicit labels, and default from the app metadata or a conservative no-personalization fallback.
- Required apps section appears after install if the plugin needs app connections.
- Required app rows show logo/fallback icon, name, description, status, and connect button.
- Connect button status can be pending, launching, waiting for callback, connected, or opened link.
- OAuth/browser fallback should be explicit and recoverable.

Required app setup should behave like a resumable checklist:

- Pending apps show a primary "Connect" action.
- Launching and waiting-for-callback apps show loading and an "Opened link" state.
- Connected apps show "Connected" and no longer behave like pending work.
- Required app rows should be reconciled against the live app list on every refresh: if the app is now accessible, mark connected even if the install flow still held a pending status.
- If the external callback is no longer pending, a waiting app should reset to pending rather than stay stuck.
- If marketplace app metadata has a fresher name, description, logo, or install URL than the original install session, prefer the live metadata in the row.
- Direct connections should mark the row connected immediately, toast success, and refresh the app list.
- OAuth-started connections should store enough return context to resume the plugin-install modal after the browser callback.
- Browser-fallback and failed connections should reset the row to pending and keep the user in the setup flow.
- A single auth-on-install app can be launched automatically after plugin installation, but multi-app setup should leave the user in the checklist so they choose the next connection deliberately.

Post-install behavior matters:

- If no app auth is required or auth happens on use, close the modal and show installed success.
- If app auth is required on install, keep the modal open and transition to required app setup.
- If a plugin supplies composer prefill, preserve that prefill after install or required-app setup completes.
- Refresh plugin/app lists after install and after auth setup.
- If list refresh fails after install, show a partial-success error: installed, but refresh failed.
- If install fails, show a visible install-failed error and reset pending state.
- While installation is pending, closing the install modal should be blocked or ignored.
- Opening another plugin install flow should be blocked while the current install is pending.

Admin and connector availability must be visible:

- Disabled-by-admin is not the same as failed install.
- Connector unavailable is not the same as not installed.
- A disabled-by-admin install button should be disabled with clear label or tooltip.
- Connector-unavailable should read like "app unavailable", not like a permissions error.
- Try-in-chat should be unavailable until the plugin is enabled.

Skill cards should mirror plugin cards:

- Skill enabled and disabled status.
- Enable/disable action.
- Uninstall action where supported.
- Open/details actions.
- Try-in-chat or try-in-thread action.
- Pending state for update/uninstall.
- Failure to update skill state shown as a visible error.
- More-actions menu in compact cards with Open and Details.
- Open action disabled for hosts where opening local skill files is not possible.
- Preview/details modal with skill title, description, body, and footer actions.
- Footer uninstall action shown only when removal is supported.
- Try-in-thread disabled while the skill is disabled or its enabled state is updating.
- Uninstall success and failure should use visible toasts and refresh recommended-skill queries.
- The hover/focus more-actions menu can be invisible by default, but it must become keyboard reachable on focus and expose the same Open and Details actions as mouse hover.
- Toggle clicks must stop propagation so the card does not open the preview while the user is only changing enabled state.
- Details should remain available even when Open is disabled for a non-local host, because reading the skill contract is still useful when the local file cannot be opened.

Uninstall/remove confirmation should be precise:

- Plugin card uninstall can say the plugin is uninstalled but bundled apps remain.
- Detail page remove can say the plugin is removed from the product while bundled apps remain installed.
- Buttons should distinguish cancel, uninstall, and remove from product.
- Destructive action should show loading while pending.

For agent products, marketplaces also need management UI:

- Loading marketplaces state.
- Failed marketplace load state with retry.
- Partial-load banner when only some marketplaces fail.
- Partial-load banner should show the first few failed marketplace paths and then summarize the remaining count.
- Retry action for partial-load failures.
- Empty marketplace state.
- Marketplace rows with display name, plugin count, and path when present.
- Upgrade marketplace action.
- Remove marketplace action.
- Upgrade-all action from the page action menu.
- Pending state per marketplace.
- Search and browse filters should include a marketplace dropdown with an accessible "choose marketplace" label.
- Upgrade disabled reason for built-in marketplaces: upgraded by the product.
- Upgrade disabled reason for workspace marketplaces: managed by the workspace.
- Upgrade disabled reason for local/non-Git marketplaces: only Git marketplaces can be upgraded.
- Remove disabled reason for built-in marketplaces: cannot remove built-ins.
- Remove disabled reason for workspace marketplaces: managed by the workspace.
- While one marketplace is upgrading or being removed, disable conflicting marketplace actions.
- Removal should open a confirmation dialog naming the marketplace.
- Removal copy should explain that plugins from that marketplace disappear until the marketplace is added again.
- Marketplace upgrade/remove should surface success and failure toasts, including partial failure for upgrade-all.

The clean-room lesson is to show capability provenance. A user should be able to answer: where did this tool come from, who developed it, what did it add, is it enabled, what auth is still required, and how do I remove it?

## Usage, Credits, And Billing UX

Usage settings are agent HCI because limits directly affect whether a user can submit work, choose a model, continue a long-running run, or use fast mode. Treat usage as operational state, not an account footer.

Usage settings should handle access and fetch states:

- Hidden when not applicable to the account.
- Checking-subscription loading state.
- Loading usage settings state.
- Load error state.
- Retry action that refetches every required usage query.
- Keep existing settings visible when a refetch fails but cached data is still available.
- Show full loading/error rows only when the needed data is absent.
- Retry should refetch both credit/auto-reload configuration and live rate-limit status.

Usage-limit rows in settings should be more explicit than compact composer status:

- Render a General usage limits section when core/default rate-limit rows exist.
- Render separate model-specific usage sections when the product exposes a named model cap that users need to understand.
- Each row should label the window in plain product language, for example "5 hour usage limit" or "Weekly usage limit", even if the underlying normalization selected the bucket algorithmically.
- Show reset metadata as "Resets {time}" when known.
- Use a native progress element with an accessible "Usage remaining" label, not just a colored div.
- Pair the progress bar with a right-aligned percent-left label using tabular numbers so changing percentages do not jitter the row.
- Clamp progress values from 0 to 100 before rendering; impossible backend percentages should not break the meter.

Credit rows should include:

- Credit remaining title.
- Fallback when credit remaining is unavailable.
- Unlimited-credit state.
- Description explaining when credit is used.
- Documentation link.
- Purchase action.
- Credit values should be whole-number formatted and should not expose distracting fractional precision.
- Purchase should be a first-class action on the credit row, not buried inside auto-reload settings.
- Credit counts and currency amounts are different display domains: credit counts can be floored and whole-number formatted, while payment estimates should use the billing currency's resolved fraction digits.
- Purchase actions should open the exact credit-modal usage URL in an external tab/window with `noopener,noreferrer`, just like other billing exits.

Auto-reload credit should be a separate row:

- Show active status when enabled.
- Settings button opens a dialog.
- Dialog title is accessible to screen readers.
- Dialog explains that the payment method will be charged automatically when minimum balance is reached.
- Minimum balance input.
- Target balance input.
- Minimum and target credit inputs should be numeric fields with `inputMode=numeric`, whole-number validation, tabular-number styling, and explicit aria labels.
- Field-specific helper text.
- Field-specific validation errors.
- Field errors should appear after blur or submit, not while the user is halfway through typing a number.
- Estimated minimum purchase amount when pricing is available.
- Loading-price fallback while pricing is fetched.
- Price-estimate loading should be an accessible inline status so screen-reader users know the amount is still being resolved.
- Turn on, save, cancel, and turn off actions depending on current state.
- Pending state for enable, update, disable, save, and payment management.
- Payment-management pending state should be separate from enable/update/disable pending state; opening the customer portal is not the same mutation as saving auto-reload thresholds.
- Default draft values can be conservative thresholds such as minimum 125 and target 250 when the server has no prior state.
- Draft state should be separate from server state so cancel reliably discards edits.
- Save intent should be derived as enable, update, disable, or none.
- Save should be enabled only when there are changes, validation passes, and no save mutation is pending.
- The dialog should not close while a save mutation is pending.
- Closing the dialog should clear transient initial-top-up failure state.

Auto-reload draft and server state should stay separate:

- Normalize typed values by trimming before comparing or saving.
- Treat the server state as the source of truth for whether the dialog starts in enabled mode.
- When the server has no values, initialize the draft with conservative defaults, such as minimum balance `125` and target balance `250`.
- Compute `hasChanges` from enabled state plus normalized threshold/target strings.
- Derive save intent as `enable`, `update`, `disable`, or `none`; do not infer intent inside the button click handler.
- Submit `enable` and `update` through the form submit path so validation, immediate top-up checks, and payment-failure recovery stay identical.
- Run `disable` through a separate "Turn off" action only when auto-reload is currently enabled on the server.
- Save payloads should contain normalized `recharge_threshold` and `recharge_target` strings, not raw input text.
- Disable the settings trigger while any enable/update/disable mutation is pending so the user cannot open a second money-moving flow mid-save.
- Use `shouldIgnoreClickOutside` or equivalent while saving; outside click should not close a dialog whose mutation may charge a payment method.

Validation should be specific:

- Missing minimum balance.
- Minimum balance must be a whole number.
- Minimum balance below allowed threshold.
- Missing target balance.
- Target balance must be a whole number.
- Target balance too close to minimum balance.
- Errors should appear after blur or submit, not immediately while the user is typing the first value.
- Target balance should be at least the configured minimum increment above the minimum balance.
- Price estimates should be hidden until both numeric fields parse cleanly.
- Inputs should use numeric keyboard hints, such as `inputMode=numeric` and a digit pattern, but still validate strings because pasted content can violate the hint.
- Minimum balance must be at least 125 credits.
- Target balance must be at least 125 credits above minimum balance.
- Field footer tone should switch to error only for actual validation errors; helper and estimate copy should remain secondary.

Auto-reload has a money-moving edge case: enabling or updating can trigger an immediate one-time purchase. That requires an inline notice before the user confirms. The notice should state the estimated cost and credit count.

Auto-reload needs two different estimates:

- The normal target-balance helper can estimate the minimum purchase created by the target/minimum gap.
- The immediate-purchase warning should estimate the purchase needed to bring the current credit balance up to the target balance.
- If pricing is still loading, expose a small "loading price" state with an accessible label instead of showing a blank or stale estimate.
- If the current balance is already above the minimum, do not show an immediate-purchase warning.
- If the backend reports an immediate top-up failure after enable/update, keep the dialog open and show the payment failure inline instead of pretending settings were saved cleanly.
- Initial top-up failure should preserve the user's draft thresholds and enabled state, because the next likely action is payment repair and retry, not retyping money-moving values.
- Use distinct banner tones: a normal informational banner before a possible charge, and an error banner only after the backend reports that the initial charge failed.

Payment failures should be actionable:

- Show inline error when initial top-up fails.
- If the amount is known, include the estimated amount.
- Provide action links to update payment method or purchase credit directly.
- Disable or visually mute payment-link actions while the payment settings flow is pending.
- Show failure to open payment settings as a visible error.
- Manage-payment failures should use a toast because they are outside the form validation model.
- Enable, update, and disable should each have distinct success and failure toasts.
- Manage-payment should request the customer portal URL from the backend, then open it externally with `noopener,noreferrer`.
- Direct credit purchase should open the usage settings web URL with a credit-modal query, not an opaque billing homepage.
- The inline failure copy should offer both "update payment method" and "purchase credit directly" so a blocked auto-reload does not trap the user in one recovery path.
- Inline payment-management links should prevent default navigation, suppress duplicate portal opens while pending, and expose `aria-disabled` when visually muted.
- If the customer-portal URL fetch succeeds, open the returned URL directly; if it fails, keep the dialog context intact and report the failure through toast instead of replacing form errors.

Usage limits should be rendered as readable resource rows:

- Separate general usage limits from model-specific usage limits.
- Rows for short-window and weekly limits.
- Reset time when known.
- Progress indicator for remaining usage.
- Percent-left label with tabular number alignment.
- Accessible label for progress bars.
- Omit the whole limits section if no usable rate-limit rows exist.
- Label a row as a short-window limit when the window is under one day, and weekly when it is at least one day.
- Clamp displayed remaining percentage to the 0-100 range.
- Show reset copy only when the reset timestamp exists.
- Keep model-specific limits in their own section so users do not confuse global runway with one model's runway.

This mirrors the composer status menu but belongs in settings because users need both live operational status and account-level planning. The composer answers "can I do this now?" Usage settings answer "what is my runway?"

## Profile, Account, And Auth Switching UX

The account/profile menu is not only an avatar menu. In an agentic app it is where identity, quota, provider authentication, settings, and sign-out risk converge.

Profile menu identity should include:

- Email row when available.
- Account display name.
- Personal account label.
- Default account fallback label.
- Profile image when available.
- Fallback avatar when the profile image fails to load.
- Copy user ID action on identity row.
- Copied-user-ID success toast.
- Failed-copy-user-ID error toast.
- Disabled-looking identity rows can still be click targets for safe utility actions such as copying the user ID.
- Profile image errors should be remembered for that URL so the menu does not repeatedly flash a broken image.
- Account-info fetches should be gated to account-provider auth and should fall back to the plan captured at login when live account info is unavailable.
- Workspace accounts should use the workspace display name when available; otherwise use a stable default account label.
- Use a wider panel-style menu in the desktop shell and a normal wide menu in non-desktop shells, because the profile menu can contain identity, account, settings, limits, and destructive actions at once.
- Treat the disabled email/account rows as readable identity rows, but allow the email wrapper to copy a stable user ID when that action is available.
- Render a separator only when identity/auth rows exist, so unauthenticated or error states do not produce orphan divider lines.

Authentication state should be visible:

- Logged in with API key.
- Logged in with Amazon Bedrock.
- Logged in with Copilot.
- Use primary provider account action.
- Use Copilot account action.
- Sign in with account-provider action when logged out or provider auth is available.
- Auth-switch actions should close the menu, persist the provider preference, and route into the login flow.
- API-key, Bedrock, and Copilot rows should be disabled status rows, not clickable fake actions.
- "Use primary provider account" should appear when the current auth method is not the primary provider but a usable primary-provider auth state exists.
- "Use Copilot account" should appear only when Copilot auth is available and is not already the active auth method.
- Switching to account provider should clear the persisted "use Copilot if available" preference before selecting the account provider auth method.
- Switching to Copilot should set the persisted "use Copilot if available" preference before selecting Copilot auth.
- Sign-in should route to the login flow only when auth is required and no account-provider auth is already available.
- If both an primary-provider switch and Copilot switch are theoretically possible, show the primary-provider switch first and suppress the alternate row until state changes; provider switching should present one clear next identity, not a checklist.
- Close the profile menu before changing provider preference or auth method so the menu does not visually outlive the identity it was describing.

Auth bootstrap should avoid flicker and duplicate account calls:

- Start in a loading state only while a host-backed auth source exists.
- Cache the inflight `getAccount` promise per host connection so concurrent components do not race the same account lookup.
- Clear that cache in a finally path after the account lookup resolves or rejects.
- On Windows desktop startup, use a short fallback timeout for auth loading so a stuck native auth probe does not blank the app indefinitely.
- Treat account lookup failure as "auth required" with no email, no plan, and no active auth method rather than showing stale identity.
- Listen for host auth-status callbacks and refresh account state after each callback.
- If a callback reports no auth method after a previously authenticated state, run the logout cleanup path so provider preferences and routes do not disagree.
- Derive the active auth method from account type plus persisted preference: API key maps to API-key auth, ChatGPT maps to account-provider auth, Amazon Bedrock maps to Bedrock, and Copilot can override only when Copilot is available and the user preference allows it.
- Copilot availability should be considered only for the local host; remote hosts should not inherit local Copilot state accidentally.
- The profile menu should expose provider switching from this derived state, not from scattered booleans in each row.

Account actions should include:

- Upgrade for higher limits when applicable.
- Settings.
- Workspace settings for workspace accounts.
- Keyboard shortcuts where the host supports opening them from the profile surface.
- Compact rate-limit panel in the profile menu when account limits are relevant.
- Upgrade should be eligibility-gated, such as free or low-tier account states, not shown unconditionally.
- If a personal free/entry account also has a workspace account available, prefer account/workspace switching over a blind upgrade push.
- Upgrade copy should match the plan: free/entry plans can say "Upgrade to Plus", Plus can say "Upgrade to Pro", Pro Lite can say "Upgrade for more usage", and organization-managed plans should point to an admin instead of self-serve billing.
- Workspace settings should appear only for signed-in workspace accounts and open externally when the workspace settings live outside the app.
- Desktop/Electron settings can route inside the app; extension-host settings can dispatch to the host settings surface.
- Keyboard-shortcut actions should close the profile menu before opening the host shortcut surface.
- Compact rate limits should be separated from identity/actions and should suppress upsell affordances when policy says to suppress them.
- Omit the compact limits panel entirely when there are no meaningful limit windows to show.
- The compact limits panel should show a heading, remaining-percent summary, optional plan-specific upgrade/admin row, model-specific limit labels with normalized model names, primary and secondary windows, reset copy when known, and a learn-more row.
- Do not fetch live account-plan data for non-account-provider auth; fall back to the login-time plan so API-key, Bedrock, and Copilot states do not create stale account calls.
- Internal settings navigation from the profile menu should carry the current workspace-root state when a local conversation has one, so settings pages that depend on workspace context can open already scoped.
- Workspace settings should close the menu and open the external workspace settings URL, not try to fake that page inside the app shell.
- Keyboard shortcuts in extension shells should dispatch to the host shortcut surface; desktop shells can route to the in-app settings page.

Logout must be a confirmation dialog:

- Log out menu item.
- Confirmation title.
- Subtitle explaining that the user must sign in again to keep using the app.
- Cancel action.
- Destructive confirm action.
- Submit behavior should prevent accidental dismissal from skipping the confirmation.
- Opening logout should close the profile menu first, then show the confirmation.
- Confirm should clear auth-provider preferences that would otherwise silently reselect the old provider.
- Confirm should run the logout command for the active host and route back to login.
- The confirmation should be a real form submit so Enter and button activation behave consistently.

Design rule: do not scatter account state across unrelated places. The composer/status menu can show operational limits, settings can show billing details, and the profile menu should connect identity, provider, limits, settings, and logout in one predictable place.

## Onboarding And Authentication UX

First-run UI should feel like a real app shell, not a web page dropped into a desktop frame.

Onboarding shell rules:

- Use a fixed full-window shell.
- Keep selection disabled where text selection would feel accidental.
- Show a draggable title/header on desktop platforms that need it.
- Hide the header on platforms where it would conflict with native window chrome.
- Center the active onboarding panel.
- Support full-bleed onboarding pages for rich first-run surfaces.
- Represent checklist-like choices as real lists and list items.
- On desktop, non-full-bleed pages should reserve the toolbar/header area and center content in the remaining viewport.
- Full-bleed pages should take the whole viewport and opt out of the centered panel wrapper.
- Windows-style window chrome can suppress the custom draggable title header.
- Choice lists should use `role=list` and each option should use `role=listitem`.
- Long choice lists should live in a bounded scroll panel, around a compact 240px height, so setup choices do not push Continue/Skip actions below the visible onboarding panel.
- Option rows should be labels tied to their checkbox/control when possible, so the whole row is an accessible click target.
- Option rows need leading content, label, description, trailing content, and left/right control placement variants.
- Long option labels, descriptions, and trailing metadata should truncate instead of wrapping into adjacent controls.

The login surface should offer account paths as separate modes:

- Continue with account-provider sign-in.
- Cancel sign-in while provider sign-in is in progress.
- Enter API key as an alternate path.
- API key mode has a labeled input, placeholder, autofocus, and continue button.
- API key continue is disabled while the field is blank or sign-in is pending.
- API key mode keeps a secondary action to return/cancel.
- Account-provider mode should not show the API key form until requested.
- When account-provider sign-in is pending, the primary button should change to cancel sign-in.
- While account-provider sign-in is pending, hide the API-key entry action to avoid competing auth paths.
- API-key emptiness should be checked after trimming whitespace.
- API-key submit should show loading on the continue button while pending.
- API-key mode should autofocus the input because the user explicitly chose that mode.

The logged-out route should be a focused desktop screen:

- Use a fixed full-window page with the app title centered above the auth controls.
- Keep the auth column narrow enough for desktop and compact windows, roughly a small-dialog width rather than a marketing layout.
- Decorative background animation should be pointer-inert and visually masked so it does not compete with the buttons.
- Show ChatGPT sign-in as the primary action unless a persisted or server-provided Copilot-first preference makes Copilot primary.
- Keep ChatGPT and Copilot sign-in as separate buttons; do not hide which account system owns the session.
- While ChatGPT sign-in is pending, change the primary label to "Cancel Sign-in" and wire it to abort the pending controller.
- Hide alternate auth entry points while a provider sign-in is pending so the user has one obvious escape path.
- On successful ChatGPT, Copilot, or API-key auth, set the auth method first and then route to first-run setup.
- On failure, show a warning toast that includes the raw error message when available.

Device-code sign-in should behave like a temporary subflow:

- Put device-code sign-in behind an explicit More options disclosure when it is feature-enabled.
- Animate the disclosure by height/opacity and mark the hidden contents `aria-hidden`.
- When device-code sign-in starts, open the verification URL in the browser and replace the button cluster with a focused device-code panel.
- Show instructions, a large monospace code, Open browser, and Cancel.
- Allow the code panel itself to copy the code on click, Enter, or Space.
- Show copied state for a short duration and success/failure toasts for clipboard operations.
- Disable Open browser until a verification URL exists.
- Cancel should abort the pending controller and return to the normal auth choices.

API-key login should be honest about capability loss:

- Preload the API key from environment/config when available, but do not overwrite a user-typed draft.
- When the user opens API-key mode, seed the field from that default only if the field is still empty.
- Select the input text on focus so pasted replacement is easy.
- Provide a "Get API Key" external link with an external-link icon.
- Include a small disclaimer that cloud tasks are disabled with API-key auth.
- Disable OK while the trimmed value is empty or login is already pending.
- Keep Cancel available and reset pending/API-key mode state without logging in.

Onboarding state should be durable:

- Last completed onboarding target.
- Projectless onboarding completed marker.
- Welcome pending marker.
- First-new-thread promo hide state.
- Plugin checklist active state.
- Primary runtime install requested and ready states.
- Workspace experiment assignment.
- Workspace auto-launch applied state.
- Welcome role-selection state.
- Default welcome state can preserve empty intents/roles, personalized suggestions enabled, and no selected work mode.
- Debug or override state should be separate from user-facing completion state.
- Time-based eligibility checks should use stored timestamps, not transient render state.

The controller should route onboarding based on target and host:

- Login onboarding.
- Welcome onboarding.
- Workspace onboarding.
- Projectless or playground skip paths.
- Remote host exclusions when workspace onboarding does not apply.
- Experiment arm and assignment captured as state, not inferred each render.
- Non-Electron windows or unrelated onboarding targets should fall back to the control path.
- Experiment assignment should be created once and then reused instead of re-randomized on every render.
- Workspace onboarding auto-launch should be skipped while workspace roots are loading.
- Workspace onboarding auto-launch should be skipped when persisted roots already exist.
- Workspace onboarding auto-launch should be skipped after it has already been applied.
- Workspace onboarding auto-launch should be skipped for remote hosts.
- Auto-launch behavior should be represented as explicit actions such as open picker/create default, skip to playground, or none.

Good onboarding in an agentic desktop app must set up the working context, not just authenticate the user. The account choice, workspace choice, runtime readiness, and initial project mode all affect what the agent can do on the first real prompt.

## Welcome Intent And Workspace Selection UX

The welcome flow should tune the first-session experience without becoming a marketing questionnaire. Each answer should map to product behavior, personalization, or context setup.

Welcome intent selection should use card/list options:

- Title asks what the agent can help with.
- Subtitle frames the choice as what the user wants to work on first.
- Intent choices can include coding, design, project management, inbox management, calendar organization, documents, data analysis, and something else.
- Each option has an icon or compact visual cue.
- Keep the intent grid compact and balanced, such as a two-column card grid, so every category reads as a peer rather than one option looking primary by layout accident.
- Continue action.
- Skip action.
- Pending state when importing or continuing.
- Intent choices should be multi-select when the app can personalize across multiple work categories.
- Selected intent cards should use pressed/selected state, not only a color shift.
- Continue may be available with zero selected intents only if the follow-on state has explicit defaults; otherwise disable it until at least one intent is selected.
- Skipping should still produce a coherent default state rather than leaving welcome state empty.
- If a later import step exists, continue should preserve the selected welcome state before entering import.

Work-mode selection should be explicit:

- Ask how technical the agent should feel.
- Offer a coding/technical mode with more technical responses and code detail.
- Offer an everyday-work mode with less technical detail.
- Make the selected mode visually clear.
- Continue action.
- Explain that the choice can be changed later in settings.
- Treat work mode as a radio group with one selected value.
- Disable continue until a work mode is selected and no continue operation is pending.
- Infer a useful work mode from role selection when the role flow is used, but still keep the derived value explicit in stored state.
- Engineering, data-science, and default technical roles can map to coding mode; other roles can map to everyday-work mode.
- Work mode should update actual product defaults, not only onboarding copy. Coding mode can keep the detailed technical thread view, while everyday-work mode can choose a less technical detail level and slightly smaller default sans/code font sizes.
- Technical/coding mode can expose stronger permission-mode choices such as approval and full-access modes; everyday-work mode should not imply those controls if the product wants a simpler first-run posture.

Personalized suggestions should be opt-in and inspectable:

- Enable personalized suggestions title.
- Toggle or checkbox labeled around suggested personalized tasks.
- Copy explains that suggestions come from searching project files and connected apps.
- About-personalized-suggestions affordance.
- Accessible label for the toggle.
- The text label itself can be a button with `aria-pressed`, paired with a switch for clear mouse and keyboard behavior.
- The info affordance should have its own accessible label and tooltip copy, not rely on the nearby title.
- Keep this setting next to the intent/role decision because it changes how the app uses selected project and connected-app context.
- If personalized suggestions are enabled on continue, persist the setting, trigger an initial ambient-suggestions refresh, and invalidate suggestion queries asynchronously.
- Suggestion refresh failure should be logged diagnostically without blocking onboarding completion or stranding the user on the welcome page.

Role or work-type selection should be structured:

- Ask what type of work the user does.
- Explain that the choice customizes the agent to the way the user works.
- Options include engineering, product, finance, marketing, sales, operations, data science, design, student, and something else.
- Continue and skip actions.
- Role choices can be multi-select.
- Selected roles should show a checkmark and `aria-pressed`.
- Continue should default to a stable generic role if nothing is selected.
- Empty role selection should be normalized to a stable default sentinel before completion, so later settings and prompts never have to infer from an empty array.
- Skip should set personalized suggestions off and use a stable generic/default role.
- The role screen can branch into an external-agent import step when an import source is available.
- Import step should offer continue and skip; continue has an importing state and must not double-submit.
- Import continue should be single-flight: if import is already pending or the preserved welcome state is missing, it should no-op rather than starting a second import.
- Import events should not mutate the user's selected role/work-mode state after the import step begins.
- Import skip should complete onboarding with the preserved selected role/work-mode state and without invoking the import operation.
- Welcome telemetry should capture step, selected option, selected roles, selected work mode, user/workspace identifiers when available, and experiment arm, but not raw prompt text or imported file contents.
- Continue should clear stale remote-project selection and reset onboarding/runtime markers in one transaction, so the first real composer state does not inherit a remote or workspace target from the pre-onboarding shell.
- Skip should store an explicit default role/work-mode and turn personalized suggestions off; it should not leave preference fields null and force later surfaces to guess.

Workspace selection is the first high-stakes permission decision:

- Title asks the user to select a project.
- Subtitle states that the agent can edit files and run commands in selected folders.
- Add project action.
- Existing-folder path and start-from-scratch path when local.
- Remote-host flow should use add project directly and hide local skip/start-from-scratch affordances that do not apply.
- Loading projects state.
- Available projects list with aria label.
- Select-all checkbox.
- Per-project checkbox rows.
- Path-existence check that hides missing local roots.
- Empty state telling the user to add a project to continue.
- Continue button disabled until at least one project is selected or while loading.
- Skip action for local onboarding.
- Continue-to-playground variant when the experiment uses a playground path.
- Pending labels for opening playground or creating a new project.
- Inline error when creating a new project fails.
- Treat loading as an aggregate over workspace-root config, recent conversations, git-origin mapping, agent app home lookup, and path-existence checks; do not enable continue while any of those can still change the candidate set.
- Workspace options should merge persisted workspace roots, inferred recent local conversation roots, roots picked during the current onboarding flow, and repository-origin de-duplicated candidates.
- Recent conversation roots should include ordinary local conversations and pending worktree source/start paths, but exclude remote conversations.
- When a recent path belongs under the product's own home/worktree area, prefer the matching repository root from git-origin metadata so the user sees the real project boundary.
- Sort and dedupe workspace roots so repeated tasks do not produce repeated rows.
- Display labels should prefer configured workspace labels and fall back to a readable basename/path label.
- Select-all must support checked, unchecked, and indeterminate state.
- Disable the whole list during loading instead of letting rows flicker independently.
- Per-row path-existence checks should hide missing local paths but should be skipped on remote hosts.
- Path-existence checks can use optimistic placeholder data for the row's path to avoid flashing a known-good row away while the query loads.
- Add-project from onboarding should clear prior skip/create errors before opening the picker.
- External project-picker callbacks should add the picked root, select it, and update selected/total counts.
- Root-pick callbacks should count the newly picked root even before it appears in the existing option list, so telemetry and visible selection counts do not lag behind the user's action.
- Selection telemetry should distinguish `toggle_root` from `select_all` and include checked state, selected count, total count, experiment arm, and account/user identifiers when available.
- Continue should mark onboarding complete, persist roots, set active workspace root to the first selected root, clear active remote project ID, route home, and focus the composer.
- If workspace roots already exist, continuing should append selected roots to the existing configured roots rather than replacing them silently.
- Auto-navigation should be guarded so it only fires once and only when loading has finished.
- If inferred roots exist but persisted roots do not, auto-continue can select those inferred roots exactly once after loading completes; it should log that the navigation was automatic.
- If the experiment arm skips to a playground/default project, dispatch the host-level create/open request once, mark auto-launch applied, disable the skip button while pending, and leave any failure inline on the skip row.
- Skip/create success should record the same onboarding completion markers as a selected-root continue; skip/create failure must not mark onboarding complete.

Adding projects should dispatch to the right setup path:

- Local add-project opens the OS/project picker.
- Remote add-project opens the remote project creation flow with host ID.
- Setting active project should update active workspace roots.
- Skip should clear active workspace roots when the user intentionally starts projectless.
- Local add-project can be a dropdown that separates "use existing folder" from "start from scratch".
- On remote hosts, add-project should be a direct action because local folder picking does not apply.
- Skip/start-from-scratch should dispatch a host-level operation and listen for a success/error result message.
- Unknown skip/create errors need a stable fallback message.

Remote project setup should be a real dialog, not a text-only prompt:

- Support two modes: choosing a remote folder path for a caller, and saving a standalone remote project into the sidebar.
- The pick-folder mode should title itself around choosing a folder path and confirm with "Use folder."
- The standalone setup mode should title itself around adding a remote project and confirm with "Add project."
- The subtitle should name the selected host when picking a folder, and should explain remote-host plus folder selection when saving a project.
- When no remote host is connected, show setup copy that says to set up a remote host first, disable the remote selector, and surface a warning notice.
- The remote-host selector should show the selected host's color/icon, display name, secondary host detail, selected checkmark, and a bounded scroll list.
- Switching remote hosts should clear the selected path and initial directory path so a folder from one host is not accidentally saved against another.
- The folder path picker should be scoped to the selected remote host and should not render as active when no host is selected.
- Normalize and trim the selected remote path before validation and saving.
- Submit blockers should be explicit: no connected remote, selected remote unavailable, missing/invalid folder path, and remote project already mapped.
- Missing/invalid folder path should use danger tone; no connected remote and unavailable selected host can use warning tone.
- A remote-project conflict notice should name both the remote host and the existing project that already owns that remote path.
- Pick-folder mode should dispatch a picked workspace-root result and close, not write a sidebar project.
- Standalone setup should create a new remote project record with stable ID, host ID, normalized path, and derived label, prepend it to the remote project list and project order, and optionally set it active.
- Save failures should keep the dialog open, log sensitive host/path/error details separately, and show a plain "Failed to save project" toast.

The local add-project dropdown should be tiny and decisive:

- Use the shared dropdown menu primitive, not a custom popover.
- First option: start from scratch, with a plus/new-project icon.
- Second option: use an existing folder, with a folder/project icon.
- Additional children can be appended after those two rows when a surface needs more actions.
- Keep the menu width at the normal menu size; this is a binary routing decision, not a setup form.
- Track open state through the caller when the surrounding setup surface needs to close or reset errors.
- The labels should be verbs that describe what happens, not implementation terms such as "create root."

Workspace-root import should be a first-class desktop handoff:

- Dragging or opening a folder with the app should add a workspace root, not become a composer attachment.
- Files dropped through the OS project-open path should be ignored or rejected as non-projects; only directories become roots.
- If multiple directories arrive in one OS batch, resolve each path, dedupe absolute paths, add any new roots, and make the last valid directory active.
- Buffer OS `open-file`/project-open events that arrive before the window/root handler is ready, then replay them once the app can update state.
- Serialize OS folder-open batches so a second batch arriving while the first is still being resolved is processed afterward, not dropped or interleaved into a half-updated root list.
- Existing roots should not be duplicated, but dropping an existing root can still make it active and focus the composer.
- Root option persistence and active-root persistence are separate state writes; do not infer one from the other after startup.
- Broadcast root-option updates, per-root additions, and active-root changes as distinct host messages so every open window, compact view, and settings page can refresh.
- After an import succeeds, show or raise the primary window, navigate to the home/new-chat route, and include a fresh focus nonce so the composer receives focus even if the route did not visibly change.
- Convert paths into the renderer's expected local/WSL format before sending picked-root or added-root messages.
- Local picker mode should support directory selection and directory creation, plus hidden-file visibility when the platform preference says hidden files are visible.
- A pick-only root flow should return the resolved root to the requesting renderer without silently adding it to the global root list.
- Remote add-project should not try to open a local file picker; it should send a host-scoped request that opens the remote project creation flow with display name, host ID, and requested active-state behavior.
- Start-from-scratch should sanitize the proposed project name, create a unique folder in a predictable user-visible area, initialize git when possible, and treat git-init failure as a warning rather than discarding the newly created folder.
- Failed stat/resolve operations should not create empty roots; diagnostics can include sensitive local errors in separated logs, but UI and telemetry should use safe operation names and recovery copy.
- Route-state, composer cwd, visible project dropdown, active workspace roots, and persisted root options should agree after every import path.

This is one of the most important agentic HCI lessons: project selection is capability grant, context setting, and safety boundary in one UI. It needs clearer copy than ordinary onboarding.

## Appearance, Language, And Input Preferences UX

Agentic apps are long-duration work environments. Appearance and input preferences are not decoration; they affect fatigue, accessibility, and error rate.

Language selection should work like a searchable picker:

- Row label and description.
- Closed trigger shows selected language or auto-detect.
- Menu includes a search input.
- Auto-detect appears as a first-class option.
- Language list shows local language name and localized label when different.
- Selected option has a checkmark.
- Selection is disabled while loading/saving.
- Selection logs the surface and chosen language for telemetry.
- Omit the row entirely if the language-override feature is not enabled.
- Sort language options by their native display label.
- Search should match both the native language label and the label localized into the current UI language.
- Auto-detect should write a null/empty override, not a magic string that can drift from defaults.
- When selecting a language equivalent to the baseline/default locale, normalize it to the baseline code instead of saving an alias.
- Failed writes should fail quietly or visibly without leaving the menu in a half-selected state.

Theme selection should be segmented:

- Light.
- Dark.
- System.
- Icons plus text labels.
- Description explains system matching.
- Loading state prevents duplicate writes.
- Each segment needs its own accessible label, not only visible text inside a composite control.
- When the stored theme has not loaded, default the selected display to system so the row does not look unset.

Theme state should also drive shell chrome:

- If the native titlebar can be tinted, derive the tint from the active theme's accent-color background.
- Choose the dark accent background when the resolved theme is dark, otherwise choose the light accent background.
- If the active theme does not provide a variant-specific background, fall back to the other variant's accent background.
- If titlebar tinting is disabled or no accent color is available, remove the titlebar tint variable instead of leaving a stale color.
- Theme command rows and settings rows should both write the same semantic appearance setting so keyboard and mouse paths cannot diverge.
- Theme-preset previews should use the same accent, ink, and surface model as the full appearance editor, not unrelated decorative swatches.

Pointer-cursor preference is a real accessibility preference. If hover affordances are too subtle, pointer cursors make interactive elements easier to discover. Represent it as a simple toggle with description and aria label.

Pointer-cursor state should default off unless explicitly enabled. The toggle should be disabled while the setting is loading, and writes should update the stored global setting rather than relying on CSS-only local state.

Follow-up behavior should be configurable because it changes the meaning of typing while the agent runs:

- Queue mode sends the follow-up later.
- Steer mode interrupts or guides the current run.
- The setting description should name the one-message invert shortcut.
- Use a segmented control so the default mental model is visible.
- Segment labels should be short, but the description must include the keyboard shortcut that temporarily inverts the current behavior.
- Store the setting as a semantic mode such as queue or steer, not as a boolean where the meaning is easy to reverse later.

Code-review delivery should also be configurable:

- Inline review tries to start `/review` in the current chat when possible.
- Detached review launches a separate review chat.
- Segment labels should be short: inline and detached.
- Description should explain the consequence, not implementation details.
- Default to inline when the setting is absent.
- Disable duplicate writes while the current value is loading.

Font sizing needs separate controls:

- UI font size affects app chrome and chat text.
- Code font size affects code blocks, diffs, and file viewers.
- Numeric inputs should have min, max, and step.
- Commit on blur and Enter.
- Reset invalid numeric entry to the current value.
- Show units next to the input.
- Use right-aligned numeric text for stable scanning.
- UI font-size controls can be desktop-only when the host controls UI scaling elsewhere.
- UI font size should use a narrower safe range, such as 11-16 px.
- Code font size can use a wider safe range, such as 8-24 px.
- After a valid edit, normalize the visible input value to the parsed number so stray text does not remain.
- Do not save when the parsed value equals the current stored value.

Mac-specific font smoothing should be a platform-gated toggle. It should not appear on platforms where it does not apply.

GPU/compositor diagnostics should be isolation toggles, not normal appearance preferences:

- Gate these controls behind an explicit debug or experimental surface.
- Default every diagnostic toggle off.
- Include separate toggles for disabling backdrop blur, disabling CSS motion, disabling scroll fade masks, disabling scroll fade mask animation, and forcing an opaque renderer background.
- Apply changes immediately so the user or developer can isolate rendering artifacts without restarting.
- Make the copy clear that these are temporary compositor-isolation controls, not aesthetic theme choices.
- Keep them out of ordinary theme export/import flows so a debug workaround does not become part of a shared design theme.

Power management belongs in settings for long-running agents:

- Prevent sleep while running should be visible on platforms that support it.
- Description should say it keeps the computer awake while a chat is running.
- Disable while the setting is loading.
- Hide prevent-sleep on unsupported platforms, including hosts where the app cannot control the operating system.
- Default prevent-sleep off when no setting is stored.

Enter-to-send behavior is an input safety preference:

- Provide a toggle for requiring the platform modifier plus Enter to send multiline prompts.
- The label should include the current platform modifier symbol.
- The description should explain that multiline prompts need modifier+Enter only when enabled.
- Update optimistically so the composer behavior changes immediately.
- Roll back the local state if saving the setting fails.

General preference rule: put input and appearance controls where users can understand their behavioral consequence. Do not hide "send behavior", "follow-up behavior", or "review delivery" under vague personalization.

## Theme Sharing And Notification Preferences UX

Appearance preferences become more useful when they are portable and recoverable. If the app supports custom themes, the theme editor should expose both editing controls and share/import feedback.

Custom theme controls should include:

- Variant-specific section title.
- Header controls for Import, Copy theme, and code-theme selection.
- Header controls that wrap on narrow viewports instead of compressing labels.
- Import action disabled while the theme is loading or saving.
- Copy-theme action disabled while the theme is loading or saving.
- Code-theme picker with a variant-specific aria label.
- Accent, surface, and text/ink color controls.
- Color controls with role-specific aria labels and no ambiguous unlabeled swatches.
- UI font input with a variant-specific aria label and placeholder fallback.
- Code font input only when code surfaces are enabled.
- Code font input hidden, not disabled, when code surfaces are unavailable.
- Translucent-sidebar toggle modeled as the inverse of the stored opaque-window setting.
- Translucent-sidebar aria label that includes the variant name.
- Contrast slider with a variant-specific aria label.
- Disabled state while theme data is loading or the theme write is in progress.

Theme sharing should be explicit:

- Copy-theme action serializes the current variant into a share string and writes it to the clipboard.
- Copy success toast names the variant.
- Copy failure toast names the variant and does not otherwise mutate the editor.
- Import dialog with both a screen-reader heading and visible title.
- Import dialog uses normal dialog sizing and does not need descriptive helper text when the input label is precise.
- Import text input with a variant-specific aria label.
- Example share string placeholder generated from the current theme.
- Autofocus when the dialog opens.
- Monospaced input styling so encoded theme strings are scannable.
- Spellcheck disabled for the share string.
- Import button disabled when settings are loading/saving or the string fails validation.
- Import submission trims whitespace before validation.
- Empty strings are treated as invalid imports.
- Cancel action closes the dialog.
- Closing the dialog clears the draft import string.
- Successful import closes the dialog, clears the draft string, and shows a variant-specific success toast.
- Failed import shows a variant-specific failure toast while preserving the open dialog and draft string for correction.

Notification preferences are supervision controls, not noise preferences:

- Notifications group is shown only in the Electron desktop shell.
- Notifications group header.
- Turn-completion notification row.
- Turn-completion mode defaults to only when unfocused when no stored value exists.
- Turn-completion modes: never, only when unfocused, always.
- Current mode shown in the trigger.
- Current mode label truncates in the trigger instead of widening the row.
- Selected mode indicated in the menu with a trailing check icon.
- Turn-completion menu uses a wide menu content width and aligns to the row end.
- Menu items have aria labels.
- Turn-completion trigger and menu items are disabled while the turn-mode setting is loading.
- Selecting the current or another mode writes the stored turn-mode key, but the write handler is guarded while loading.
- Permission-notification toggle.
- Permission-notification toggle defaults to on when no stored value exists.
- Permission-notification toggle is disabled only while its own setting is loading.
- Question-notification toggle.
- Question-notification toggle defaults to on when no stored value exists.
- Question-notification toggle is disabled only while its own setting is loading.
- Permission notification copy says alerts are shown when notification permissions are required.
- Question notification copy says alerts are shown when input is needed to continue.
- Toggle aria labels match the visible row labels.
- Loading state should not collapse the rows; it only disables the affected control.

The core rule: notifications should map to human supervision moments. Completion, blocked permissions, and required input are different events and deserve separate controls.

## Dictation And Voice Input UX

Voice input is a recovery-sensitive feature. Users dictate because they want speed, but they need strong safeguards when text fails to land in the target field.

Dictation settings should include:

- Dictation group shown only in the Electron desktop shell.
- Dictation group hidden when the host reports dictation is unsupported.
- Dictation group header.
- Hold-to-dictate hotkey.
- Toggle dictation hotkey.
- Dictation dictionary.
- Recent dictations.
- Query dictation hotkey state only when the desktop shell can answer it.

Hotkey rows should distinguish interaction model:

- Hold-to-dictate row appears before toggle dictation.
- Toggle hotkey: press once anywhere on desktop to dictate, press again to stop.
- Hold hotkey: hold anywhere on desktop to dictate where the cursor is.
- Current shortcut display in a fixed-width, right-aligned label.
- "Off" state when no shortcut is configured.
- Set action when no hotkey exists.
- Change action when a hotkey exists.
- Clear action when a hotkey exists.
- Pending state while saving.
- Inline error text when capture or save fails.
- Successful updates replace the cached hotkey state and invalidate the hotkey query.
- Clear writes a null hotkey through the same save path as Set and Change.

Hotkey capture should behave like a focused mini-mode:

- Read-only capture input with "Press shortcut" prompt.
- Autofocus.
- Escape cancels capture.
- Blur cancels capture.
- Cancel button prevents blur races.
- Repeated keydown ignored.
- Platform-specific capture handling for macOS function keys and modifier timing.
- Capture input has distinct aria label for hold versus toggle mode.
- Capture start clears any prior row error.
- Capture uses a generation counter so late async macOS capture results cannot overwrite a newer capture or canceled state.
- Capture prevents default and stops propagation so the shortcut does not leak into the composer, page, or browser shell while being recorded.

Native shortcut validation should be strict before persistence:

- Empty shortcut values should mean Off only when the user intentionally clears; capture should not save an accidental blank string.
- A normal global shortcut should have exactly one non-modifier key.
- A normal global shortcut should include Cmd/Ctrl or Alt, not only Shift plus a key.
- If a shortcut uses a bare modifier key, treat it as a platform-specific native monitor path, not as an ordinary Electron accelerator.
- Bare-modifier shortcuts should be allowed only where the host has a native monitor and permission story; unsupported bare modifiers should fail with inline copy.
- macOS bare-modifier monitoring can expose down/up events, permission-denied state, immediate-press mode, release-trigger mode, and release-watching for hold gestures.
- Unsupported platforms should hide or disable global shortcut features rather than accepting a shortcut that can never fire.
- Registration failure should roll the configured shortcut back to the previous value and return the host error to the settings row.
- Changing a registered shortcut should unregister the old handle only after the new handle is registered, so a failed change does not leave the feature half-configured.
- Deactivating the feature should unregister shortcuts, close or hide transient windows, stop active capture/recording, clear release watchers, and release native locks.
- User-facing validation messages should describe the interaction rule, not expose the native implementation detail.

The dictation dictionary should be an expandable editor:

- Disclosure button with `aria-expanded`.
- Disclosure chevron rotates when open.
- Opening or closing resets local unsaved dictionary draft state.
- Label and description explain that entries are words or phrases dictation should recognize.
- Entries are editable inputs.
- First entry autofocuses when opened.
- Empty fallback row exists when no entries are saved.
- Entry input has an aria label.
- Entry placeholders cycle through example terms when available.
- Enter inserts a new entry below and focuses it.
- Enter insertion suppresses the blur save from the previous row so adding a row does not prematurely overwrite the draft.
- Blur persists trimmed, non-empty entries and drops empty entries.
- Remove-entry button per row.
- Remove-entry persists immediately by saving the remaining trimmed entries.
- Remove disabled when the only row is empty.
- Add-entry button with dashed/secondary visual treatment.
- Add-entry appends a local empty row; persistence happens through blur/remove/save behavior rather than a surprising immediate write.
- Dictionary list should cap its visible height and scroll internally.

Recent dictations should be a recovery panel:

- Empty title and description explain that recent dictations appear there if text does not land where expected.
- Keep a bounded recent list; A mature implementation can show the first four non-empty history entries.
- Filter empty dictation history entries before rendering.
- Each row shows a compact timestamp with an ISO `dateTime` value.
- Transcript text wraps whitespace and clamps to a few lines.
- Provide copy action per dictation.
- Copy action has both tooltip and aria label.
- Copy action is disabled while the copy-history mutation is pending.
- Copy feedback should be visible and should not remove the recovery row.

Composer dictation should behave like an input mode, not like an unrelated recorder:

- Dictation is enabled only when the composer input is visible and the execution host supports dictation.
- Global host dictation should be handled only when the editor view has focus.
- Starting dictation can fail with a specific toast generated from the dictation error type.
- Transcription failure uses a separate toast path from startup failure.
- Unsupported-device failure uses explicit "not available on this device" copy.
- If the composer input becomes hidden while dictating, stop dictation and insert the captured text rather than dropping it.
- While dictating or transcribing, the footer should switch to a voice layout with waveform/progress feedback.
- The dictation button is disabled whenever realtime voice is not inactive.
- Retry dictation appears only when the dictation hook reports a retryable state.
- Sent dictation can either insert text into the composer or send it, but the result should be represented as ordinary composer intent, not as a hidden side channel.

The composer footer should enforce voice/text exclusivity:

- While realtime voice is active, starting, or stopping, replace the normal footer with the realtime footer rather than showing duplicate send, dictation, and voice controls.
- While dictation is active, replace the normal footer with the dictation waveform/transcribing footer and keep a direct stop action visible.
- Disable the dictation button whenever realtime voice is not inactive; a user should never wonder whether the microphone belongs to dictation or realtime.
- Only turn the primary submit button into "Start realtime voice" when the draft is empty, no ordinary response is in progress, and realtime can start on either the current thread or a new realtime conversation.
- If the realtime session is active and the user has typed text, keep a normal send action inside the realtime footer so speech collaboration does not block precise text submission.
- Submit/queue/steer tooltips should continue to show the active keyboard shortcut grid while a response is in progress, but voice-start tooltips should stay simple and not mention queueing.
- Measure available footer width and collapse secondary controls into overflow before they collide with dictation, submit, or voice buttons.

Dictation errors should map to user remedies:

- Transcription 429/API-limit responses should show the API-provided message when parseable and should not offer retry.
- Transcription network errors should say to check the connection and can offer retry.
- Generic transcription errors should say audio could not be transcribed and can offer retry.
- Microphone permission denial should say to allow microphone access and should not offer retry inside the same failed state.
- Missing microphone/device-not-found errors should say to connect a microphone.
- Microphone already in use or unreadable errors should say to close other apps using the microphone.
- Unsupported browser/device errors should say dictation is not available on this device.
- Startup errors without a more specific cause should say unable to start dictation and should not pretend a retry will fix permissions.
- The product should distinguish retryable transcription failures from non-retryable device/permission failures in both the toast and the overlay.

Global dictation needs a compact recovery overlay:

- Use a separate lightweight window or route for global dictation so it can follow the desktop focus rather than the current app page.
- Request microphone permission before calling `getUserMedia`.
- Capture mono audio and start waveform capture only after a stream exists.
- Track a session ID through start, stop, completed, failed, dismissed, and layout messages.
- Use `MediaRecorder` chunks and stop all stream tracks in a finally path.
- Reset waveform capture and display whenever recording ends or startup fails.
- Treat empty chunks or very short recordings as an empty successful completion instead of surfacing a scary error.
- Keep cached audio only for transcription retry; do not offer retry for startup or microphone failures.
- Distinguish `starting`, `listening`, `transcribing`, and `error` states.
- The listening mini-window should be a compact rounded pill with a waveform canvas and screen-reader "Listening" status.
- The transcribing state should replace the waveform with a spinner and screen-reader "Transcribing" status.
- The error state should expand to fit a short truncated error message, optional retry button, and dismiss button.
- Retry and dismiss buttons need icon sizing, cursor-interaction/no-drag classes, hover/focus states, and accessible labels.
- Use `aria-live="polite"` and an explicit waveform aria label so the floating UI is perceivable without stealing focus.
- Make the mini-window draggable except while the user is actively interacting with recording/error controls.
- Dispatch an error layout when transcription fails and return to compact layout on retry.

Global dictation ownership should be host-driven:

- Support only platforms where the host can register the shortcut and paste the result safely; The product can support the global dictation runtime on macOS and Windows.
- Hold-to-dictate and toggle-dictation shortcuts must be different.
- Apply a one-owner lifecycle lock so two running app instances cannot both capture the same global dictation gesture.
- If a focused agent window can accept in-app dictation, send an in-app start request and wait briefly for acknowledgement before falling back to the floating overlay.
- The global dictation overlay should be focusable false, always on top, shown inactive, and positioned near the current display's bottom center so it gives feedback without stealing the target app's insertion point.
- Hold mode should stop on release. If the shortcut registration API does not provide release events, start a host release watcher and stop recording when the watcher reports release, exits, or loses permission.
- Toggle mode should stop only when the same toggle shortcut fires again or when the user dismisses/errors out.
- Every start, stop, failed, completed, history-record, layout, and dismiss message should carry a session ID so stale messages from an older recording cannot mutate the current overlay.
- Startup/recording failures should close or hide the overlay and clear the active session; transcription failures should keep an error overlay with retry only when cached audio exists.
- Successful transcripts should be trimmed, added to bounded history, and pasted with a trailing space so dictated text can continue naturally in ordinary fields.
- The paste path should preserve the previous clipboard contents, temporarily write the dictated text, invoke the OS paste action, then restore the clipboard only if the temporary text is still present.
- macOS paste needs Accessibility permission; Windows can use a scripted SendKeys path; unsupported OSes should surface a failure and keep the text recoverable in recent dictations.
- Recent dictation history should persist outside renderer memory so paste failures, target-focus mistakes, and app reloads still leave the text copyable.
- Copying a history row should be a direct clipboard action with success/failure feedback, not a resend or hidden paste attempt.

This is the same principle as generated artifacts and terminal output: the product should never make transient agent-related text unrecoverable.

## Realtime Voice Collaboration UX

Realtime voice is not the same feature as dictation. Dictation captures text. Realtime collaboration creates a live speech session that must stay coherent with the visible thread.

Realtime availability should be feature-gated and kill-switchable:

- Show realtime controls only when the product feature gate is enabled.
- Respect a global/debug disable setting as a hard off switch.
- Treat the kill switch as unavailable capability, not as a runtime error.
- If realtime is hidden by gating, the ordinary text composer should remain fully usable and should not show a broken voice affordance.

Realtime collaboration should model modes explicitly:

- Dictation mode when the active realtime thread is visible, the app is focused, and the right panel is not full-width.
- Pairing mode when the user may be working in another app surface or full-width panel.
- Voice-only mode when the user relies on speech as the primary interface.
- App-provided mode instructions should be injected out-of-band and not treated as user text.
- Mode changes should be sent only when the collaboration key changes.
- Mode instructions should tell the voice surface to speak as the same assistant, not as a separate realtime model.
- Dictation mode should bias toward silence after the visible agent response unless the user asks for speech or silence would be confusing.
- Pairing mode should use short spoken receipts and point back to the thread for dense code, diffs, tables, and long results.
- Voice-only mode can be more conversational while still keeping long artifacts in the durable thread.
- Control instructions should escape special characters before injection.
- Context-injection deduplication should be by slot, version, and mode, with rollback if append fails.

Session lifecycle should be explicit:

- Inactive.
- Starting.
- Active.
- Stopping.
- Requested-stop flag.
- Session generation counter.
- Current realtime conversation ID.
- Manager reference.
- Cleanup on app unmount.
- Only one realtime conversation should own the realtime manager at a time.
- Stale start attempts should be ignored using a request counter.
- Stop while still starting should clean up local state and discard an empty conversation without waiting for a full remote session.
- Failed stop should restore the previous phase when the user-requested stop did not complete.

Realtime startup should handle browser/platform prerequisites:

- WebRTC availability check.
- Microphone permission request through the host.
- `getUserMedia` audio stream acquisition.
- Peer connection creation.
- Hidden autoplay audio output element.
- Data channel for realtime events.
- SDP offer creation.
- Failure cleanup that stops tracks and discards empty conversations.
- Hidden audio output should autoplay, stay hidden, and recover playback when unmuted.
- Local microphone tracks should be stopped on every cleanup path.
- Text-only output modality should start with output audio muted.
- SDP answer failure should stop local session state and tell the backend to close the realtime session.

Realtime controls should include:

- Start.
- Stop.
- Output audio mute.
- Input microphone mute.
- Mute toggle rollback when backend sync fails.
- Context injection for collaboration instructions.
- Text-only output modality that mutes output audio while preserving text responses.
- Primary submit button can become Start realtime voice when the draft is empty, no response is in progress, and realtime is available.
- Existing-thread start should start realtime on that conversation.
- New-thread start should create a dedicated realtime conversation, set a readable title, then navigate/start realtime.
- New realtime conversation creation should preserve project/workspace roots, service tier, collaboration mode, and permission defaults.
- New realtime conversation creation failure should show the same unable-to-start family of errors as session startup.
- A route-provided start-realtime flag should auto-start at most once per thread. Guard with both a local mounted ref and a process-level seen set so remounts, Strict Mode, or navigation refreshes do not trigger duplicate microphone prompts or duplicate realtime sessions.
- The start-realtime auto-start should wait until the composer is visible, the target conversation ID exists, realtime availability is true, and the realtime phase is still inactive.
- Voice footer should replace the normal composer footer while realtime is active/starting/stopping.
- Realtime footer can expose a send action when the user has text to submit during an active voice session.
- Output mute should send an out-of-band instruction to suppress or resume spoken audio and should not ask the voice model to acknowledge it.
- Microphone mute should locally disable audio tracks without changing output audio state.

Realtime transcript behavior should be recoverable but lightweight:

- Assistant transcript deltas accumulate into visible ephemeral text.
- User transcript completion clears assistant transcript on the next assistant response.
- Ephemeral transcript clears after a timeout; A mature implementation can use a short timeout after the latest assistant speech text.
- Transcript resets on mute changes, stop, and session reset.
- The visible thread remains the durable record.
- Assistant transcript is shown as ephemeral text mainly while output audio is muted, so text-only responses are still visible.
- User transcript completion should not erase assistant text until the next assistant transcript starts.

Realtime events should map to UI and telemetry:

- Started.
- Item added.
- Transcript delta.
- Transcript done.
- SDP answer.
- Error.
- Closed.
- WebRTC connection failed.
- User message sent.
- Realtime turn started.
- Handoff request items with non-empty input transcripts count as realtime user messages.
- Output audio buffer start counts as a realtime turn started event.
- Invalid data-channel JSON should be ignored and logged without breaking the visible session.
- The app should subscribe only to the realtime and turn event types needed for the active conversation.

Realtime delegation should be visible in the transcript:

- Voice-originated user messages can be labeled "Sent via realtime voice."
- If the voice message steers an active turn, label it as steering via realtime voice.
- If steering is accepted, label it as steered via realtime voice.
- Provide a tooltip explaining that the visible message can be shorter than the full spoken context because the voice conversation is included as extra context.
- Preserve the ordinary user-message timestamp, cwd, and host routing behavior.
- Do not make voice delegation look like a separate assistant identity.

Dedicated realtime voice chats should coordinate work instead of blocking speech:

- Use a clear default title for a new realtime voice chat.
- Inject coordinator instructions that distinguish thinking here, quick checks here, and delegating slow work to worker threads.
- Tell delegated worker threads to send a short return report back to the coordinator thread when finished or blocked.
- Keep project-specific work in project threads and general browsing/app errands in projectless threads.
- If unsure, the realtime coordinator should answer or ask briefly before delegating.

Error handling should be specific:

- Microphone permission required.
- Unable to start realtime voice.
- Unable to stop realtime voice.
- Unable to toggle realtime voice mute.
- Realtime voice error with message.
- Realtime voice mode closed with reason.
- Realtime voice connection failed.
- SDP accept failure should stop the session and ask the backend to close.
- Invalid data-channel messages should be ignored without breaking the session.

The HCI rule: spoken interaction should feel like the same assistant supervising the same thread. Do not create a separate "voice bot" mental model, and do not read dense code, diffs, tables, or long artifacts aloud when the thread can hold them better.

## Settings Scope And Host Selection UX

Settings are not a flat preference page in a serious agentic desktop app. Some settings affect the app shell, account, input, and appearance. Others affect a specific execution host. The UI should make that distinction visible.

Settings navigation should be split by scope:

- App-scoped section group.
- Host-scoped section group.
- App group should contain settings that affect the shell or account-level product: General, Appearance, Connections, Git, and Usage where visible.
- Host group should contain settings that affect a selected execution endpoint: Configuration, Personalization, Keyboard shortcuts, MCP servers, Browser use, Computer use, Environments, Worktrees, and Archived chats where visible.
- If the grouped layout is not active, use a stable ordering rather than an arbitrary route order.
- Collapsible settings navigation for compact desktop windows.
- Collapse should hide labels but keep tooltip/aria labels for every item.
- Collapse/expand button should expose both tooltip and aria label.
- Back-to-app action that returns to the workbench.
- Back-to-app row should be keyboard activatable with Enter and Space.
- Back-to-app row should collapse to an icon plus screen-reader label when navigation is collapsed.
- Explicit aria label for the settings navigation.
- Tooltip or disabled state for alpha, external, or not-yet-implemented settings.
- External settings rows should open a browser tab with `noopener,noreferrer` semantics and show an external-link cue when labels are visible.
- Disabled settings rows should show the not-available reason instead of silently ignoring clicks.
- Host dropdown only on host-scoped pages.
- Host dropdown should be rendered as a title action for the Host group, not as a global top-bar control on app-scoped settings.
- The visible section list should be recomputed from capability flags, shell type, host type, and account access.
- If the requested section is hidden or unavailable and the visibility decision is not still loading, redirect to the nearest visible settings section.
- If a route has no valid section, fall back to General settings rather than a blank page.
- Settings content should remount when the selected host changes so host-scoped pages cannot retain stale form state.
- Suspense/loading boundaries should wrap the content pane, not the whole settings shell.
- Host selection should be validated against the current connected-host list; if the stored host no longer exists, fall back to the local host instead of rendering stale remote settings.
- Project lists inside settings should be filtered by selected host: local projects for local host, remote projects for the matching remote host.
- Host dropdown rows should show a local-vs-remote identity icon and a selected checkmark in a stable right-side slot.
- Host dropdown content should be height-bounded and scrollable so many remote hosts do not push the settings shell offscreen.
- In desktop settings, Escape can return to the workbench, but it must not fire while focus is inside inputs, editable content, selects, or an open dialog.
- Electron settings layout should respect the host shell zoom variable for viewport width/height so settings do not drift from the native window scale.
- Electron layout should account for window zoom when sizing the full settings viewport.
- Desktop settings shell should preserve a draggable toolbar region.
- Extension layout may collapse navigation; Electron should keep a fixed sidebar unless using the panel layout.
- Escape closes settings in Electron only when focus is not inside an input, textarea, select, contenteditable region, or open dialog.

Settings row grammar should stay consistent:

- Standard setting rows should separate label/description from the control, with the text side allowed to shrink and the control side kept stable.
- Descriptions should be secondary text and slightly smaller inside nested rows, so dense settings do not become a wall of equal-weight copy.
- Nested setting rows can reflow to a stacked layout on small screens; the control should remain reachable instead of overflowing the row.
- Icon-bearing rows should keep the icon in a fixed shrink-free slot before the label/description stack.
- Compact key-value rows should use a two-column grid with a fixed label column on wider screens, and preserve truncation on both columns.
- Settings groups should be quiet bordered panels with internal dividers, not independent floating cards for every row.
- Group headers should use a title/subtitle stack plus a right-aligned action cluster; actions should never push the title out of view.
- Empty group headers should render nothing rather than leaving decorative spacing.

Settings content layout should be constrained by default:

- Keep the back slot in a draggable toolbar row, separate from the scrollable content body.
- Put title, subtitle, and optional page action in one header row, with title/subtitle truncation and a shrink-free action slot.
- The page body should own vertical scrolling; the outer shell should remain full-height with a stable toolbar and sidebar.
- Default settings content should be centered with a readable max width; use full-width mode only for pages that need tables, boards, or wide editors.
- Electron minimum content width should account for native window zoom so the layout does not collapse at non-100-percent zoom levels.
- Content sections should be separated by the shared panel padding token rather than page-specific spacer hacks.

Settings section visibility should be a matrix, not a hard-coded sidebar:

- Plugins appear in the extension shell when the plugin-management surface is active.
- Skills appear in the extension shell when plugins are not the active management surface.
- Connections appears only in Electron when local connection management is meaningful.
- Usage appears only when usage/billing access checks permit it.
- Computer use appears only when its computed availability says the surface can be shown.
- Browser use appears only when browser-use availability says the surface can be shown.
- Appearance, Git, Worktrees, local Environments, Archived chats, and Cloud Environments are Electron-scoped surfaces.
- Account, General, Configuration, Personalization, and MCP servers can remain visible across shells when their dependencies are loaded.
- Keyboard shortcuts require Electron plus shortcut-support availability.
- If a hidden target section is still loading its availability decision, wait rather than redirecting prematurely.
- If a section is definitely hidden, replace-route to the active fallback section so the Back stack does not retain a dead settings route.

Host selection should work like a scoped context switch:

- Local host is a first-class option.
- Remote hosts appear as selectable options with stable display names.
- Selected host has a checkmark.
- Remote host options use a distinctive host icon or color cue.
- Host IDs are constrained to connected/available hosts with local fallback.
- Host dropdown trigger shows the local laptop icon for local and a colored remote-host icon for remotes.
- Host dropdown trigger label truncates and uses a compact max width so it does not dominate the navigation row.
- Disabled host dropdowns should remain readable as scope labels, but hide the chevron and avoid mounting an inert menu.
- Host menu title should say "Host".
- Host menu should include Local first, then connected remotes.
- Host menu should cap its height and scroll internally.
- Selected remote should use the remote connection display name; missing selected remote should fall back to Local display.
- Selecting a host should switch only the host-scoped setting context, not navigate away from the current section.
- Project filters distinguish local projects from remote projects by host.
- The selected host should persist across host-scoped settings while app-scoped settings remain host-independent.
- Capability visibility should distinguish local-only features from remote-compatible features; for example, Worktrees, local Environments, Git, Appearance, and Archived chats are desktop/Electron surfaces, while MCP and Configuration remain visible across host contexts.
- Usage and Connections visibility should respect account/access/loading flags instead of assuming every account has those pages.

Host selection helpers should be conservative:

- If the requested host ID is null, local, or one of the connected remote host IDs, keep it.
- If the requested host ID no longer exists, fall back to Local rather than leaving the UI scoped to a phantom host.
- Project lists should be filtered by selected host: local host shows local projects, remote host shows only remote projects for that host ID.
- Changing host should not rewrite project identity silently; pages that depend on project lists should recompute from the filtered project set.

Utility settings pages should still follow the shell contract:

- Provide a visible Back action with an arrow icon and text label.
- Preserve the caller's back path only when it is a trusted settings route; otherwise fall back to the general settings route.
- Use a normal settings title and subtitle even for legal, diagnostic, or dependency-notice pages.
- Fetch host-specific utility content only in host/window types where it is available.
- Show an explicit not-available state instead of a blank page when the current shell cannot provide the content.
- Render long plain-text notices in a preformatted, wrapping block with small readable text.
- Include loading and missing-content states distinct from unavailable-host state.

The HCI principle is simple: never let a user edit "the sandbox", "the environment", "the config", or "the connection" without showing which host that change applies to.
