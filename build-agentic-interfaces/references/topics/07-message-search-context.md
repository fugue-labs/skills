# Messages, Editing, Forking, Search, Context, File Viewing

## User Message UX

User messages need almost as much UI treatment as assistant messages because they often carry context, commands, steering, review requests, and workflow state.

A user message render unit should support:

- Plain text message.
- Empty-text message with attachments or comments.
- Context-only message summary when the typed text is empty but selected text, comments, annotations, checks, or other structured context exists.
- Attached files.
- Attached images.
- Parent-thread or prior-conversation context.
- Browser annotation count.
- Diff comment count.
- Pull request check count.
- Review mode indicator.
- Pull request fix mode indicator.
- Auto-resolve or sync indicator.
- Sent timestamp.
- Edit action when the message is eligible.

Special user-message types should render with provenance, not as ordinary bubbles:

- Heartbeat automation trigger messages should show the automation ID/source and timestamp.
- Delegation messages should show the source thread ID and preserve cwd/host context.
- Realtime delegation messages should include steering status.
- Parent-thread attachments should render as parent-context chips.

This distinction matters because some "user messages" are product-generated or delegation-generated. They still belong in the audit trail, but they should not imply the human typed every word manually.

Context-only user messages should never look blank:

- If the user typed text, render that text as the primary bubble.
- If text is empty but browser/PDF annotations or diff comments exist, synthesize a short visible summary from the annotation/comment counts.
- If text is empty and selected-text snippets are the meaningful payload, show the localized selection count.
- If comment details render as separate chips/popovers, suppress duplicate comment-count text inside the main user bubble.
- Keep attachments, image thumbnails, parent-context chips, PR chips, and comment-count chips above or next to the user bubble so the transcript reads as one submitted intent packet.
- Use the same count grammar before submit and after submit; the user should recognize the transcript row as the thing they just sent.

Sent comment and annotation details should preserve source:

- Browser and PDF pseudo-paths can strip `browser:` and `pdf:` prefixes for display, but preserve enough path/source text to open the underlying surface when possible.
- PDF screenshot evidence should say "PDF annotation attached."
- Browser region evidence should say "Selected region attached."
- Diff comments should show path, side, and line range before the body.
- Side labels can be compact, such as "L" and "R", but only alongside path or line metadata.
- For diff comments that can open a file, build a side-panel file reference from cwd plus path and normalized line number.
- Preserve comment body whitespace with pre-wrap, because review instructions often contain code-shaped text.

Provenance labels should be useful controls, not just decoration:

- Heartbeat automation triggers should label the message as sent via automation.
- If the automation ID exists, the label should open an automation detail tab or rail, not a generic thread page.
- Delegated messages should label the message as sent from another thread.
- Clicking the delegated-thread label should navigate back to the source thread, using the compact-window route when the user is already in a compact window and the normal local-thread route otherwise.
- Realtime voice messages should use three distinct labels: sent via realtime voice, steering via realtime voice, and steered via realtime voice.
- Realtime voice provenance should include a tooltip explaining that the voice conversation is used as extra context and may look shorter than the full spoken exchange.
- Provenance message bodies should use the same user-bubble renderer as ordinary messages, but can clamp/collapse long text more aggressively because the label carries the context.

Steering messages need explicit status labels. If a user steers a running conversation, show a pending state while the steer is being accepted, then an accepted state after it has been integrated. Without this distinction, users cannot tell whether mid-run corrections were actually seen.

Steering status labels should be short:

- Steering conversation.
- Steered conversation.

Place the label above or near the user bubble so it reads as message state, not as agent output.

Message editing should be constrained by turn state:

- The latest editable user message can usually be edited directly.
- Older user messages should fork or confirm before edit-like continuation.
- Editing a message with attachments must preserve or explicitly remove those attachments.
- Editing should keep the composer focused and prefilled with the old text.
- The transcript should not silently rewrite history without making the edited state clear.

When a user message is mostly context, render the context instead of an empty bubble. Examples:

- A selected-text-only message should show a selection-count chip.
- A browser-comment-only message should show browser annotation count.
- A diff-comment-only message should show diff comment count.
- A pull-request-checks message should show failing check count.

The UI should never make the user wonder whether a context-only submission happened.

Attachment rendering for sent user messages should be right-aligned with the message and type-specific:

- Files render as file pills/cards with cwd/host-aware open behavior.
- Images render as thumbnails tied to the conversation for preview.
- Parent context renders before files/images so provenance is visible first.
- Browser/PDF annotations render as annotation-count chips.
- Diff comments render as comment-count chips.
- PR merge-helper references render as PR/task-number chips when available.

Attachment ordering is part of comprehension. Render right-aligned attachments in this order:

- Parent chat context.
- File attachments.
- Image thumbnails.
- PR or merge-helper reference chip.
- Browser/PDF annotation count chip.
- Diff comment count chip.
- Text body, when text should be visible.

That order makes the transcript read from provenance to concrete attached material to the user's actual words.

Annotation and comment count chips should be inspectable without moving the user away from the transcript:

- Use count text, such as one annotation, multiple annotations, one comment, or multiple comments.
- Keep a compact maximum chip width and truncate the label if needed.
- Open the details popover on hover or focus, and keep it open while the pointer moves from the chip into the popover.
- Do not autofocus the popover content; transcript focus should not jump just because the user inspected context.
- Bound popover height to the available viewport and make the inner list scrollable.
- Divide multiple comments with visible separators.
- Leave count chips visible even when the message body is suppressed.

Comment and annotation tooltip content should be inspectable:

- Browser region selected.
- PDF annotation attached.
- Path or target label.
- Diff side when applicable, such as left or right.
- Line or range label when available.
- Comment body with preserved line breaks.
- Clickable diff/file references when the path can be resolved.

If a comment path came from a browser or PDF pseudo-path, strip the product prefix for display while preserving enough target text to identify it. Browser-region and PDF-annotation comments should show a human-readable metadata row instead of a fake file path. If a diff path can be resolved against the cwd, clicking it should open the file or diff in the side panel. Diff side labels can be terse, such as `L` and `R`, but line references should still resolve into path-plus-line targets when the range format allows it.

User message body visibility rules:

- Render the text bubble when text exists.
- Render an override text only when the real message is empty and an explicit empty-message override exists.
- Suppress an empty bubble when the message consists only of comments, unless PR checks or another summary chip needs the body area.
- Suppress duplicate comment counts in the body row when explicit annotation/comment chips are already rendered.
- Do not expose edit for an override-only body that did not come from real original message text.
- Still show sent metadata and context chips so context-only submissions are auditable.

Long user messages should be collapsible, but only after measuring real rendered lines:

- Measure the rendered text width, font, and line height instead of using a character-count heuristic.
- Default to a generous clamp, around 20 rendered lines, so normal prompts do not sprout noisy controls.
- Use `pre-wrap` text handling so pasted instructions, lists, and code-adjacent spacing survive both collapsed and expanded states.
- Clamp with line-based overflow while collapsed; remove the clamp entirely when expanded.
- Hide the toggle when the message fits within the clamp.
- The toggle should say "Show more" when collapsed and "Show less" when expanded.
- Give the toggle `aria-expanded`, make it a real button, and rotate the chevron when expanded.
- Align the show-more control with the user bubble rather than the left transcript rail, because it controls the user's message.
- Track expansion by the current message text; if the message text changes, reset the expansion state rather than carrying an old expanded state to different content.

User-message rendering should preserve lightweight inline affordances:

- Code fences render as horizontal-scroll code blocks inside the bubble rather than becoming generic markdown prose.
- Inline code stays monospace.
- Skill mentions such as `$skill` or `$[skill]` can become compact skill pills.
- File mentions such as `@path` should resolve to file links when the path is valid for the current cwd/host.
- Markdown links should open as safe external links when they are not local file references.
- File-link labels that intentionally begin with `$` can open in a side panel when that is the established product convention.

Mode indicators in user messages should be compact:

- References prior conversation.
- Review mode.
- Pull request fix mode.
- Auto-resolve/sync.
- Pull request check count.

These indicators explain why the agent may behave differently after this message. They should not be buried in a hover-only tooltip.

The clean-room rule is that user messages are intent packets. They can carry text, files, images, selected regions, comments, prior context, PR checks, and steering state. Render the whole packet, not just the text.

## Message Editing And Resubmission UX

Editing a user message is not a text-field convenience. In an agentic transcript, it changes the branch of work the agent should continue from. Treat it as a controlled resubmission workflow.

Edit eligibility should be narrow:

- Prefer editing only the latest eligible user message in a local conversation.
- Do not show edit when a turn is actively running, resuming, waiting on a blocking request, or otherwise owned by an in-progress backend operation.
- Do not expose edit for product-generated provenance messages such as heartbeat triggers, cross-thread delegation, or realtime steering unless the product has a specific edit semantics for that source.
- Do not expose edit for an override-only body that was generated just to describe empty context.
- Older-message edit-like actions should become fork flows with explicit confirmation rather than silently rewriting history.
- Wire the edit callback only into the most recent visible turn, only when that turn has a durable turn ID and is not in progress.
- If the latest visible turn changes while old collapsed state exists, collapse the previous latest turn instead of leaving both latest contexts visually expanded forever.
- Make fork callbacks obey the same durable-boundary rule: no turn ID or in-progress status means no message-boundary fork affordance.
- Keep edit/fork handlers out of hidden renderer variants so hover rails do not expose stale actions on non-renderable or inherited parent turns.

