# Frontend Review Reference

Load this reference when the diff touches UI code, client-side state, web or mobile screens, templates, CSS, or frontend API consumption.

## What To Inspect

### 1. Component And UI Design

- Components should have a clear responsibility.
- Props, events, and state boundaries should follow project patterns.
- New abstractions should reduce complexity, not hide it.
- Design system usage should stay consistent unless the change explicitly introduces a new pattern.

### 2. Async Flows And State Safety

- Loading, empty, success, and error states must all be handled.
- User actions that trigger mutations should be safe against double submit.
- Requests should not leave stale UI or race-condition bugs behind.
- Optimistic updates need rollback behavior.
- Client-side caches must not silently diverge from server truth.

### 3. Performance And Rendering

- Look for new waterfalls, heavy client bundles, unnecessary rerenders, or expensive lists.
- Check whether large dependencies are introduced without need.
- Review lazy-loading, suspense boundaries, and critical-path rendering.
- Watch for regressions caused by new effects, polling, or large DOM trees.

### 4. Accessibility And UX Resilience

- Interactive elements need correct semantics and keyboard support.
- Focus management should still work for dialogs, forms, and navigation flows.
- Error states should be recoverable and user-safe.
- Responsive behavior should not break core tasks.

### 5. Frontend Security

- No secrets, tokens, or privileged logic should leak into the client bundle.
- Do not trust client-only authorization checks.
- Unsafe HTML rendering, unchecked URLs, and insecure storage are high-risk.
- Browser-facing changes should still align with the project's web best practices.

### 6. Error Handling And Observability

- Failures should be surfaced to users without leaking internal detail.
- Critical client failures should be traceable through logs or telemetry if the project uses them.
- Error boundaries, retry controls, or fallback UI should exist where failures are expected.

## Frontend Red Flags

- Submit buttons can be triggered repeatedly and create duplicate mutations.
- The change adds a happy path but no loading, empty, or error state.
- Sensitive values are added to the client bundle, local storage, or HTML.
- The UI relies on client-side checks for privileged operations.
- A large dependency is introduced for a narrow use case.
- New code bypasses the design system or established state management without a strong reason.
- Rendering logic or effects can trigger loops, stale state, or race conditions.

## Scoring Notes

- Deduct `3-5` points for duplicate-submit risks, silent failures, or auth logic handled only in the client.
- Deduct `2-4` points for missing error states, inaccessible flows, or major performance regressions.
- Deduct `1-3` points for inconsistent patterns, minor resilience gaps, or avoidable bundle growth.
