# Conversations, Timeline, Tool Calls, Approvals, Decisions

## Conversation States

Model conversation state as a finite state machine, not as one `isRunning` boolean. The state must decide the header status, task-row chip, composer primary action, above-composer attention target, side-panel availability, notification behavior, and recovery route. Users should always know: does work exist, who owns the next action, what is safe to click, and whether the transcript is writable, read-only, resumable, or missing.

Canonical states:

- **Empty/new chat:** no conversation record exists yet. The composer is focused, project/run-location/model controls are visible, new-chat prefills are editable, and no transcript chrome should pretend that work already exists.
- **Composing:** the user owns the next action. Text, files, images, selected text, comments, prior conversation, PR checks, review findings, and context-only chips all count as intent. The primary button submits only when the structured draft passes validation.
- **Submitting:** the UI is packaging payload, resolving uploads, collecting workspace roots, and prewarming or starting the run. Duplicate submit is blocked; attachments and chips remain visible until the submit succeeds.
- **Running:** the agent owns the next action. The transcript streams typed activity, the composer exposes stop plus queue/steer depending on policy, the latest active turn stays pinned near the composer, and task/sidebar rows show active/loading status.
- **Resuming:** an existing conversation exists but the runtime stream is not fully attached. This is different from running: show a resume/loading affordance, suppress destructive edits, dedupe resume errors, and recover after reconnect or app-server restart by marking affected threads as needing resume.
- **Needs resume:** the thread is durable but inactive until the user or runtime resumes it. Local and remote rows should have an explicit `needs-resume` or idle/loading state instead of looking completed.
- **Blocked on approval:** a command, patch, MCP, permission, or auto-review decision owns attention. The approval card or auto-review row becomes the main focus; task rows show an awaiting-approval chip; composer behavior should avoid implying that ordinary chat text is the primary unblocker.
- **Blocked on user input:** the agent asked a structured question or a pending request expects a response. Show an awaiting-response chip, focus the request card when appropriate, and keep the user's answer tied to the request payload rather than treating it as generic chat.
- **Queued follow-up:** the user has authored intent while the agent is still running. Keep the queued packet visible above the composer, preserve every attachment/context/comment, and distinguish "send now", "steer", and "retry later" timing.
- **Background work:** terminals, subagents, automations, or heartbeat threads continue outside the foreground turn. Represent them in trays, panels, task rows, or notifications with stop/open/read actions; do not bury them in stale transcript text.
- **Interrupted/stopped/cancelled:** the agent was stopped by the user, host, policy, or error. Preserve audit rows and partial output, keep completed work inspectable, and expose resume/continue/retry only when the backend can actually honor it.
- **Final answer started:** prior tool chatter becomes eligible for auto-collapse. The final answer should take reading priority while hidden work remains recoverable through summaries and search.
- **Reviewing result:** the user is inspecting answer, diff, browser, file, terminal, resources, citations, or generated artifacts. Composer remains ready for follow-up, but side-panel and message action focus may temporarily own shortcuts.
- **Read-only or follower:** the user can inspect but not own the stream. Header/task status should say follower or read-only through behavior and disabled controls, not by letting submit fail late.
- **Missing conversation:** the route points to a conversation that is absent. Show a clear not-found toast or recovery route; do not render an empty new chat that silently loses the user's mental model.
- **Missing or cleaned-up workspace:** the conversation exists but its working directory or worktree is gone. Show a banner with title/body, restore CTA when a snapshot exists, missing-directory copy when it does not, success/error toasts, and query/session refresh after restore.
- **Archived:** the thread is intentionally removed from active navigation. Confirm archive actions, explain where archived chats can be found, and keep unarchive/reopen paths distinct from not-found or deleted states.

State transitions should be explicit:

- Empty/new chat -> composing when any editable draft or context appears.
- Composing -> submitting only through a validated submit action.
- Submitting -> running after the runtime accepts ownership; submitting -> composing on recoverable upload/package failure with draft intact.
- Running -> blocked on approval or blocked on user input when the next runtime event requires a human decision.
- Blocked -> running after a valid decision response; blocked -> interrupted when the user denies, skips, or stops.
- Running -> final answer started when assistant prose begins; final answer started -> reviewing result when streaming completes or the user opens an artifact.
- Any active/resuming state -> needs resume after reconnect, app-server restart, lost owner stream, or stale runtime attachment.
- Needs resume -> resuming -> running when the runtime reattaches; needs resume -> error when no rollout/session can be found.
- Reviewing result -> composing when the user starts a new follow-up; reviewing result -> fork/setup when the user branches old context into a new chat or worktree.
- Existing conversation -> missing conversation only through failed lookup; missing conversation should route back, show a toast, or use a known local-conversation override instead of silently resetting.
- Existing workspace -> missing/cleaned-up workspace when path checks fail; restore success should invalidate path/git queries and reattach any active session to the restored cwd.

Component ownership rules:

- Header owns identity and coarse lifecycle: project, environment, role, active/loading/error/approval/response/needs-resume, archive/pin/fork/side-chat actions.
- Task/sidebar rows own scanning status: unread, active/loading, awaiting approval, awaiting response, automation/heartbeat markers, archived state, and parent-child thread context.
- The timeline owns audit truth: what was sent, what ran, what was approved, what failed, what was cancelled, and what changed.
- The above-composer tray owns immediate blockers and live background work.
- The composer owns next human intent and must never destroy a draft during resume, route repair, upload failure, or missing-workspace recovery.
- The side panel owns inspectable artifacts and should stay available in reviewing/result states without stealing the transcript's role as history.

Task-row state should be derived, not guessed:

- Treat system-error runtime status as an error row even if other flags still look idle.
- Treat latest-turn system errors as row errors even when the runtime itself is not currently active.
- Map response-in-progress to loading, but keep needs-resume separate so rows can show idle/loading recovery states.
- Awaiting-approval chips should be driven by actual approval, permission, MCP, or pending child approval state, not by text matching.
- Awaiting-response chips should be driven by user-input request state or active runtime waitingOnUserInput flags.
- Environment metadata should distinguish local worktree, remote, remote worktree, grouped local, and projectless chat.
- Branch mismatch warnings should explain that the chat branch reflects the branch active when the chat was last used, and that sending a message can update it.
- Automation and heartbeat automation indicators should be separate badges from ordinary running, unread, or blocked state.

Missing-conversation recovery should be route-aware:

- If a route points at a missing conversation after a real conversation was present, navigate back to the last known conversation route or the shell home path with replace.
- If the conversation is still resuming, wait rather than showing a not-found toast.
- If there is no recovery route and no resume is in progress, show a not-found toast.
- Compact or hotkey windows can use their own home fallback; main windows can route home.
- Do not turn a missing conversation route into a blank new chat without an explicit new-chat intent.

Missing-workspace recovery should refresh runtime ownership:

- Check path existence before showing a missing-workspace banner.
- Only offer restore when the missing path is inside the managed worktree area and a snapshot ref exists.
- If the missing directory is not restorable, explain that the current working directory no longer exists instead of presenting a dead restore button.
- After successful restore, refresh path, worktree, git metadata, snapshot, and conversation-session cwd attachment so the next agent action uses the restored directory.
- If restore fails, show the backend message and keep the banner actionable.

Every visible component should have explicit `idle`, `active`, `pending`, `blocked`, `error`, `empty`, `completed`, `read-only`, `resuming`, `needs-resume`, `missing`, and `archived` presentations where relevant. The important HCI rule is that state should be cross-surface consistent: a task row that says awaiting approval, a transcript approval card, a notification, and the composer primary action must all describe the same reality.

## Stop, Resume, Retry, And Continue UX

Agent apps need a precise recovery vocabulary. Stop, interrupt, cancel, resume, retry, continue, steer, queue, and fork are different actions with different ownership, risk, and UI promises.

Use these definitions:

- **Stop:** ask the runtime to stop the currently running turn or process.
- **Interrupt:** backend or host-level stop request, often triggered by Stop, denial, dismissing a required request, follower forwarding, or policy.
- **Cancel:** abandon a local setup/edit/dialog operation before it becomes durable.
- **Resume:** reattach a durable conversation/run stream after reconnect, app restart, owner change, or remote host recovery.
- **Retry:** repeat a failed operation or failed queued follow-up with the same intent packet.
- **Continue:** submit new intent after prior work, or move work into another execution location.
- **Steer:** send new instructions to a running local conversation without necessarily interrupting the model.
- **Queue:** store a follow-up packet to send later after the current run clears.
- **Fork:** branch from a transcript boundary into a new conversation/worktree, not resume the same run.

Stop behavior:

- The primary composer button should become Stop only when the agent is running and the draft is empty.
- If the draft has content while the agent is running, the primary action should be Queue or Steer, not Stop.
- Stop should be a named icon/button with tooltip and accessible label.
- Escape may stop only when focus/context ownership makes that safe; it should not stop while a terminal, modal, mention menu, command menu, or text input owns Escape.
- Stop should not clear the user's current draft, attachments, queued follow-ups, selected text, comments, or side-panel state.
- Stop should preserve partial transcript output and mark cancelled/interrupted work honestly.
- Stop errors should use operation-specific copy such as failed to stop chat or unable to stop background terminals.
- Stop all background terminals and Stop all subagents should be separate controls from stopping the main agent run.
- If a stop request is already pending, disable duplicate Stop clicks but keep non-conflicting controls usable.
- Followers should not mutate the run locally; follower Stop should send a request to the owner/host and show failure if forwarding fails.

Resume behavior:

- `needs resume` is not completed and not running. It is a recoverable dormant state.
- Sidebar/task rows should expose needs-resume status through a labeled badge or tooltip, not only a red dot.
- Opening a resumable thread should attempt reattachment only when the runtime can own the stream.
- While reattaching, show resuming/loading state and suppress edits that would conflict with stream recovery.
- Resume errors should dedupe per conversation so the user is not spammed by repeated reconnect attempts.
- A resume failure should leave the transcript visible and recoverable.
- If the conversation is missing, show not-found recovery instead of pretending the resume failed.
- If the conversation was archived or is being archived, suppress noisy resume errors.
- Reconnect handling may mark multiple conversations as needing resume, but only the opened thread should ask for visible attention unless background notifications are enabled.
- Remote/cloud task streams should cancel stale stream subscriptions on route change and resume from stored events plus live stream when reopened.

Retry behavior:

- Retry should name the failed operation, not act as a generic "try something."
- Retrying a queued follow-up should preserve the full intent packet: prompt, attachments, comments, selected text, prior conversation, cwd, host, and collaboration mode.
- Retry failed handoff should keep the operation dialog or row visible with prior progress and error details.
- Retry branch/code-review/environment loading should stay scoped to the panel that failed.
- Auto-review one-retry approval is not a blanket allow rule. It records one retry and still routes the action through auto-review.
- If retry keeps failing, offer edit/delete/cancel/remediation where applicable.
- Do not auto-retry destructive or external side-effect actions unless the user explicitly asked or the backend has idempotency guarantees.
- Use stable toast IDs for repeated retry failures so the UI updates instead of stacking identical messages.

Continue behavior:

- Continue should mean "add new work" or "move work forward", not "silently replay the last run."
- Continue in same worktree, new local chat, and new worktree should be explicit fork/handoff targets with disabled reasons.
- Continue from a blocked request should send the structured decision payload, not ordinary freeform chat text.
- Continue after cloud apply/revert should state whether local changes were applied and whether follow-up will happen locally or remotely.
- Continue with a different model should show a typed timeline marker or warning when it changes the run configuration.
- Continue from compact/hotkey windows should use the same route and prefill contract as the main app.

Cross-surface state mapping:

- Header: shows active, resuming, needs resume, awaiting approval, awaiting response, read-only/follower, and missing-workspace status.
- Sidebar/task row: shows running, unread, awaiting input, needs resume, archived, remote/cloud/worktree environment, and active owner/follower dots.
- Timeline: preserves interruption, cancellation, partial output, failed tool rows, synthetic markers, and retry decisions as audit history.
- Above-composer tray: owns live blockers, running background terminals/subagents, failed queued follow-ups, and cleanup/stop controls.
- Composer: owns draft state, Stop/Queue/Steer/Submit selection, direct comment fallback, and interrupted-steer resumption.
- Notification/overlay: escalates only when user attention is needed or a background run completes/fails.

The recovery rule: stopping should never erase work, resuming should never fabricate work, retrying should never change the intent packet silently, and continuing should always make the next owner and execution location visible.

## New Chat HCI

Starting a new chat should be lightweight and stateful:

- Any new-chat action should route to the home/new-chat surface and focus the composer immediately.
- The navigation state should carry a focus nonce so focus can be re-triggered even when the route does not change.
- Prefill should support prompt text and current working directory/project.
- Starting from a sidebar, command palette, project picker, browser context, or plugin card should converge on the same new-chat route contract.
- If a host environment has a native command path, the UI can dispatch that command instead of duplicating logic.
- Starting a new chat should clear draft-scoped permission overrides so the new task begins from the current default permission policy instead of inheriting a one-off previous turn choice.
- The focus nonce should be generated at invocation time, not once per component mount.

User-visible design rule: "new chat" is not only a blank page. It is a prepared task surface with the selected project, mode, model, memory/context settings, and composer focus already correct.

New-chat routing should be a single product primitive with different callers, not one-off navigation code per button. The primitive should accept:

- Optional prefill prompt.
- Optional prefill cwd/project.
- Optional prior-conversation attachment.
- Optional starting composer mode.
- Optional start-in-sidebar hint.
- Focus composer nonce.
- Host/native-shell context.

The focus nonce matters because "New chat" can be invoked while the user is already on the new-chat route. A route change alone may not occur, but the composer still needs a fresh focus/select cycle.

New-chat invocation should be a tiny adapter over the handoff primitive:

- Copy the caller's handoff object, then stamp a fresh `focusComposerNonce` at the moment of invocation.
- In a normal desktop webview, dispatch one host navigation message to the home route with the handoff object as route state.
- In an embedded host that owns native chat panels, use the host command for `newChat` or `newAgentPanel` and keep route details in a short-lived shared prefill only when the host command cannot carry them.
- If the target is the sidebar/new-chat panel, open that panel first, then write the shared composer prefill so the target surface can consume it during initialization.
- Only write prompt prefill into the shared object when the prompt has non-whitespace content; cwd-only handoffs should travel through visible project/cwd state.
- Include `prefillCwd` even when there is no prompt, because opening a new chat in the right project is as important as filling the editor.
- The invocation adapter should not read global UI state other than host/shell capability. All user choices should already be in the packet.

Prefill should mean editable preparation, not automatic submission:

- Put prefilled text in the composer.
- Preserve line breaks and user-editable state.
- Apply prior conversation and requested composer mode from route state when provided.
- Show the selected cwd/project in the composer controls.
- Let the user change model, reasoning, permissions, run location, memory, and attachments before sending.
- Do not hide the source of the prefill if it came from a plugin, browser context, command, or selected workspace.
- Only apply shared prefill before a conversation exists; an existing thread should not be overwritten by a late shared object.
- Preserve structured prompt text with prompt-aware editor APIs when possible; fall back to plain text only for ordinary text.
- If route state provides a focus nonce, store it in local component state and update it whenever the nonce changes; do not rely on initial render only.
- If route state provides prefill text, compare it with the current editor text before replacing so repeated navigation state does not churn the editor unnecessarily.
- Extension-style shells can refocus the composer on window focus while the new-chat page is active, but should remove that listener once a conversation exists or the surface unmounts.
- Desktop/Electron shells can install a capture-phase keydown bridge on the new-chat surface for composer shortcuts, but should suppress it when another modal or blocking surface owns keyboard input.

Shared prefill consumption should be single-use:

- The new-chat composer should read shared prefill only while no conversation ID exists.
- Shared cwd should be applied before shared text so the composer never flashes a prompt under the wrong project selector.
- After applying shared text, focus the editor with the new nonce and clear the shared object immediately.
- Once a real conversation is created, clear any leftover shared cwd and prompt prefill even if the route is still mounted.
- If a shared prefill arrives after the user has started typing, protect the dirty draft and show a recovery choice instead of replacing text silently.
- Shared prefill is a bridge workaround, not a second source of truth; the visible composer state owns what will actually be submitted.

Project/cwd changes on the new-chat surface should update both visible state and route state:

