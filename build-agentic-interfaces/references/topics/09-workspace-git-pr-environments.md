# Workspace, Worktrees, Git, Pull Requests, Environments

## Workspace, Worktree, And Git Lifecycle UX

Coding agents need workspace lifecycle UI because they create durable filesystem state. Worktrees, branches, pull requests, commits, and cleanup are part of the product experience, not backend details.

Worktree creation should be represented as a pending resource:

- Assign a stable pending worktree ID immediately.
- Show phase, label, source workspace, starting state, environment, prompt, and created time.
- Allow rename while pending.
- Allow pinning and reorder relative to other pinned threads.
- Mark items that need attention.
- Support retry when creation fails.
- Support cancel while creation is active.
- Support dismiss after terminal failure or completion.
- Keep output text and error message inspectable.

Pending worktree phases should drive both copy and icon state:

- `queued` and `creating`: loading status, pulsing worktree icon, "Setting up worktree" fallback title.
- `worktree-ready`: success state while conversation start is pending or complete.
- Renderer-level conversation start pending: "Starting conversation."
- Renderer-level conversation start failed: "Worktree ready, but failed to start the conversation."
- Worktree setup failed: error state and "Worktree init failed" fallback title.
- Completed conversation start: redirect to the new conversation route.

Pending worktree rows should behave like recent task rows, not like transient toasts:

- They participate in recent/local/cloud task ordering by created time.
- They count as attention-worthy until opened or cleared.
- They should be searchable by edited label or fallback titles such as "Setting up worktree" and "Worktree init failed".
- Clicking opens `/worktree-init-v2/{pendingWorktreeId}`.
- The row can be archived or dismissed with confirmation copy.
- The metadata hovercard should show project label plus branch/worktree rows when available.
- Starting branch should render with a branch icon.
- A derived worktree path label should render with a worktree icon; strip internal `.codex/worktrees` hash prefixes so the row shows a meaningful repository/worktree name.
- Failed rows should replace the title with "Worktree init failed" while preserving the underlying prompt and output log.

A pending worktree can originate from multiple launch modes:

- Create a stable worktree.
- Fork an existing conversation.
- Start a new conversation in a worktree.

Each launch mode has different provenance. The UI should preserve source conversation, source collaboration mode, target turn, source workspace, starting state, and start-conversation payload where applicable. This is what makes later debugging and cleanup possible.

Starting state should be explicit:

- "Working tree" means use current filesystem state.
- "Branch" means start from a named branch.
- If the user starts from a branch, show the branch name.
- If branch metadata is unavailable, disable branch-specific actions with a reason.

The dedicated worktree setup page should be a recovery console:

- Render the original prompt as a user-message bubble so the user remembers what is being launched.
- If the prompt references a PR, show the pull-request chip near the prompt.
- Auto-scroll the setup output log to the bottom as new output arrives.
- Show a fixed-height, scrollable, monospace output panel.
- Use "Waiting for output..." before setup produces output.
- Clear the pending-worktree attention flag when the page opens.
- Redirect to the conversation when conversation start succeeds.
- Redirect home if the pending worktree entry no longer exists.

Worktree setup actions should match the current failure point:

- While queued/creating, show "Work locally instead" except for stable-worktree creation.
- "Work locally instead" should cancel the pending worktree and start a local conversation from the source workspace.
- While queued/creating, show "Cancel" as a separate action.
- Cancel should cancel the pending worktree and return the prompt to a local new-chat path instead of losing it.
- If worktree setup failed, show "Edit environment" and route to the relevant local environment settings with `workspaceRoot`, and include `configPath` plus edit mode when the failing config path is known.
- If worktree setup failed, "Retry" should retry worktree creation/setup.
- If only conversation start failed after the worktree is ready, "Retry" should retry conversation start without recreating the worktree.
- If a stable-worktree creation is still running, hide the local fallback so the user does not accidentally turn a stable-resource workflow into an ordinary local chat.

After a pending worktree is ready, conversation handoff must preserve ownership metadata:

- Fork launch from latest should call a latest-conversation fork using the new worktree cwd and workspace root.
- Fork launch from a specific turn should call a turn-scoped fork with the target turn ID.
- Start-conversation launch should start a new conversation with cwd and workspace roots set to the worktree.
- If a worktree git root exists, set owner-thread metadata so later cleanup/recovery knows which thread owns it.
- If the pending worktree was pinned, pin the resulting conversation in the same relative position.
- If the user supplied or edited a label, set the conversation title after creation.
- Metadata failures should log warnings but should not discard an already-created conversation.

Worktree inventory settings should make filesystem state inspectable:

- Provide loading, error, and empty states.
- Error states should prefer the backend error message when one exists, with a plain fallback otherwise.
- Provide a refresh button that shows loading while fetching.
- Group worktrees by repository root.
- Filter out worktrees that are already configured as workspace roots so the inventory does not list the user's ordinary active projects as cleanup targets.
- Use a monospaced repository/root label with "Unknown repository" fallback.
- If repository metadata is still loading, show a small "Loading repository metadata" subtitle rather than blocking the whole group.
- Show per-worktree path rows with a destructive Delete button.
- When deleting a worktree, archive linked conversations without deleting the worktree through each archive call, then run the targeted worktree delete operation.
- On delete failure, show a failure toast and preserve the row.
- Show linked conversations under each worktree.
- Display visible non-background linked conversations in the row, but archive all linked conversations before deleting the worktree.
- Use loading and empty states for linked conversations.
- Clicking a linked conversation should navigate to that conversation.
- Within a repository group, sort worktrees with linked visible conversations ahead of orphaned worktrees while preserving stable original order for ties.

Worktree settings should group filesystem state by repository:

- Scope inventory to the currently selected host; host switching should change the worktree list, metadata queries, and delete calls together.
- Filter the raw worktree list against configured workspace roots so ordinary active projects are not presented as managed cleanup targets.
- Group rows by normalized repository root. Prefer the git directory parent when known, otherwise fall back to the worktree directory.
- Use a monospaced root label for each group, with `Unknown repository` when the root cannot be resolved.
- If repository metadata is still loading and no root path is available, show a small `Loading repository metadata...` subtitle in the group header rather than blocking the full page.
- Keep the global refresh action in the first repository group header so it remains easy to find without repeating it on every group.
- The refresh action should be a compact toolbar control with `Refresh` as both title and accessible label; while fetching, it should show a spinner and suppress the normal refresh icon.
- Worktrees within a repository should sort by linked visible conversation count descending, while preserving original order for ties.
- Visible linked conversations should exclude background subagent conversations when the background-subagent feature is enabled.

Worktree settings need crisp global states:

- Loading title: `Loading worktrees`.
- Loading body: spinner plus `Fetching worktree details.`
- Error title: `Unable to load worktrees`.
- Error body: prefer the actual backend error message, otherwise use `Something went wrong while loading worktrees.`
- Empty title: `No worktrees yet`.
- Empty body: `Worktrees created by The agent will appear here.`
- Error and empty states should keep the same refresh affordance so the user can recover without leaving settings.

Worktree rows should connect filesystem cleanup to conversation cleanup:

- Each row should be titled `Worktree` and show the worktree directory in a truncated monospace line.
- The row delete button should be a destructive toolbar action with an inline loading state so repeat clicks cannot launch duplicate deletion.
- The conversation subsection should have its own label, loading state, empty state, and clickable rows.
- Conversation loading copy should be short: `Loading conversations...`
- Conversation empty copy should be explicit: `No conversations linked to this worktree.`
- Conversation buttons should fill the row width, use the conversation title when available, and fall back to `Untitled conversation`.
- Clicking a linked conversation should navigate directly to that local conversation instead of requiring the user to search the sidebar.
- Delete should archive every conversation under the worktree first, using archive calls with worktree cleanup disabled.
- Only after conversation archive calls finish should the product call targeted worktree deletion with a settings-specific reason.
- Successful targeted deletion should refetch the worktree inventory.
- Delete failure should log the sensitive error, show a danger toast saying `Failed to delete worktree`, and leave the row in place.