The edit action should restore a full composer state, not only text:

- Original text.
- Files and path references.
- Images.
- Browser/PDF annotations.
- Diff comments.
- Selected text.
- Prior-conversation or parent-thread context.
- Review/fix/auto-resolve mode markers when they are part of the original intent.
- Project/cwd/host context needed to resolve references.

If any original context type cannot be restored, the UI must say so and either block edit or require explicit removal. Silent context loss is worse than no edit button.

Message provenance should gate edit and fork affordances:

- Heartbeat-triggered messages, cross-thread delegation messages, and realtime steering messages need their own renderers and status labels; do not treat them as ordinary editable user prompts unless the product defines a lossless restore path.
- Steering messages should show pending or accepted status above the user bubble so the user understands that the text was a control signal, not a normal queued turn.
- Empty-message overrides can explain context-only submissions, but they should not expose edit because there is no original text packet to restore.
- Parent or previous-conversation context should render as its own chip and should be restored as structured context if edited or forked.
- Browser/PDF annotation comments and diff comments should remain inspectable after send; editing or forking must preserve those attachments or block with an explanation.
- Fork-from-turn actions should require a durable turn ID and should be disabled while fork creation is pending or the turn is still in progress.

Editing should preserve focus and orientation:

- Put the old message text in the composer.
- Keep the composer focused after the edit affordance is activated.
- Keep attachments visible as editable/removable chips.
- Keep a clear submit action so the user knows the edited message will be sent as a replacement/resubmission, not appended as a new follow-up.
- If the product needs to re-run from the edited turn boundary, label that behavior near the submit action.

Failure behavior:

- If saving or submitting the edited message fails, show a specific "failed to edit message" toast or inline error.
- Keep the transcript unchanged on failure.
- Keep the edit draft available so the user can retry or cancel.
- Do not erase attachments, comments, selected text, or mode chips after a failed edit.
- If the failure is caused by auth/cloud requirements, show the specific sign-in or requirements recovery message instead of a generic edit failure.

Message editing and forking should share mental models:

- Edit latest message when the user is correcting the current branch.
- Fork from older message when the user wants to explore an alternate past.
- Fork into a worktree when the user needs filesystem isolation.
- Explain that older forks do not rewind the current disk state.

The HCI standard: editing must be lossless or honest. Either restore the same intent packet the user sent, or tell the user exactly what cannot be restored.

## Forking Earlier Turns

Forking from the latest turn is a convenience. Forking from an older turn is a risk because later tool calls may have changed files, branches, generated artifacts, or environment state.

Older-turn fork UX should include a confirmation dialog, not an instant action. The dialog anatomy should be:

- Leading fork icon.
- Direct title such as "Fork from earlier message?"
- Subtitle explaining that current files and worktree state remain as-is.
- Explicit warning that later filesystem changes may make the forked transcript inconsistent with what is currently on disk.
- Stacked full-row target buttons.
- Secondary cancel action in the footer.

Fork target rows should be full-width buttons with:

- Icon.
- Title.
- One-line consequence description.
- Hover and focus background.
- Disabled opacity and not-allowed cursor.
- Text that wraps without clipping.

The first target changes with context:

- In a worktree thread, show "Fork into same worktree" with copy like "Continue from this message in the same worktree."
- In a normal local thread, show "Fork into local" with copy like "Continue from this message in a new local chat."

The new-worktree target is conditional:

- Show it only when the product supports worktree forks in the current context.
- Enable it only when the current workspace is backed by a git repository.
- When git support is missing, keep the row visible but disabled if the product already exposed the worktree choice; use requirement copy such as "Fork into new worktree requires a git repository."
- If the user invokes worktree fork outside a valid git repo from a non-dialog path, show the same requirement as an error toast instead of failing silently.

Pending state rules:

- Disable all fork target rows while fork creation is pending.
- Disable cancel while the operation is pending.
- Keep the dialog open until the operation resolves or routes away.
- Do not let repeated clicks create duplicate forks.
- If local fork creation fails, show an operation-specific error such as "Failed to fork chat"; if auth/cloud requirements caused the failure, use a more specific sign-in recovery message.
- While a fork mutation is pending, ignore dialog close requests instead of dismissing the modal and leaving the operation invisible.
- The latest-turn message fork can go directly to fork creation; older-turn message forks should first store the target turn ID in modal state and ask the user to choose a target.

Worktree fork routing should be explicit. Creating the worktree fork should route to a pending worktree setup surface with:

- Pending label such as "Forked conversation."
- Source workspace root.
- Starting state set to the current working tree when that is the chosen behavior.
- Local environment config path when available.
- Launch mode that records this as a conversation fork.
- Source conversation ID.
- Source collaboration mode.
- Target turn/message ID for older-turn forks, or null for whole-thread/header forks.
- Human-readable prompt such as "Fork this conversation into a new worktree."
- Local fork creation should pass the current cwd, workspace roots when a cwd exists, target turn ID, and collaboration mode, then route to the new local conversation with a focus-composer nonce.
- Worktree fork creation should create a pending worktree record before routing, so setup progress, retries, and failures have a durable home even before the forked conversation exists.

The fork slash command should reuse the same target grammar:

- Stable command ID such as `fork`.
- Requires-empty-composer filtering so it cannot collide with unsent draft text.
- Disabled while a response is in progress.
- Description that changes by context: local-or-worktree, same-worktree-or-new-worktree, or local-only for projectless chats.
- Inline content rows for "Fork into new worktree", "Fork into same worktree", and "Fork into local" as applicable.
- Row ordering that favors the current isolation model: worktree threads can show same-worktree first; ordinary local threads can show worktree first when supported, then local.
- Close the slash command panel after a selected fork action resolves.

Fork entry points should share the same target grammar:

- Header/latest-turn fork and slash-command fork can skip the older-turn warning only when they operate on the latest safe boundary.
- Slash-command fork should require an empty composer because it changes lifecycle state rather than sending the draft.
- Disable fork while a response is in progress; do not allow a branch operation to race the active turn.
- In worktree threads, list "same worktree" before "new worktree"; in normal local threads, list new-worktree before local if worktree is the higher-isolation target.
- Projectless chats should describe the fork as a new local chat and omit worktree-specific choices.
- All fork entry points should route to the new chat with an explicit focus-composer nonce or to the pending worktree setup page; do not leave users on a stale source thread after a successful fork.

Message-boundary fork and header fork are different products:

- Message fork means "continue from this exact point in the transcript."
- Older user-message fork needs the confirmation dialog because it may rewind conversation context without rewinding disk.
- Assistant-message action fork should branch from the exact assistant message boundary exposed by the action row.
- Header fork means "fork the whole current conversation" and can target local, same worktree, or a new worktree without implying an older-turn rewind.

This is one of the places where product integrity matters. The UI must not imply that time travel in the transcript also reverts the filesystem unless the product actually does that.

## Queued Follow-Up Row UX

Queued follow-ups are not just pending messages. They are a control system for steering without interrupting the current agent run.

Queue state rules:

- Store queued follow-ups by conversation ID, not globally.
- Each queued item should include stable ID, text, structured context payload, cwd, creation time, and optional paused reason.
- The structured context payload should be the same shape the composer would have submitted now: IDE context, browser context, workspace roots, collaboration mode, images, files, added files, comments, selected text, PR checks, review findings, and prior conversation context.
- While queue state is still loading, buffer local mutations and flush them after the latest stored state arrives.
- If the thread is mirrored into owner/follower windows, sync queue mutations from the follower to the owner and broadcast owner changes back to followers.
- On sync failure, keep local UI state and log the failure; do not erase the queue.
- Remove the conversation key entirely when its queue becomes empty.
- Reorder by stable message IDs; ignore unknown IDs and append any queued items that were not included in the reorder payload.
- Persist queue-vs-steer as a user preference for future follow-ups; do not let the toggle fire while that preference is still loading.

A queued message row should include:

- Short clamped preview of message text or attached-context summary.
- Drag handle for reordering.
- Send-now/steer action.
- Retry action when paused/failed.
- Delete action.
- More-actions menu.
- Edit message action.
- Turn queueing on/off action.
- Per-row paused/error indicator.

The preview text should be computed from the payload, not just the text field:

- If text exists after trimming, show it.
- Else, if browser annotations or diff comments exist, show a localized attachment count summary.
- Else, if selected-text snippets exist, show a localized selection count.
- Else, leave the preview empty rather than inventing content.

The queued list should be bounded in height and scrollable. A long queue should not push the composer or transcript offscreen. A good bound is around 30 percent of the dynamic viewport height, with a vertical scroll fade and no horizontal overflow.

