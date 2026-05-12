# Pattern: Reasoning And Thinking Rendering

## Use When

- The agent emits progress, reasoning summaries, planning notes, "thinking" placeholders, or worked-for markers.
- The product needs transparency without exposing private chain-of-thought or unsafe internals.

## Owned State

- Visible reasoning summary groups.
- Streaming progress placeholder state.
- Collapse state for completed summaries.
- Copy/export eligibility for reasoning-adjacent content.
- Safety policy for hidden internal reasoning.

## Inputs

- Public reasoning summaries.
- Progress markers.
- Plan/todo updates.
- Tool activity.
- Assistant final response.
- Model or mode capability indicating whether summaries are available.
- User expand/collapse actions.

## Derived State

- `displayKind`: hidden, placeholder, progress, summary, plan, or worked-for marker.
- `isCurrent`: true while the agent is actively producing progress.
- `safeToCopy`: true only for user-visible summaries, not hidden internal reasoning.
- `collapseDefault`: true for completed low-signal summaries in dense turns.

## Algorithm

1. Treat hidden internal reasoning as unavailable content, not collapsed content.
2. Render only public summaries or progress events that the runtime intentionally exposes.
3. While work is active and no summary exists, show a lightweight progress placeholder or current activity label.
4. When summaries arrive, append or update stable summary groups rather than creating flickering rows.
5. Keep plans and todos structured separately from reasoning summaries.
6. Collapse completed summaries by default when they are dense and not needed for audit.
7. Keep markers visible when they explain model changes, reroutes, compaction, or risk changes.
8. Exclude hidden reasoning from transcript export, copy, and search.
9. Allow copy of visible summaries only when the product policy allows it.
10. Prefer "what happened" and "what is happening" labels over anthropomorphic inner-life labels.

## UI Contract

- Users should understand that the agent is working, what phase it is in, and what high-level plan exists.
- The interface should not imply access to private internal reasoning when none is exposed.
- Progress rows should reduce anxiety during long work, not become noisy logs.
- Summary text should be distinguishable from final answers and tool results.

## Failure Modes

- No reasoning summary available: show current tool/activity status instead of blank space.
- Summary stream stalls: keep last progress, mark reconnecting/stale if needed.
- Summary conflicts with actual tool state: prioritize tool and run state in visible status.
- Export requested: include visible summaries only, with policy-compliant labels.

## Accessibility And Keyboard

- Progress placeholders should not create excessive screen-reader announcements.
- Summary expand/collapse controls need accessible labels.
- Reduced-motion mode should disable pulsing or animated thinking indicators.
- Focus should not jump when summaries stream in.

## Acceptance Tests

- Hidden reasoning is never displayed, copied, or exported.
- Public summary updates in place while streaming.
- Completed dense summaries can collapse with summary label.
- Long-running work without summaries still shows activity.
- Model/config markers remain visible.
- Screen reader output is not spammed by every token or spinner frame.

## Do Not

- Do not fabricate reasoning text when the runtime did not provide public summaries.
- Do not label hidden content as merely collapsed.
- Do not let reasoning rows visually compete with approvals or errors.
- Do not expose private reasoning in raw export/debug paths by accident.