Worktree cleanup settings are an HCI safety net:

- Automatic deletion should be a visible toggle.
- The description should explain disk usage and why automatic cleanup is recommended.
- Turning off cleanup can require confirmation because old worktrees accumulate real filesystem state.
- Auto-delete limit should be numeric with min/step constraints.
- If automatic cleanup is disabled, the keep-count row should explain that the saved limit is inactive.
- Cleanup should snapshot before deleting when restorable cleanup is part of the product contract.
- Saving automatic deletion should show enabled/disabled success toasts and failure toast.
- Disabling automatic deletion should use a confirmation dialog with "Keep automatic deletion" and destructive "Disable automatic deletion" actions.
- The keep-count input should save on blur or Enter, ignore empty/non-numeric input, clamp to at least 1, and avoid saving unchanged values.

Git defaults need their own settings because they affect generated git operations:

- Branch prefix controls naming for new branches.
- Branch prefix should save on blur and use a placeholder like `codex/`.
- Pull request merge method should be a segmented selector, not free text.
- Force-push default should explicitly name `--force-with-lease` so users know it is safer than blind force push.
- Draft pull request default should be a toggle.
- Sidebar PR icons should be toggleable because PR state changes visual density in navigation.
- Commit instructions and pull-request instructions should have multiline fields and explicit save buttons.
- Each setting should disable while loading or saving and show success/error toasts specific to the setting.
- Feature-gated PR controls should be absent when unsupported, rather than shown as broken toggles.
- Instruction textareas should keep local drafts until Save and disable Save when unchanged, empty, or pending.

Git-operation controls should always have disabled reasons. Examples:

- Merge blocked because checks are pending.
- PR comments unavailable because branch metadata is missing.
- Fix action disabled because the checked-out branch differs from the thread branch.
- Commit or push blocked because required metadata is unavailable.

The point is not merely to prevent clicks. The point is to teach the user what state must change before the action becomes available.

## Branch Switcher And Commit Recovery UX

Branch switching belongs near the composer because it changes the filesystem target for the agent's next action. It should not feel like an unrelated git tool bolted onto the app.

The compact branch control should show:

- A branch icon.
- Current branch label, truncated when needed.
- A tooltip saying the control switches branches.
- A chevron when interactive.
- A pending spinner or disabled state while checkout/create work is running.
- A non-interactive label fallback when no git root is available.
- A branch-name tooltip even in non-interactive fallback mode.

The branch-switcher state model should be explicit:

- Current branch.
- Git root, or null when branch switching is not available.
- Whether branch list/search/create/checkout work is pending.
- Whether the create dialog is open.
- Whether the blocked-checkout dialog is open.
- The next action blocked by checkout, such as checkout existing branch or create-and-checkout.
- The conflicted paths returned by git, if any.
- A reset function that clears blocked-checkout paths and next action when the dialog closes.

The branch dropdown should support both normal scanning and search:

- Show the current branch as selected.
- Include local branch options with stable ordering: default branch first, current branch next, then the fetched branch list, all deduplicated.
- Allow searching branches with a short debounce such as 200 ms.
- Show loading while branches are fetched.
- Show search loading separately from initial branch-list loading, including the brief debounce-settling state before the search request returns.
- Show branch-list error and search error states with retry actions.
- If the current branch has uncommitted tracked changes, show a small sublabel such as "Uncommitted: 3 files" under that branch.
- Selecting the already-current branch should simply close the menu.
- Selecting a different branch should call a checkout operation and update the thread's branch metadata on success.

The dropdown should include a "create and checkout new branch" action separated from existing branch choices. This action needs its own disabled reason. For example, if the repository has no commits, the tooltip should explain that changes must be committed before a new branch can be created and checked out.

Branch creation should open a dialog, not overload the menu row:

- Title the dialog around creating and checking out a branch.
- Autofocus the branch-name input.
- Prepopulate from the configured branch prefix and conversation title when available.
- Sanitize the branch name as the user types by stripping whitespace and invalid git-ref characters.
- Use a placeholder such as `new-branch`.
- Provide an aria label for the input.
- Disable the primary action until the name is non-empty, the repo is ready, the branch does not exist, and the name passes validation.
- Validate that the name does not end in `/`.
- Validate that the branch does not already exist.
- Use a secondary close button and a primary "create and checkout" button.
- Show loading on the primary action during creation/checkout.
- Pressing Enter in the input should submit only when the action is valid.
- The underlying branch create operation should fail if the branch already exists, then checkout only after create succeeds.

Checkout failure should distinguish generic errors from working-tree blocks:

- Generic checkout failure can be a toast naming the failure message.
- Generic create failure can be a separate toast so the user knows which operation failed.
- A checkout blocked by local changes should open a recovery dialog instead of only showing a toast.
- A blocked checkout should close the branch menu and create dialog before opening the recovery dialog.
- The recovery dialog should remember whether it needs to retry checkout or create-and-checkout after committing.

The blocked-checkout dialog should explain why branch switching is blocked:

- Title: commit changes to switch branch.
- If checkout would overwrite specific files, list those file paths.
- Add per-file diff stats when available.
- If there is no conflict list but diff stats exist, summarize additions/deletions and affected file count.
- If diff stats are unavailable, still state the affected file count and target branch.
- Include cancel.
- Include a primary "commit and switch branch" action.
- Fetch staged and unstaged review summaries while the dialog is open, with a short stale time, so file counts and diff stats stay fresh without thrashing.
- Use a fallback target branch label such as "the selected branch" when the branch name is unavailable.

Commit-and-switch is a recovery workflow, not a shortcut. It should open a commit dialog that can generate a commit message from:

- User commit instructions.
- Existing draft message, if the user has already typed one.
- Current uncommitted diff.
- Token usage or conversation context when relevant.
- A fresh branch-switch commit draft; clear stale draft text before opening the recovery commit modal.

Commit-message generation needs visible failure states:

- Toast if generation fails.
- Toast if the generated message is empty.
- Do not overwrite a user-edited draft if it changed while generation was running.
- Only fill the generated message when the existing draft is empty or unchanged from the earlier draft.
- After a successful commit, resume the remembered checkout or create-and-checkout action automatically.
- Provide a reset callback so closing the commit dialog does not leave stale conflicted paths in memory.

The branch-switcher clean-room rule: every branch operation must either complete, explain why it is blocked, or offer the next safe git action. A coding-agent UI should never make local changes disappear behind a vague "failed to switch branch" message.

## Commit Push And Pull Request Workflow UX

Commit, push, and pull request actions are not generic toolbar buttons in an agent UI. They are the bridge from agent work to durable version-control history, so they need a guided workflow.

Every git action should compute a blocked reason before the user clicks:

- Commit blocked because changes are still loading.
- Commit blocked because commit is already running.
- Commit blocked because there are no selected changes.
- Commit blocked because the change summary cannot be loaded.
- Push blocked because branch information is unavailable.
- Push blocked because push status is loading.
- Push blocked because there are no commits ahead of remote.
- Create-PR blocked because code-hosting CLI status is loading.
- Create-PR blocked because code-hosting CLI is missing.
- Create-PR blocked because code-hosting CLI is not authenticated.
- Create-PR blocked because there is no git repository.
- Create-PR blocked because default branch or current branch is missing.
- Create-PR blocked because the default branch is checked out.
- Create-PR blocked because the branch has no upstream.
- Create-PR blocked because a PR already exists.
- Create-PR blocked because PR status is still loading.

The git action menu should render these as disabled rows with tooltips, not as clickable actions that fail after the fact. The menu should hide actions that are structurally irrelevant, such as create-PR when an open PR already exists, while still exposing the existing PR path.