Place queued rows in the above-composer area, not deep in the transcript. They are pending user intent that affects the next tool boundary, so they should remain adjacent to stop/submit controls and coexist with other above-composer status rows such as background terminal cleanup or latest-turn previews.

Row visual behavior:

- Animate row entry and exit from height 0 and opacity 0 to natural height and opacity 1.
- Keep row dimensions stable during drag.
- Dim the row while it is being edited or dragged.
- Reveal the drag handle on hover and keep it visible while dragging.
- Use a small grab handle separate from the action buttons.
- Stop event propagation from action buttons so clicks do not trigger row drag or parent selection behavior.
- Give icon buttons explicit aria labels.

Paused queued messages need specific remediation:

- Explain that the queued message could not be sent.
- Offer retry.
- Offer edit.
- Offer delete.
- Explain that the queue cannot continue normally until the paused item is resolved.

Paused row behavior:

- Show a warning icon at the start of the row.
- Tooltip primary text should explain the failure, for example "This queued message could not be sent."
- Tooltip secondary text should explain the remedy, for example "Retry, edit, or delete it to continue the queue."
- The primary row action label changes from "Steer" to "Retry."
- Retry should attempt to submit the same payload and cwd again.
- If retry succeeds, remove the queued item.
- If retry fails, keep the row and update its paused reason.
- A retry lock should prevent duplicate sends of the same queued message.

Send-now semantics should be explicit:

- The action label can be "Steer" for an unpaused queued row.
- Tooltip primary text should explain that it submits without interrupting the model.
- Tooltip secondary text should explain timing, for example "After next model tool call."
- Send-now should use the queued item's original structured context and cwd, not rebuild context from the current composer.
- On success, remove the item from the queue.
- On failure, keep the item and mark it paused.

Drag reorder should use a small handle and a movement threshold so normal clicking does not accidentally reorder. While dragging, opacity and stable row dimensions should preserve spatial orientation.

The drag threshold should be large enough to distinguish click from drag; a small distance threshold around 6 px works well. Reorder should apply only on drag end when both the active item and over item are known, and it should be a no-op when the target ID is missing or unchanged.

Editing a queued message should be lossless:

- Remove the queued item from the queue when editing begins.
- Put its text back into the composer using the same prompt/plain-text path the composer uses for normal drafts.
- Restore image attachments.
- Restore file attachments.
- Restore added context files.
- Restore browser/PDF/diff comment attachments.
- Restore selected text snippets.
- Restore pull request checks.
- Restore prior-conversation context.
- Focus the composer.

Deleting a queued message should be immediate and row-local. It should not change composer text or other queued items.

The more-actions menu should include:

- "Edit message."
- "Turn off queueing" when queue mode is currently enabled.
- "Turn on queueing" when steer mode is currently enabled.

Queue-mode switching is a default for future follow-ups. It should not rewrite existing queued rows. The submit button tooltip should say "Queue" or "Steer" based on the current mode, and keyboard submit shortcuts should be able to temporarily use the alternate action.

Direct browser or PDF comments should join this same system. When the user submits a browser/PDF comment while a local agent run is active and queue mode is selected, enqueue the comment as a full context payload and close the overlay only after enqueue succeeds. If submit is blocked, restore or leave the source overlay intact so the comment is not lost.

Direct-comment fallback should be source-aware. A PDF comment can be restored into the composer as a visible comment chip; a browser-sidebar comment should be returned to the browser overlay with its body and local attached images so the overlay can keep the draft.

Composer integration rules:

- While a local response is in progress, draft submit should become either queue or steer depending on the current follow-up mode.
- Queue is only available for local running threads that can accept queued follow-ups.
- If the user tries to steer while there is a paused queued message at the front, retry that paused item first.
- Empty-draft steer during a running local response can act as "retry the first paused queued item" when such an item exists, instead of producing an empty-message shake.
- If queue mode is selected, enqueue the current draft payload, clear the composer, and leave the model run uninterrupted.
- If steer mode is selected, submit as steering work and resume any interrupted steers when the active local submit completes.
- Do not treat queue, steer, and stop as the same action. Stop is only the primary action when the agent is running and the draft is empty.
- Guard retry/send-now with an in-flight lock for the conversation so repeated clicks cannot submit the same queued context more than once.

Steering lifecycle rules:

- A steer should create a provisional user-message item in the active turn with status `pending`, not immediately pretend it was accepted.
- The provisional steer should remember the target active turn ID when available; if no turn ID exists yet, it should remember the target turn start timestamp.
- If the backend reports that the expected active turn ID changed, update the target turn ID and retry the steer once through the normal steer endpoint.
- When the steer is accepted, update the visible message status so the user can distinguish "steering conversation" from "steered conversation."
- If the steer submit fails, remove the provisional steering message from the active turn and surface the submit error through the normal composer failure path.
- If the active turn ends before an unaccepted steer is accepted, convert the restored intent back into a queued follow-up with a paused reason.
- Use distinct paused reasons for interrupted turns versus normally ended turns, for example "Interrupted before the steer was accepted." and "Run ended before the steer was accepted."
- Resuming interrupted steers should clear only the paused reason that represents interrupted steering; do not clear unrelated paused queue failures.

Steering should preserve the same intent packet as queueing:

- Text.
- Images.
- File attachments.
- Added context files.
- Browser/PDF/diff comments.
- Selected text.
- Pull request checks.
- Review findings.
- Prior conversation context.
- Cwd and workspace roots.
- Collaboration mode.

Queue/steer preference should have two visible entry points:

- A settings row titled "Follow-up behavior" with Queue and Steer options.
- A queued-row more menu that flips the same preference with "Turn on queueing" or "Turn off queueing."

The settings description should explain the one-message inversion shortcut. In desktop terms, `CmdOrCtrl+Enter` should submit the opposite follow-up behavior for one message: if Queue is the default, the shortcut steers; if Steer is the default, the shortcut queues. Do not let either settings control mutate while the preference is still loading.

Above-composer stacking should be deterministic:

- Queued follow-up rows first, because they are pending human intent.
- Background terminal cleanup rows next, because they can affect whether the next agent action is safe.
- Background-agent or subagent status next, because it supervises parallel work.
- Setup or safety suggestion rows next.
- Any product-specific above-composer portal content next.
- Latest-turn preview last, because it summarizes current work but should not cover blockers or queued intent.

The latest-turn preview fallback should be an `aria-live=polite` text region, bounded to the same approximate 30dvh maximum used by the queued list, with `break-words` and `white-space: pre-wrap` so streamed status text remains readable without pushing the composer away.

Direct comment queueing should follow the same lifecycle:

- Build a full composer context from the comment, IDE context, browser context, workspace roots, and collaboration mode.
- If a local run is active and queue mode is selected, enqueue that full context and close the browser/PDF overlay only after enqueue succeeds.
- If direct submit is blocked, restore the source-specific draft instead of dropping it: PDF comments return to the PDF comment chip/path, while browser-sidebar comments return to the browser overlay with the body and local attached images.
- If direct submit steers instead of queues, use the same steering error and restoration behavior as a normal composer steer.

## Command Menu Anatomy

The global command menu is a modeful launcher, not just a fuzzy list.

It should support at least these modes:

- Root command search.
- Chat search.
- File search.

Opening behavior:

- Trigger from a global command-menu command, chat-search command, file-search command, or host message.
- Host messages should be able to open root, chat, or file mode without requiring an in-app button to be visible.
- Generic command-menu open resets to root mode and clears search when no query is supplied.
- Generic command-menu open with a query resets to root mode, fills the query, opens the menu, focuses the input, and selects the query.
- Generic command-menu trigger toggles closed when already open and no explicit query is supplied.
- Chat-search trigger opens chat mode, clears search, focuses the input, and selects it.
- File-search trigger opens the shared command menu, switches to file mode, and focuses the input.
- Refocus and select the input whenever the already-open menu receives a focus/open trigger.
- Preserve enough mode state to show the correct placeholder: "Type command", "Search chats", or "Search files."
- Closing the menu should reset the mode to root, clear search, and mark the dialog closed so the next open starts predictably.

Dialog accessibility:

- Use a real dialog with a stable accessible title such as "Command menu."
- Include a screen-reader-only description such as "Search commands and past chats."
- Keep the search input as the first active control.
- Use one list surface for all modes so keyboard muscle memory stays stable.
- Disable built-in fuzzy filtering for file mode when file results are already prefiltered by the file-search provider.

Command row anatomy:

- Icon.
- Title.
- Optional description/keywords for filtering.
- Optional right accessory showing assigned shortcut keys.
- Stable command ID.
- Group key.
- Enabled/capability state.
- Optional custom renderer for richer rows.
- On select: execute the action, then close the menu unless the action intentionally switches mode.
- Filter against both visible row value and keywords; return every item when the query is empty so groups can decide ordering.

Root mode should include:

- Suggested commands when search is empty.
- Global commands.
- Extension/app-contributed commands where applicable.
- Workspace commands.
- Thread commands.
- Navigation commands.
- Panel commands.
- Skills/plugin commands.
- Configuration commands.
- App commands.

Root-mode behavior:

- When search is empty and no exclusive mode is active, show a "Suggested" group first.
- Suggested defaults can include new chat, open folder, and settings.
- Dynamic suggested rows from other surfaces can join that group.
- Hide default suggested rows from the later full command list to avoid duplication.
- Render command groups in a stable order: Chat, Navigation, Panels, Project, Skills, Configure, App.
- In the Chat group, include a "Search chats" row that switches into chat mode and shows its shortcut accessory.
- Commands with negative order can appear before grouped rows; commands with non-negative order can appear after grouped rows.
- Empty states should say "No matches" rather than leaving a blank panel.

Command availability should be capability-aware. Hide or disable commands when their surface is unavailable:

- Browser tab/panel commands require browser capability.
- Floating overlay/control-window commands require that feature flag or runtime.
- Keyboard shortcut settings require shortcut support.
- Runtime install requires the runtime install feature and a valid host.
- Extension/browser/electron commands should only appear in the platform where their action can run.
- A command that only works in another shell should be removed from the command list rather than shown as a permanently disabled row.
- Commands unavailable in the current workspace should not be searchable as dead rows.

Chat mode should include:

- Pinned chats group.
- Recent chats group.
- Untitled chat fallback label.
- Navigation to selected chat.

Chat-mode behavior:

- Scope chat search to the active host.
- With an empty query, show pinned chats first, in saved pinned order.
- Then show recent chats excluding pinned chats.
- Limit visible chats to the number of supported quick-jump slots.
- If there are no chats, render an empty state with "Create a chat to get started!" and a "Create chat" action.
- With a query, defer search briefly, around a few hundred milliseconds, so typing stays responsive.
- Combine local fuzzy matches with backend thread-search results.
- Cache backend thread-search results briefly and use placeholder data so the list does not blank while the next query resolves.
- Deduplicate merged search results by thread ID.
- Split results into pinned and recent groups even when searching.
- Use "Untitled chat" for missing titles.
- Use the cwd basename as row description, but leave projectless chats without a fake path description.
- Include title, thread ID, cwd, and query keywords in the row value so fuzzy search can find old chats.
- Truncate long titles for filter values, but keep full title in tooltip/accessibility.
- Show shortcut accessories for the first visible chat slots.
- Register direct "go to visible chat index" commands so number-key or menu shortcuts can open the corresponding visible row.
- Selecting a chat navigates to that conversation and closes the menu.

File mode should include:

- Workspace file search results.
- Open/add-to-context behavior depending on product mode.
- Empty state when no files match.

File-mode behavior:

- Only enable file search when there is a usable workspace root.
- The root can come from a git workspace root, plain cwd, or local project root depending on host state.
- The root command list should expose a "Search files" row when file search is available.
- Selecting that row should clear the root search and switch the command menu into file mode.
- File mode uses the same input query as the command menu.
- File mode should mark itself exclusive and disable the generic command-menu filter when the file provider is already returning filtered rows.
- When the file-mode query changes, reset the selected command value to the first file item so Enter continues to open the top result.
- Results should be grouped under "Files."
- Each file row should show label, optional detail, and file icon.
- Selecting a file should close the command menu and open the file in the side panel or primary file viewer.
- Strip internal result prefixes such as `file:` before opening.
- Keep a stable first item value so keyboard selection works even while the result list changes.
- If the file provider returns an empty/loading state, render it as a non-action list item instead of a blank panel.
- Open files with the active host/window context and side-panel preference preserved; command-menu file open should not silently switch to a different host or external editor.

File search should be registered as a command-menu contribution rather than a separate floating search UI:

- Register a suggested command with a stable ID such as `thread-file-search`.
- Give it a very early order so "Search files" appears near the top of suggested commands when available.
- Mark it enabled only when a real workspace root exists.
- Mark it exclusive while file mode is active so the command menu stops showing ordinary command rows underneath file results.
- Let the global file-search hotkey open the normal command menu with an empty query, then switch the shared command-menu mode to files.
- If the command menu closes while file mode is active, reset the shared mode back to root so the next command-menu open is predictable.

File result rows should preserve keyboard stability:

- Give the first file result a stable command value such as `command-menu-first-file-item` so Enter can keep selecting the top result while the provider refreshes.
- Force-mount result and loading/empty rows so the command-list layout does not collapse between provider states.
- Render provider empty/loading copy as a non-action item with a loading marker, not as the global "No matches" empty state.
- Strip only the internal `file:` prefix before opening; do not otherwise rewrite the selected path.
- Always open through the same host-aware open-file path used elsewhere, with side-panel preference and current route scope preserved.

Command and file rows should use tooltip-on-overflow, not permanent verbose rows. Titles and descriptions can be truncated in the row for speed, but full titles/descriptions should be recoverable through tooltip content when they overflow. This is especially important for long chat titles, deep paths, and localized strings.

The clean-room standard is that the command menu is the keyboard spine of the app. It should navigate across conversations, files, panels, settings, projects, runtime actions, and contextual commands without forcing users to leave the current workbench.

## Keyboard Shortcut Customization

Keyboard shortcuts are part of the agentic HCI, not an accessibility afterthought. Coding-agent users often drive the app while looking at code, terminal output, or diffs.

Page-level behavior:

- Load the command keymap state before rendering rows.
- Show a compact "Loading shortcuts..." state while the keymap is unavailable.
- Cache keymap state long enough to avoid page flicker, but invalidate/broadcast it after successful mutations.
- Keep a per-command error map so one failed update does not poison the whole table.
- Render command titles from the command catalog for webview commands and from menu titles for native/electron menu commands.

Shortcut catalogs should be filtered before rendering:

- Start from the product's unified command/keybinding catalog, then filter to commands that are actually configurable in the current shell.
- Do not render placeholder rows for commands whose shortcuts are native-only, unavailable, or unsupported by the host.
- Use the command ID as the primary grouping key and the accelerator as the row key, with an explicit `unassigned` row key when a command has no shortcut.
- Keep page copy short and concrete; the page subtitle can simply say `Customize app shortcuts`.
- Fetch command-keymap state with a modest stale window so navigating away and back does not flash the table.
- On successful mutation, update the cached keymap immediately and broadcast invalidation so command-menu accessories and visible shortcut labels refresh together.

Command keymap data should be derived, not copied:

- Keep a single command catalog that can describe Electron menu entries, VS Code/extension commands, command-menu visibility, group keys, titles, descriptions, and default keybindings.
- Derive displayed shortcut labels from the current keymap state plus the command defaults. Do not hard-code shortcut text inside individual buttons.
- A command should know whether it has any configurable bindings before the settings page renders it; unsupported commands should stay out of the table.
- Multiple accelerators for one command should be preserved as an ordered list, for example command-menu alternatives.
- A helper should expose both machine accelerators and display labels so command-menu accessories, tooltips, and settings rows render the same keybinding.
- Shortcut state should have a stale window, around one minute, so ordinary settings navigation is stable while still allowing mutation invalidation.
- Native menu titles and in-app command titles can differ slightly, but they must share the same stable command ID.
- Extension/VS Code commands with host-specific enablement should not be treated as Electron menu shortcuts unless the current shell supports mutation for them.

Shortcut settings should render:

- Command column.
- Keybinding column.
- Actions column with screen-reader-only heading if visually compact.
- Loading state while shortcut state is fetched.
- Unassigned state for commands without shortcuts.
- Shortcut keycaps for assigned bindings.
- Multiple bindings per command when supported.

Table layout rules:

- Use a fixed table layout so shortcut labels and actions do not resize the command column.
- Give the keybinding column enough width for multi-key accelerators.
- Render one table row per binding.
- Show the command title only on the first row for a command.
- If a command has no shortcut, render a single row with "Unassigned."
- If the user is appending a shortcut to a command that already has bindings, render an additional capture row after the existing bindings.
- Put a border before the first row of every command after the first command.
- Keep the row controls hover/focus-visible rather than permanently noisy.

Shortcut table identity should make multi-binding rows predictable:

- For a command with zero bindings, render one row whose keybinding cell says `Unassigned`.
- For a command with one or more bindings, render each accelerator as its own row.
- When appending a binding, append a temporary capture row after existing accelerators instead of replacing the first row in place.
- Show the command title and any command-specific error only on the first row for that command.
- Keep action cells empty during capture, because the capture row itself owns Cancel and the pending save.
- The reset action should appear on the first row where the custom binding list diverges from the command defaults; if no divergence index is found, put reset on the first row.

Per-command actions should include:

- Set shortcut.
- Change shortcut.
- Create new shortcut.
- Clear shortcut.
- Reset shortcut to default.

Action semantics:

- "Set shortcut" appears when the command has no binding.
- "Change shortcut" appears when the command has an existing binding.
- "Create new shortcut" is the Shift-modified action for commands that already have a binding.
- Shift hover/move over the edit button should update the aria label and click behavior from replace to append.
- Clear removes only the specific accelerator for that row.
- Reset appears only for custom bindings and only on the row where the binding list first diverges from defaults.
- Disable shortcut mutation controls while an update is pending, but keep the table readable and leave existing shortcut labels visible.
- Keep clear and reset as icon buttons with tooltips and command-specific aria labels.