- Choosing a local project sets the shared composer cwd, clears selected remote project state, updates Electron's active workspace root, and replaces the current route state with the new `prefillCwd`.
- Choosing a remote project stores the remote project selection and uses a null local cwd so the composer does not pretend it is in a local checkout.
- Choosing projectless/no-project mode can use `~` as an explicit sentinel, clear the active workspace root, and replace route state with that sentinel.
- Route replacement is important: changing the new-chat project should not create noisy back-button history.

The cwd resolver should be deterministic and user-visible:

- Prefer shared prefill cwd first, because a host bridge may have just opened the new-chat surface for a specific project.
- Then use route-state prefill cwd, because normal desktop navigation owns explicit one-shot handoff state.
- Then use the existing local conversation cwd when the composer is mounted for a follow-up or side chat.
- Then use the selected remote project path when the user chose a remote target.
- Then choose a workspace root that belongs to the app's project/home model instead of blindly picking the first arbitrary root.
- Then use the active workspace root when it is meaningful and not `/`.
- If no better root exists, fall back to the projectless sentinel `~` only when projectless threads are supported; otherwise use `/` as the explicit no-project fallback.
- The footer/project control should render the resolved value, not a separately guessed cwd, so visible state and submission state cannot diverge.

The new-chat project selector should behave like a compact command menu:

- Show a searchable list of projects, not only a static dropdown. Search should match project label, path, repository root folder, and host display name.
- Use distinct icons for local folders, git repositories, managed worktrees, and remote projects so the user can predict where execution will happen before selecting.
- When duplicate project labels exist, add a disambiguating path tooltip instead of forcing long labels into the visible row.
- A selected project row should show a right-side check indicator; the active footer control should still be truncated safely.
- The footer label should say "New chat" or "Work in a project" when no project is selected, instead of showing an empty path.
- Include footer actions for adding a local project, creating a new project option, adding a remote project, and choosing projectless/no-project when those capabilities exist.
- Selecting a local project should close the menu, clear any remote project selection, notify the native shell of the active root, and then update route state.
- Selecting a remote project should close the menu, store the remote project ID, and avoid setting a fake local cwd.
- Selecting projectless should clear the remote project ID, clear the native active root, set the shared cwd sentinel, and replace route state with `prefillCwd: "~"`.
- Log project selection and add-project actions as separate telemetry events so product teams can see whether failures come from discovery, setup, or execution.

Projectless cwd handling needs a real resolution step:

- Treat an empty cwd list or a single `~` value as projectless, not as a real filesystem root.
- Ask the host/runtime for a projectless thread cwd before starting, optionally passing the prompt so the runtime can choose a suitable output directory.
- Preserve three values separately: execution cwd, projectless output directory, and workspace roots.
- If projectless resolution receives a normal workspace-root list, return the first root as cwd, null projectless output directory, and the full root list unchanged. Do not run projectless allocation for normal projects.
- The projectless sentinel should be interpreted before packet creation, not inside the backend start call, because the start packet needs an explicit workspace kind and output directory.
- When the user chose a real folder, use the first folder as cwd and the complete folder list as workspace roots.
- Do not invent a fake project label for projectless chats; show projectless/no-project copy in the controls and rows.
- If projectless cwd resolution fails, keep the composer draft visible and show a recoverable start failure instead of silently falling back to the home directory.

Start-conversation packets should be explicit:

- Include the user input as an input field, not as an implicit side effect of the editor.
- Include comment attachments separately from ordinary file attachments.
- Deduplicate file attachments and newly added files before sending.
- Include workspace roots exactly as selected, not inferred later from cwd alone.
- Include collaboration mode and service tier when those controls are visible.
- Derive permissions from agent mode, workspace roots, and configuration in one helper so composer, compact windows, and extension panels do not diverge.
- Copy the approvals reviewer from the resolved permissions into the packet when the runtime expects it.
- Always include cwd, even when workspace roots carry broader project context.
- Include workspace kind, such as project or projectless.
- For projectless starts, require a projectless output directory and fail before dispatch if it is missing.
- Include memory preferences only when the user or caller supplied them, so absent preferences still mean "use defaults."
- Treat this packet as the audit boundary for a new run: every visible choice in the composer should be represented in the packet or intentionally left to runtime defaults.
- New local starts should resolve config for the chosen host/cwd before building runtime permissions, then start the conversation with deduped file/image attachments.
- The runtime input should begin with the text item, then structured image/comment context items. Generic file attachments and newly added files stay in their own attachment fields.
- Existing local follow-ups should reuse the active conversation ID and send a message into it; they should not allocate a new conversation while a follow-up target exists.
- Worktree starts should create a pending-worktree resource with source workspace root, starting state, local environment config path, prompt, and start-conversation params, then route to setup instead of pretending the chat already exists.
- Cloud starts should send cloud-specific payloads that omit local-only permission controls and include remote task metadata such as task type, repo, and optional best-of-N where the product exposes it.

The start packet should be runtime-ready before the RPC:

- Resolve projectless cwd/output directory before packet construction; do not ask the backend to infer projectless state from `~`.
- Read host config for the selected cwd before deriving permissions so sandbox/approval policy matches the real project.
- Derive permissions from agent mode, workspace roots, and config once, then copy the resulting approvals reviewer into the packet.
- Merge file attachments and newly added files with structural dedupe before dispatch; duplicate context chips should not duplicate runtime attachments.
- Keep comment attachments outside the generic attachments array so browser/PDF/diff comments preserve their annotation semantics.
- Omit optional fields such as service tier or memory preferences when the user did not set them, so defaults remain distinguishable from explicit choices.
- Fail before dispatch if a projectless start has no output directory; a half-started projectless conversation is harder to recover than a visible preflight error.
- The response should be a conversation ID or an explicit pending-worktree route, not an ambiguous "started" boolean.

First-turn preparation can be part of the start boundary:

- If the runtime may need installation or preparation, start the conversation through a path that can run a bounded `beforeFirstTurn` hook.
- Mark per-conversation preparation state while runtime setup is active so the transcript can show why first output has not started.
- Run the first turn in the background when the conversation is projectless or lacks git info, because setup may need to finish before normal project affordances exist.
- Clear the preparation marker in a finally path so a failed install does not leave the new chat permanently looking busy.
- The user should still see the created thread and recoverable setup state; runtime preparation must not hide the conversation allocation.

Realtime voice creation is still a new-chat flow:

- Starting voice should allocate a normal conversation with an empty input packet, explicit workspace kind, config-derived permissions, collaboration mode, and service tier.
- Voice-specific coordination instructions belong in additional developer instructions or equivalent runtime metadata, not in a hidden user message.
- Set a human-readable title such as "New Realtime Voice Chat" immediately after creation so recent-chat lists do not show an empty or generic row.
- Clear any transient collaboration-mode selection after the voice thread is created so the next text chat does not inherit voice-only setup.
- Route to the created conversation with a start-realtime flag or invoke the embedded shell callback; do not leave the user on the blank new-chat surface after voice allocation succeeds.
- On create failure, show a specific "Unable to start realtime voice" toast and keep the project/composer state visible for retry.

Realtime voice should remain one coherent agent session, not a parallel assistant:

- Treat collaboration-mode updates as app-provided control context, not as user utterances.
- Do not verbally acknowledge internal mode updates unless the user asks about voice behavior.
- Derive the live mode from interaction context: visible active realtime thread plus focused app can act like dictation, while hidden, unfocused, or full-width artifact work should shift toward sparse pairing.
- Send collaboration context through a keyed slot and skip duplicate injections so the realtime model is updated when mode changes without polluting the turn stream.
- Use a normal thread title and normal transcript routing so recent chats, notifications, Markdown export, and side panels do not need a second voice-only history model.
- When voice delegates work into the text thread, label the user-message row as sent or steered via realtime voice instead of pretending it was typed.
- Add a tooltip explaining that the visible delegation message may be shorter because the app used the voice conversation as extra context.

Realtime voice lifecycle should expose user-recoverable phases:

- Gate availability on the shell and browser capabilities: desktop/electron shell, visible composer, microphone APIs, and WebRTC support.
- When the composer draft is empty and realtime is available, the primary action can become Start realtime voice rather than a dead disabled send button.
- Start by asking the native shell for microphone permission, opening `getUserMedia`, creating a peer connection, and creating a data channel for realtime events.
- Keep an explicit phase such as inactive, starting, active, and stopping; never overload the ordinary submit loading flag for voice transport state.
- If startup fails because microphone permission is denied, show microphone-specific copy; if startup fails otherwise, show a general realtime-start failure.
- On startup, SDP, WebRTC, realtime error, or unexpected close failures, stop local media, reset voice state, and discard the empty thread if no useful conversation was created.
- On normal stop, close the data channel, peer connection, audio element, and every media track before resetting UI state.

Voice mute controls should distinguish output silence from microphone silence:

- Output mute is a conversation instruction: tell the realtime side to continue text work without spoken audio, and roll back the mute UI if that instruction fails.
- Microphone mute is local device control: disable or enable the audio tracks without injecting a conversational instruction.
- If spoken output is muted, show assistant transcript text as an ephemeral caption and clear it after a short timeout so the footer does not become a second transcript.
- Toggle errors should restore the prior state and use a recoverable toast; silent mute failure is dangerous because the user may think the microphone or speaker is off.
- Realtime voice telemetry should count starts, delegated user turns, and realtime turn starts by event source, but should not log spoken transcript content.

Dictation should share composer mechanics but remain distinct from realtime voice:

- Enable composer dictation only when the composer is visible, the host supports dictation, and realtime voice is inactive.
- Host/global dictation shortcuts should be handled only when the composer editor has focus or a dedicated overlay owns the dictation session.
- If the composer input becomes invisible while dictation is active, stop dictation through the insert path so captured speech is not abandoned silently.
- Insert and send outcomes should route through the same draft controller and submit gate as typed text; dictation should not bypass attachments, cwd, permissions, or blocked-submit explanations.
- Expose recording duration and waveform state through the same footer layout that replaces normal controls during active voice/dictation modes.
- Keep retry capability separate from active recording; retry means retranscribe saved audio, not restart the microphone.

The global dictation overlay should be a tiny status HUD, not a modal:

- Represent phases explicitly: starting, listening, transcribing, and error.
- Request microphone permission, capture mono audio, start waveform capture, and record chunks with `MediaRecorder`.
- Treat empty chunks or extremely short recordings as an empty completed dictation rather than an error.
- When listening, make the compact pill clickable to stop recording; in non-listening states, make it draggable so the user can move the overlay without accidentally stopping work.
- During transcribing, show a spinner and screen-reader status instead of a clickable stop control.
- Keep the waveform canvas `aria-hidden` and expose status text through a polite live region.
- Error mode should widen only enough to show a truncated message plus retry and dismiss buttons.
- Show retry only for retryable transcription failures, and reuse the saved audio blob; do not ask the user to speak again for a network retry.
- Map start failures to concrete copy: allow microphone access, connect a microphone, close other apps using the microphone, unsupported device, or generic start failure.
- Map transcription failures separately: connection retry, rate-limit/no-retry when the API error says so, or generic transcribe retry.
- Tell the native shell when the overlay layout changes between compact and error so the floating window can resize around the content instead of clipping it.

Native-shell integrations need a bridge path:

- If the app is running inside a host with a native command for opening chat, dispatch the host command.
- If the start target is the sidebar chat surface, dispatch the native new-chat command for that surface.
- If the start target is the full agent panel, dispatch the native open-panel command.
- If the host command cannot carry rich route state, write a short-lived shared prefill object keyed for the composer.
- Include both prompt text and cwd in that shared object.
- Write the shared prefill only when the prefill prompt has non-whitespace text; cwd alone should travel through route state or visible project controls.
- Clear or consume shared prefill after it is applied so stale prompts do not leak into later chats.
- Shared prefill should update the shared cwd first, then set editor text, then focus the composer, then clear the shared object. That ordering avoids a visible prompt appearing in the wrong project selector for a frame.
- When a real conversation ID appears, clear any leftover shared cwd/prefill state so future new-chat actions start from fresh visible controls.
- If no native command path exists, navigate to the normal home/new-chat route with state.

This pattern lets the same "new chat" action work from a desktop shell, a VS Code-like sidebar, a command menu, a compact capture window, or a plugin install flow.

New-chat entry points should converge on the same contract:

- Sidebar plus button.
- Global command menu.
- Keyboard shortcut.
- Project row.
- Workspace setup completion.
- Plugin "try in chat" or post-install prompt.
- Skill or plugin creator prompts.
- Browser context action.
- File or selection context action.
- Compact hotkey window.
- Thread header fork/new action when appropriate.

Each entry point may add context, but none should bypass the visible composer. If a workflow wants to propose a prompt, it should prefill the composer and focus it.

Extension and desktop shells can use different route surfaces while preserving the same contract. An extension-only new-thread panel can render the composer directly, while the desktop app can redirect to the normal home/new-chat route. The difference is shell layout, not task semantics.

Host-embedded new-thread panels should still feel like the same workbench:

- Redirect away from the embedded panel when the current shell is not the host type it was built for.
- Put the composing surface inside a `main` landmark with an accessible label.
- Make the root panel focusable so host keyboard/context-menu integration can target it.
- Preserve host context metadata such as a `supportsNewChatMenu` flag for right-click or command integration.
- Leave a reserved main-content area above the composer so banners, setup nudges, and NUX gates can appear without pushing the composer off-screen.
- Hide empty banner stacks with an `empty:hidden`-style rule so the composer does not float below a phantom spacer.
- Hide desktop-only composer chrome when embedded in extension/sidebar shells.
- Keep NUX gates outside the composer itself so onboarding banners do not rewrite draft or submit behavior.

The new-chat surface should visibly initialize:

- Composer text.
- Selected project/cwd.
- Permission mode default.
- Model default.
- Reasoning effort default.
- Speed/service tier default.
- Run location.
- Auto-context setting.
- Memory use/generation controls.
- Attachment tray.
- Welcome or suggestion state when no project is selected.

The product should treat an empty prompt with rich context as a legitimate composing state. A user may open a new chat from a file, selected code, browser annotation, or plugin action before adding text. The UI should show the attached context instead of pretending nothing has happened.

Failure and edge states:

- If the requested cwd no longer exists, show a project/cwd warning and let the user choose a new workspace.
- If the requested workspace belongs to a disconnected host, route to host connection or show a disabled reason.
- If a plugin/action prefill cannot be loaded, still open a blank chat and toast the prefill failure.
- If the composer is already dirty, starting a new chat should not silently overwrite the current draft.
- If a native host command opens a different window/panel, keep the originating surface stable and avoid duplicate chats.

The clean-room rule is that new chat is a state handoff, not just navigation. A high-quality agent interface gives every entry point the same editable, focused, context-aware composer surface.

## New Chat Entry-Point Matrix UX

A high-quality app has many "new chat" doors, but they should all hand off to one task-start contract. The user should never have to learn which button creates a weaker or less contextual chat.

Entry points to support:

- Sidebar New chat button.
- Sidebar project group New chat action.
- Sidebar projectless or modifier-key quick chat.
- Global command menu New chat command.
- Global command menu New chat in project row.
- Keyboard shortcut.
- Native menu item.
- Compact hotkey window home composer.
- Compact hotkey window new-thread page.
- Home starter prompt row.
- Ambient generated suggestion.
- Plugin card Try in chat.
- Plugin install post-install prompt.
- Skill page New skill / skill creator prompt.
- Installed skill Try action.
- App-connect post-OAuth return prompt.
- File or workspace command-menu row.
- Browser, PDF, diff, or selected-text context action.
- Project setup completion.
- Worktree setup completion.
- Fork older turn into new local chat.
- Fork older turn into new worktree.
- Remote/cloud task apply-and-continue local handoff.

Each entry point should declare a handoff packet:

- Intent source, such as sidebar, command menu, plugin detail, skill page, compact window, file viewer, or ambient suggestion.
- Prefill prompt text.
- Prefill cwd or project reference.
- Projectless sentinel when no project should be used.
- Prior conversation reference, if any.
- Selected text/comment/annotation context, if any.
- Starting composer mode, such as plan/default/review.
- Run location preference, such as local, worktree, remote, or cloud.
- Model, reasoning effort, service tier, and collaboration mode when the caller intentionally sets them.
- Focus composer nonce.
- Target shell surface: main window, sidebar panel, compact window, or native host command.

Sidebar behavior:

- A plain sidebar New chat should open the normal editable composer with the current/default workspace context.
- A project-row New chat should prefill the cwd/project for that row.
- A projectless quick action should explicitly clear project state and use the projectless output directory or `~` sentinel.
- Sidebar rows should not create the conversation until the user submits, unless the product has a specific background-start operation with visible pending state.
- If a modifier key changes the target, the tooltip/aria label should change with it.
- A sidebar quick-chat modifier should be live only while the modifier is held and the focused element is not editable. Ignore modifier switching when focus is inside contenteditable, input, textarea, select, or the composer.
- Track modifier state from keydown, keyup, blur, mouse enter, and mouse move so hover labels, icons, and shortcut accessories stay correct even when the user holds the modifier before hovering the button.
- When quick-chat modifier mode is active, swap all three visible cues together: label, icon, and shortcut. Do not only change the click behavior.
- Blur should reset quick-chat modifier state so a stuck Option/Alt state cannot turn future ordinary new-chat clicks into projectless chats.

Sidebar new-chat controls should be stable small targets:

- The normal New chat control can be a compact icon button with a tooltip and shortcut accessory; the visible affordance should not depend on the current thread title.
- The projectless quick-chat variant should reuse the same physical target, not add a second nearby button that competes with search and project rows.
- Modifier state should be derived from global key events plus current focus, then refreshed on pointer enter/move so the label is correct when the pointer arrives after the modifier key.
- If the active element is editable, ignore the modifier so users can type Option/Alt characters without changing the button's meaning.
- The click handler should receive an explicit `{ projectless: true/false }` style flag; downstream code should not re-read modifier state after the click.
- Shortcut accessories should be `aria-hidden` when they are purely visual; the accessible label should carry the current command name.

Command menu behavior:

- A root New chat command opens the same new-chat primitive as the sidebar.
- Project rows should include hidden search values for project label/path/host and route with `prefillCwd`.
- File-search rows that start a chat should attach file context or cwd without losing the file search selection.
- When the command menu closes, focus should land in the composer or the context surface that owns the next action.

Command-menu empty and project rows need real behavior:

- When no chats exist, show an empty state inside the command menu with a "Create chat" action instead of only returning no results.
- The empty-state Create chat action should stop propagation, close the command menu, and then invoke the normal new-chat primitive.
- Project-scoped new-chat rows should register only when project groups are available, and they should be disabled as a group when no project choices exist.
- Give the project-scoped row group an early workspace order so "new chat in project" appears before less common project commands.
- Each project row should search by label, path, host display name, and keywords such as "new chat", "project", and "thread".
- Row icons should distinguish local project, git repo, managed worktree, and remote project so the command menu doubles as a project picker.
- Selecting a remote project should set the selected remote project ID and start a new chat with null local cwd.
- Selecting a local project should clear selected remote project state, tell Electron the active workspace root, and route with `prefillCwd`.
- Close the command menu after selecting the project so the new-chat surface has first focus.

Home and suggestion behavior:

- Starter prompts should either prefill the composer, route to setup, or start an explicit worktree/cloud flow.
- A generated suggestion should not auto-submit unless the UI labels it as starting work now and provides a pending/recovery state.
- Dismissed suggestions should remain dismissed even if the user opens a blank new chat.
- Accepted suggestions should mark accepted only after prefill/setup/thread launch is durable enough to recover.
- Suggestion rows that create a new chat should set plan/default mode first when the suggestion declares it, then prefill the prompt rather than sending immediately.
- Suggestions that continue an existing thread should update that thread's conversation settings before sending the continuation, so model/service tier/collaboration mode do not silently fall out of sync.
- If a suggestion can start in a worktree and the target is a real project, route to pending worktree setup with the prompt and start packet attached.
- If the same suggestion is projectless, require a projectless output directory and start locally rather than routing into worktree setup.

Starter suggestions should have two paths, not one:

- A "new-thread" suggestion should set declared plan/default mode first, then write the prompt into the composer prefill.
- A "continue-thread" suggestion should navigate or attach to the existing thread, synchronize thread settings, and then submit continuation input into that conversation.
- Suggestions that start work immediately must build the same start-conversation packet as manual submit, including config-derived permissions and projectless/worktree decisions.
- Worktree-eligible suggestions should preserve prompt, starting branch, source workspace root, local environment config, and start packet in the pending-worktree record.
- Projectless suggestions should skip worktree setup entirely and require projectless output-directory resolution before start.
- An accepted suggestion should remain recoverable if worktree setup or conversation start fails; do not mark it accepted only because the user clicked it.

Plugin and skill behavior:

- Plugin Try in chat should wait until install/enable/app setup is complete enough for the prompt to work.
- If OAuth is required, preserve the post-install prompt through browser handoff.
- Skill creator/New skill should prefill an editable creator prompt only when the creator path exists.
- Skill mentions from install flows should be visible in the composer before submit.

Compact/hotkey behavior:

- Compact new-thread pages can render the composer directly, but they still use the same handoff packet shape.
- After local conversation creation inside the compact window, route the compact window to the created thread instead of only opening the main window.
- Compact headers should show New chat title, project/environment controls where supported, and a path back to the main window.
- Compact new-thread detail pages should be allowed to opt out of collapse-to-home. A dedicated new-chat page is already home-like, so a global new-thread command should not collapse it again if the page marks `canCollapseToHome` false.
- Compact new-thread pages can set the main-window path to `/`, so "open in main" promotes the same new-chat/home intent rather than inventing a compact-only route.
- Collapsing compact home should not lose a prepared draft.
- Compact home should keep task settings in a small overflow menu rather than sprawling footer controls. Expected rows are Project, Start in, Environment when worktree mode is selected, Branch when git/worktree state exists, and Permissions for local non-cloud starts.
- Compact placeholders should name the execution context: projectless local, local in project, cloud, or worktree in project. A compact composer should not rely on tiny mode chips alone.
- Projectless compact chats should explicitly disable non-local start modes with a tooltip explaining that projectless chats run locally.
- Non-git compact projects should disable cloud/worktree starts with copy that asks the user to initialize a git repo.
- Changing project inside the compact task settings menu should replace route state with the new `prefillCwd` instead of pushing a new navigation entry.
- Compact pointer interactivity should notify the native host when the interactive region becomes active or inactive, so floating-window click-through behavior does not swallow composer and menu input.
- A compact new-thread page can hide the workspace dropdown in the footer if the surface already owns workspace selection elsewhere.
- Decorative compact-home hero icons should be `aria-hidden`; the accessible identity should come from the header title and composer/task controls.

Compact route state should explain the execution target:

- Use route `prefillCwd` as the compact page's selected project source; `~` means projectless, not a literal folder to display.
- If no cwd is present, fall back to the host's first workspace root only after loading completes, then make that choice visible.
- Compact placeholders should change for projectless local, local in project, cloud, and worktree-in-project modes.
- The Start in menu should disable cloud/worktree when the target is projectless, with a tooltip explaining that projectless chats run locally.
- The Start in menu should disable cloud/worktree for non-git local projects, with recovery copy that points to git initialization.
- Changing compact project state should replace current route state; it should not stack browser history entries for every project toggle.
- After a compact-local conversation is created, reopen the ready conversation inside the hotkey window route so the compact surface remains a real owner/mirror, not just a launcher.
- Compact pointer interactivity should be reported to the host while menus or composer controls are active so click-through behavior cannot swallow the prepared draft.

Extension new-thread panels should be shell-specific, not a generic web home page:

- Redirect to the normal home route when the route is opened outside the extension shell.
- Render a `role=main` landmark with an accessible label for the main content area.
- Keep the centered content column narrow and stable, with room for banners above the composer.
- Expose a host context flag that enables the host's new-chat menu only on this surface.
- Reuse home banners and NUX rows, but hide Electron-only composer chrome in the extension panel.
- Keep the composer in the same footer/overlap contract as other new-chat surfaces so prompt focus, banners, and route state behave consistently.

Fork and handoff behavior:

- Forking an older turn into a new local chat should carry source conversation ID, target turn/message boundary, collaboration mode, cwd, and focus nonce.
- Forking into a new worktree should route to a pending worktree setup page rather than hiding setup behind the new-chat composer.
- Branch/worktree/cloud handoffs should show transaction progress and only open a new chat when the target context exists.
- A "continue locally" cloud handoff should say what has been applied locally before opening the local continuation.

Failure behavior:

- If prefill fails, open the composer anyway and show a source-specific failure toast.
- If cwd/project is missing, keep the draft visible and show a project warning or project picker.
- If the host is disconnected, route to connection recovery or show a disabled reason before accepting input.
- If the target surface is unavailable, fall back to the main new-chat route and keep the handoff packet intact.
- If a dirty draft exists on the target new-chat route, do not overwrite it without a visible choice or separate route instance.

The entry-point rule: the caller may add context, but it may not bypass the visible composer, lose recoverability, or create a different class of chat.

## Scratchpad Multi-Task UX

The scratchpad pattern is an experimental but important agentic HCI shape: a user can jot several tasks in a list, start each as its own lightweight chat, and indent a later row to send it as a follow-up to the nearest earlier task. This is not a transcript replacement. It is a task-launch and supervision board.

The scratchpad page should look like a compact operational surface:

- Header title `Scratchpad`.
- Secondary label such as `Experiment` when the surface is not a stable primary workflow.
- Toolbar `Clear` action.
- Full-height scrollable task list centered to the same maximum width as the thread composer.
- Left padding reserved for hover timestamps and status icons so rows do not jump when metadata appears.
- One initial draft row after Clear.
- New draft rows appended after successful top-level submit.
- Separate row state from conversation state; a scratchpad row can be draft, starting, started, queued follow-up, sending follow-up, or error.

The row editor should reuse the normal composer intelligence where useful:

- Use the same rich prompt editor substrate as the main composer, not a separate plain input.
- Enable file mentions and skill mentions in scratchpad rows.
- Sync mention metadata from the current app and skill lists so rows do not offer stale capabilities.
- Scope app and skill mention popups separately so one menu does not mix incompatible mention kinds.
- Keep the editor small: minimum one-line height, stable `24px` inner editor height, and no accidental max-height growth in a list row.
- Disable autofocus except for the currently focused draft row.
- Use the row placeholder as the accessible label.
- Support normal submit from the row editor rather than requiring a separate per-row button.

Scratchpad placeholders should teach indentation without a tutorial:

- Before any submitted work exists, the placeholder is `Add a task`.
- Once there is submitted work, the top-level placeholder becomes `Add a task, or tab for a follow up`.
- An indented draft uses `Add a follow up`.
- `Tab` on a top-level draft indents only when there is already non-draft work to follow up on.
- `Backspace` at the start of an empty-selection indented draft outdents the row.
- Indentation should be visible with a small left offset and a distinct follow-up icon.
- Indentation is semantic, not decorative: it changes whether submit creates a new chat or queues a follow-up to an existing chat.

Submitting a top-level row should create a visible projectless task:

- Trim the row text; empty rows no-op.
- Move the row from draft to starting before creating the chat.
- Resolve the projectless execution context before calling the backend.
- Start the conversation with text input, host ID, `workspaceKind` projectless, projectless output directory, workspace roots, null collaboration mode, and user approval reviewer.
- Attach the resulting conversation ID and first turn ID back to the row.
- Add the conversation to the scratchpad's active conversation set so status and follow-up watchers can observe it.
- Append a new draft row after the submitted row so the user can keep typing.
- On create failure, keep the row visible as error and show a scoped toast such as `Could not create chat`.

Submitting an indented row should queue a follow-up, not blindly create another chat:

- Find the nearest previous row that has a conversation owner: started, queued follow-up, sending follow-up, or recoverable error with conversation ID.
- If no owner exists, treat the draft as top-level or keep it editable rather than inventing a hidden target.
- Store the parent row ID and conversation ID on the follow-up row.
- Set the row state to queued follow-up.
- Dispatch queued follow-ups in the background when their target conversation can accept input.
- Deduplicate sends per conversation so two queued follow-ups cannot race into the same thread at once.
- If the target conversation needs resume, resume it before sending the follow-up.
- While sending, show the row as sending follow-up with a spinner/progress affordance.
- After send succeeds, attach the returned turn ID and move the row to started.
- On send failure, keep the row in error with its parent and conversation ID so retry or inspection remains possible.

Row status should be glanceable but auditable:

- Draft top-level row: neutral task/user icon.
- Draft indented row: follow-up icon.
- Starting or sending follow-up: spinner plus quiet thinking shimmer.
- Started row with in-progress turn: spinner.
- Completed row: success check.
- Failed or interrupted row: error icon.
- Queued follow-up row: follow-up icon, not a success state.
- Error row: error icon, with the row text preserved.
- Awaiting approval chip overrides generic summary and should read `Awaiting approval`.
- Awaiting response chip overrides generic summary and should read `Awaiting response`.
- Active rows can show the latest reasoning/thinking line as a shimmer label.
- Completed rows should not keep shimmering once a stable summary is available.

Completed rows need a short outcome, not a transcript dump:

- Generate a short completion summary from the final assistant response when the task completes.
- While the summary mutation is in flight, show `Summarizing final assistant response`.
- Cache the summary against the exact assistant message so stale summaries do not attach to a later answer.
- If generated summary fails or returns empty, fall back to the first non-empty assistant line.
- If no assistant line exists, fall back to the first safe reasoning line.
- Cap the displayed summary to a compact width and truncate rather than wrapping the entire row.
- Treat the row summary as orientation, not as the audit record. The full conversation remains the source of truth.

Scratchpad rows should route back to full chats:

- A started top-level row's prompt text should be a button that opens the owning conversation.
- Indented follow-up rows can stay static if clicking them would create ambiguous navigation.
- Use underline-on-hover for clickable prompt text, not a separate noisy `Open` button on every row.
- If prompt text truncates, show a tooltip with the full prompt.
- Disable the tooltip when the text fits; do not create empty hover chrome.
- Parse Markdown-style links inside row text and route them through the same safe link renderer as other prompt surfaces.
- Keep link rendering host-aware so local file links and external links follow the normal app handoff rules.

Timestamps should stay out of the way:

- Show a compact left-side timestamp only when the row has a real start time.
- Format it as hour and minute using the user's locale and 24-hour settings when configured.
- Reveal the timestamp on row hover instead of showing a clock column on every row.
- Mark hover-only timestamp text as decorative when it repeats information available through the full conversation.

Clear/reset should be scoped:

- `Clear` resets the scratchpad to one empty top-level draft row.
- Clear should also reset focused row, pending local count, queued row list, and scratchpad summary entries.
- If a product turns scratchpad into a durable workflow, Clear should confirm when it would discard unsent drafts or queued follow-ups. Ephemeral experiments can keep Clear lighter, but the destructive boundary must be explicit.
- Clearing the scratchpad must not delete or archive conversations that were already created from rows.

The scratchpad state model should remain separate from the main transcript:

- Row IDs should be generated independently, such as `scratchpad-0`, `scratchpad-1`, and so on.
- Keep an ordered row ID list for presentation.
- Keep per-row state in keyed atoms or equivalent isolated state so one failed row does not corrupt neighboring rows.
- Keep queued follow-up row IDs in a separate selector/list.
- Keep active started conversation IDs in a separate set.
- Store generated summary entries separately from row state so a summary retry cannot mutate task ownership.
- Watch row state and host readiness to flush queued follow-ups, but do not let a watcher send into a conversation that is already blocked or unavailable.
- Guard duplicate sends with an in-memory per-conversation lock and release it in a finally path.

The HCI principle: a scratchpad is a bridge between notes and agent threads. It should make it cheap to launch many small tasks while preserving the same guarantees as normal chat: editable intent before send, visible ownership, resumable follow-ups, compact outcomes, and full audit access.

## Timeline Event Taxonomy

Render timeline items by meaning, not by internal protocol event. The app should classify at least these event families:

- User messages.
- Assistant text.
- Reasoning/thinking summaries.
- Shell commands.
- File reads/writes/patches.
- Permission requests.
- Command/network/patch approvals.
- MCP/app/plugin tool calls.
- Web search or external lookup.
- Browser/computer-use actions.
- Todo lists.
- Plans and proposed plans.
- Plan implementation prompts.
- Multi-agent/subagent work.
- Background terminal/process status.
- Generated images or artifacts.
- Diffs and review findings.
- Error/status/system events.
- Model/mode/service-tier changes.
- Forks, reroutes, and conversation links.