The commit modal should summarize the operation before the user commits:

- Header icon and title.
- Branch row with unknown-branch fallback.
- Changes row with file count, commit count when relevant, additions, and deletions.
- Loading indicator when diff stats are still being computed.
- Error/unavailable state when the summary cannot be loaded.
- Textarea for commit message.
- Placeholder explaining that leaving the message blank can autogenerate it.
- Link to custom commit instructions.
- Include-unstaged toggle with an aria label.
- Keyboard shortcut for continue, such as Cmd/Ctrl+Enter.
- Primary continue button with loading and disabled tooltip.

Commit modal state should be keyed by host and cwd so drafts survive modal reopen without leaking across repositories:

- Commit message draft.
- Include-unstaged toggle.
- Draft-PR toggle.
- Generated PR title/body cache.
- Current operation phase, such as committing, pushing, or creating PR.
- Selected next step.
- Use the same keyed action state for branch-switch recovery commits and ordinary git actions so stale drafts do not cross repositories.
- Reset cached PR title/body only when closing outside a running operation.

Change summaries should be derived from structured review summaries:

- Staged changes are always summarized.
- Unstaged changes are included only when the include-unstaged toggle is on.
- File rows should show basename, parent path, additions, and deletions.
- Summary rows should distinguish loading, no changes, unavailable/error, and real file counts.
- The commit disabled tooltip should say whether it is committing, loading diff, unavailable, or has no changes.

Next steps should be explicit in the commit modal. A user should choose whether they are only committing, committing and pushing, or committing and creating a PR. These are different workflows and deserve separate selectable rows:

- Commit.
- Commit and push.
- Commit and create PR.

Each row should show selected state, icon, disabled state, and a tooltip for the blocked reason. If creating a PR requires code-hosting CLI, the row should include a small hint rather than forcing discovery after commit.

Next-step rows should be real buttons with `aria-pressed` and a visible checkmark. They are a mode selector for the pending git transaction, not just explanatory text.

Next-step availability should degrade gracefully:

- If commit-and-push is not available, running that path should reduce to commit rather than crashing.
- If commit-and-create-PR is not available, running that path should reduce to commit.
- The create-PR path should query code-hosting CLI status and existing PR status only when branch and authentication prerequisites exist.
- If a PR already exists, hide create-PR as an action and expose the existing PR path elsewhere.
- Show the Draft toggle only when a create-PR path is selected and draft PRs are supported.

Branch mismatch is a high-risk moment. If the conversation was previously associated with one branch and the working tree is now on another branch, show a warning inside the commit modal before continuing. The warning should name both branches as code-like labels and ask the user to confirm committing to the currently checked-out branch.

Generated commit and PR messages should be helpful but bounded:

- Build the prompt from commit instructions, current draft message, relevant diff, and oversized-diff summary when full diff is too large.
- If the commit message field is not empty, treat it as the user's draft.
- If the source conversation is near the context limit, such as 80 percent token usage or higher, omit the conversation ID from generation requests so generation does not depend on an overfull chat context.
- When generating a combined commit and PR message, require a commit message, PR title, and PR body.
- If any generated field is empty, show a specific error toast.
- Do not overwrite a draft that changed while generation was running.
- Cache generated PR title/body only for the current operation.
- For PR generation, include head/base branch names when known.
- Apply PR instructions only to title/body generation, not to git mechanics.
- If the diff is larger than a bounded threshold, such as 1000 lines, summarize by file list instead of sending an enormous diff.
- Cap file lists in generation prompts, such as around 100 entries, and state how many files were omitted.
- If user instructions contain an unclosed fenced code block, close it before adding more prompt sections.

Push has a separate modal because pushing may publish existing commits without a new commit:

- Show target branch.
- Explain that latest commits will be pushed to the remote repository.
- Offer next-step choices: push, or commit and push when uncommitted changes are present.
- Default the selected next step to commit-and-push when selected uncommitted changes exist and that path is available; otherwise prefer push when push is available.
- Disable push if branch state or push status is not ready.
- Disable commit-and-push if commit is blocked.
- Use a primary continue button, not separate scattered buttons.
- Do not reset modal state or close semantics while a push is in progress.

Push execution should handle first push cleanly:

- If the branch has no upstream but a branch name exists, set the upstream on push.
- Use the force-push setting as the default force value.
- Log push success with whether force was used.
- Refresh push status and PR status after push succeeds.

Push error UX should identify the failure mode:

- Remote has new commits.
- No upstream is configured.
- Authentication is required.
- Remote rejected the push.
- Unknown push failure.

If push fails because the remote changed, the error surface can offer a force-push retry. This must be an explicit action with cancel plus force-push options, and settings should default to `--force-with-lease` rather than blind force push.

The force-push retry should reuse the same push path and still set upstream/refspec when the branch has not been pushed before. A retry is a constrained continuation of the failed operation, not a brand-new hidden command.

Create-PR should support multiple paths:

- Create PR from already pushed commits.
- Push and create PR.
- Commit, push, and create PR.

The create-PR flow should know whether the branch has commits ahead, whether uncommitted changes exist, whether an existing PR URL is available, and whether the PR should be draft by default. It should refresh PR status and push status after success.

Existing PR state should change the modal title to "Pull request ready" and turn the primary action into Open PR when a URL exists. If an open PR is known but no URL is available yet, disable the primary action instead of pretending creation is possible.

PR title and description inputs should use "Leave blank to generate" placeholders. Typed values should be preserved, and generation should fill only missing title/body fields when possible.

A direct "Open PR page" or compare-page action should be available when the branch has upstream information. Disable it with a tooltip until the branch is pushed.

Draft PR toggle changes should save the same default draft-PR setting used elsewhere and show a failure toast if persistence fails.

Create-PR execution should update local UI caches:

- On successful PR creation, mark the branch as having an open PR.
- Store PR URL, number, and draft state when returned.
- Keep a fallback PR status object even when the previous status query was empty.
- Invoke any post-create callback with the branch name so the surrounding page can refresh related UI.

Success toasts should name the resulting branch or use a human fallback:

- Committed to branch.
- Pushed branch.
- Created PR for branch.
- PR creation success can include a clickable PR label that opens the created pull request in the browser.

Failure toasts should include operation-specific titles and preserve command output when available. Git failures are not just notifications; they are debugging surfaces. If the app has terminal output or exec output, the toast/card should make it inspectable.

Operation phases should be visible or inferable:

- `committing` while commit mutation is running.
- `pushing` while push mutation is running.
- `creating-pr` while PR creation is running.
- Success should reset draft/generated state and close the modal.
- Error should reset loading state but keep enough draft context for retry.
- Closing the modal during an operation should be blocked or ignored until the operation leaves its loading state.

The clean-room rule is that git workflows should guide the user through stateful intent: what will be committed, where it will be pushed, whether a PR will be created, and why a path is unavailable.

## Pull Request Board And Detail UX

Pull requests deserve an operational board because they are the review queue for agent-produced work. A PR page should combine inbox scanning with a detail rail so the user can move from "what needs attention?" to "what should I do?" without losing context.

The PR page header should include:

- A title.
- Repository dropdown.
- "All repos" option.
- Per-repository options derived from code-hosting remotes and workspace groups.
- Selected repo label with truncation.
- Loading state while repositories or origins are being discovered.
- Empty no-repos state when no code-hosting remotes are available.

Repository selection should be stateful but not sticky in surprising ways:

- Derive repository options from actual code-hosting remotes plus workspace repository metadata.
- Deduplicate options by stable repo key.
- Prefer a non-worktree workspace over a generated worktree when both point at the same repository.
- Sort repo labels alphabetically.
- Persist the last selected repository locally.
- Also encode the selected repo in the URL query so deep links and reloads restore it.
- If the requested repo is missing, fall back to the first available repo.
- Treat `all` as a first-class repo key rather than a null ad hoc state.