Shortcut capture should use:

- Focused read-only input.
- "Press shortcut" prompt.
- Escape to cancel.
- Blur to cancel when appropriate.
- Repeat-key guard.
- Normalized accelerator parsing.
- Inline error when update fails.
- `aria-label` naming the command being captured.
- Capture should ignore pure modifier keydowns such as Shift, Control, Alt, and Command; require a real key plus optional modifiers so users do not accidentally bind a command to a modifier press.
- Normalize letters and digits from the physical `KeyboardEvent.code` when available, and handle special keys such as Space, Plus, Arrow keys, Escape, Fn, and F-keys consistently.
- Emit modifier prefixes in a stable order: Ctrl, Command, Alt, Shift, then the non-modifier key. Stable ordering keeps conflict detection, display labels, and persistence from treating the same chord as multiple shortcuts.
- Normalize `Escape` to `Esc`, arrow keys to `Up`/`Down`/`Left`/`Right`, space to `Space`, plus to `Plus`, and F-keys to uppercase labels. Avoid leaking raw browser key names into the accelerator contract.
- Prefer physical letter and digit codes such as `KeyA` and `Digit1` over localized character output when available. Shortcut labels should not change because the user typed on a different keyboard layout.
- Treat AltGraph as a pure modifier for capture purposes. It should not become a standalone shortcut just because the browser reports it as a key.
- If the platform emits `Fn` as a key, normalize it deliberately instead of dropping it into an unknown-key fallback.
- Keep low-level left/right modifier helpers separate from user-facing shortcut capture. LeftOption/RightOption/LeftCommand/RightCommand/LeftControl are useful for release/press detection, but normal app shortcut capture should still present portable accelerators.

Capture flow:

- Starting capture clears any existing error for that command.
- The capture input prevents default key handling so the captured shortcut does not trigger the app command.
- Ignore repeat keydown events.
- Escape cancels and closes capture mode.
- Blur cancels capture mode.
- Convert the native keyboard event into a normalized accelerator before saving.
- If the user is appending, submit an append update.
- If the row is unassigned, submit a set update.
- If the row has an existing accelerator, submit a replace update with both previous accelerator and new accelerator.
- Cancel is a visible button beside the capture input, and mouse-down on cancel should not steal focus before the click can run.

Mutation behavior:

- Clear the command's error before every update.
- On success, update cached keymap state and invalidate/broadcast the query so command-menu shortcut accessories refresh.
- On failure, show the backend error message when available.
- Fall back to "Failed to update shortcut" only when no useful error message exists.
- On failure, rewrite only the failed command's error entry; unrelated command rows should keep their current capture/error state.
- Leave the previous shortcut visible after a failed update.

Shortcut rows should stay readable while mutations are pending. A pending update can temporarily disable shortcut mutation controls, but it should not replace the whole table with a spinner or hide existing bindings.

This system should cover app commands, navigation, panels, thread actions, and search. A shortcut settings page that only covers a few editor commands does not match the expectations of a desktop agent workbench.

## Rate Limit And Context Indicators

Resource awareness belongs near the composer because it directly affects whether the next prompt will work.

Rate-limit UI should include:

- Compact percent remaining label.
- Expanded "rate limits remaining" summary.
- Window duration labels.
- Reset time when known.
- Model-specific limit sections when limits differ by model.
- Upgrade or learn-more row when account plan makes it relevant.
- Promotion or plan-specific tooltip only when applicable.

Composer rate-limit menu behavior:

- The trigger row should say "Rate limits remaining."
- If a primary/default rate-limit snapshot is available, show a compact remaining-percent label on the trigger row; do not synthesize this from unrelated model-specific buckets.
- The expanded menu should list each available limit bucket, not just one aggregate number.
- Support primary and secondary windows per limit snapshot.
- For model-specific limits, add a section label such as "{modelName} limit:" before that model's windows.
- Treat the default/core bucket as unlabeled and add model section labels only for named buckets.
- Normalize internal model names for display, for example by replacing underscores with hyphens.
- For each bucket, show the window duration, percent left, and reset time when known.
- If reset time is unknown, say so in the status/plain surface instead of omitting it.
- Use compact grid spacing in tight composer menus and wider label/value spacing in full menus.
- Include a persistent "Learn more" row that opens rate-limit help.
- Compact mode can indent detail rows under the trigger icon and use two tight columns; full mode should use clearer label/value spacing.

Rate-limit normalization should happen before rendering:

- Treat authenticated 401/403/404 rate-limit fetches as "unavailable" rather than as app crashes.
- Refresh live rate-limit status on reconnect, focus, mount, and a short interval when the status surface is enabled. The live status query should stay immediately stale, avoid automatic retries, and refetch about once per minute while visible/enabled.
- Build snapshots from primary and secondary windows, each with used percent, window duration minutes, and reset timestamp.
- Calculate remaining percent by clamping `100 - usedPercent` between 0 and 100.
- If primary and secondary windows both exist, warnings should use the more constrained or longer-lasting window rather than whichever one happens to be listed first.
- Treat 90 percent used as a useful warning threshold and 100 percent used as blocked.
- Separate core/default limits from named/model limits.
- Treat the internal/default limit name, such as `codex`, as the core bucket rather than a visible model section label.
- Normalize model limit names by trimming, lowercasing, and replacing underscores, spaces, and periods with hyphens before matching selected model or active limit.
- Filter named limits to the selected model when a selected model-specific limit is relevant; otherwise show the default/core limit.
- Classify selected-model blocked state separately from core-account blocked state so the CTA does not imply upgrading fixes a model-specific cap.
- When choosing a summary reset time, prefer the most-used relevant window and break ties by the later reset.
- If the reset timestamp is in the past or invalid, show an immediate/unknown reset label rather than a broken date.
- Reset labels should degrade by distance: "now" or equivalent for elapsed reset times, local time for near-term resets, and month/day for later resets. Do not force a full timestamp into compact composer rows.

Rate-limit bucket rows should be deliberately selected:

- For short-window rows, prefer the bucket closest to roughly five hours.
- For long-window rows, prefer the bucket closest to roughly a week.
- If two candidate windows are equally close, choose the longer window so the row is more conservative.
- Do not show rows for windows with missing or zero duration.
- Use weekly, daily, hourly, and minute labels based on actual duration rather than hard-coded product names.
- If a weekly duration is a multi-week window, label the number of weeks rather than still calling it weekly.

Plan CTA behavior:

- Free or entry-level plans can show "Upgrade to Plus."
- Plus can show "Upgrade to Pro."
- Pro Lite or similar intermediate plans can show "Upgrade for more usage" rather than pretending the next plan is always named Pro.
- Usage-based or enterprise/workspace plans should avoid consumer upgrade CTAs and can instead say to contact an admin.
- Pro-level plans do not need an upgrade row.
- Temporary promotions can appear as a tooltip on the rate-limit trigger, but should not replace the actual usage numbers.

Plain status menu behavior:

- If detailed rate-limit rows exist, show percent-left and reset metadata for each window.
- If no detailed rows exist, show "Rate limit: Unavailable."
- If a rate-limit alert exists but detailed rows do not, show an alert row with remaining percent and affected window.
- Use a compact progress visualization beside the expanded text when the status surface has room.
- Label rate-limit windows by duration: minutes, hours, or days. If no useful duration exists, fall back to "Rate limit" rather than a blank label.
- For model-specific limits, add one section label per model and normalize internal names for display, such as replacing underscores with hyphens.
- Keep parenthetical reset metadata visually quieter than the remaining-percent phrase so the eye lands on the resource level first.
- Make the text progress bar responsive to its container width and clamp the number of cells so it remains legible in compact and wide layouts.

Context-window UI should include:

- Percent used.
- Percent remaining when below a threshold.
- Percent full when above a threshold.
- Tooltip with used tokens and context-window size.
- Visual ring or meter.
- Auto-compaction explanation when automatic compaction is enabled.

Context-window behavior:

- Derive percent, used tokens, and total context window from one normalized usage object.
- If usage is unavailable and the UI is not configured to show a placeholder, render nothing.
- If usage is unavailable but the UI needs a placeholder, show 0% used and 100% left.
- Below the attention threshold, phrase the tooltip as "{usage}% used ({remaining}% left)."
- At or above the attention threshold, phrase it as "{usage}% full."
- A sensible attention threshold is around 50 percent used.
- Show token details in thousands, for example "{usedTokens}k / {contextWindow}k tokens used."
- Show a circular or ring meter with the current percent.
- If auto-compaction is enabled, add a tooltip line explaining that the agent automatically compacts its context.
- Keep the inline composer footprint small; detailed explanation belongs in the tooltip.

The context indicator should not be scary at low usage. It becomes important around mid-to-high usage, when users need to understand why the agent may compact context or lose detail.

Compact status trays can summarize usage elsewhere, but the composer should remain the primary place where users learn whether the next message is safe to send. Compact trays should use short labels that combine the default/core window, remaining percent, and reset time when known; they are summaries, not substitutes for the composer/status detail view.