Typed events enable typed UI. A shell command summary, browser annotation, MCP call, and permission request should never look like four random JSON blocks.

The visible timeline should be a dispatch layer, not a dump layer:

- User messages can specialize into heartbeat-trigger, child-agent delegation, realtime-voice steering, or ordinary submitted-message rows.
- Assistant messages can specialize into code-review output, heartbeat output, streaming placeholder, or ordinary assistant text.
- Tool families should dispatch to purpose-built renderers: web search, shell exec, patch, MCP elicitation, MCP tool call, dynamic tool call, automatic approval review, and multi-agent action.
- Lifecycle/control-plane families should dispatch to compact markers: steered, worked-for, remote task created, personality changed, forked from conversation, model changed, model rerouted, context compaction, and automation update.
- Work-product families should dispatch to review or resource surfaces: turn diffs, generated resources, generated images, and artifact previews.
- Error families need separate renderers for stream errors and system errors so retryable transport failures do not look like model-authored content.
- Todo lists and plans should be typed cards; proposed plan and implementation-prompt events may be owned by request-card surfaces instead of raw timeline rows.
- Permission requests and user-input prompts may render elsewhere as blocker cards or modal affordances; returning no row is acceptable only when another visible surface owns the state.
- Generated images may be suppressed as raw timeline events when they are rendered as inline output or durable resource cards.
- Detail-level modes may suppress unfinished read/search/list shell events until there is a useful summary, preventing the transcript from flashing internal scaffolding.

Turn splitting should produce named slots before visual grouping:

- Pre-user hook rows, for hooks that happen before the first visible user message.
- User rows, including heartbeat-triggered user messages and the first ordinary user message.
- Agent-work rows, after removing state that belongs to blockers or side surfaces.
- Assistant final-answer row, kept separate from tool output so answer actions can attach to it.
- Tool-output rows, such as generated images that should appear after the assistant body rather than as ordinary command chatter.
- Post-assistant rows, including hooks and automatic approval reviews that follow the assistant.
- System-event row, usually a trailing system error when no assistant content owns the end of the turn.
- Unified diff row, todo-list row, proposed-plan row, implementation-prompt row, pending approval row, user-input row, MCP elicitation rows, permission-request rows, remote-task markers, personality/model/fork markers, and reroute markers.

This split is important because collapse and render order are different problems. A pending permission request should be pulled out as a blocker card, not buried inside a collapsed command group. A proposed plan should render as a plan card, not as assistant Markdown. A generated image can be a tool-output artifact even when the raw event appears among agent items.

Agent exploration should be grouped before collapse:

- Consecutive file read, file search, and list-files commands should become an exploration group.
- Reasoning rows that occur during exploration can stay inside that exploration cluster rather than breaking the mental model.
- Exploration status should be "exploring" only when the turn is still in progress and no more important non-exploration agent item is active.
- Exploration summary counts should dedupe normalized read paths using cwd plus path, while counting search and list operations separately.
- Partial streaming read/search/list commands can be hidden in prose-focused detail modes until they produce useful content.

Tool-activity grouping should be summary-driven:

- Group only the semantic types that contribute to a useful work summary: exploration, patch, exec, MCP/tool call, web search, and approved/denied automatic approval review.
- Do not put assistant messages or generic "other" events inside collapsed tool activity.
- Do not collapse a single automatic approval review into a fake tool group; render it as its own row when it is the only item.
- In standard detail mode, avoid collapsing a single non-current exec row unless grouping creates real value.
- If final assistant content has already appeared, collapse the tool activity between assistant messages separately from the currently trailing activity.
- If there is no trailing assistant message yet, treat post-assistant MCP calls carefully so current app/tool state can remain inspectable.
- Use a stable collapsed key derived from the first grouped item: item ID, call ID, exploration first item, web-search query, pending MCP key, or multi-agent status/action.

Pending MCP/app tool calls need their own pre-collapse pass:

- Collect consecutive incomplete MCP tool calls by resolved app or server source.
- Do not combine Computer Use, node REPL, or auto-expanded MCP app calls into generic pending groups when those calls need their own specialized surface.
- When app metadata exists, key by app ID; otherwise key by MCP server name.
- Hide incomplete MCP calls that are already owned by an MCP elicitation blocker for the same server, so the blocker card does not duplicate a dead pending row.
- Keep completed MCP calls in the normal audit trail, where they can summarize as used app/source.

Multi-agent and web-search grouping should preserve user comprehension:

- Consecutive web-search events become a web-search group, with running count derived from incomplete searches.
- Completed multi-agent actions with the same action and status can group into one multi-agent group.
- In-progress multi-agent actions should remain itemized, because the user may need to stop or inspect the live child task.
- Multi-agent group keys should include action, status, and an item ID fallback so repeated groups do not collide.

The active-state predicate should be typed:

- Assistant messages, proposed plans, reasoning, hooks, execs, patches, MCP/dynamic tool calls, automatic approval review, multi-agent action, web search, todo list, user-input, MCP elicitation, permission request, and context compaction each have their own "still active" rule.
- User messages, turn diffs, system/stream errors, steering markers, generated images, fork/model/personality markers, automation updates, remote-task creation, and worked-for dividers are not active merely because they exist.
- A todo list is active while any task is not completed.
- A context-compaction event is active only until it completes.
- A hook is active only while its run status is running.

The implementation standard is simple: every event either becomes a typed visible surface or is intentionally owned by another visible surface. No meaningful runtime state should disappear merely because it was inconvenient to render inline.

## Progressive Disclosure

The high-quality agentic interface succeeds largely because it aggressively reduces cognitive load without hiding important active work.

Required patterns:

- **Classify before rendering:** convert raw events into semantic render units.
- **Group adjacent noise:** combine adjacent tool calls, web searches, MCP calls, and multi-agent steps into groups.
- **Prefer summaries by default:** completed work collapses into a compact line with counts, app/source names, or action labels.
- **Keep active work visible:** running commands, pending MCP calls, and approval blockers should stay more prominent.
- **Auto-collapse old tool activity:** once final assistant text starts, prior agent/tool activity can collapse.
- **Persist manual collapse state:** a user's expanded/collapsed choice should survive re-renders for the same turn.
- **Expose counts:** collapsed summaries should say how many hidden messages or actions are inside.
- **Use "worked for" duration:** when available, collapsed summaries should preserve elapsed effort, not just item count.
- **Animate height and opacity:** transitions should clarify where content went.
- **Disable pointer events while collapsed:** avoid hidden controls catching clicks.
- **Use accessible toggles:** collapsible controls need `aria-expanded`, keyboard activation, and visible focus.

Progressive disclosure should be staged, not improvised:

- First classify protocol events into UI meanings.
- Then split the turn into stable slots such as user intent, agent work, assistant answer, blocker cards, generated output, and post-answer audit rows.
- Then group adjacent low-level work such as file exploration, web search, MCP calls, and matching multi-agent actions.
- Then summarize grouped work from structured counters, not from raw log strings.
- Then choose a view state: visible, preview, collapsed, expanded, or owned by another surface.
- Finally preserve an inspection path through expansion, side panel, file/diff view, raw output dialog, or copy/export.

Never use collapse as deletion:

- A collapsed row still needs a truthful summary.
- A suppressed raw event must be intentionally owned by another visible surface.
- A compact chip must have a path to detail when the detail affects user trust.
- A side-panel preview must keep a route back to source text or file content.
- A hidden body must be pointer-inert and should not trap search/focus unless search explicitly expands it.

Disclosure should prioritize current risk:

- Pending approvals, permission requests, user-input prompts, hard errors, and active background processes stay prominent.
- Current running work can stay expanded or in preview, but completed old work can collapse.
- Generated work products get durable cards or side-panel previews instead of being buried under command chatter.
- Reasoning/thinking gets operational labels and safe summaries, not raw internal traces.
- Status/resource limits belong near submission because they affect the next action, not only in settings.

The product should have a small number of disclosure grammars and reuse them:

- Transcript turn collapse for old work.
- Tool/app accordion for grouped operations.
- Request card for human decisions.
- Chip/popover for attached context evidence.
- Side-panel tab for spatial inspection.
- Modal/dialog only for focused inspection or explicit confirmation.

Recommended collapsible state model:

```text
preview
  - shows the current/running item and a limited body height
expanded
  - shows full scrollable body up to a sensible max height
collapsed
  - shows only summary line and optional count/duration
```

Useful observed sizing conventions to adapt:

- Latest-turn preview above composer: constrained to a medium-height panel rather than expanding the whole transcript.
- Pending tool calls: preview and expanded heights are distinct.
- Long command approval previews: clamp to a few lines, then provide an explicit expand/collapse action.
- Patch previews: scroll inside the approval body rather than stretching the whole composer area.
- Todo details: scroll within a compact region and use fade masks to imply more content.

## Turn Collapse And Render Order UX

A long agent turn should have a deterministic render order and a deterministic collapse state. This prevents the transcript from feeling like a stream of arbitrary protocol events.

Turn collapse should be allowed only when all of these are true:

- The final assistant answer has started.
- The turn was not cancelled.
- The turn contains renderable agent/tool activity.
- The turn has a real renderable agent body; pure user/assistant text should not get an empty collapse wrapper.

When collapse is allowed, choose the state in this order:

- Use the user's persisted collapsed/expanded choice for that conversation and turn when it exists.
- Otherwise collapse by default after the final answer starts.
- Do not auto-collapse when a feature explicitly needs active expansion, such as an auto-expanded app/tool detail.
- Most-recent turns can auto-expand MCP/app details when the app requires setup or inspection, preventing the auto-collapse heuristic from hiding the important app surface.
- If the only renderable body item is context-compaction progress, suppress the normal collapse toggle and show the progress placeholder instead.

Encode collapse eligibility as a pure decision:

- Inputs should be `hasFinalAssistantStarted`, `isTurnCancelled`, `hasRenderableAgentItems`, `preventAutoCollapse`, and `persistedCollapsed`.
- If final assistant output has not started, render expanded and do not show the normal collapsed-work header.
- If the turn is cancelled, render expanded and keep the cancellation/audit rows visible.
- If there are no renderable agent items after grouping, render no collapse shell at all.
- If a persisted value exists, it wins over the heuristic because user intent beats default compaction.
- If no persisted value exists, collapse by default unless a live app/tool detail or other contextual override prevents auto-collapse.
- Treat contextual auto-expand as a view override, not as a persisted user toggle.

Persist collapsed state by conversation ID and turn ID. Do not store it as a global boolean. Users often want one noisy turn collapsed and another important turn expanded.

Cancelled turns should remain expanded enough to explain what happened. A cancellation is itself a state the user may need to audit; auto-collapsing it can hide the reason work stopped.

Turn-body pruning should be explicit when a turn collapses:

- When collapse is allowed, remove the `worked-for` item from the expanded agent body and pass it to the collapsed header as metadata.
- If no worked-for item exists, use the number of hidden renderable agent items as the header fallback.
- Do not count the worked-for item itself as a hidden message.
- If the compact/latest-turn renderer starts after the turn intro, first skip everything after the worked-for boundary when present.
- If there is no worked-for boundary, skip leading hooks and user-message framing until the first non-hook, non-user item.
- Preserve the original turn item order for the expanded body after pruning; pruning should never reorder work.
- The pruning rule should be local to the preview/collapse surface and should not mutate the canonical turn data.

Context-compaction is a special case:

- If the pruned agent body contains exactly one context-compaction item, suppress the ordinary collapse toggle.
- Show the compaction progress/status row in place, because the user needs to know the lifecycle of context recovery more than a previous-message count.
- Do not count compaction progress as generic hidden tool activity.
- When compaction finishes, render the proper completed/automatic/manual compaction marker elsewhere in the timeline rather than hiding it under old-work collapse.

The collapsed agent-body header should include:

- Toggle button.
- `aria-expanded`.
- Count of hidden agent/tool items.
- "Worked for" duration when present.
- Last or most relevant active tool/app label when useful.
- Separator line between the compact header and the assistant answer.
- Hover/focus affordance for the chevron without making the whole transcript look busy.
- If "worked for" is available, prefer that timer as the summary; otherwise fall back to pluralized hidden-message count.
- The chevron direction should reflect expanded/collapsed state and animate between states.
- The header button should be small and focus-ring visible, not an invisible whole-row click trap.

Collapsed-turn header copy should have a strict priority. If a worked-for item exists, render the working/worked timer as the summary. If no worked-for item exists, fall back to a localized previous-message count. Do not mix both into a verbose sentence; the header is a compact affordance, not a second transcript.

The collapsed-turn toggle should be a real button with `type=button`, `aria-expanded`, focus-ring styling, and a tiny chevron that rotates between collapsed and expanded. The button can be compact, but it should not be visually invisible because it is the recovery path for hidden work.

Collapsed state persistence should update only on intentional user toggles:

- Store collapsed state in a map keyed by conversation ID, then by turn ID.
- Treat missing persisted state as "use the heuristic" rather than as always collapsed or always expanded.
- When the user toggles a turn, write only that conversation/turn entry and preserve all sibling entries.
- If the turn is not currently eligible for collapse, render it expanded even if stale persisted state says collapsed.
- If auto-collapse is prevented by an expanded app/tool detail, leave persisted user state untouched; that prevention is a contextual override.

Search and latest-turn movement should cooperate with collapse:

- When in-thread search scrolls to a collapsed turn, uncollapse that specific turn first, wait for layout to settle, then scroll to the content-search key.
- If the virtualized list API is not ready, treat search scrolling as a recoverable view-layer error rather than marking the conversation broken.
- When the latest visible turn advances, auto-collapse the previous latest turn if it is not the new latest. This keeps the transcript from leaving multiple recent work blocks open after a long session.
- Reset the previous-latest tracking when the conversation ID changes so one conversation cannot collapse a turn in another conversation.
- Search-driven uncollapse should be a view convenience. It should update the same persisted collapse map only for the target turn and should not globally expand the transcript.
- New live work should remain expanded until a final answer or eligible collapsed-work boundary appears; do not prematurely collapse the current turn simply because older turns were collapsed.

The expanded body should animate:

- Height from zero to auto.
- Opacity from zero to one.
- Overflow hidden during transition.
- Stable spacing between header and body.
- Content rendering can use offscreen/content-visibility optimization for long histories, but must disable it when an expanded MCP/app detail needs normal layout.

When collapsed, the body should not render hidden interactive controls in a way that can receive focus or pointer events. Hidden approve/copy/open buttons are worse than no buttons because they create invisible traps.

Collapsed tool-activity summaries should be generated from typed work, not from raw log text:

- Build the summary from structured counters for created, edited, deleted, explored, searched, listed, command, MCP, approval, denial, and web-search activity.
- Use sentence-case for the first summary segment and lower-case continuations after the comma separator.
- Prefer action verbs that match state: `Created`, `Creating`, `Edited`, `Editing`, `Deleted`, `Deleting`, `Explored`, `Exploring`, `Listed files`, `Listing files`, `Ran`, `Running`, `Searched web`, and `Searching the web`.
- When a running file creation has line-count progress, include a compact `writing # lines` detail next to the file-creation segment.
- Treat folder creation as a distinct running command summary when all running commands are folder creation.
- Treat web-search shell commands as web search, not as generic command noise.
- Count approved and denied automatic-approval requests separately so the user can audit what the agent was allowed or refused to do.
- Summarize MCP/app calls by source when source names are available, for example `Used {sources}`; use generic tool counts only for calls that do not map to named sources.
- Localize Browser Use as `the browser` inside the summary rather than exposing an implementation package name.
- Use the dominant activity to choose the icon: web search, local code search, list files, edit files, run command, approved request, denied request, or app/source icon.

Summary icon precedence should be deterministic:

- Use an explicitly supplied icon first when the summary builder already knows the dominant activity.
- Otherwise prefer web-search iconography when any web-search count or web-search command is present.
- Otherwise prefer code-search/list-files iconography for file exploration, search, and listing.
- Otherwise prefer edit-file iconography for create/edit/delete file activity.
- Otherwise prefer terminal/run-command iconography for shell commands.
- Otherwise prefer approved/denied icons for permission outcomes.
- Otherwise use the first named MCP/app source icon, resolving Browser Use to a browser glyph and other app sources to their logo or fallback.
- If no icon can be resolved, keep the summary text aligned without inventing decoration.

Active tool summaries should scan newest useful work first:

- Look for an in-progress work item from the end of the grouped unit list before falling back to completed work.
- Ignore assistant text, user messages, reasoning rows, plan cards, generated images, hooks, system errors, and timeline markers when choosing an active summary.
- For command summaries, distinguish read, search, list, format/lint/test/noop/unknown, interrupted, running, and completed commands.
- For file reads of skill-definition files, summarize as reading a named skill rather than reading an arbitrary path.
- For searches, show folder names when scoped, query text when available, and a generic file-search label only as fallback.
- For patches, use the last changed path and choose creating, editing, or deleting based on patch type.
- For web-search entries, prefer the latest incomplete search; otherwise use the last completed search.
- For automatic approvals, summarize approved and denied states but do not create active summary noise for aborted, timed-out, or still-reviewing entries unless another visible row needs it.
- In prose-focused detail modes, format search terms for readability and allow generic command details to be suppressed.

Active summaries should avoid stale status:

- When a turn is in progress, a running create/edit/delete/search/list/web-search segment can shimmer, but completed segments should read as stable history.
- If running file creation includes a `writing N lines` suffix, shimmer the active verb/count while leaving the line-count suffix readable.
- If all running commands are folder-creation commands, show folder creation rather than a generic "Running command" line.
- If all running commands are web-search commands, show web-search language rather than terminal language.
- If no current work item is meaningful, fall back to the aggregate completed summary rather than showing a random last log line.

Collapsed tool-activity controls should have their own microinteraction grammar:

- If the activity cannot expand, render the summary as text instead of a fake disabled accordion.
- If it can expand, render a compact button with `aria-expanded`.
- Keep the summary single-line and truncating, with a fade mask at the right edge so long source lists do not shove the chevron away.
- Keep the chevron mostly invisible until hover/focus, then rotate it when expanded.
- On first expansion, mount the body, wait one animation frame, then animate open; this avoids measuring or focusing content before it exists.
- On collapse, animate opacity and height to zero, set pointer events to none, then unmount the body after the animation completes.
- Running summaries should shimmer only on the active parts. If the line-count detail is stable, keep that detail readable while the surrounding active text shimmers.
- Active summaries can override the generic count summary, for example showing the currently running command/tool label while the turn is still in progress.

Pending MCP/app-call groups need a separate compact row:

- The header should choose the most relevant pending call: prefer the latest incomplete call, otherwise the last completed call.
- When all calls are complete and the group precedes later transcript content, collapse the header to `Used {apps}` instead of showing stale call text.
- Include the app/source icon or native desktop app icon when it can be resolved from the invocation arguments.
- Animate the active call label while the call is incomplete.
- Keep the pending-call body in a bounded scroll/list container rather than expanding an unbounded JSON dump.
- Append the current thinking/status row into the pending-call group when that is the clearest representation of what is still happening.
- The pending group should not auto-scroll or smooth-scroll its own body; the transcript scroll manager owns transcript movement.

Pending MCP/app header selection should avoid stale calls:

- Map each pending call to app metadata before choosing the display label so source icons and names are available.
- Prefer the latest incomplete call as the header while any call is unfinished.
- If every call is complete and later transcript content follows, switch the header to `Used {apps}`.
- If every call is complete but the group is still the last meaningful item, keep the last completed call label only when it is more informative than a generic source list.
- For Computer Use, try to resolve native desktop app metadata from invocation arguments and use the native app icon when present.
- For Browser Use, use browser wording and browser iconography rather than the internal server name.
- Deduplicate app names before formatting the conjunction list.

Pending MCP/app body behavior should stay bounded:

- Use the same three state names as other compact bodies: collapsed, preview, and expanded.
- Keep collapsed height at zero, preview around a short fixed height, and expanded around a larger fixed height rather than letting tool payloads stretch the transcript.
- Render the body inside a local scroll/fade container with transcript typography, not as raw unstyled JSON.
- Keep the header as the single disclosure button; body rows should not each fight for top-level collapse state.
- If the pending group includes a thinking row, give it an empty icon slot so text aligns with app/tool rows.
- Resolve Browser Use to browser copy and iconography; resolve Computer Use to native app metadata when the invocation arguments identify an app.
- Deduplicate app/source names before formatting the completed "Used {apps}" header.
- Keep active app/tool text animated only while the call is incomplete; completed call labels should read as history.

"Worked for" is a special item:

- Remove it from the expanded tool body when it is used as collapse summary metadata.
- Keep it visible in the collapsed header.
- Use it to communicate effort, not correctness.
- Show plain "Working" for sub-second active work, then "Working for {time}" once the elapsed time is meaningful.
- On completed turns, switch to "Worked for {time}" and freeze the timer from the recorded completion timestamp.
- Refresh the active timer about once per second only while the status is working and no completion timestamp exists.
- Clamp negative elapsed time to zero so clock skew or bad event ordering never renders a confusing duration.
- Format duration compactly with seconds, minutes, and hours, trimming zero units for long durations.
- In the expanded turn body, pair the worked-for line with a quiet divider so the final answer has a visual boundary from the hidden work.

Thinking placeholders should follow work state:

- Show thinking/status text while the model is preparing or exploring.
- Hide thinking when assistant text has started and there is meaningful assistant content.
- Keep a visible placeholder when there is forced thinking or a pending non-assistant operation.
- Use a progress-style placeholder only when backed by actual task progress or a product-specific progress signal.
- Never expose hidden chain of thought; expose operational status.
- When the agent is exploring, planning, blocked on a user decision, actively web-searching, or already streaming assistant text, the placeholder state should change instead of showing a generic "thinking" line.
- Context-compaction progress is a special placeholder: animate toward actual progress with a short interval instead of pretending it is ordinary reasoning.
- When a placeholder must be suppressed for state reasons, keep layout stable with an invisible, `aria-hidden` row rather than repeatedly mounting and unmounting visible text.

The turn render order should stay stable:

- Model-change notices that affect the whole turn.
- Pre-user system/context items.
- User message items.
- High-risk model-reroute notices after user intent, only when the reroute reason is user-relevant.
- Collapsible agent/tool activity body.
- Automation update items.
- System event item.
- Assistant message.
- Assistant-adjacent resources or generated outputs.
- Post-assistant items.
- MCP elicitation or user-input request cards.
- Proposed plan.
- Thinking placeholder when no assistant content exists yet.
- Unified diff item when it is not already represented as an end resource.
- Remote task created item.
- Personality change notice.
- Forked-from notice.
- In-progress fixed content for blockers or active diff.
- Proposed plans can be collapsed by default in extension contexts or while still incomplete.
- In-progress fixed diff content belongs in a stable portal near the composer when there is no blocking request and the detail mode is not prose-only.

Render-order exceptions should also be explicit:

- Only user-relevant high-risk reroute notices should appear in the early reroute slot; ordinary internal routing should not become transcript noise.
- The assistant message may own adjacent resources, generated image tiles, auto-review stats, rating/fork actions, and assistant copy scope through an `assistantAfter` area.
- If there is no assistant message yet but tool outputs have generated visible resources, render those resources with the assistant action rail shape so users still have copy/fork/rating recovery where appropriate.
- Post-assistant hooks should render as hook rows, not as assistant prose.
- MCP elicitation and permission/user-input cards belong after assistant/post-assistant context when they are follow-on blockers, not buried inside the collapsed old-work body.
- Proposed plans should render after blocker cards and can default collapsed in extension shells or while incomplete.
- A unified diff should render inline only when it is not already represented as an end resource or an open review-panel update.
- In-progress fixed diff content should be portaled near the composer only when there is no blocking request, so approvals and user-input cards keep priority.

This order makes the transcript readable: user intent first, agent work second, answer third, follow-on blockers and artifacts in the right places.

User and assistant messages should be wrapped with search-unit keys. Long transcripts need find-in-chat to land on meaningful content, not on individual rendering fragments.

Diff items should update the open review panel when possible. If a unified diff appears in the turn and the review panel is open, refresh or replace the panel diff instead of forcing the user to scroll to the inline diff.

Generated resources should appear near the assistant answer or as end resources:

- Files.
- Websites.
- Images.
- Unified diffs when not already represented elsewhere.
- If a completed generated image is already represented by a richer end resource such as a presentation file, suppress the duplicate image tile while preserving pending-image progress.

Avoid rendering the same artifact twice in equally prominent positions. If an assistant answer already ends with resource cards, the inline diff should not compete unless it is the primary thing to review.

Latest-turn or compact contexts may start after the turn intro:

- Skip hooks and user-message framing when the context is only meant to preview active work.
- Start after the "worked for" item when present.
- Otherwise start at the first non-hook, non-user item.

This keeps compact previews focused on what the agent is doing now instead of restating the user prompt.

Manual actions on messages need turn-state gates:

- Edit the last user message only when it is the most recent turn and not in progress.
- Fork a turn only when the turn has a durable ID and is not in progress.
- Keep copy/rating/timestamp actions available on completed assistant output.
- Disable or omit actions while the required turn identity does not exist.

The clean-room rule is that collapse is a state machine, not a cosmetic accordion. It should depend on final-answer progress, cancellation, renderable work, persisted user choice, and active blocker state.

## Synthetic Timeline Markers And Run-Configuration Changes UX

Some transcript events are not ordinary assistant content or tool calls. They are timeline markers that explain how the work context changed: model changes, model reroutes, personality/style changes, fork provenance, cloud-task creation, compaction, and safety interruptions. These markers protect user trust because they make invisible control-plane changes visible.

Render these as dividers, not chat bubbles:

- Horizontal rules on both sides of compact text.
- Secondary color and compact chat-size text.
- Optional leading icon when the marker type benefits from recognition.
- Optional trailing warning or help tooltip.
- No assistant avatar, no user bubble, and no action rail.
- No collapse wrapper unless the marker is part of a larger grouped event.
- Stable position in the turn render order.

Model-change markers should appear when the next-turn model changes during a conversation:

- Show the previous model display name and the new model display name.
- Prefer friendly display names from model metadata; fall back to a generic "Custom" label when the model is config-defined or unknown.
- Add a warning tooltip when mid-conversation model change may degrade performance or trigger context compaction.
- Keep the marker near the turn boundary it affects, not buried in settings history.
- Do not make the marker look like a model answer.
- Do not log raw prompt content with the model-change event.

Model-reroute markers are more sensitive than ordinary model changes:

- Show the destination model in plain language.
- Render the marker after the user intent it applies to so the user can connect cause and effect.
- Only show risk-specific reroute markers when the reason is user-relevant.
- If the reroute is safety-related, attach a tooltip that explains the category at a high level and gives a review or feedback path.
- Keep the warning tooltip interactive if it contains a link.
- Do not expose internal classifier details, raw policy labels, or hidden moderation text.
- Do not allow the reroute warning to replace the actual answer or blocker state.

Personality or response-style changes should also be auditable:

- The composer or slash command can offer a small finite set of styles.
- Each style row should have a human behavioral description.
- The selected style should have a checkmark.
- If the active model ignores the style setting, the command summary should say so before the user changes it.
- When the user changes style inside an existing conversation, add a synthetic transcript marker such as "switched to X style."
- Render the marker as a divider with style iconography, not as assistant prose.
- Do not backdate style changes; the marker should explain behavior from that point forward.

Fork-provenance markers help users orient in branched work:

- A forked thread should include a compact link back to its source conversation.
- The marker should be clickable and route to the source in the correct window context, including compact-window routes when applicable.
- The text should truncate safely so a long source title or path cannot crush the timeline.
- Parent-context attachments in child/subagent threads can use a chip-like reference, but full thread forks should use a timeline divider.
- Fork provenance should not pretend filesystem state was rewound; older-turn fork warnings belong in the fork dialog.

Remote-task creation markers bridge local and cloud work:

- When local work creates a remote/cloud task, insert a compact timeline marker with a link to the remote task.
- The marker should route to the remote task page without replacing the local transcript identity.
- Use an icon and divider treatment so users understand this is a handoff, not an answer.
- Preserve the local conversation as the audit source.
- Keep the remote task ID in routing state, not in user-facing copy unless it is useful for support.

Safety and interruption markers should be terse but inspectable:

- Auto-review short-circuit markers should explain that the turn ended because review blocked repeated attempts.
- High-risk reroute warnings should point to appeal or feedback paths without revealing raw policy internals.
- These markers should not be dismissible if they explain why work stopped or changed; they are part of the audit trail.
- They can have tooltips, but the primary reason should still be readable without hovering.

Synthetic marker ordering rules:

- Model-change notices that affect the whole turn belong before user intent for that turn.
- Risk reroute notices belong after the relevant user intent.
- Personality-change notices belong near the point where the user changed the style, often after the affected turn content.
- Fork-provenance markers belong near the start of a forked conversation.
- Remote-task-created markers belong after the local action that created the task.
- Compaction markers belong exactly where compaction occurred in the conversation lifecycle.

The clean-room rule: whenever the runtime, model, style, safety path, provenance, or execution venue changes, render a small typed timeline marker. Users should never have to infer from changed answer behavior that the control plane changed.

## Latest-Turn Preview

When the agent is working, the user should not have to scroll the full timeline to understand current progress. Keep a compact latest-turn panel above the composer:

- Header changes between "working" and "latest turn" semantics.
- Collapsed state shows a summary, hidden count, or active "worked for" item.
- Expanded state shows a mini timeline for the current turn only.
- It should not duplicate every side-panel app or heavyweight artifact.
- It should preserve composer focus and avoid pushing the input too far away.

Latest-turn preview should be derived from the same canonical turn data as the transcript, not from a separate progress feed:

- Resolve the current visible/latest turn for the conversation.
- Filter runtime events to that exact turn ID before rendering the preview.
- Return no panel when there is no conversation, no latest turn, or no renderable turn state.
- Render the expanded body with the same turn renderer, but mark it as the most recent turn and give it a distinct search key such as `expanded-review-composer-preview`.
- Start after the normal turn intro so the preview does not repeat transcript chrome.
- Suppress in-progress fixed diff content and MCP/app rendering inside this compact preview; heavy inspection belongs in the transcript or side panel.
- Resolve app metadata only for the real turn renderer, not for collapsed summary math.

Collapsed summary math should be conservative:

- Split the latest turn through the same turn-state function used by the transcript.
- Count only renderable agent items after exploration/tool grouping.
- Treat an assistant item or proposed plan still in progress as higher-priority visible work so the collapsed-work summary does not compete with it.
- If there is a working timer, synthesize a worked-for item with `status: working`, the recorded start time, and no completion time.
- If there is no timer and no hidden renderable agent work, return no header summary instead of showing a misleading "0 previous messages" panel.
- Do not let app metadata, MCP iframe rendering, or fixed diff content change the summary count; the preview is for orientation, not full inspection.

The preview header is a real disclosure control:

- Use a full-width button with `aria-expanded`.
- Keep the label truncated so the composer layout stays stable.
- Rotate the chevron when expanded.
- Use "Working" while the turn is in progress and "Latest turn" after completion when no richer summary is available.
- If there is renderable hidden work, replace the generic label with the same collapsed-work summary grammar used in the transcript.
- If the turn is running and has a worked-for timer, synthesize a `worked-for` summary in working state so the header communicates duration without expanding the panel.
- Do not count the worked-for row itself as hidden work.

Expanded preview layout should be bounded:

- Animate height and opacity instead of mounting a jarring block.
- Use `pointer-events: none` when collapsed so hidden controls cannot catch clicks.
- Use `overflow: hidden` while collapsed and `overflow: visible` when expanded.
- Cap the preview around a compact height, about `18rem`, with a small scroll fade.
- Auto-scroll to the bottom when expanded and keep auto-scroll on content resize, because this panel represents the live latest turn.
- Keep padding tight enough that the composer remains visually attached to the running work.

This panel is especially valuable when a long thread has scrolled far above the composer.

## Thinking And Reasoning UX

Do not expose raw chain-of-thought. Provide operational transparency instead:

- Show a lightweight "working" or "thinking" placeholder before final assistant text.
- Use subtle animated indicators for active work.
- Show concise reasoning summaries only when intentionally produced for the user.
- Hide internal reasoning render units in the main path unless they have a safe summary representation.
- Maintain layout stability by hiding placeholders visually when necessary instead of constantly inserting/removing rows.
- If progress is knowable, animate a small progress indicator; otherwise prefer indeterminate state.

Reasoning rows should reveal only safe summaries:

- While active, label the row "Thinking".
- After completion, label it "Thought" or "Thought for {elapsed}" if elapsed time is known.
- Do not show elapsed time until there is a real positive duration; avoid meaningless `0s` noise in reasoning rows.
- Update the elapsed timer once per second while active.
- If the reasoning content starts with a markdown heading or a single bold lead phrase, treat that as a summary heading and remove it from the expandable body.
- While reasoning is active, show the live safe-summary body directly when content exists; do not expose an expand control that implies the thought is complete.
- Active reasoning should auto-scroll its own bounded body to the bottom as summary text streams, without forcing the whole transcript to jump.
- After reasoning completes, initialize it collapsed even if it was visible while streaming; completion changes it from progress to reviewable history.
- While active, keep the body visible when content exists and auto-scroll it to the bottom as new safe summary text streams in.
- When reasoning completes, collapse the body by default and let the user reopen it.
- Show the chevron only when there is completed body content to inspect; reveal it on hover/focus and rotate it when expanded.
- Render markdown with compact transcript typography: small headings, tight paragraphs, compact lists, and optional code-block hiding in prose-focused modes.
- Bound the body with a scroll fade so a reasoning summary never consumes the transcript.
- Disable pointer events in the collapsed body so hidden content cannot steal clicks or focus.
- Animate reasoning body height and opacity from measured content height, not an arbitrary text-line count, so expansion matches real rendered markdown.

Reasoning bodies need a distinct completed/active contract:

- Active reasoning can show its safe summary body immediately because it is progress, not archived detail.
- Completed reasoning should initialize collapsed even if it was expanded while streaming.
- Completed reasoning should expose expansion only when there is non-empty body content after heading extraction.
- The row header can be a compact clickable group, but it should not advertise a disclosure affordance when there is nothing to disclose.
- The chevron should be mostly hidden until hover/focus and become persistent while expanded.
- Body content should use a bounded local scroll region with a fade mask, around a compact maximum height, so a long safe summary does not dominate the turn.
- While active, keep the local reasoning scroll pinned to the bottom as new safe-summary text arrives.
- While collapsed, set pointer events to none and render height/opacity to zero so hidden links or code controls cannot receive focus.
- If code blocks are hidden in a prose-focused detail mode, the reasoning renderer should obey that same mode instead of leaking bulky technical output.

Worked-for dividers are separate from reasoning:

- Before one second, show "Working" rather than a noisy timer.
- After one second, show "Working for {time}" while the turn is active.
- After completion, show "Worked for {time}" between hidden agent activity and the final assistant response.
- Update the live working timer once per second, then freeze it at completion.
- Pair the label with a subtle divider line so the user understands it as a transition between work and answer, not as assistant prose.

Thinking placeholders should be priority-aware. If a visible blocking approval, user input, active web search, or planning/proposed-plan card is already explaining the wait, suppress generic "Thinking" so the UI does not stack redundant loaders.

Thinking placeholder state should be computed from visible work:

- Force a visible placeholder only for special progress states that otherwise have no row, such as context compaction or runtime preparation.
- If the turn is exploring files without richer visible work, show exploring/progress semantics rather than a generic thought row.
- If a proposed plan is actively streaming, let the plan card explain the state.
- If a blocking approval, MCP elicitation, user-input request, assistant stream, or active web search is visible, suppress the generic placeholder.
- If an assistant message is already streaming meaningful content, do not add a separate thinking row above it.
- If a placeholder must disappear for state reasons, preserve layout with an invisible `aria-hidden` row when needed rather than causing repeated vertical jumps.

The user needs confidence that work is happening and enough context to supervise it. They do not need internal hidden deliberation.

## Tool Call UX

Tool calls should render like work items, not logs.

For each tool call, define:

- **Short summary:** one line that names the action.
- **Running state:** active shimmer/spinner/status icon.
- **Completed state:** subdued summary with optional result stats.
- **Expandable details:** command, arguments, sources, output, diff, file paths, or app name.
- **Error state:** clear error label plus details on expansion.
- **Source icon:** terminal, browser, app, plugin, MCP server, file, search, or subagent.
- **Safety relation:** whether it required permission, ran under approval, or was auto-approved.

Patterns to use:

- Group repeated MCP/app calls by app/source.
- Group web searches and search results separately from terminal commands.
- Group multi-agent activity under a single parent with child rows.
- Keep the most recent incomplete item in a group header.
- After completion, summarize with "used apps/sources" rather than every call line.
- Do not show command output inline by default if it is long; use scrollable code panes and line clamps.
- Make failed commands easy to expand because errors are diagnostic.
- In prose-focused detail modes, hide noisy command details while keeping the status row and audit trail.
- Auto-expanded MCP/app details should be limited to the most recent turn and gated by shell/capability/server status so older transcript rows do not suddenly open.

Collapsed tool-activity summaries need domain-specific verbs:

- File creation should distinguish Created, Creating, Stopped creating, and writing line-count progress when line counts are available.
- File edits and deletes should distinguish completed and running states: Edited vs editing, Deleted vs deleting.
- Exploration should summarize files read, local searches, and directory listings, with separate Listed files/Listing files wording when the group is only a list operation.
- Exploration counts should deduplicate repeated file reads by normalized cwd plus path, but count search commands and list commands as distinct events.
- Exploration headers should be able to show count parts such as files, searches, and lists in one sentence-like row, with localized separators between the parts.
- While exploration is actively running, the row can prioritize the current active label and icon over a full expandable body. Completed exploration can then become expandable/collapsible audit detail.
- Exploration detail rows should render terse action labels such as read, searched, or listed files; do not dump raw command protocol unless the parsed summary cannot produce a useful label.
- Exploration preview and expanded bodies should use bounded heights, roughly a short 7-rem preview and a taller 20-rem expanded state, with collapsed height at zero.
- Web activity should distinguish searched web, searching the web, and web-search commands that were routed through shell/tool execution.
- Command activity should separate completed commands from running commands and special-case folder creation or running web-search commands when every running command belongs to that category.
- Approval activity should preserve approved and denied request counts in the collapsed line.
- MCP/app activity should prefer "Used {sources}" with a formatted source list; Browser Use can be localized as "the browser" rather than an implementation package name.
- The first segment should use sentence-leading capitalization; later joined segments can be lower-case so the summary reads as one compact sentence.
- Join segments with localized separators, not hard-coded comma handling.
- Choose the summary icon from the dominant activity: web search, file edit, command, approved/denied request, MCP/app source, or supplied explicit icon.
- Use shimmer only while there is running file/search/list/web/command activity. Completed summaries should be still and subdued.
- If a "writing N lines" suffix is present, shimmer the active surrounding text but keep the line-count suffix stable enough to read.

Collapsed tool-activity controls should lazy-mount details:

- If the summary cannot expand, render it as static text rather than a fake button.
- If it can expand, the summary row should be a compact button with `aria-expanded`, truncated text with a fade mask, and a chevron that appears on hover/focus or while expanded.
- On first expansion, mount the body and animate height/opacity. On later collapses, keep overflow hidden, disable pointer events, and unmount after the collapse animation finishes.
- Initial collapse can animate for an in-progress turn, but completed old work should not bounce the transcript.
- The shared tool-detail body should auto-scroll only when the user is already near the bottom. Treat a small threshold, around 24 pixels from bottom, as still bottom-pinned.
- Content-resize auto-scroll should be tied to bottom-pinned state, not every resize. Expanding a completed tool group should not yank the transcript.
- Use a vertical fade mask on scrollable tool detail bodies so users can see that more output exists without reading a scrollbar.

Pending MCP/app-call accordions should have their own grammar:

- Start collapsed unless the current turn needs auto-expanded app setup or inspection.
- Header button uses `aria-expanded`, a subdued source icon, a one-line truncated label, and a chevron that appears on hover/focus and rotates when expanded.
- While a call is running, summarize the currently incomplete call; otherwise summarize the last call or "Used {apps}" with a formatted app/source list.
- Use active shimmer or animated text only for incomplete calls.
- Body height should be bounded by state: collapsed at zero, preview at a small fixed height, expanded at a larger fixed height.
- A concrete sizing pattern is preview around `7rem` and expanded around `20rem`; this makes live tool detail inspectable without letting embedded app/tool rows consume the transcript.
- If all calls are complete and a following render unit is more relevant, summarize the final app/source list instead of privileging a stale last tool row.
- Do not autoscroll or smooth-scroll completed tool accordions; avoid motion that steals attention from the live transcript.
- Append an operational thinking row inside the body only when the group needs it.
- Resolve connected-app and native desktop app icons when available, then fall back to generic server/tool identity.
- If the detail mode hides command details and no summary/source remains, omit the empty wrapper rather than rendering a dead accordion.

## MCP And App Tool UX

MCP/app tool calls are richer than shell commands. A single tool call can be a status row, an approval question, a connector setup nudge, a raw JSON result, an embedded resource, or a live app surface hosted inside the transcript. Treat this as a product surface, not as a generic JSON dump.

MCP status belongs behind a lightweight slash command, not a settings detour:

- Register `/mcp` as a composer command with a plain title such as "MCP" and description such as "Show MCP server status."
- Do not require an empty composer; this is an inspection action, not a prompt-transforming action.
- Open a compact above-composer panel with a heading and a visible Close button.
- Keep the panel bounded to a short scroll region, roughly 200px, so checking server status does not push the whole transcript away.
- Use monospaced, small status rows in a two-column grid: server/status label on the left, combined auth/enabled state on the right.
- Show loading as an inline spinner row inside the same panel instead of replacing the composer or routing to settings.
- Show load failure as a labeled row such as "Status:" plus "Unable to load MCP status."
- Show the empty state as a labeled row such as "Servers:" plus "No MCP servers configured."
- Sort configured server rows by display name so repeated checks are visually stable.
- For each server, show enabled or disabled state separately from authentication state.
- Distinguish authentication states: auth unsupported, not authenticated, authenticated by API key, and authenticated by OAuth.
- When horizontal space is tight, let the auth state truncate first while keeping the enabled/disabled state right-aligned and visible.

MCP/app result rows need three layers:

- **Summary layer:** one compact row with app/server icon, action label, running or completed state, and hover/focus expand affordance.
- **Inspectable layer:** bounded content blocks, structured JSON, resource links, errors, and raw-output access.
- **Interactive app layer:** iframe/webview surface for renderable app resources, with inline and fullscreen display states.

MCP/app result rows should treat expansion as stateful inspection:

- While a tool call is incomplete, the summary row should show active text but should not behave like a completed disclosure control.
- After completion, clicking the summary toggles expansion.
- The chevron should appear only for completed calls, stay mostly hidden until hover/focus, and rotate when expanded.
- If app rendering is enabled and a resource URI can be resolved, initialize the row expanded for the auto-expand case.
- Track whether the user manually toggled the row; do not keep force-opening an app row after the user has collapsed it.
- Preserve the last successful raw result in local row state so a temporarily missing result/resource lookup does not blank the app surface while async resource status refreshes.
- Keep expansion animation based on measured content height; set pointer events to none while collapsed.
- If the expanded app surface represents the result, suppress duplicate plain text/JSON content unless it adds information the app surface does not show.
- If a single text block is just formatted JSON equivalent to structured content, show one JSON representation instead of two identical panes.
- When structured content exists but app UI is not available, render formatted JSON as an inspectable fallback.
- If the call succeeds with no content, show an explicit `Tool returned no content` row.
- Keep raw output behind a hover/focus-revealed icon button. The raw dialog should include call ID, invocation, duration, and result JSON, and its heading should name the exact `server.tool`.

Interactive MCP app surfaces should behave like embedded tools:

- Only render the app surface when app rendering is enabled and a resource URI or app resource can be resolved from the tool result.
- Auto-expand only for the current high-value case; otherwise keep the transcript compact and let the user expand.
- Use a stable app/frame ID per tool call, but reuse the actual frame only when conversation, server, app scope, and sandbox origin scope match.
- Keep inline and fullscreen state separate. Inline expansion belongs in the transcript; fullscreen expansion belongs in the side/panel host with an explicit exit path.
- Use a portal target for the iframe/webview so transcript layout can reserve height while the heavy frame is managed outside normal markdown flow.
- Store intrinsic height from the app, clamp it through a safe hint, and resize through observer-driven host-context updates.
- Give the iframe/webview an accessible title that includes the server and tool identity.
- Show first-class app states: loading, no content, load failed with message, and too-large HTML.
- Loading should be a real status region with a stable bounded placeholder height, so the transcript does not jump while the app initializes.
- A practical inline loading placeholder can reserve around 240px of height; this is enough to feel like an app surface without pushing the whole transcript away before content exists.
- Refuse to render app HTML above the product's safety size limit; show a clear error instead of partially mounting it.
- A practical HTML size guard can be around 10 MB; exceeding it should produce a user-visible "too large" app-load error.
- Request resource teardown on unmount with a short timeout so app-side resources are cleaned up without blocking navigation.
- Reset sandbox error state before each fresh app initialization.
- If fullscreen display is requested but the side-panel/fullscreen host target disappears, exit fullscreen rather than leaving the app in an invisible or orphaned display mode.
- Keep a development-only DevTools affordance behind host capability checks, with a tooltip and aria label.

The app bridge should be explicit and auditable:

- Send host context into the app: dimensions, display mode, locale, theme, and user agent.
- Send tool input, tool output, structured content, and response metadata after the tool result is available.
- Support app-to-host calls for tool calls, MCP proxy calls, resource reads, downloads, follow-up messages, external links, background color, intrinsic dimensions, display-mode requests, and widget state.
- Validate every app-to-host payload before executing it. Invalid tool calls, proxy calls, resource reads, downloads, and follow-up requests should return structured errors.
- Run app-to-host calls over explicit request/response channels with abort and timeout handling. Aborted and timed-out calls should resolve to typed errors rather than hanging the embedded UI.
- Represent app follow-up requests as a user-confirmed path. The app can propose a prompt, but the human chooses current thread, new local thread, or new worktree where supported.
- Allow only one app-proposed follow-up confirmation at a time. If another request arrives while one is pending, reject it with a clear structured error rather than stacking confirmation dialogs.
- The app-follow-up confirmation should open a modal titled "Send follow-up?", auto-focus an editable prompt textarea, and say that an app wants to send the prompt.
- If the user leaves "Create new thread" unchecked, the prompt goes to the current thread.
- If the user checks "Create new thread", show run mode and project controls before enabling Send.
- New-thread app follow-ups should offer Work locally and New worktree; New worktree should be disabled unless a local git project is available.
- Remote projects should be excluded from this app-follow-up project picker unless the product has a deliberate remote follow-up contract.
- Send should stay disabled when the prompt is empty, when no required project root exists, or when worktree mode is selected without an eligible project.
- When a follow-up starts a new thread or worktree, preserve project root and execution-mode context rather than treating it as a blank chat.
- Notify the app when tool input, result, cancellation, or host context changes so the embedded UI does not drift from the transcript.
- Recompute and send host context on resize/layout ticks, including display mode, locale, theme, user agent, and container dimensions, so embedded apps can adapt without asking users to reload.

MCP result content should degrade gracefully:

- Text blocks render in bounded, readable code-style panes with annotations preserved.
- Images and audio use native media controls or preview surfaces, with annotation text underneath.
- Resource links should be phrased as readable actions, such as "Read {resource}", not exposed only as URI blobs.
- Embedded resources need labeled URI, MIME type, annotations, and bounded content.
- Structured content should appear as formatted JSON only when it is not already represented by app UI or equivalent display content.
- Raw tool output should live behind an icon button and dialog, with a heading naming the exact server and tool. It is an audit escape hatch, not the primary UI.
- Empty success needs an explicit "no content" message. Silent blank space looks broken.
- Error results should use an error callout with bounded text so failures remain inspectable.

MCP approvals need connector-specific decision cards:

- Header identity should show connector/app logo when available, with a generic fallback.
- The title should name the connector and emphasize the tool being requested.
- A high-risk approval needs an explicit elevated-risk label in the card header, not only different color.
- Show tool parameters as a compact preview by default. Reveal only the first few entries, then offer "show more" and "show fewer."
- Each long parameter value needs its own expand/collapse control with an accessible label that combines action and parameter name.
- Preserve typed parameter values well enough for the user to understand whether the request is benign, repetitive, or dangerous.
- Persistent approval controls should reflect actual backend scope: always allow, allow for this chat, or do not ask again. Do not show persistence UI when no durable policy will be written.
- Approval and denial should return audit-friendly payloads, including whether persistence was selected.
- Escape should map to the visible negative action only when the card has a dismiss/decline affordance.