The board should have preset filter views:

- Authored PRs.
- PRs requesting review.

Use a segmented control with an accessible label. Persist the last selected repository so returning to the board restores the user's working context.

The PR board should fetch and refresh as an operational inbox:

- Poll on a modest interval, such as every 30 seconds.
- Query either all known repos or the selected repo.
- Include search/filter state in the query key.
- Auto-select the first useful PR only when the user has not already selected one.
- Keep selection addressable by PR number or PR URL.
- Allow closing the detail panel without losing the board filter state.

The board URL should preserve the user's working context:

- `repoKey` selects a repository or all repositories.
- `view` selects authored vs review.
- `pullRequestNumber` and `pullRequestUrl` select the detail panel item.
- Changing repo or view clears selected PR fields.
- Selecting a PR sets both number and URL when possible.
- Closing the detail panel removes selected PR fields while keeping repo and view.
- Auto-selecting the first PR should use history replacement so it does not pollute back-button history.

Board sections should be grouped by PR state:

- Unmet checks.
- Draft.
- Ready.
- Merged.

Each section needs:

- Stable section ID.
- Accessible section navigation label.
- Collapsible header.
- `aria-expanded` and `aria-controls`.
- Role-based list/listitem structure.
- Hidden collapsed state that does not destroy the rest of the board.

Merged PRs should start collapsed. They are valuable historical context, but they should not compete with active review work by default.

Empty and error states should be specific:

- Could not load PRs: mention code-hosting CLI auth and retry later.
- No PRs in all repos: say PRs across code-hosting repositories will appear here.
- No authored PRs in repo: say authored PRs for this repo will appear here.
- No review PRs in repo: say review requests for this repo will appear here.
- No code-hosting repositories: ask the user to add a workspace with a code-hosting remote.

PR cards should be compact but information-rich:

- State icon.
- Title.
- PR number.
- Repository label when showing all repos.
- Branch pair: head branch to base branch.
- Diff stats with additions/deletions.
- Selected state.
- Context menu.
- Optional merge or merge-helper action when the PR is ready and the user can act.

The selected row should be determined by URL first, then number. This lets copied PR links and browser deep links remain stable even when multiple repositories contain the same PR number.

Card context menu actions should include:

- Copy PR URL.
- Success toast after copy.
- Error toast if copy fails.
- Open in browser.

Selecting a PR should open a right-side detail panel rather than navigating away from the board. The detail panel should receive:

- Host ID.
- PR item.
- Repo.
- Related threads for the PR branch.
- Close handler.

This makes PR review a two-pane workflow: queue on the left, details on the right.

Related chats should be matched by PR head branch and sorted by recency. A PR can have multiple related chats because an agent may create the branch in one thread, repair it in another, and discuss review comments in a third.

Merge affordances need guardrails:

- Show merge button only when the user is the author and the PR is ready.
- Use the configured merge method.
- Show loading while merge is pending.
- Refresh board queries after merge.
- Toast success when merge succeeds.
- Toast backend error when merge fails.
- If a merge-helper feature is enabled, render a helper action for PRs that are mergeable but need extra guidance.

PR status summaries should break down checks and review state:

- Checks can be passing, pending, failing, skipped, unknown, or none.
- Checks summary should expand into individual check rows.
- Check rows should expose labels, descriptions, and open-check behavior when available.
- Reviewer state should distinguish approved, changes requested, commented, and requested.
- Merge disabled reasons should name the blocker: draft, pending checks, requested changes, already merged, or not ready.

The PR page should also be reachable from thread-level PR rows. A thread side panel can show the compact branch/PR state, while the dedicated PR page provides the queue and detail workflow.

The clean-room rule is that pull requests are not just links to a code host. They are agent-work handoff objects: inspectable, grouped, actionable, and connected back to the chats that produced or discussed them.

## Pull Request Detail Review And Merge Helper UX

The selected PR panel should behave like a review cockpit, not an embedded code-hosting provider page. It must answer four questions quickly:

- What is this PR?
- What changed?
- What is blocking it?
- What can the human or agent do next?

The detail header should stay compact and action-oriented:

- State icon.
- PR title.
- PR number.
- Head branch to base branch.
- Copy PR URL icon button.
- Copy success toast.
- Copy failure toast.
- Open-on-code-host icon button.
- Close-detail-panel icon button.

Keep the branch pair visible in the header because PR review often depends on whether the agent targeted the right base branch. The PR number is also a durable handle for support, search, command menus, and transcript references.

The detail panel should have two top-level views:

- PR overview.
- Code review.

Use a view toggle, not separate pages. The user should be able to switch between overview and code without losing board selection, scroll context, or open detail state. The code-review toolbar should only appear in code-review mode so overview mode remains readable.

The detail panel should be copy-friendly:

- `Copy PR URL` should exist as a visible icon button and a copy-working-directory-style command binding when the PR panel is active.
- Copy actions should log the source surface so board-card copy and detail-header copy can be distinguished.
- `Open pull request on code host` should be separate from copy; do not make the title itself the only link.
- Closing the panel should leave the board and filter controls intact.

The PR overview should be divided into durable sections:

- Related chats.
- Description/body.
- Reviewers.
- Checks.
- Activity.
- Author actions.

Related chats should connect the PR back to the agent conversations that produced or discussed the branch. Each row needs a title fallback for untitled chats, branch/context metadata where available, and a direct open action. A PR without related chats is still valid, but when related chats exist they should be above body/activity because they are the provenance path.

The body section needs distinct async states:

- Loading body.
- Refreshing body while old content remains usable.
- Error loading body.
- Empty or no description.
- Rendered markdown when available.

Do not replace an existing rendered body with a blank spinner during refresh. Use subtle "refreshing" copy or a section-level pending state while preserving the last usable content.

The body query should refresh on a steady cadence, but markdown rendering should remain bounded:

- Keep the description in a scrollable region so long PR templates do not push reviewers/actions off screen.
- Render markdown with basic HTML support only where the renderer can safely constrain it.
- Use an explicit "No description provided" empty state instead of a blank panel.

The reviewers section should distinguish:

- Loading reviewers.
- Refreshing reviewers.
- Error loading reviewers.
- No requested reviewers.
- Requested reviewers grouped by person or team.
- Reviewer status such as approved, changes requested, commented, or requested.

Review status must be separate from check status. A green CI state with requested changes is not ready, and an approved review with failing checks is still blocked.

Reviewer and check widgets should use compact section rows, not large cards. The panel is a high-frequency triage surface; oversized blocks make the user scroll past the information that decides whether they can merge.

The checks section should include:

- Loading checks.
- Refreshing checks.
- Error loading checks.
- Empty/no checks.
- Summary status.
- Individual check rows.
- Check label.
- Check description or status text.
- Open-check action when a check URL exists.

Check status should map to visible icons and colors for passing, pending, failing, skipped, unknown, and none. The individual row list matters because "checks failed" is not actionable until the user can inspect which check failed.

Checks should expand inline. A single summary row is useful for scanning, but the user should be able to disclose the individual jobs without leaving the app. If a check has a URL, clicking its row should open the external check page.

The activity section should render a timeline, not raw comments:

- Loading activity.
- Refreshing activity.
- Error loading activity.
- Empty/no comments.
- Main comment composer.
- Comment cards.
- Reply actions.
- Reply composer.
- Review events.
- Merge/open events.
- Relative timestamp.
- Exact timestamp in tooltip or accessible label.
- Unknown actor fallback.
- File and line location for inline comments.

Timeline events should have typed language:

- Approved.
- Requested changes.
- Merged.
- Opened.
- Commented.
- Replied.

This lets humans scan the state of the review without reading every paragraph.

