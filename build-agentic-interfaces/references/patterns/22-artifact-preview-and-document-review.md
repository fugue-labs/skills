# Pattern: Artifact Preview And Document Review

## Use When

- The agent produces files, images, documents, PDFs, presentations, spreadsheets, generated websites, or other reviewable resources.
- Users need to preview, open, annotate, export, or inspect generated artifacts.

## Owned State

- Artifact registry and resource cards.
- Preview tab state.
- Document page, zoom, annotation, and source-view state.
- Open/open-with pending state.
- Loading/error/unsupported preview state.

## Inputs

- Generated resource events.
- File metadata, type, path, size, thumbnail, preview capability.
- Preview renderer lifecycle.
- User actions: preview, open, open with, reveal, download/export, annotate, copy path.

## Derived State

- `artifactKind`: image, text, code, PDF, document, presentation, spreadsheet, website, binary, unsupported.
- `previewStatus`: preparing, ready, failed, unsupported, stale, missing.
- `openTargets`: default app, editor, browser, file manager, source view, external viewer.
- `pageControls`: previous/next, current page, total pages, zoom, fit, fullscreen.

## Algorithm

1. Render generated resources as cards with broad open targets and clear file type subtitles.
2. Open previews in side-panel tabs or focused review surfaces, not only inline bubbles.
3. Show preparing/loading state before renderer readiness.
4. For paged documents, track current page, total pages, zoom, fit mode, and fullscreen/presentation state.
5. For unsupported/binary files, show honest fallback with open/reveal/copy path.
6. For preview failures, isolate the failure to the preview and offer reload/open externally.
7. For annotations, store source, page/region/line, body, screenshot/crop metadata, and draft state.
8. Preserve annotation drafts on failed submit and route changes.
9. Use generation guards for async document rendering so stale renders do not overwrite current preview.
10. Keep source-view and rich-preview toggles explicit when both exist.

## UI Contract

- Users should see what was generated and how to inspect it.
- Preview controls should match artifact type.
- Open/open-with actions need pending and failure feedback.
- Annotation/comment affordances should preserve source context.
- Unsupported files should still be recoverable through external open or reveal.

## Failure Modes

- Preview renderer fails: show failed panel with reload/open externally.
- File missing: show missing state and remove/reveal options.
- Open-with list fails: show default open and retry list.
- Annotation post fails: keep draft and target.
- Document render stale: ignore completion and keep current preview.

## Accessibility And Keyboard

- Resource cards need labels naming type and title/path.
- Page navigation needs button labels and current page field semantics.
- Zoom controls need selected state and keyboard operation.
- Annotation region selection must have a keyboard alternative or explicit limitation.

## Acceptance Tests

- Generated text, image, PDF/document, and unsupported binary render different cards/states.
- Preview loading, ready, failed, and missing states exist.
- Page navigation and zoom persist per artifact.
- Open/open-with failure is recoverable.
- Annotation draft survives failed post.
- Stale async render cannot overwrite newer artifact preview.

## Do Not

- Do not assume every generated file can be previewed.
- Do not make inline transcript previews the only review path.
- Do not drop annotation source metadata.
- Do not hide open/reveal actions behind only a tiny hover target.

