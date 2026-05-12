# Pattern: Approval And Decision Cards

## Use When

- The agent needs human permission, input, confirmation, or a high-risk retry decision.
- Decisions include shell commands, file mutations, network/browser/computer actions, app tools, plan implementation, and user-input requests.

## Owned State

- Decision request ID and turn ID.
- Request kind, risk level, parameters, and preview.
- Pending response mutation state.
- Chosen response and audit result.
- Retry or denial context.

## Inputs

- Tool or runtime request.
- Permission mode and policy.
- Command/file/network/app parameters.
- Risk classification and recent denial history.
- User action: allow, allow once, always allow within scope, deny, edit, provide input, retry.

## Derived State

- `decisionKind`: command, file, network, app tool, plan, user input, or high-risk retry.
- `riskSummary`: what may change, where it runs, and what data may be exposed.
- `allowedOptions`: scoped choices available under current policy.
- `isBlocking`: true when the agent cannot proceed without response.
- `responseStatus`: idle, sending, accepted, denied, failed, expired.

## Algorithm

1. Render blocking decisions as durable transcript cards, not transient dialogs or toasts.
2. Normalize each request into title, risk summary, parameter preview, scope, and actions.
3. Keep raw parameters available behind a details control when useful.
4. Show the default safe action without hiding alternatives.
5. Disable card actions while a response mutation is in flight.
6. On allow/deny/input, append the response to the transcript or update the card with final state.
7. If the response fails, keep the card actionable and show retry.
8. If the request expires, mark it expired and offer resume/retry at the run level.
9. For plan implementation, show plan summary and affected scope before approval.
10. For high-risk retry, show the prior denial or failure reason and explain what retry changes.
11. Record decisions as audit events so refresh/export preserves them.

## UI Contract

- The human must know what is being approved, where it runs, and what can change.
- Denial must be as easy and durable as approval.
- Decisions should stay visible after completion.
- Risk preview should be short first, detailed on demand.
- Input requests need typed fields with validation and preservation.

## Failure Modes

- Response mutation fails: keep card open, preserve typed input, show retry.
- Request is no longer valid: mark stale and provide resume/retry.
- Policy disallows all choices: show blocked state and settings link if fixable.
- Parameters cannot be previewed: show generic risk plus raw details behind explicit reveal.

## Accessibility And Keyboard

- Card title and description must explain the decision.
- Primary and secondary actions need consequence-specific labels.
- Cmd/Ctrl+Enter may submit typed user input only when focus is inside that card.
- Escape should not deny or dismiss a blocking card unless there is an explicit cancel action.
- Status changes should be announced.

## Acceptance Tests

- Command, file, browser/computer, app tool, plan, and user-input requests share card grammar.
- Allow and deny both leave durable transcript evidence.
- Failed response preserves card and typed text.
- Expired request cannot be approved silently.
- Keyboard users can inspect details, approve, deny, and submit input.
- Approval cards remain visible when dense tool groups collapse.

## Do Not

- Do not hide blocking decisions in toast notifications.
- Do not approve from a collapsed row without showing scope.
- Do not make denial destructive to the transcript.
- Do not dismiss decision cards with outside click.