Activity refresh should keep old comments visible while a small section-level spinner indicates freshness. Reviewers often use the timeline as a working memory surface; wiping it during refresh creates unnecessary context loss.

Author actions should be colocated with the detail panel, not hidden in board cards. Include actions for:

- Mark ready for review.
- Convert to draft.
- Enable auto-merge.
- Disable auto-merge.
- Merge.
- Start merge helper when applicable.
- Resume/open merge helper task when one already exists.

Action availability should be explicit. Disable or hide actions based on state:

- PR body failed to load.
- PR is closed.
- PR is already merged.
- PR is a draft.
- User is not the author.
- Mergeability is unknown.
- Checks are pending.
- Checks are failing.
- Review changes are requested.
- A mutation is already pending.

Every action should refresh PR body, checks, comments, merge status, and board queries after success because PR state is cross-cutting. A successful action should produce a targeted toast such as "Marked ready for review", "Converted to draft", "Enabled auto-merge", "Disabled auto-merge", or "Merged PR".

Optimistic cache updates are appropriate for draft/readiness and auto-merge toggles, but they must be followed by invalidation. Provider state can change through branch protection, external reviewers, and CI, so the local optimistic state is only a temporary display improvement.

Merge error UX should preserve backend specificity. If the repository disallows merge commits, the UI can offer a squash retry and optionally save squash as the default merge method. Do not collapse this into a generic "merge failed" toast; merge method policy is a user-correctable configuration issue.

The merge helper is an agentic recovery flow for PRs that are close but blocked. It should appear when the current user can act and the PR is not ready to merge because checks, conflicts, or review feedback require work.

The merge-helper entry should support these states:

- No helper task yet.
- Starting helper task.
- Helper task active.
- Helper task paused.
- Helper task completed or no longer relevant.
- Open existing helper task.
- Resume paused helper task.

Starting a merge helper should use a confirmation dialog. The dialog should explain that the helper will:

- Push fixes only for CI failures caused by this PR.
- Resolve merge conflicts when needed.
- Address review feedback when enabled.
- Check CI on a heartbeat interval, such as every 10 minutes.
- Enable auto-merge if needed.
- Continue until the PR is actually merged, not merely until checks pass.

The helper prompt should encode operational boundaries:

- Work in a new worktree only.
- Resolve conflicts between the PR branch and base branch.
- Inspect latest checks before changing code.
- Fix only failures caused by this PR or required for this PR to pass.
- Avoid unrelated refactors.
- Run narrow verification after changes.
- Commit and push fixes to the PR branch.
- Treat the stop condition as the PR being merged, not merely auto-merge being enabled.
- Use a heartbeat automation instead of sleeping or waiting inside a turn.

The dialog should include:

- Primary start button.
- Cancel button.
- Toggle for automatically addressing review feedback.
- "Do not show again" or equivalent preference when appropriate.
- Clear repository/branch/PR identity.

The merge-helper task should be created as a new agent task with PR-specific context. The prompt should name the PR, repository, branches, failing checks or feedback, and the objective of merging. A heartbeat automation can re-open or continue the task while CI progresses. The important UX principle is that the helper is not a magic button; it is an inspectable agent thread connected to the PR.

Merge-helper creation should preserve the exact execution context:

- Start from the PR head branch in a new pending worktree, not in the user's current local branch.
- Carry the PR repository, number, URL, head branch, base branch, and cwd into the generated task prompt.
- Carry the current collaboration mode, agent mode, service tier, and config-derived permissions into the new worktree conversation.
- Resolve and pass the selected local environment config path so setup failures are attributable to the environment the user chose.
- Give the pending worktree a recognizable title such as `Agent Merge PR #N`.
- Attach a heartbeat automation at creation time rather than asking the model to create one later.
- Name the heartbeat automation after the PR, for example `Merge PR #N`, so automation rows and notifications are recognizable.
- Map the PR URL to the pending worktree ID first, then to the real conversation ID once the worktree conversation starts, so the detail panel can keep one continuous helper status.
- On start success, close the dialog and route to the pending worktree/task; on start failure, keep the PR panel available and show a specific failure toast that includes a safe error summary.
- If the confirmation is skipped by preference, starting should still emit the same telemetry and create the same inspectable worktree/heartbeat pair.

The merge-helper status block should summarize progress in human terms:

- Starting.
- Paused.
- Active.
- Open task.
- No progress reported yet.
- CI jobs fixed.
- Conflicts resolved.
- Review feedback addressed.

When progress is unknown, say so plainly rather than implying action happened. When progress exists, use countable summaries because they let the user decide whether to inspect the helper thread.

Merge-helper task controls should be state-aware:

- If the helper task is still becoming a conversation, show `Starting agent task` rather than an inert open button.
- If the heartbeat automation is active, show `The agent is working on this PR` plus an Open action to the task route.
- If the heartbeat automation is paused, turn the main helper button into `Resume agent merge` and resume the existing automation instead of starting a duplicate task.
- If an existing task route can be resolved from pending-worktree ID or conversation ID, the Open action should use that route; otherwise keep it disabled.
- Show `No fixes reported yet` until the task reports explicit progress directives.
- When progress exists, summarize CI jobs fixed and merge conflicts resolved separately, with pluralized counts.
- Resume success and resume failure should use dedicated toasts and structured automation telemetry, including a missing-automation failure reason when the automation was manually deleted.

Progress should be reported by explicit hidden directives from the helper thread, not inferred from vague text. Count CI jobs fixed and merge conflicts resolved separately so the UI can say "No fixes reported yet", "1 CI job fixed", or "2 conflicts resolved" without overclaiming.

Code-review mode should provide a real review surface:

- File tree.
- File search.
- Active file selection.
- Unified diff mode.
- Split diff mode.
- Line wrapping toggle.
- Rich preview toggle.
- Word diff toggle when supported.
- Load-full-file behavior when supported.
- Sticky file headers.
- Default-open logic for changed files.
- Deleted-file handling.
- Empty/no-code-changes state.
- Diff loading state.
- Diff error state.

The file tree should be hideable. The toggle needs two labels or tooltips, such as "hide file tree" and "show file tree", because narrow layouts and focused review both benefit from reclaiming horizontal space.

The code-review view should preserve local review preferences:

- Unified vs split diff.
- Line wrapping.
- Rich preview.
- Word diff.
- Load-full-file preference when supported.
- File-tree open/closed state.
- Split width.

These are reviewer ergonomics, not cosmetic settings. Losing them on every PR makes review feel unstable.

Inline comments should be first-class review objects:

- Existing comments render in the relevant file and line context.
- Existing comments can be read-only when the app cannot safely edit them.
- New comments attach to a diff line.
- Replies attach to an existing review comment.
- Submitting comment state is keyed so only the relevant thread looks pending.
- Duplicate comments are reconciled after refresh.
- Reply lists are merged into the canonical activity/comment model.

Inline comment reconciliation matters because code-hosting providers may return newly posted comments asynchronously:

- Track a temporary submitting key per pending comment or reply.
- Remove only the matching pending comment on success or failure.
- Merge newly returned comments with existing local comments.
- Treat an empty local placeholder that later receives body text as the same reply thread.
- Do not duplicate a comment if the refresh races the local optimistic insert.

The comment composer should include:

- Current provider user avatar.
- Avatar fallback.
- Comment author fallback label.
- Textarea.
- Comment placeholder.
- Reply placeholder.
- Submit-comment button.
- Submit-reply button.
- Disabled empty state.
- Pending submit state.
- Cancel-reply icon button.
- Cancel-reply tooltip.
- `Cmd+Enter` or `Ctrl+Enter` submit.
- Inline error message when posting fails.
- Success toast when posting succeeds.

Composer behavior should match chat submit muscle memory:

- `Cmd+Enter` or `Ctrl+Enter` submits.
- Empty trimmed body disables submit.
- Pending submit disables the textarea.
- Reply composers should auto-focus when opened.
- Reply composers should be visually attached to the comment they answer.
- Main PR comments should use a bordered input surface.
- Reply inputs can be lighter-weight rows inside the activity card.

Comment telemetry should distinguish a new code-review comment from a code-review reply. That distinction matters because a product can later analyze whether reviewers are starting new conversations or resolving existing ones.

The PR detail panel should maintain board context while comments and actions happen. Posting a comment, marking ready, toggling auto-merge, or merging should not eject the user from the selected PR, reset the repo filter, or close the detail panel.

The clean-room rule is that PR detail UX should turn code review into supervised agent operations. The surface should combine code, checks, review comments, related chats, and merge assistance in one cockpit while keeping every mutation inspectable and reversible where possible.

## Worktree Setup Recovery And Inventory UX

Worktree creation is long-running setup work, so it deserves a page-level progress surface.

The setup surface should show:

- Host and prompt context.
- Prompt context should render like a user-message preview, including normal message actions when appropriate, so the user can confirm which instruction is launching the worktree.
- If the prompt references a pull request number or similar launch context, show that context near the prompt rather than burying it in setup logs.
- Phase-specific status: creating setup, creating worktree to fork, worktree ready, starting conversation, worktree ready but conversation failed, or setup failed.
- A bounded monospaced output panel with a "waiting for output" placeholder.
- The output panel should keep a stable large height during setup so logs do not constantly resize the page.
- Auto-scroll to the newest setup output.
- Cancel while setup is queued or creating.
- "Work locally instead" when a non-stable worktree setup is still running and a local fallback is possible.
- Retry after setup failure.
- Retry conversation start separately when the worktree exists but starting the chat failed.
- Edit-environment action after setup failure, deep-linked to the relevant project/environment config.
- Redirect to the started conversation when the worktree conversation succeeds.

The setup route should also manage pending-worktree ownership:

- Clear the pending-worktree attention flag when the setup page opens; the page itself is now the attention owner.
- If the pending-worktree ID cannot be resolved, redirect away instead of showing a broken setup shell.
- If the pending-worktree exists but its eventual conversation has already succeeded, replace-route to that conversation rather than leaving a stale setup page in history.
- While cancel, local fallback, or redirect mutation is pending or already successful, suppress the old setup surface so the user does not click stale actions.
- Keep setup output auto-scrolled to the newest line, but only from setup-output changes, not from unrelated page rerenders.
- "Work locally instead" should cancel the pending worktree first, then start the equivalent local conversation from the pending entry's source workspace root.
- If local fallback fails after cancellation, cancel the pending worktree again and show a specific "error starting chat" toast instead of leaving two half-owned tasks.
- Stable-worktree launch modes can omit the local-fallback button; a user-requested stable worktree should not silently become an ordinary local chat.

The key HCI distinction is between "worktree creation failed" and "worktree succeeded but conversation start failed." They need different recovery paths. If the worktree exists, do not throw it away just because the chat did not start.

Conversation handoff after worktree setup should preserve task identity:

- Fork-from-latest and fork-from-turn are separate operations; preserve the target turn ID when the user forked from an older boundary.
- Starting a new conversation from a worktree should reuse the same structured start-conversation params, with the worktree cwd and workspace root substituted deliberately.
- After the conversation starts, set worktree owner metadata so future cleanup screens can connect the filesystem worktree back to the thread.
- Preserve pending pin state and pinned order when the pending worktree becomes a real conversation.
- Apply an initial title from the pending worktree label or edited label after the thread exists.
- Failure to set owner metadata or pin metadata should be logged but should not block opening the successfully created conversation.

Worktree inventory settings should include:

- Refresh action.
- Loading state while details are fetched.
- Error state with refresh.
- Empty state that says agent-created worktrees will appear here.
- Repository groups with repo root or unknown-repository fallback.
- Repository metadata loading sublabel.
- Worktree rows showing path.
- Delete action with pending state.
- Linked conversations list.
- Conversation loading state.
- Empty linked-conversation state.
- Clickable conversation rows with untitled fallback.
- Repository groups should be derived from git directory metadata when available, with the worktree directory as a fallback key.
- Worktree rows should be grouped under repository headers so users can understand which cleanup action affects which repo.
- Filter inventory rows against configured workspace roots before grouping, so workspace roots do not appear as ordinary cleanup candidates.
- The refresh action should remain available in loading, error, empty, and populated states.
- Conversation lists should distinguish all linked conversations from currently visible conversations, so cleanup can archive hidden linked chats before deleting the worktree.
- Sort worktrees with visible linked conversations above empty-looking worktrees while preserving original order as the tie-breaker.
- The delete button should stay in a stable row slot while pending so the row does not jump during destructive work.

Deleting a worktree is destructive enough to require careful behavior. Archive linked conversations without cleaning the worktree before deleting the worktree itself, show an error toast if deletion fails, and refresh the inventory after success.

## Worktree Restore And Missing Directory UX

Worktree cleanup can make an old conversation point at a missing working directory. The app should treat this as a recoverable conversation state, not a generic filesystem crash.

A missing-worktree banner should detect and distinguish:

- The current working directory is missing and no restorable snapshot exists.
- The worktree was cleaned up to save disk space and a snapshot can be restored.
- The path still exists, so no banner is needed.

The detection model should be conservative:

- Check whether the conversation `cwd` exists before showing any banner.
- Detect whether the missing path is inside the product-managed worktree area.
- Derive the managed worktree path from the configured worktrees segment, not from fragile string guessing.
- Only ask for a snapshot ref when candidate workspace roots exist.
- Treat "path missing but not managed by the app" as a missing-directory state without a restore CTA.
- Treat "managed path missing and snapshot exists" as a cleaned-up worktree with restore available.
- Treat "managed path missing and snapshot does not exist" as missing-directory without restore.

The banner should include:

- A compact title.
- A short body explaining the state.
- A primary restore action only when restoration is possible.
- Loading state while restore is running.
- Success toast after restore.
- Error toast with the restore failure message.
- For a non-restorable missing cwd, title it plainly, for example "Current working directory missing."
- For a restorable cleaned-up worktree, title it as cleanup, for example "Worktree cleaned up."
- The body should explain the cause, such as "This chat's working directory no longer exists" or "This chat's worktree was removed to save disk space."
- The banner can use a horizontal info layout with title and body in one row; at small widths, hide the body before hiding the title or restore CTA.
- The restore CTA should be absent, not disabled, when no snapshot exists.
- The restore CTA should show a loading state tied to the restore mutation.

Restore should refresh all affected state after success:

- Path existence queries.
- Worktree inventory.
- Git metadata.
- Worktree snapshot reference.
- Conversation session attachment to the restored cwd.

After restore, force the active session back onto the restored cwd. The important HCI point is that the banner should disappear because the workspace is real again, and the next agent action should run in the restored directory without making the user restart the chat.

If the directory is gone and cannot be restored, the banner should still be visible. The user needs to know why the thread cannot safely continue in its original filesystem context.

The clean-room rule is that long-lived agent conversations must degrade gracefully when their workspace disappears. Show whether the workspace is missing, cleaned up, restorable, or permanently unavailable.

## Thread Handoff Between Branch And Worktree UX

A mature coding-agent app lets an in-progress conversation move between a normal branch workspace and a worktree. That movement is not just navigation; it is a git operation plus a conversation-routing operation.

The handoff entry point should be contextual:

- From a worktree conversation, label the action as handoff to branch or local.
- From a local branch conversation, label the action as handoff to worktree.
- If an operation is already queued or running, clicking the row should open progress.
- If the latest operation ended in warning or error, the row should carry that status.
- If the current turn is running, disable the action with a tooltip that says the chat cannot be moved while a turn is in progress.

The operation model should preserve enough provenance to make recovery possible:

- Direction: to local or to worktree.
- Source conversation ID.
- Target conversation ID when created.
- Source branch.
- Local branch.
- Worktree branch.
- Source and target workspace roots.
- Whether an existing worktree is being reused.
- Whether target worktree changes already exist.
- Ordered step IDs.
- Step status.
- Error message.
- Warning message.
- Terminal output.
- Unseen terminal state.

Progress UI should title the operation by direction:

- Handing off to worktree.
- Handing off to local.
- Hand-off to worktree needs attention.
- Hand-off to local needs attention.
- Hand-off to worktree failed.
- Hand-off to local failed.
- Handed off to worktree.
- Handed off to local.

Progress copy should explicitly tell the user they can close the modal while the operation runs. Closing is not cancellation; it returns the user to the thread while the footer row continues to expose the operation.

Progress steps should be concrete git/workspace actions, not vague "processing" labels:

- Creating a new worktree.
- Reusing the existing worktree.
- Stashing uncommitted changes.
- Checking out the chosen branch locally.
- Stashing worktree changes.
- Checking out the chosen branch in the worktree.
- Detaching the worktree branch.
- Applying uncommitted changes to worktree.
- Applying uncommitted changes locally.
- Moving the chat to worktree or local.
- Rolling back changes after a failed step.

The failure display should keep completed and failed steps visible, then append a rollback-running step when cleanup is underway. This makes it clear that the app is actively restoring state after an error.

Step rows should have status-specific icons:

- Pending: quiet outlined dot.
- Running: spinner.
- Done: success check.
- Failed: error mark.

Use the step text color to reinforce the state: running as primary/medium, done as normal foreground, failed as error, pending as secondary. This makes the sequence legible even when the user only glances at it.

The operation result modal should branch by status:

- Queued/running: progress header plus step list.
- Warning: warning icon, direction-specific title, warning message, Close.
- Success: success icon, direction-specific title, branch/workspace success copy.
- Error: error icon, direction-specific title, error message, terminal output when available, Close, and Try again.

Terminal output belongs in the error state because git failures are often only understandable from stderr. Do not hide it behind a generic toast.

The composer footer should reflect handoff state even when the modal is closed:

- Spinner for queued/running operations.
- Error icon for failed operations.
- Warning icon when there is unseen terminal/warning state.
- Directional handoff icon otherwise.
- Tooltip "View progress" while running.
- Disabled tooltip when a turn is in progress.
- Clicking an existing operation opens the latest operation, not a new one.

Handoff-to-local requires more than a button. The app must check and explain:

- Available local workspaces are still loading.
- No local workspace exists for this worktree.
- The target branch is already checked out in another worktree.
- The current worktree root cannot be resolved.
- Local workspace status is still loading.
- The current local branch cannot be determined.
- Clean/dirty local status cannot be determined.
- The local destination has changes that must be stashed or committed first.

The handoff-to-local confirmation should include:

- A destination label, local versus remote when relevant.
- Current branch.
- Source worktree root.
- Candidate local workspaces.
- Selected local target.
- Workspace-root labels when available.
- A primary confirmation action disabled with the exact reason above.

The target workspace picker should be a real menu:

- Trigger label falls back to "No local workspace found".
- Candidate rows show a friendly workspace label when available.
- Candidate rows expose the full workspace root as subtext and tooltip.
- The menu portal should attach inside the dialog so it layers correctly.
- Disable the picker when there is no choice to make.
- Use path truncation that preserves the significant tail of long paths.

Handoff-to-worktree needs its own validation:

- Show a "checking ability" state while prerequisites load.
- If moving from a default branch, require a target worktree branch name.
- Reject a branch name ending in `/`.
- Reject using the default branch as the new worktree branch.
- Reject a branch that already exists.
- Warn or toast if the user tries to proceed with an existing branch.
- When a local checkout branch must be chosen first, provide a branch dropdown.
- Show branch-dropdown loading, error, retry, and no-other-branches states.
- Use a placeholder and aria label for the target worktree branch input.

When moving from the default branch:

- Show a `Branch name` field.
- Auto-suggest a branch name derived from the conversation title and configured branch prefix when possible.
- Use `new-branch` as the placeholder.
- Submit on Enter if validation passes.
- Do not allow the new worktree branch to equal the default branch.

When moving from a non-default branch:

- Show the branch that will be checked out in the worktree.
- If the current local branch must switch first, show "Local workspace will switch to" with a branch dropdown.
- Prefer the default branch at the top of the branch list when it is present.
- Filter out the current source branch from local checkout choices.
- Retry branch loading from inside the branch menu when the list fails.

The worktree handoff dialog should explain whether it will create a new worktree or reuse an existing one. If a local checkout branch will be switched as part of the move, show that explicitly rather than hiding it in terminal output.

The operation request should preserve whether an existing worktree was resolved for this thread. If an owned worktree already exists, the operation should reuse it; otherwise it should create a new worktree. That distinction changes user expectations around setup time and whether previous worktree changes may already be present.

Success copy should name the resulting branch and workspace type:

- For local handoff, say the user is now working on the branch locally.
- For worktree handoff, say the user is now working on the worktree branch in a new or existing worktree.
- If a local branch was also checked out, mention that branch separately.

Retry should reset the operation to a queued state with the same request. Close behavior should differ by state:

- Closing an in-progress modal should keep the operation in the status row.
- Closing a success/error/warning modal can clear or mark the operation seen.
- Reopening should show the latest state and terminal output, not restart work.

Retry should not reconstruct the request from current UI state. It should reset the stored operation object to queued with the same source conversation, branches, workspace roots, and step IDs. Handoff operations are git transactions; retrying a failed transaction should replay the exact intended move unless the user explicitly starts a different handoff.

The clean-room rule is that moving a chat between workspaces must feel like a transaction. The UI should show what git state is being moved, what filesystem state may be stashed or applied, and where the conversation will continue.

## Local Environment Configuration UX

Local environments explain how the agent prepares worktrees for a project. Treat this as a setup wizard plus an editable configuration surface.

The environment settings entry should begin with project selection:

- Title the step around selecting a project.
- Provide an "add project" action in the header.
- Show a loading state while projects are fetched.
- Show an empty state when no projects exist, with the same add-project action nearby.
- Render available projects as a list with an accessible list label.
- Preserve project grouping and repository metadata when available.

Local environment project selection should be a real setup step:

- Use `Select a project` as the page title for the selection state.
- Put `Add project` in the header, and repeat the add-project primary action in the empty state so setup is not blocked by a missing project.
- While projects load, show a spinner row labeled `Loading projects.`
- When there are no projects, explain the next action with `No projects yet. Add one to configure local environments.`
- Render projects inside a list with `Available projects` as the accessible list label.
- Preserve workspace groups instead of flattening every root into an anonymous row.
- Give each row a project or managed-worktree icon, a project label, and owner/repository subtitle when metadata exists.
- Query environment rows per host and workspace so each project row can say whether it has a viewable environment, an addable environment, or an environment problem.
- Use `Loading environment` for per-row fetches and `Environment needs attention` when environment metadata cannot be read.
- Keep `View` and `Add environment` as simple action labels; the row context carries the project name.
- Separate project-specific environments from inherited parent-folder environments so users can tell whether a script belongs to this project or came from a broader workspace group.

The page should also support direct-link state:

- `workspaceRoot` selects a project.
- `configPath` selects a specific environment config.
- `mode=edit` opens the editor rather than the read-only details view.

This matters because other parts of the product can deep-link the user from a failed setup, pending worktree, or environment warning straight into the relevant configuration.

Local-environment editor state should be config-file aware:

