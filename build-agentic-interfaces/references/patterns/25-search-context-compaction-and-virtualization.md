# Pattern: Search, Context, Compaction, And Virtualization

## Use When

- Long transcripts need find, scoped search, context-window indicators, compaction markers, virtualized rendering, scroll restoration, and anchored citations or annotations.

## Owned State

- Search query and active match.
- Search index units.
- Context usage/compaction status.
- Virtualized row measurements and scroll offset.
- Scroll-to-turn adapter.
- Anchored citation/annotation mapping.

## Inputs

- Canonical transcript events and render groups.
- Collapsed content metadata.
- User search query, next/previous, scope filters.
- Context-window telemetry or estimates.
- Compaction events and summaries.
- Route changes, window resize, and new stream events.

## Derived State

- `searchScope`: current thread, visible text, collapsed eligible text, files, tools, or annotations.
- `matchState`: none, loading, active, hidden-collapsed, stale, error.
- `contextState`: healthy, approaching limit, compacting, compacted, unavailable.
- `virtualRows`: mounted range plus overscan.
- `scrollIntent`: preserve, scroll to bottom, scroll to turn, reveal match.

## Algorithm

1. Build search units from canonical events, not mounted DOM.
2. Include collapsed summaries and eligible hidden text according to privacy/sensitivity policy.
3. When a match is inside collapsed content, reveal or focus the owning group.
4. Keep active match stable across streaming updates when possible.
5. Show context-window usage near model/composer controls and as timeline markers when compaction occurs.
6. Treat compaction as a visible state transition with summary, not invisible deletion.
7. Virtualize long transcripts with stable row keys and measurement caching.
8. Preserve scroll offset on refresh, route return, and non-user expansion updates.
9. Auto-scroll to bottom only when the user is already at or near the bottom.
10. Provide scroll-to-turn and scroll-to-latest controls for long conversations.
11. Anchor citations, comments, and annotations to source IDs and paths, not fragile line text alone.

## UI Contract

- Users should be able to find text in long threads, including eligible collapsed work.
- Context limits and compaction should be understandable before they affect quality.
- Virtualization must not break copy, selection, search, or focus.
- Scroll behavior should respect whether the user is reading history.
- Anchors should survive refresh and show stale/missing states when source changes.

## Failure Modes

- Search index stale: rebuild and show loading rather than returning false no-match.
- Match target unmounted: scroll to row and mount before focusing.
- Compaction summary missing: show marker with unavailable summary and retry if possible.
- Row measurement drift: remeasure without jumping current reading position.
- Anchor source missing: show stale anchor and preserve comment body.

## Accessibility And Keyboard

- Find controls need current/total match status.
- Next/previous match keyboard shortcuts should not steal editor input.
- Context warnings need accessible descriptions, not color alone.
- Virtualized rows must preserve tab order for mounted interactive controls.

## Acceptance Tests

- Search finds visible assistant text and eligible collapsed tool summary.
- Search reveals collapsed match.
- Context approaching-limit state appears before compaction.
- Compaction marker survives refresh.
- Virtualized transcript preserves scroll during streaming.
- Scroll-to-turn works for unmounted rows.
- Stale annotation source remains understandable and recoverable.

## Do Not

- Do not search only mounted DOM.
- Do not silently compact without a visible marker or summary.
- Do not auto-scroll while the user is reading older content.
- Do not anchor comments only to mutable display text.

