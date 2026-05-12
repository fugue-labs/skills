# Pattern: Composer Draft, Attachment, And Context Lifecycle

## Use When

- The composer accepts typed prompts, prefills, files, images, annotations, selected text, prompt history, or generated context.
- Route changes, reloads, failed submits, and compact windows must not lose user intent.

## Owned State

- Draft text by conversation or start packet.
- Editor selection and focus nonce.
- Attachment list with upload/generation state.
- Context references and removable chips.
- Prompt history.
- Shared prefill consumption marker.
- Last failed-send snapshot.

## Inputs

- Typed input, paste, drag/drop, file picker, voice transcript, slash command insertion.
- Shared prefill packet from command menu, plugin, skill, import, file action, or external handoff.
- Selected text, diff/file lines, browser regions, annotations, PR comments, or artifact refs.
- Upload progress, upload error, image processing result, and route lifecycle events.

## Derived State

- `hasSendablePayload`: text, command payload, attachment, or context ref exists.
- `dirty`: current draft differs from last durable snapshot.
- `contextSummary`: compact labels for files, lines, images, comments, artifacts, and prior context.
- `invalidItems`: attachments or refs that cannot be sent.
- `dropMode`: accept, reject, or require workspace.

## Algorithm

1. Load the draft for the current conversation or start packet before rendering the editor.
2. Consume a shared prefill once; merge it with existing draft only if the user has not typed since the prefill was created.
3. Store user-authored text separately from generated prefill metadata.
4. On paste, split plain text from file/image payloads and preserve local paths when allowed.
5. On drop, show a drop overlay only for accepted file types and context surfaces.
6. Add attachments as pending items before upload starts so the user sees progress immediately.
7. Use generation guards for async upload or image processing; ignore stale completions from removed or replaced items.
8. Render context as chips or rows with source, path/title, count, and remove action.
9. Persist draft and context after every meaningful edit with debounce appropriate to the app.
10. On submit, snapshot draft, attachments, context, workspace, and settings.
11. Clear the editor only after durable receipt; keep sent context visible in the transcript.
12. On submit failure, restore the snapshot or show a failed-send recovery row.
13. Preserve prompt history only for user-authored prompts, excluding secrets and large generated context.
14. On route change, retain draft unless the user explicitly discards it or sends it.

## UI Contract

- Context items should be visible, removable, and inspectable before submit.
- Uploads need progress, failure, retry, and remove states at item level.
- Large context should be summarized, not dumped into the editor.
- Prompt history should be opt-in by keystroke/menu and never overwrite current dirty text without confirmation.
- Failed send must be recoverable without reselecting files or workspace.

## Failure Modes

- Upload failure: mark item failed, keep draft, allow retry/remove.
- Stale prefill: show a warning and keep the current draft authoritative.
- Removed item completes upload: ignore completion and avoid re-adding.
- Route unload during edit: persist snapshot and restore on return.
- Attachment too large or unsupported: reject with item-level explanation.

## Accessibility And Keyboard

- Attachment chips need descriptive labels and remove buttons.
- Drop overlay needs visible and screen-reader text describing accepted content.
- Prompt history navigation must not fight browser/editor text-selection shortcuts.
- Focus should return to the editor after removing context unless another error requires attention.

## Acceptance Tests

- Prefill is consumed once and never duplicated after reload.
- Typed draft survives route change and failed submit.
- Removing an uploading item prevents stale completion from reappearing.
- Pasted text plus images become text draft plus image items.
- Context chips expose source and remove labels.
- Prompt history insertion does not overwrite dirty text unexpectedly.

## Do Not

- Do not paste huge file or artifact bodies into the editor by default.
- Do not drop user text when switching projects or run locations.
- Do not let async upload races mutate removed items.
- Do not hide failed attachments behind a page-level error.