MCP approval footer behavior should make the decision obvious:

- Put persistence controls on the left and decision buttons on the right on wider layouts.
- Stack the footer vertically on narrow layouts so persistence copy does not squeeze the buttons.
- Use a ghost secondary button for decline/cancel and a primary toolbar button for approval.
- Show an Escape key hint on the decline action when Escape triggers the same path.
- Show an Enter key hint on the approve action when Enter submits the same path.
- Autofocus the primary approval button only when the card is a focused blocker and the decline path remains visible.
- Prevent duplicate event propagation from approval/denial button handlers so a keypress or click cannot also trigger transcript-level shortcuts.

MCP approval header details should preserve identity:

- Connector approvals should prefer the connector logo and connector display name; fall back to a generic "Connector" label only when metadata is missing.
- Generic server approvals should trim and humanize server names, including removing connector-style prefixes when that is all the server supplied.
- If the generic message is only boilerplate such as "tool call needs your approval", promote the explicit reason metadata instead of showing a useless title.
- If the message already ends with `Reason: {reason}`, strip that duplicate suffix from the title and render the reason in the body.
- Elevated-risk approval should add a warning icon plus an "Elevated Risk" label in the header identity area.

MCP parameter previews should be compact but inspectable:

- Show the first four parameter entries by default when many parameters exist.
- "Show N more items" should expand the full parameter list; "Show fewer items" should collapse back to the compact list.
- Parameter keys should be converted from implementation casing into human-readable labels.
- Strings can render as text and become expandable when they are long or multi-line.
- Numbers, booleans, and null should render as simple scalar text without fake expand controls.
- Objects and arrays should render as formatted JSON, with a short preview for compact mode and pretty printed content on expansion.
- Text values should line-clamp aggressively in preview, while JSON can use a deeper clamp because structure often needs more lines to inspect safely.
- Collapsed long values should use a fade at the bottom so the user can see the value continues.
- Each parameter expand/collapse button should be small, row-local, and carry `aria-expanded` plus an aria label such as "Expand {parameter}" or "Collapse {parameter}".
- The global show-more control and per-parameter expand controls should be independent. Expanding the list should not also expand every long value.
- String values should become expandable after about four lines or a long single-line threshold around 120 characters.
- JSON values can use a one-line compact preview for short values, but truncate longer compact previews around 48 characters and require expansion for the pretty printed body.
- Non-expanded JSON can clamp to roughly 12 lines; non-expanded text can clamp to roughly four lines.
- The bottom fade should appear only when a value is expandable and currently collapsed, not on every parameter row.
- Show-more and show-fewer controls should be visually secondary, right-aligned with the parameter block, and use an up/down chevron rather than a primary CTA.

MCP parameter row layout should be optimized for scanning:

- Use a two-column label/value grid on wider screens, with a narrow fixed label column and flexible value column.
- Let both labels and values wrap anywhere; approval cards must survive long keys, URLs, paths, and IDs.
- Non-expandable scalar values should not render an inert expand button.
- Text values become expandable after roughly four lines or after a long single-line threshold.
- JSON values should preview as a short one-line/truncated JSON string when compact, then expand into pretty printed JSON.
- Text previews can line-clamp around four lines; JSON previews can line-clamp deeper, around twelve lines, because nested structure often needs more context.
- The per-parameter expand/collapse button should sit under the value at row end, not in the global footer, so the user knows which parameter it controls.
- The chevron for a parameter value should rotate when expanded, separately from any show-more-list chevron.

MCP approval persistence must be explicit and scoped:

- Show a checkbox such as "Don't ask again" only when the backend supplied at least one persist mode.
- If multiple persist modes exist, pair the checkbox with a small menu for the selected mode.
- Use human copy for modes, such as "Always allow" and "Allow for this chat".
- Default the selected mode to the first supported mode, but do not send it unless the user checks the persistence box.
- Decline should not silently write an allow persistence policy.
- Tool-suggestion persistence is a different control with different copy, such as "Don't show again"; do not reuse approval persistence semantics for install/enable suggestions.

MCP tool suggestions are a separate decision type:

- A suggestion can ask the user to install a connector/plugin, enable an installed but disabled target, or continue after external setup.
- Primary actions should change label by state: install, enable, or continue.
- The primary action should show loading while install/enable/continue checks are in progress and should be keyboard-submittable.
- The negative action should be explicit, such as "Not now", and should show an Escape key hint when Escape declines the request.
- Re-check readiness after the user returns from setup; show a specific not-ready toast for connectors and plugins.
- If plugin metadata cannot be loaded, keep the card recoverable and show a specific failure toast.
- Suggestions may have their own "do not show again" persistence, separate from tool-call approval persistence.
- Installing a plugin or connecting an app can open nested setup dialogs, but the original request card should remain the decision anchor.

Collapsed MCP/app summaries should be source-first:

- Prefer "Used {apps}" after all calls complete when the sources are known.
- Use "called {count} tools" only for unattributed calls.
- Localize special sources where user-facing naming differs from server IDs, for example browser-use becoming "the browser."
- Deduplicate source names and format them as a natural-language list.
- Keep the currently running call visible while the turn is active; after completion, switch to a used-sources summary.
- Domain-specific tools should have domain-specific verbs. Computer Use should say clicking, dragging, looking, pressing key, scrolling, setting value, or typing text, including app names and short direction/text details when safe.
- Ignore stale or unmatched progress events rather than producing ghost activity rows.

## Hook And Extension Lifecycle UX

Hooks are a special class of tool activity. They are not the assistant's answer, but they can influence, block, warn, or annotate agent work. Treat them as audit events with compact visibility.

Hook rows should have:

- A stable event-name label such as PreToolUse, PermissionRequest, PostToolUse, SessionStart, UserPromptSubmit, or Stop.
- A collapsed summary that can append the hook's status message.
- A running status indicator when the hook is active.
- An expanded details area with bounded scrolling and auto-scroll while running.
- Distinct entry kinds for context, warning, stop, feedback, and error.
- `aria-expanded` on the collapsible trigger.
- A collapsed trigger only when there are details to inspect; rows without expandable content should render as static summary text instead of a fake accordion.
- An accessible collapsed-button label that combines the summary and current status.
- No status chip for completed hooks; completed should read as quiet audit history, not an active blocker.
- Running status should use the same subtle active-text treatment as other live agent work and align to the row end.
- Detail entries should preserve whitespace and prefix each value with its entry kind label, such as `warning: ...` or `error: ...`.
- Collapsed detail bodies should be noninteractive and visually hidden with opacity/pointer-events, not left as focusable invisible text.
- Auto-scroll should be enabled only while the hook is running, with deferred enablement so expanding a completed hook does not jump unexpectedly.

The compact summary should answer "which lifecycle point ran and what did it report?" The expanded state should answer "what exact context, warning, stop reason, feedback, or error did the hook emit?"

Hook placement should preserve transcript causality:

- Insert SessionStart and UserPromptSubmit hooks before the user message they prepare, ordered by displayOrder.
- Append PreToolUse, PermissionRequest, PostToolUse, and Stop hooks at the point where tool or lifecycle work occurs.
- Render hooks emitted after assistant content as hook rows after the answer, not as assistant text.
- For active-turn previews, omit leading hooks and user-message framing until meaningful work appears, so the preview does not read like internal scaffolding.

Hook identity should update existing rows:

- A started hook creates or refreshes one running row keyed by run id.
- A completed hook replaces the matching running row instead of adding a second visible row.
- If there is no running match, completed hooks can match prior completed rows by run id plus completed timestamp.
- Multiple visible rows for the same run id need deterministic suffixes; never let list keys collide or reorder unpredictably.
- Hook started events should mark the conversation as streaming and can rebind the latest in-progress placeholder turn.
- Ignore hook events for unknown conversations instead of creating orphan audit rows.

Hook status should be quiet but exact:

- Completed hook rows should not show an active status label.
- Running hooks should use active text aligned at the row end; noncompleted nonrunning states should render as plain status text.
- Only append the status message to the summary when the trimmed message is non-empty.
- Keep entry-kind labels lower-case and visible, such as `hook context`, `warning`, `stop`, `feedback`, and `error`.
- Preserve whitespace in entry values and expose only safe classification attributes, such as the entry kind, not raw content.

Do not mix hook output into the assistant answer. Put it near the relevant turn/tool activity, keep the typography quieter than chat text, and make it expandable for debugging. This preserves trust without forcing every user to learn the extension system.

## Approvals And Human Decisions

Approvals should be structured decision moments, not modal interruptions with vague "OK" buttons.

Approval card anatomy:

- Header: direct question.
- Body: reason, affected host/path/command/patch/network host, and preview.
- Options: explicit scope choices.
- Freeform text: lets the user deny or redirect with instructions.
- Secondary action: skip/deny/dismiss where appropriate.
- Primary action: submit/continue with keyboard hint.
- Loading state: once a decision is being sent.
- Audit event: log what type of approval was answered and whether feedback was included.

Command approval options should distinguish:

- Allow this run once.
- Allow for this session.
- Allow future commands matching a safe prefix or policy amendment.

Network approval options should distinguish:

- Allow once.
- Allow this host for the current conversation.
- Add this host to a broader future allowlist, if product policy supports it.

Patch/file-change approval options should distinguish:

- Apply this patch once.
- Allow file changes for the current session, if policy supports it.

Permission requests should distinguish:

- Current turn scope.
- Current session scope.
- Specific network and filesystem scopes.
- Optional reason from the agent.
- Auto-deny path when the requested permission payload is empty or invalid.
- Session scope can be hidden in prose-focused modes when broad carryover would be too much for the current surface.
- Use specific titles for network, read, write, read-and-write, and multi-grant additional access.
- Render requested paths in monospaced wrapping text and keep full paths available through title/tooltip behavior.

Long command previews should be line-clamped with an explicit expand action. Users need the first lines immediately, not a wall of shell text.

Approval cards should use one reusable request-card shell:

- Treat the approval card as a content region plus a footer form, not as a generic modal. The footer submit path should map to the positive decision so Enter and the primary button share one behavior.
- Header content should carry identity: connector logo/name, server fallback, warning icon, child-agent actor, or plain product icon depending on the approval kind.
- Title and subtitle should be separate from details. The title asks the question; the subtitle can carry supporting context; details carry reason, command, paths, host, tool parameters, or file changes.
- Detail rows should use stable label/value layout. A practical pattern is a narrow fixed label column plus a wrapping value column, so "Reason", "Network", "Read", and "Write" align without truncating long paths.
- The secondary action should be a ghost button with the visible negative label. If Escape performs that action, show the Escape hint beside the same button.
- The primary action should autofocus, use primary styling, and show an Enter hint when Enter submits. The user should never wonder which key will answer the blocker.
- Footer leading content is for policy scope controls, not explanatory prose. Put persistence checkboxes or dropdowns there and keep the action buttons grouped at the end.
- On narrow layouts, stack persistence and action controls vertically so the decision labels do not squeeze into unreadable fragments.
- Do not expose a dismiss key or hidden close path unless it sends the same explicit decline/skip response as the visible negative action.

Persistence choices should be explicit and scoped:

- Render a persistence checkbox only when the pending request includes persist modes. The UI should not imply a durable rule when the backend cannot write one.
- For approval persistence, the copy can map to "Don't ask again" with mode labels such as "Always allow" and "Allow for this chat."
- For tool-suggestion persistence, the same control means "Don't show again", not "allow this tool". Keep suggestion suppression semantically distinct from permission approval.
- If only one persist mode exists, show the mode as static copy beside the checkbox. If multiple modes exist, use a dropdown so the user can choose scope.
- Default persistence should be unchecked even when a mode is preselected internally. A preselected mode only defines what will happen if the user opts in.
- The response payload should include persistence only when the user checked the persistence control. Otherwise send a one-off accept/decline.

MCP tool-call approvals should name connector and tool separately:

- Resolve connector metadata before rendering the card. Use the connector display name and logo when available, then fall back to the connector name in the approval payload, then to a generic connector/server label.
- Format titles so the connector identity and the tool name are visually distinct. The tool name should be emphasized as the thing that will run.
- Generic MCP elicitation still needs a server identity row; when the server name is empty, use a neutral fallback such as "Server" instead of leaving the header blank.
- Elevated-risk approvals need a warning icon and explicit "Elevated Risk" header treatment. Do not rely only on color or copy buried in the body.
- Accept should dismiss or clear the active elicitation state after sending the response; decline should send the decline without pretending the tool ran.

Approval parameter previews should be bounded:

- Convert tool parameters into label/value rows rather than dumping JSON as the first view.
- Title-case or otherwise humanize parameter keys so `repository_path` becomes readable without losing the underlying meaning.
- Show only the first few parameter rows by default. Four rows is a useful ceiling because it makes the approval scannable while exposing the shape of the request.
- If additional rows exist, provide "Show N more items" and "Show fewer items" controls at the bottom of the parameter list.
- Each long parameter value needs its own expand/collapse state. Expanding one value should not force every other value open.
- The per-parameter toggle should have an accessible label that combines the action and parameter label, for example "Expand Path" or "Collapse Query."
- Preserve the typed value enough for risk evaluation. Strings, arrays, objects, and structured content should remain inspectable rather than flattened into misleading prose.

Tool suggestion cards should not pretend installation is approval:

- Suggestions for missing or disabled MCP tools are setup cards, not permission cards. Their actions should be Install, Enable, Continue, and Not now rather than Allow/Deny.
- Connector and plugin suggestions need separate metadata paths: connector logos/descriptions from app metadata, plugin logos/descriptions from plugin metadata, and a generic fallback icon for either.
- After an install or enable attempt, Continue should refresh readiness before accepting the elicitation. If the connector or plugin is still not ready, show a toast that says setup is not complete.
- Missing plugin metadata and readiness refresh failures should produce specific toasts, not a silent disabled card.
- Not now should send a decline response and expose Escape as the same action.
- Optional "Don't show again" persistence belongs to suggestion suppression. It should not be reused for tool-call approval persistence.

Permission cards should show access, scope, and denial path:

- The permission title should reflect the exact grant: network access, read access to one path, write access to one path, read/write access to one path, or additional access for mixed/multiple grants.
- The body should include the agent's reason when available, followed by detail rows for each requested grant.
- Network details should read as a named grant such as "Network: Internet access" rather than exposing only a boolean flag.
- Filesystem details should group paths under Read, Write, or Read and write. Path text should be monospace, wrap anywhere, and keep the full path in a title/tooltip.
- The first approval option should be turn-scoped. A session-scoped option should appear only on surfaces where broad carryover is appropriate; prose-focused modes can suppress it.
- Dismiss and skip should send an explicit empty-permissions response with turn scope. Hiding the card locally is not a valid decision.
- If the request is malformed or resolves to no permissions, auto-deny once for that request and render no blocker instead of leaving the user stuck.
- If the user types freeform guidance instead of choosing an allow option, deny the permission request and send that guidance as the next local follow-up.

Permission request submission should be auditable:

- Track the request ID currently being answered so repeated clicks, Escape, or retrying failed sends cannot produce duplicate permission responses.
- Log submitted, dismissed, and auto-denied permission requests as distinct events. The event should identify the request kind without storing sensitive payload text by default.
- Submit the exact permissions object that was rendered, plus the chosen scope. Do not recompute a broader permission set at submit time.
- When strict automatic review is enabled for a prose-mode network request, include that flag in the permission response so later safety behavior matches the UI promise.
- If the send fails, clear the in-flight guard only when it still matches the same request ID. A newer request should not be made answerable again by an older failure.

Approval cards must propagate state across surfaces:

- The timeline card, composer blocker, task/sidebar row, notification action, and owner/follower window should agree on whether an approval is pending, answered, loading, or dismissed.
- When a follower surface cannot safely answer directly, forward the decision request to the owner with request IDs and render follower loading/error state locally.
- Answering one surface should remove or update every other visible copy of the same blocker. Duplicate cards for the same request train users to click twice.
- Notifications should open the owning thread for ambiguous approvals rather than sending a decision from stale context.

## Automatic Approval Review UX

Auto-review is not the same as an approval card. It is a background reviewer agent evaluating whether a proposed action should run. The UI should make that review visible as agent work, not hide it as backend policy.