Do not hide resource constraints behind settings. A user should not discover a limit only after submit fails.

## Context Window And Compaction UX

Context budget is a user-facing resource in a long-running agent session. The user does not need tokenizer internals, but they do need to understand when the conversation is getting full, whether the app will compact automatically, when manual compaction is available, and what happened after compaction.

The composer should expose context usage near submission:

- Show a compact visual meter in the composer footer or status surface.
- Show a percentage label only when the app has real usage data.
- Use a tooltip or status menu for full detail, such as used tokens and total context window.
- Round large token counts into readable units, such as thousands.
- If usage is unavailable, either hide the meter or show a deliberate fallback only on surfaces where a placeholder is useful.
- Avoid making context budget look like a hard error while normal work can continue.

Context copy should explain the user impact:

- Below threshold, copy can say how much is used and how much remains.
- Above threshold, copy can switch to "full" language because remaining-percent copy becomes less helpful.
- If automatic compaction is enabled, the tooltip should say the app automatically compacts context.
- If compaction depends on model/provider/account state, hide that promise when it is not true.
- Do not use vague "memory" language for context-window compaction; memories and transcript compaction are different user concepts.

Manual compaction should be an explicit command:

- Provide a slash command or command-menu action named "Compact."
- Describe it as compacting this thread's context.
- Require an existing conversation ID.
- Disable it while a response is in progress.
- Require an empty composer so compaction cannot accidentally discard or reinterpret an unsent draft.
- Keep it available as a power action, not as a scary warning modal.
- If no conversation exists, hide or disable the command rather than creating a fake compaction event.

Automatic compaction should be visible but low-noise:

- When compaction starts automatically, show an in-progress divider such as "Automatically compacting context."
- When it completes, show a completed divider such as "Context automatically compacted."
- Use a lightweight icon only in completed state if it improves scanning.
- Render dividers as timeline separators, not assistant prose.
- Keep manual and automatic source labels distinct.
- Do not collapse the divider into old tool chatter; it is part of the conversation lifecycle.

Compaction progress is not ordinary reasoning:

- If a turn contains only context-compaction progress, suppress the normal turn-collapse toggle and show the compaction placeholder.
- Do not show a generic "Thinking" placeholder when compaction is already explaining the wait.
- Do not summarize compaction as a tool call, shell command, or user message.
- If compaction is in progress, keep composer controls honest: the agent may not be ready for new work even though no shell command is running.

After compaction completes:

- Preserve transcript readability; old turns should still exist as history even if the runtime context has been summarized.
- Preserve message actions, citations, generated resources, and artifacts.
- Keep search behavior honest: search should find transcript content that remains mounted/indexed, while runtime context may be different.
- If a future answer depends on compacted context, avoid pretending that every old detail was still sent verbatim.
- Do not erase pending comments, queued follow-ups, unsent drafts, side-panel tabs, or selected artifacts.

Failure and recovery rules:

- If manual compaction fails, show operation-specific failure feedback and keep the draft/composer state intact.
- If automatic compaction fails but the agent can continue, show a non-blocking warning or status row.
- If automatic compaction failure blocks the run, make that a blocker rather than a silent stream error.
- If compaction changes model/context accounting, refresh the context meter after the event settles.
- If a compacted thread is forked, copied, exported, or reopened, preserve the fact that compaction happened as a timeline event.

The context rule: context compaction is lifecycle infrastructure, not hidden cleanup. Show the budget near submit, make manual compaction explicit and draft-safe, show automatic compaction as a timeline divider, and preserve user-visible history even when runtime context has been compressed.

## Diff And File Viewer Micro-HCI

Diff and file review surfaces are where coding-agent trust is either earned or lost. They need first-class controls, not a generic text viewer.

Diff file context menus are dynamic. They should build actions from the current file, selection, and available open targets.

Diff file context menus should include:

- Request changes.
- Open in primary target.
- Open with alternate target submenu.
- Copy selection.
- Copy path.
- Toggle line wrap.

Diff context menu rules:

- "Request changes" should always be first when comments are available.
- "Open in {target}" should appear only when there is a primary open target.
- "Open with" should appear only when alternate visible targets exist.
- Alternate open targets should show target labels and icons.
- Put a separator between open-target actions and utility actions.
- "Copy selection" should be disabled until the current text selection is non-empty after trimming.
- "Copy selection" should copy the actual selected text from the window selection.
- "Copy path" should be enabled only when the file can be opened/copied.
- "Toggle line wrap" should remain available even when no open target exists.
- The context menu provider should compute items lazily so selection state is fresh when the menu opens.

The request-changes action should create a comment or draft comment anchored to the selected line or file. It should not become a vague chat message disconnected from the diff location.

Workspace file previews should include:

- Breadcrumb or path context.
- Open in editor button.
- Options menu.
- Copy path action.
- Word wrap toggle.
- Rich view toggle when supported.
- Artifact preview toggle when supported.
- Git blame toggle when supported.
- Loading state.
- Unable-to-load state.
- Too-large-to-preview state with size and limit.
- Unsupported file type state.

Workspace file viewer header behavior:

- Provide an "Open in editor" icon button near the breadcrumb/path.
- Give that button both tooltip text and an aria label.
- Keep file viewer options in a menu aligned to the end of the header.
- The options trigger needs an aria label such as "File viewer options."
- Hide controls that are not supported for the current file or host instead of showing dead toggles.

Workspace file viewer options should include:

- Copy path.
- Enable rich view when an artifact preview is available.
- Enable/disable rich view when the current file type supports rich rendering.
- Enable/disable word wrap.
- Show/hide git blame when blame is supported.

Option semantics:

- Copy path copies the full file path and closes the menu.
- Enabling artifact preview should switch the viewer to a rich rendering mode when possible.
- Rich view toggles should switch between source/fallback and rich preview without losing the tab.
- Word wrap should toggle between wrap and horizontal scroll.
- Git blame should show a selected/check indicator when enabled.
- Git blame should log an explicit event when the user enables it, because it can trigger repository metadata work.
- Every menu selection should close the menu after it applies.

File viewer options should be persistent enough that users do not repeat the same setup every time they inspect a file. Word wrap, rich view, and git blame are reading preferences.

Git blame belongs in a tooltip or gutter affordance, not inline noise. When enabled, it should show author, commit, date, and pull request where available, and link out through the browser when repository URLs exist.

Git blame behavior:

- Fetch blame only when the feature is enabled, the user has toggled blame on, and a workspace root is available.
- Cache blame briefly so moving around a file does not refetch constantly.
- Index blame by line number for fast gutter lookup.
- Show blame details from a gutter tooltip or selected line state.
- Include labeled fields for author, commit, date, and PR.
- If repository web URLs are available, open them through the host browser command.
- Let clicking/activating a blame gutter entry toggle the active blame line.

Line selection and comments should work in both diff and file-preview contexts:

- Hovering a line reveals the comment affordance.
- Selecting a line range creates a range-aware draft.
- Existing comments render as annotations.
- Focus or mouse activity should set the active find/search scope to diff/file when relevant.

File viewer line/comment behavior:

- Enable gutter utility controls.
- Enable line selection.
- Track the line under the pointer so context-menu "request changes" can target it.
- A gutter utility click on a selected range should create a draft comment on the final selected line and include the range start.
- A single-line request should create a draft comment for that line.
- Avoid creating a duplicate draft when an annotation already exists for that line/side.
- Render both saved comments and draft comments as line annotations.
- Clear selected lines when the corresponding draft selection is cleared.
- Register the file contents as the active diff/file search source while the file viewer is mounted.
- On focus or mouse down inside the viewer, set find/search scope to diff/file.

File preview states:

- Show "Loading file..." while file contents are being read.
- Show "Unable to load file" on read errors.
- For oversized files, show "File is too large to preview" plus a detail line with actual size and preview limit.
- Format sizes as bytes, KB, or MB.
- Image, markdown, and PDF previews should use rich preview components when available and fall back to source/error UI when preview rendering fails.
- Missing image/PDF previews should show a specific missing-preview fallback rather than a blank panel.

Scroll and initial-position behavior:

- Preserve scroll position in tab state.
- Restore prior scroll position when the tab remounts.
- If an initial line is supplied and no prior scroll exists, scroll that line into the center after the code renderer finishes.
- Use a bounded retry loop with animation frames and a timeout so failed line lookup does not spin forever.

Large or unsupported previews should not dead-end. Offer open-in-editor, copy path, and reveal/open-with actions where possible.

## Anchored Selection, Comments, And Annotation UX

Agentic review works best when feedback stays attached to the thing the user meant. Treat selections, comments, annotations, screenshots, and PR replies as anchored context objects, not loose chat prose.

Selection acquisition has two modes:

- **Text selection acquisition:** a readable surface detects a text selection and shows an anchored "Add to chat" overlay.
- **Line/range selection acquisition:** a diff or file surface lets the user click, drag, shift-extend, or use the gutter utility to select a line range.

Text selection overlay rules:

- Place the overlay near the active selection without covering the selected text when possible.
- Use a small icon plus a text label; a lone floating icon is too ambiguous for a high-trust capture action.
- Prevent mouse down from clearing the underlying selection before the app captures it.
- Convert captured text into a visible selected-text chip in the composer.
- Do not put the full selected text in the composer chip; use a localized count summary and keep full content inspectable through the sent message/context system.
- Clear the overlay if the selection disappears, the surface unmounts, or a higher-priority modal opens.

Line and diff selection rules:

- The line-selection manager should own pointerdown, pointermove, pointerup, pointercancel, hover, click, and cleanup.
- Left-click drag should create a range; shift-click or shift-drag should extend from the current anchor.
- Clicking a selected single line again can clear that selection, but only after pointerup confirms it was not a drag.
- Selection needs side awareness in split diffs: left and right ranges are not interchangeable.
- Render selected line numbers and selected line bodies, not only a border or gutter mark.
- Selection rendering should be throttled through animation frames so dragging across a large diff does not stutter.
- Cleanup must detach document-level pointer listeners, remove hover state, clear queued selection rendering, and remove utility nodes.

Gutter utility behavior:

- The hover utility should appear only when comments or line actions are available.
- The utility should follow the hovered line number rather than floating at a fixed panel location.
- If the user starts a drag on the gutter utility, preserve the selection anchor and stop propagation so row-level clicks do not fire.
- Gutter utility activation should produce a draft comment on the selected range's final line, with the start line retained as range metadata.
- Avoid creating duplicate draft comments when a saved or draft annotation already exists at the same line/side.
- If comments are unavailable, hide the utility instead of presenting a disabled plus button with no recovery path.

Annotations should be rendered as first-class line content:

- Existing comments and draft comments render inline as line annotations.
- Split diff annotations must keep both sides vertically aligned; annotation height should be measured and synchronized across columns.
- Annotation slots should be stable so rerendering a large file does not duplicate, reorder, or orphan comment nodes.
- Partial file renders should preserve annotations outside the current viewport or restore them when the range remounts.
- Collapsing a file should remove heavyweight code rows but keep enough header metadata to show that comments exist.
- Saved comments, draft comments, review findings, and generated annotations should be visually distinct without inventing a different interaction grammar for each.

Comment attachment packaging:

- Browser/PDF annotations, selected browser regions, diff comments, and file comments should all package source, body, path or pseudo-path, line range, side, host, cwd, and any captured screenshot/region metadata.
- Browser pseudo-paths should display as browser targets, not fake local files.
- PDF pseudo-paths should display as PDF targets, not fake local files.
- Browser region attachments should say selected region attached.
- PDF annotation attachments should say PDF annotation attached.
- Diff comments should preserve left/right side labels and line ranges.
- If a diff path can resolve against the cwd, the metadata row should be clickable and open in the side panel at the right file/line.
- If a path cannot resolve, it should still be displayed with breakable text and tooltip-safe full detail.

Composer and transcript rules:

- Draft comments appear as count chips in the composer, grouped by annotation/comment kind.
- Removing an annotation/comment chip should remove only that context class, not all attachments.
- Context-only turns with comments or annotations are valid; do not force filler text.
- Sent user messages should render comment and annotation chips beside the message so the transcript explains what the agent saw.
- Hover/focus on a sent comment chip should show a bounded tooltip or popover with the comment body and source metadata.
- If explicit annotation/comment chips are shown, suppress duplicate comment counts inside the normal user-message body row.
- Failed submit, failed queue, failed steer, or failed edit must restore the selected text and comment attachments.

Browser comment overlay runtime rules:

- Mount the browser annotation UI in an isolated shadow root and replace its children on initialization. This keeps the product overlay from inheriting arbitrary page CSS and lets the runtime dispose cleanly.
- Keep the overlay fixed at `inset: 0` with `pointer-events: none` by default. Only comment markers should opt back into pointer events, so the page remains usable outside explicit comment interactions.
- Treat host sync as the owner of comments, locale config, interaction mode, viewport scale, and zoom percentage. The preload can cache initial state, but every visible overlay state should reconcile from host messages.
- Queue select, create-at-point, restore-editor, and close-editor messages that arrive before the React overlay subscribes. Browser comments often race page load, so user intent should survive preload timing.
- In browse mode, clear hover snapshots, selected comment IDs, draft region selections, open editor targets, screenshot targets, and suppression flags. Exiting comment mode should feel like a complete reset, not a half-disabled page.
- In comment mode with no open editor, inject a crosshair/comment cursor and disable text selection across the page and accessible frames. This prevents accidental page selection while the user is choosing an annotation target.
- Only honor trusted primary pointer and click events. Ignore synthetic events for anchor creation, drag selection, escape handling, and marker activation.
- Element comments can be created from hover/click, from a host "create at point" command, or from a right-click action. Preserve the right-click target for a short window so the context-menu Comment action anchors to the element the user actually invoked.
- For host-created point comments, retry element lookup over a couple of animation frames before giving up. Dynamic pages often mutate immediately after the host issues a command.
- Region comments should start on primary left pointerdown, update a drag rectangle on pointermove, and create only when the final pointerup has a real region. Do not open an editor for a click that never became a region selection.
- Region creation should send the host both the region anchor and a `wantsScreenshot` signal, then suppress the follow-up page click. A screenshot-backed region comment is a richer context object than a naked coordinate box.
- Escape should cancel an active region drag first. If no drag or editor is active, Escape should exit comment mode through the host rather than silently doing nothing.
- While a comment editor is open, recompute the anchor on scroll and resize and send update-anchor messages to the host. If the original element can no longer be resolved, keep the saved anchor state and null out only the live element pointer.
- Saved browser comments should render as numbered accessible marker buttons. The temporary draft marker should be a button too, with an accessible label that focuses the unsaved comment editor.
- Marker click behavior should respect editor modality: if any editor is open, clicking another marker focuses the editor instead of switching targets underneath the user.
- Hovering a saved marker should show a compact comment preview near the anchor. Keep it single-line with ellipsis; long comment text belongs in the editor or transcript, not in a floating overlay.
- When the host asks for a comment screenshot, isolate that comment's highlight/marker view and send screenshot-ready on the next animation frame. The capture path should know exactly when the overlay has settled.
- Metadata hovercards should expose practical inspection facts: element tag, size, computed text color, and font. Keep labels and values in a two-column grid so designers can scan the target without opening devtools.
- Scale the overlay inversely to browser zoom and derive marker, label, tooltip, and preview sizes from viewport-scale CSS variables. Agent annotation UI must stay visually attached to the page at non-100-percent zoom.
- Recompute overlay positions on window/frame resize, page/frame scroll, and relevant DOM mutations such as class, style, hidden, inert, popover, and aria state changes. Anchors on dynamic pages drift unless the runtime watches layout-affecting changes.
- Install pointer, key, scroll, resize, blur, and context-menu listeners across accessible documents/frames, and remove all of them on cleanup. Browser comments should not leave global handlers behind after the page or mode changes.
- Intercept mouse back and forward buttons at preload level and route them as typed browser navigation commands. Otherwise hardware-button navigation can bypass the app's browser state and confuse the agent/session model.

PR comments and replies are external write actions:

- Inline PR code-review comments should show pending state per target position.
- Posting success should toast and refresh the comment query.
- Posting failure should keep the draft text and surface the error near the comment composer.
- Reply composers need a placeholder naming the reply target and a cancel control with tooltip and aria label.
- `Cmd+Enter` or `Ctrl+Enter` should submit a PR comment/reply, but only when the body is valid and no posting mutation is pending.
- The post button should have state-specific accessible labels: post comment, post reply, posting, disabled.
- Pending replies should show the current user's avatar or a stable fallback avatar label.
- Telemetry should distinguish a new code-review comment from a reply and include the surface, not the comment body.

The design rule: every piece of human feedback must retain its anchor. If a comment starts on a browser region, PDF annotation, diff side, PR thread, selected code range, or file line, every chip, transcript row, queue packet, side-chat handoff, and retry path must preserve that anchor until the agent receives it or the user removes it.

## Thread Find And Scoped Search

Find-in-thread is a supervision tool. It lets users recover facts from long transcripts, inspect diffs, and jump across the work surface without manual scrolling.

The find surface should be a lightweight portal overlay, not a route change. It should appear fixed near the top-right of the workbench, float above the transcript, and avoid rendering when another app dialog overlay is open.

The find bar should support:

- Search chat scope.
- Search diff scope.
- Scope toggle buttons with `aria-pressed`.
- Search input placeholder that changes by scope.
- Loading/spinner state while indexing or searching.
- Selected text seeding from the active selection.
- Focus and select-on-open behavior.
- Keyboard shortcut registration.
- No conflict with ordinary input fields.

Find surface anatomy:

- Input area.
- Chat/diff scope toggle area.
- Previous/next result controls.
- Result count label.
- Close button separated by a small divider.
- Single rounded frame with a fixed practical width and max viewport width.
- Pointer events only on the frame, not on the surrounding overlay.