- Pass host ID, workspace root, workspace group, config path, whether the config exists, initial environment data, parse errors, read errors, and the exit-edit callback into the editor as first-class state.
- Derive the default environment name from the workspace/root label when possible, with `local` as the fallback.
- Preserve the existing config version while editing; new configs should start at version 1.
- Normalize the form shape from the environment: default setup script, platform-specific setup scripts, default cleanup script, platform-specific cleanup scripts, and normalized custom actions.
- Parse errors should say that the existing file cannot be parsed and that saving will overwrite it, including the underlying error when available.
- Read errors should say local environment data failed to load and include the underlying error when available.
- Save should be unavailable when the environment name is empty; do not write unnamed environment configs.
- Save should build the raw config from the normalized form and preserved version rather than mutating the previous config object in place.
- On success, invalidate local-environment config, resolved environment, and environment-list queries for the same host/workspace.
- On first save of a new config, store the config path in the worktree-scoped default-environment config key so the visible newly created environment becomes the active project environment.
- Show a success toast saying `Saved local environment`, then leave edit mode.
- If save fails, keep the editor open and show `Failed to save the file.` with the underlying error in parentheses.

Per-workspace environment selection should be durable:

- Query local environments only in desktop/electron shells and only when a workspace key can be formed.
- Key local environment selection by host ID plus normalized workspace root so two machines or roots do not share the wrong config.
- Normalize config paths before comparing selected/default environments.
- Identify the default environment separately from other available environments.
- Keep `environments`, `defaultEnvironment`, `availableEnvironments`, `resolvedConfigPath`, loading, fetching, and error as separate state so controls can distinguish loading from empty from invalid selection.
- If the stored selection points at a config that no longer exists and fetching has settled, fall back to the default environment path.
- If the user explicitly selected no environment, persist null rather than rediscovering a default every render.
- If the workspace root is missing or `/`, disable the workspace-scoped selection instead of storing a global accidental key.
- Let run-location, worktree setup, and automation surfaces read the same resolved environment so a visible selected environment actually affects created work.

Environment rows should reveal state at a glance:

- Project environment count.
- Inherited environments.
- Loading row while environment data is fetched.
- Needs-attention row when environment data fails.
- View action for existing environments.
- Add-environment action for projects without the desired environment.

Project rows should include:

- Project/worktree icon.
- Project label.
- Repository owner or repository metadata when available.
- Add-environment icon button with an accessible label.
- Click target that opens the default or selected environment when one exists.
- Loading child row while environment data is fetched.
- Error child row labeled "Environment needs attention" when environment data fails.
- Project-level environments first.
- Inherited parent-folder environments under a collapsible inherited section with a count.

Environment child rows should prefer a human environment name. If the config filename is different from the environment name, show the filename/path as secondary context. Error rows should use error color and preserve a generic action label so the user can inspect the broken config.

The read-only details view should have a clear project summary before environment content:

- Project section with workspace root/group metadata.
- Environment details section.
- Name row.
- Setup script code block.
- Setup platform overrides for macOS, Linux, and Windows when configured.
- Cleanup script code block or "No cleanup script configured."
- Cleanup platform overrides for macOS, Linux, and Windows when configured.
- Actions section with configured commands or an empty state.
- Edit or create primary action depending on whether a config exists.

The detail editor should make save eligibility obvious:

- Save disabled because the environment name is missing.
- Save disabled because there are no changes.
- Save disabled because a save is already in progress.
- Tooltip or row description explains the disabled reason.
- Save button shows pending state.

The editor should expose the actual runnable pieces:

- Environment name field.
- Setup script textarea.
- Setup script platform selector with default, macOS, Linux, and Windows.
- Cleanup script textarea.
- Cleanup script platform selector with default, macOS, Linux, and Windows.
- Monospace script inputs sized for short shell snippets.
- Parse error warning that saving will overwrite the existing file.
- Read error warning with the load failure.
- Save error message with the underlying error.

Setup, cleanup, and action scripts need first-class editors:

- The setup section should explicitly say it runs at the project root on worktree creation.
- The cleanup section should explicitly say it runs at the project root before worktree cleanup.
- Setup and cleanup should each use a platform selector with an accessible label, not separate disconnected text boxes.
- The default script and platform overrides should share the same visual editor position so switching OS tabs feels like changing variants of one script.
- Script textareas should be monospace, stable-height controls sized for short shell snippets, with stable IDs tied to the selected platform.
- Use separate selected-platform state for setup and cleanup so editing a macOS setup override does not unexpectedly move the cleanup editor to macOS too.
- Save disabled reasons should be surfaced in a tooltip wrapper around the Save button, not only by graying the button out.
- The Save button click handler should no-op when save is unavailable, even if a keyboard or assistive-technology activation slips through disabled styling.
- Disable or block save while a save mutation is pending so duplicate writes do not race.

Setup and cleanup copy should be concrete:

- Setup runs at the project root on worktree creation.
- Cleanup runs at the project root before worktree cleanup.
- Platform overrides replace the default script for a specific OS.

Setup scripts need an adjacent variable disclosure:

- Put a compact `Variables` toolbar button near the setup script editor instead of burying available variables in docs.
- Open a small popover titled `Setup script environment variables`.
- Align the popover to the editor action edge and cap its width so it does not cover the script body on narrow windows.
- Show each variable as a description plus monospaced code row, not as prose that users must retype from memory.
- Include `CODEX_SOURCE_TREE_PATH` with description `Source workspace path`.
- Include `CODEX_WORKTREE_PATH` with description `New worktree path`.
- Keep variable rows horizontally scrollable and whitespace-preserving so long variable names remain exact.
- Treat the variable popover as contextual help, not a modal; opening it should not clear script drafts or move the user out of edit mode.
- Use stable variable names from the setup contract rather than localizing or prettifying the code tokens.

The editor should default intelligently:

- Use the existing environment name when present.
- Otherwise derive a useful name from the workspace/config path.
- Fall back to `local` when no better name exists.
- Preserve config version when writing.
- On first save of a new config, store the config path in the worktree-scoped configuration key so the project points at the newly created environment.
- After save, invalidate config, environment, and environment-list queries before leaving edit mode.

Configuration surfaces need resilient global states:

- Loading local environments while project configuration is being fetched.
- Unavailable local environments when config cannot be loaded for the project.
- Parse and read errors preserved when entering edit mode.
- Back slot or breadcrumb so the user can return to project selection without losing context.

Custom actions should be treated as part of the environment, not as generic settings:

- Add action button in an Actions section.
- Empty state explaining actions can run commands from the local toolbar.
- Per-action icon selector.
- Per-action name input.
- Per-action script textarea.
- Optional platform-specific toggle.
- OS selector shown only when platform-specific is enabled.
- Delete action with tooltip and accessible label.
- Description that actions can run any command and will be displayed in the header.

Local action cards should make runnability visible:

- The Actions section should explain that actions can run any command and will be displayed in the header.
- An empty Actions section should invite the user to add an action to run commands from the local toolbar.
- Each action should be contained in its own editable card so icon, name, command, platform specificity, and delete are visually bound together.
- The icon picker should be an actual dropdown using the current icon label as its accessible button label.
- The command editor should be a multiline monospace textarea, not a single-line command input, because local actions are often short scripts.
- The platform-specific toggle should reveal the platform selector only when enabled.
- Platform-specific help text should say the action only runs on a specific OS.
- Deleting an action should use an icon button with a `Delete` tooltip and accessible label to avoid oversized destructive text inside each card.

The platform-specific control should be explicit because local actions are often host-dependent. A command that opens Xcode, runs `open`, or touches a Windows-only tool should not appear runnable on every OS.

Environment setup should explain scope in plain language: these scripts and settings tell the agent how to set up worktrees for a project. Users should not have to infer whether the configuration applies globally, to a project group, or to one workspace root.

A strong local-environment UX prevents a common agent failure mode: the model appears incompetent when the real issue is an unprepared workspace. Make environment setup visible, selectable, reusable, and debuggable.