Automatic approval review rows should support these statuses:

- In progress: show an active label such as "Auto-reviewing" and explain that a reviewer agent is checking the request before execution.
- Approved: show "Auto-review approved" and the rationale when available.
- Denied: show "Auto-review denied" and the rationale when available.
- Denied high risk: use a distinct warning icon and label such as "Auto-review denied high risk."
- Timed out: show "Auto-review timed out" with copy that the review timed out before the action ran.
- Aborted: show "Auto-review stopped" with copy that review ended before the action ran.

The row should be compact but inspectable:

- Use the same collapsed-tool-activity grammar as other work rows.
- Keep the title in the summary line and the rationale in a bounded detail body.
- Animate the label while review is in progress.
- Keep high-risk denial visually distinct even when collapsed.
- If no rationale exists, use a fallback sentence that explains what the reviewer did or why it stopped.
- Preserve started/completed timestamps so duration and ordering remain coherent.

Auto-review action summaries must name the thing being reviewed:

- Shell command or exec argv.
- Apply-patch/file edits, including one-file versus multi-file summaries.
- Network target.
- MCP tool call, including connector/server identity.
- Permission request, optionally with the agent's reason.

Denied auto-review events should be recoverable without becoming a blanket allow:

- Store a normalized denial event containing review ID, target item ID, turn ID, status, risk level, user authorization, rationale, decision source, and reviewed action.
- Expose a slash-command panel for recent denials in the current thread.
- Limit the panel to a bounded recent set so it remains a decision surface, not a log browser.
- Empty state should say there are no recent denials and explain that future denials from the thread will appear there.
- Panel instructions should say that selecting a denial approves one retry and that the retry will still go through auto-review.
- Rows should show the action title in monospace and the rationale beneath it.
- While recording a retry approval, disable other rows and show row-local pending copy.
- Success should toast that approval was recorded for one retry.
- Failure should keep the panel available and show a specific failure toast.

If auto-review repeatedly denies requests and stops the turn, render a synthetic interruption divider:

- Label it as the turn ending by auto-review.
- Include a tooltip that explains repeated denials stopped the turn.
- Suggest adding more context or choosing a different permission mode to continue.
- Do not bury this as an ordinary command failure; it is a control-plane stop reason.

Assistant message actions can expose auto-review stats as a tooltip:

- Show accepted count.
- Show rejected count.
- Show total review duration.
- Include command/action history with decision, monospace action text, and per-action duration.
- Put the stats behind a compact icon button with an accessible label so it helps debugging without cluttering every response.

The HCI principle: auto-review should feel like a visible safety collaborator. The user should know when it is checking, what it approved or denied, how to inspect its rationale, and how to authorize exactly one retry without disabling the safety system globally.

## Generic Request Cards

Use one reusable request-card component for:

- Agent asks the user a question.
- MCP/app elicits input.
- Permission request asks for scope.
- Approval request asks for decision.
- Proposed plan asks whether to implement.

Behavioral requirements:

- Multiple questions should be paged, with a "1 of N" indicator.
- Multi-question state should keep page index, per-question selected option, per-question freeform text, first-visit state, and revisit state separately.
- Previous/next icon buttons should appear only for multi-question cards, should be disabled at the ends, and should return focus to the card wrapper after navigation.
- Option rows should be radio-like buttons with numeric shortcuts.
- Option rows should be a real `radiogroup` with each row as `role="radio"` and `aria-checked`.
- The selected badge should appear only when revisiting a question, not during the first pass.
- Arrow keys should move selection; left/right should page questions.
- Enter should submit the current answer or continue to next question.
- Escape should dismiss when allowed.
- Freeform "other" input should support redirecting the agent.
- Inline "other" should be numbered as the option after the fixed choices, so the user can press that number to focus the text area.
- Standalone freeform should use a larger textarea; inline "other" should use a one-line auto-resizing textarea.
- Textareas should auto-resize in compact inline mode.
- Selected choices should remain visible when revisiting a question.
- Options may include descriptions shown in tooltips to keep rows compact.
- Focus the panel on mount so keyboard handling works immediately.
- The card wrapper should be focusable, for example with `tabIndex=0`, so shortcuts work without stealing focus from textareas.
- Dismiss should be shown only when escape dismissal exists and skip is absent; if skip exists, keep skip as the visible secondary action.
- Submit buttons should expose loading state and should not need the user to infer whether Enter is accepted.
- If a user submits freeform text without choosing an approval option, treat it as denial plus local follow-up guidance, not as a silent no-op.
- Empty answers should be omitted from serialized user-input responses. Fixed-option answers should serialize the chosen label; `isOther` questions can fall back to the typed freeform text.

Keyboard handling details that make the generic card feel reliable:

- Shortcut ownership should be card-local. Global Arrow, Enter, and Escape handlers should ignore high-precision nested surfaces such as terminals and branch-create dialogs, and the card wrapper should avoid re-handling events that originate inside its own textarea region.
- Number keys `1` through `9` should choose fixed options. If an inline "other" row exists, the next numeric index after the fixed options should focus the inline textarea rather than submitting a hidden choice.
- ArrowLeft and ArrowRight should page only when the card has multiple questions. A single-question card should not steal horizontal navigation.
- ArrowUp and ArrowDown should move through fixed choices and should bridge into inline "other" only at the edge. ArrowUp from an inline one-line textarea can return focus to the last fixed option; multiline textarea content should keep ordinary text editing behavior.
- Enter on the focusable card wrapper should Continue or Submit. Enter inside a textarea should submit only for non-Shift Enter; Shift+Enter should remain a newline.
- Selecting or clearing a fixed option should preserve any already typed freeform text. Typing into an inline "other" field should clear the fixed choice only for `isOther` questions.
- Inline "other" should use a one-line auto-resizing textarea with a custom placeholder overlay so the numbered row remains visually compact. Standalone freeform should use a larger textarea with ordinary placeholder behavior.
- Description text belongs behind compact option tooltips, not in the main row body, so dense decision cards stay scannable.
- Dismiss and Skip should be visually distinct paths. Show Dismiss with a visible ESC keycap only when an escape-dismiss handler exists and there is no Skip action; otherwise keep Skip as the visible secondary action.
- The primary button should label itself `Continue` before the last page and `Submit` on the last page, include an Enter key hint, and expose loading state. Plan-mode styling can emphasize the primary action, but it should not change the semantics.

Request-card responses should serialize through the owning surface, not through one generic untyped blob:

- User-input cards should render nothing when the runtime sends zero questions. On submit, they should include `conversationId`, `requestId`, and an answers object keyed by question ID; fixed options serialize selected labels, freeform-only questions serialize trimmed text, and empty answers are omitted.
- User-input dismissal should be an explicit conversation interruption path with lightweight `kind: user_input` telemetry, not a silent close.
- Permission cards should map the fixed options to actual scope values such as turn or session. If no fixed option is selected but the user typed freeform guidance, dismiss or deny the permission and send the typed guidance as a local follow-up.
- Permission-card telemetry can share generic submitted/dismissed events, but metadata should still identify `kind: permission_request` and question count. Auto-denial for invalid requests should use its own event and should reply with empty permissions plus turn scope.
- Approval cards should log only lightweight metadata such as `kind: approval`, question count, and whether feedback exists. Freeform approval feedback should be routed as a follow-up/feedback payload, not stored as generic analytics text.
- Command execution approvals and file-change approvals should use separate reply messages and decision payload mappers. Do not collapse exec, network, and patch decisions into one overloaded approval value.

This component is a major HCI multiplier: every human-agent blocker gets the same interaction grammar.

## Decision Card Keyboard And Permission UX

Decision cards should be keyboard-first. The card itself can be focusable and receive the active key handling while preserving ordinary textarea behavior inside freeform fields.

Multi-question cards need paging:

- Show "1 of N" progress.
- Previous and next icon buttons.
- Disable previous on the first question.
- Disable next on the last question.
- Preserve answers when moving between questions.
- Mark revisited selected options with a "Selected" badge.

Decision-card state should start useful but remain editable:

- Initialize each question with its first fixed option selected when fixed options exist.
- Initialize freeform text as empty/null, not as a placeholder value.
- Track first-visited and revisited question indexes separately so the selected badge appears only after the user has left and returned.
- Moving to a different page should focus the card wrapper again, not the previous option row.
- Keep selected option and freeform text for each page independent; changing question 2 should not erase question 1.
- For inline "other", typing freeform should clear the fixed option selection so the payload cannot contain both a fixed approval and a freeform denial.
- For standalone freeform, the card should not require a fake selected option before submit.

Options should be rendered as accessible radio rows:

- Parent `radiogroup`.
- Each option `role=radio`.
- `aria-checked` for selected state.
- Optional `aria-label`.
- Numeric prefix such as `1.`.
- Truncated label.
- Description tooltip when present.
- Keyboard hint on selected row for up/down navigation.
- Hidden keyboard hints should keep row width stable; avoid making the selected row resize when the hint appears.

Numeric shortcuts should work outside text input:

- `1` through `9` choose the corresponding option.
- If an "other" freeform row is present after options, its number should focus the freeform input.
- Selecting an option on a non-final question advances to the next question.
- Selecting an option on the final question submits.

Arrow keys should be meaningful:

- Left and right page between questions when there is more than one.
- Up and down move through option rows.
- Down from the final option can move into freeform input when an "other" field exists.
- Up from a single-line freeform field can return to the last option when the textarea has not grown into multiple lines.
- Do not hijack arrow keys while the event target is inside the freeform wrapper unless the textarea-specific rule applies.
- If a textarea has grown beyond one line, keep Up inside the textarea instead of jumping back to option navigation.

Enter behavior should be predictable:

- Enter submits the current selection or continues to the next question.
- Enter inside freeform submits unless Shift is held.
- Shift+Enter inserts a newline in freeform text.
- The primary button should show an Enter key glyph or hint.

Escape behavior should be explicit:

- If escape dismissal is allowed, show a Dismiss action with an `ESC` hint.
- Escape should trigger the same dismiss path as the visible dismiss action.
- If dismiss is not allowed, do not show the hint.

Freeform input has two modes:

- Standalone textarea when there are no fixed options.
- Inline "other" row when options exist.

The inline "other" row should look like another numbered choice but contain an auto-resizing textarea. Its placeholder should invite redirection, such as "No, and tell the agent what to do differently." This makes denial productive rather than a dead end.

The standalone freeform placeholder can be plain, such as "Type here", and should use enough rows that the user recognizes it as an answer field rather than a one-line comment.

User-input request serialization should be sparse:

- Convert each question into an answer only when the selected option label or freeform text is non-empty after trimming.
- For fixed-option questions, serialize the chosen option label, not the numeric shortcut.
- For `isOther` questions with no fixed option selected, fall back to trimmed freeform text.
- Omit empty answers entirely so the backend can distinguish "no answer" from an empty string answer.
- Dismissing a general user-input request should interrupt or decline the blocked runtime request, not simply hide the card locally.

Primary and secondary actions:

- Primary says Continue before the final question.
- Primary says Submit on the final question.
- Primary shows loading while submitting.
- Primary shows an Enter-key hint.
- Skip is a secondary action when skipping is semantically allowed.
- Dismiss is a secondary action when escape dismissal is allowed and skip is not present.
- Plan-mode approval can use stronger primary styling because it is a deliberate transition from planning to execution.

Approval cards should map freeform feedback carefully:

- If the user selects no approval option and enters feedback, decline the approval and send the feedback as a follow-up.
- If the user selects an approval option and enters feedback, include that feedback in telemetry and still honor the selected approval path only when policy allows.
- If the user dismisses without feedback, send the explicit decline/skip decision.

Approval responses should guard against duplicate sends:

- Track the request ID currently being answered and avoid sending repeated permission responses for the same request.
- If sending a permission response fails, clear the in-flight request ID only if it still matches the failed request.
- Auto-deny malformed permission requests once per request ID, then leave the card unrendered.
- Approval and permission dismiss paths should log a request-input dismissed event before sending the decline/empty response.
- Freeform feedback on a declined command or patch approval should become an ordinary local follow-up instruction after the decline response is sent.

Command approval choices should distinguish:

- Run once.
- Run without asking again this session.
- Run without asking again for commands matching a proposed safe prefix.

When showing a proposed command prefix, keep it monospaced, truncatable, and accessible through an `aria-label` or title. Multi-line prefixes should fall back to a safer label rather than trying to cram unsafe text into one row.

The persistent command-prefix option should only appear when the backend proposes a concrete command policy amendment. Otherwise, use the session-scoped option rather than inventing a prefix rule in the UI.

Treat command-prefix display as data validation, not just layout. Join proposed prefix tokens into one display string; if the result contains a newline or carriage return, do not render the prefix variant and fall back to a session-scoped approval.

Network approval choices should distinguish:

- Allow just this once.
- Allow this host for this conversation.
- Allow this host in the future when a policy amendment exists.

Network approval body should name the host and explain that it is not on the current allowlist. The user should understand whether they are approving a single request, a conversation-scoped rule, or a broader future rule.

The future-host option should only appear when a concrete network policy amendment exists. Otherwise, do not tease a persistent allowlist action that cannot be saved.

Approval policy amendments should be validated before display and before submit:

- Join proposed command-prefix tokens with spaces only for display; keep the structured amendment for the decision payload.
- If the displayed command prefix contains a newline or carriage return, suppress the prefix-specific option and fall back to session-scoped approval.
- If the user somehow submits a prefix approval without a valid exec-policy amendment, send the session-scoped approval instead.
- If the user submits a future-network approval without a valid network-policy amendment, send the conversation/session-scoped approval instead.
- Audit metadata should still record the user's chosen visible option as the mapped choice where possible.

Patch approval choices should distinguish:

- Apply once.
- Apply without asking again this session.

Patch approval body should show a bounded list of changed files or patch entries. Keep it scrollable and compact; approval should not become a full diff review surface unless the user opens review.

Command approval body should use a monospaced, whitespace-preserving preview with a compact max height. Show Expand/Collapse only when the preview is actually collapsible.

The command preview should start collapsed to a small fixed line count, use a fallback small code font for long commands, and keep the outer preview bounded so the approval card cannot consume the whole viewport.

Permission request cards should use human titles:

- Allow network access?
- Allow read access to path?
- Allow write access to path?
- Allow read and write access to path?
- Allow additional access?

Permission request details should separate:

- Reason.
- Network access.
- File read access.
- File write access.
- File read/write access.
- Requested paths in monospaced, wrapping text.

Permission options should distinguish:

- Allow for this turn.
- Allow for this session.
- Deny with optional freeform direction.

In prose-focused permission surfaces, allow-for-session may be intentionally absent; the safe default is a turn-scoped grant plus optional freeform denial guidance.

The permission card should always start from the turn-scoped option. Add the session-scoped option only when the interaction mode supports it, and avoid offering a scope the backend will ignore.

For prose-focused permission flows with network enabled, a turn-scoped approval can also request stricter automatic review. The HCI point is that one approval can keep the prose workflow moving without silently disabling the network safety loop.

Invalid or empty permission requests should auto-deny with empty permissions and turn scope, and should log that an auto-denial happened. A malformed permission request should not leave the user staring at a broken approval card.

Implement-plan prompts should reuse the same decision card:

- Question: implement this plan?
- Option: yes, implement this plan.
- Other/freeform: redirect with changes.
- Escape dismiss removes the implementation request.
- Accepting switches out of plan mode and submits the implementation instruction plus plan content.

Every decision card should emit auditable events:

- Submitted.
- Dismissed.
- Kind: user input, approval, permission request, implement plan, or MCP elicitation.
- Question count.
- Approval choice.
- Whether feedback was included.

Approval audit metadata should be low-content and scoped:

- For command approval, record kind `exec`.
- For network approval, record kind `network`.
- For patch approval, record kind `file_change`.
- Record the active agent mode when available.
- Map choices to stable atoms such as `decline`, `accept`, `accept_for_session`, `accept_with_execpolicy_amendment`, and `apply_network_policy_amendment`.
- Record only whether freeform feedback existed, not the feedback text itself, in the lightweight audit event.
- The actual feedback text belongs in the explicit follow-up/response payload, not in generic analytics.

The clean-room rule is that every human blocker should share one interaction grammar. Users should not have to relearn keyboard shortcuts, option semantics, freeform denial, or submit/dismiss behavior for each kind of agent question.