When the browser panel is focused, find-in-thread should delegate to browser find instead of hijacking the transcript. This preserves the user's mental model: the shortcut searches the surface they are currently working in.

Scope behavior:

- If focus is in the browser panel, open browser find.
- If focus is in the transcript or diff panel, open the thread find bar.
- If the find input is already focused, toggling can switch between chat and diff search.
- If the user had selected text before opening find, seed the search with that text unless it contains line breaks.

Search state should be shared but scoped:

- Store open/closed state separately from query text so closing find can clear query, result, loading, and active-match state in one reset.
- Store preferred default domain separately from current active search domain so a diff panel can default find to diff without permanently changing ordinary chat find.
- Keep conversation and diff result selectors domain-checked against the route context ID; stale results from a prior route or domain must not render as current matches.
- Debounce live searching after query/domain changes, but run immediately when the user presses Enter and the current result is stale.
- Abort stale searches and stale ensure-visible calls when query, domain, route, or active result changes.
- Preserve scroll before clearing diff results so clearing a search does not jump the review pane.
- Wrap previous/next navigation modulo the result count instead of trapping at the beginning or end.
- If the active match index is already selected and the user requests it again, re-run ensure-visible rather than silently doing nothing.

Conversation search should index user-visible discourse, not every renderer node:

- Trim the query; empty queries return an empty result object with zero matches and no capped state.
- Build turn keys from durable turn IDs and fall back to a turn-index key only when a turn ID is missing.
- Only include renderable turns after the same visibility/background-subagent filtering used by the transcript renderer.
- Index non-empty user-message text units.
- Index only the final assistant message in a turn, after converting its rich content to searchable text.
- Exclude intermediate assistant fragments, tool rows, approval cards, generated resources, and hidden technical detail from the default chat search corpus unless the product adds a dedicated detail scope.
- Build match IDs from domain, turn key, unit ID, and start offset so the active match can be re-found after virtualization or rerender.
- Cap returned matches around a fixed maximum and preserve total match count separately so the label can say more matches exist.
- Store a snippet with bounded before/match/after text for search-result logic, even when the UI only shows counts.

Browser delegation should check both:

- The right panel is open on the browser tab for the current conversation.
- Focus is either inside the browser webview or inside the right-panel focus area.

If both are true, dispatch a browser-panel "open find" command instead of opening transcript find.

Input behavior:

- Use a stable input ID so focus restoration and selected-text seeding can find it.
- Focus and select the input on open using an animation-frame handoff.
- Put `aria-busy` on the input while search/indexing is running, and keep the loading spinner decorative.
- Enter should jump to the next result.
- Shift+Enter should jump to the previous result.
- Escape should close the find surface, not send a composer stop/submit action.
- The previous/next buttons should use explicit aria labels and disable when there are zero matches.
- The result-count row can animate open only when search has actually run; a newly opened empty find bar should not immediately claim "0 results."
- A capped result set should say "{active} / {matches}+ results" so the user knows more matches may exist beyond the search cap.
- Set `aria-busy` while search is loading.
- Show a spinner in the input row while loading and a search icon otherwise.
- Placeholder changes by scope: "Search chat..." or "Search diff..."
- Accessible label can remain "Find in chat" if the scope buttons expose the active domain.
- Enter navigates to the next result.
- Shift+Enter navigates to the previous result.
- Escape closes find.
- Changes update the shared search query immediately.

Scope toggle behavior:

- Chat scope button label: "Search chat."
- Diff scope button label: "Search diffs."
- Active scope uses pressed state and active color.
- Inactive scope uses description color.
- Clicking a scope changes the search domain without closing the find surface.
- The global find shortcut should toggle scope when the find input is already focused.

Selected-text seeding rules:

- If focus is in a text input or textarea, use that control's selected range.
- Otherwise use the window selection.
- Trim whitespace.
- If the selection is empty, do not seed.
- If the selection contains a newline, seed an empty string instead of a multi-line query.

Result navigation and labels:

- Disable previous and next buttons when there are zero matches.
- Show "0 results" when search has run and no matches exist.
- Show "{active} / {matches} results" when result count is known.
- Show "{active} / {matches}+ results" when results are capped.
- Animate the result label and navigation row open/closed with max-height, translate, padding, and opacity changes.

Highlighting should be DOM-resilient:

- Remove existing find marks before re-highlighting a scope so rerenders do not leave duplicate highlights.
- Apply a distinct class for active match separate from normal match styling.
- Attach a data attribute containing the match ID to each highlight so navigation can locate it without relying on text offsets in the live DOM.
- Inject highlight styles into shadow roots when searching diff/rendered surfaces that may contain shadow DOM.
- Ignore scripts, styles, textareas, contenteditable nodes, line-number columns, and explicit skip regions while walking text nodes.
- Treat mutations caused only by mark insertion/removal as internal find mutations, not as content changes that should restart highlighting.
- Scroll the active match into the center of the container, and if it is not present yet, poll on animation frames with a timeout so virtualized or lazy-rendered content can appear.

Diff search needs a dedicated provider:

- Search hunk text by file path and hunk ID, not by flattened DOM text alone.
- Map each match back to line start/end and addition/deletion side when line-span metadata can prove the side.
- If line-span metadata is absent, derive approximate line numbers for contiguous hunks and fall back to the hunk range for non-contiguous mappings.
- Prefer host-side review search when the diff is ready, local, uncapped, and backed by a review summary source; fall back to already-loaded diff hunks otherwise.
- In capped review mode, search only the visible/selected subset until the user requests more matches.
- Provide a "Load more matches" affordance when capped review search has more files to expose.
- When clearing diff results, maintain the selected file's relative scroll position across rerenders.

The find UI should be compact and floating enough not to reflow the transcript. It should still have a screen-reader title/description and visible scope controls.

## Transcript Virtualization And Scroll UX

Long agent sessions should stay fast without making search, collapse, or scroll behavior feel broken. Virtualization is an implementation detail; the user should experience a stable transcript.

Conversation detail level should be a user-facing rendering preference:

- Preserve a stored conversation-detail mode instead of hard-coding the transcript density.
- Treat prose/summary mode and command/steps mode as renderer modes, not as different transcript data.
- Normalize legacy or backend-specific values into the closest current mode so old settings do not break display.
- If a legacy execution-steps value exists, map it to the command/steps detail mode rather than showing an unknown mode.
- Detail level should be part of row-render memoization so switching it intentionally rerenders transcript rows while ordinary streaming does not churn old content.

Virtualized transcript rows need stable identity:

- Key rows by durable turn keys, not array indexes.
- Attach a `data-turn-key` or equivalent to the measured row container.
- Measure row height after render and preserve the total spacer height so the scrollbar does not jump.
- Use overscan above the visible window so fast reverse scrolling does not reveal blank gaps.
- Memoize row rendering against conversation ID, host ID, turn key, detail level, cwd, collapse state, parent context, app rendering settings, and resolved app metadata.

Search must cooperate with virtualization:

- Wrap searchable user and assistant content in stable content-search unit keys.
- Give each turn container a stable content-search turn key.
- A search scroll should first uncollapse the target turn when it was manually or automatically collapsed.
- Wait for the uncollapse/layout pass before calling the virtualized list's scroll-to-key API.
- Support abort signals so a new search, closed find bar, or route change can cancel stale scrolling.
- After scrolling to a target, wait one layout tick again before trying to query or highlight the target content.
- If the virtualized API is not ready, throw/log a specific internal error rather than silently doing nothing.

Search targets should land on meaningful content:

- Search-unit keys should point to user messages, assistant messages, and other readable transcript bodies, not every tiny rendering fragment.
- Tool rows and generated resources can be searchable when their summary text is meaningful.
- Collapsed tool details should not steal the primary search target unless the user expands them or searches a detail scope.
- Diff/browser/file scopes should use their own search provider instead of pretending everything is chat text.

Scroll-to-bottom is a supervision affordance:

- Show a floating "Scroll to bottom" button only when the user is away from the latest content.
- Anchor it just above the composer/above-composer tray so it does not cover the input.
- Clicking it should call the virtualized list's scroll-to-bottom API, not approximate with document scrolling.
- Hide it when the user is already near the bottom.
- Keep the button accessible and labeled, because it is often the fastest way back to a running agent.

Auto-scroll rules should protect user intent:

- Stay pinned to bottom while the user is watching the current run and has not manually scrolled away.
- Do not yank the viewport to completed old tool rows, background updates, or search result changes.
- Preserve distance from bottom when rows above the viewport change height.
- For active streaming output, update smoothly enough to remain readable but never fight manual scroll.
- When a search result or explicit jump opens a collapsed turn, prioritize the requested target over bottom pinning.

Heavy offscreen content should be deferred carefully:

- Defer offscreen diff rendering in long transcripts.
- Do not defer content that is currently expanded for inspection.
- Avoid content-visibility optimizations for expanded MCP/app frames that need normal layout measurement.
- Keep generated resource cards and final assistant text mounted enough for search and copy behavior to remain consistent.

The rule: performance must not break the transcript contract. Every turn still needs stable identity, searchable content, predictable scroll restoration, and a clear way back to live work.

