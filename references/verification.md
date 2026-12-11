# Verification Plan

A change is not done until the friction is gone **and** the failure modes still behave. Verify in this order: static checks, automated tests, manual edge cases, then measurement.

## Verification by change type

| Change | Minimum verification |
|---|---|
| Input normalization or parsing | Table-driven unit tests: whitespace, case, Unicode, legacy payloads, empty, oversized, invalid |
| Optimistic update | Success path, failure rollback, concurrent edit, pending state |
| Debounce or abort | Fake timers; request count; stale response ignored |
| New async screen | Loading, empty, error, success, timeout, retry |
| Pagination or virtualization | Large dataset, keyboard access, scroll and filter preservation |
| Multi-step flow | Back and refresh preserve data; step count announced; no late steps |
| Caching | Invalidation after mutation; per-user isolation; stale marker |
| New dependency | Bundle-size delta, license, maintenance cost, existing alternative |

## 1. Static checks

Run the project's own toolchain before writing new tests:

```bash
# Adapt to the repository; do not invent commands.
npm run typecheck
npm run lint
npm test -- --run
```

If a check cannot run in the environment, say so explicitly and mark the finding as static-analysis only.

## 2. Input and normalization tests

Cover the forgiving side and the strict side. Every accepted variant and every rejected edge case gets a row.

```ts
describe("normalizeEmail", () => {
  it.each([
    ["  Ada@Example.COM ", "ada@example.com"],
    ["ADA@EXAMPLE.COM", "ada@example.com"],
    ["ada@example.com", "ada@example.com"],
  ])("normalizes %p", (input, expected) => {
    expect(normalizeEmail(input)).toEqual({ ok: true, value: expected });
  });

  it.each(["", "   ", "ada", "ada@", "@example.com", `${"a".repeat(255)}@x.com`])(
    "rejects %p",
    (input) => expect(normalizeEmail(input).ok).toBe(false),
  );
});
```

Also test:

- Legacy and alias payload keys (`user_id`, `created_at`) map to the canonical shape.
- Unknown fields are ignored, not crashed on.
- Ambiguous values (dates, money, IDs) are rejected or explicitly interpreted, never guessed.
- Limits are enforced (length, range, item count).

## 3. Async UI tests

Use the project's existing test stack. Mock the network at the boundary (MSW, a fetch stub, or the framework's loader mock); never mock the component under test.

```tsx
it("rolls back an optimistic toggle when the request fails", async () => {
  server.use(http.post("/api/todos/:id/toggle", () => HttpResponse.error()));
  render(<TodoList initial={[{ id: "1", title: "Write", done: false }]} />);

  await userEvent.click(screen.getByRole("checkbox", { name: /write/i }));
  expect(screen.getByRole("checkbox", { name: /write/i })).toBeChecked();

  await waitFor(() => expect(screen.getByRole("alert")).toHaveTextContent(/reverted/i));
  expect(screen.getByRole("checkbox", { name: /write/i })).not.toBeChecked();
});
```

```tsx
it("sends one request for a double click", async () => {
  let calls = 0;
  let release!: () => void;
  server.use(http.post("/api/orders", async () => {
    calls += 1;
    await new Promise<void>((resolve) => { release = resolve; });
    return HttpResponse.json({ id: "1" });
  }));
  render(<Checkout />);

  const pay = screen.getByRole("button", { name: /pay/i });
  await userEvent.dblClick(pay);

  await waitFor(() => expect(pay).toBeDisabled());
  expect(calls).toBe(1);

  release();
  await waitFor(() => expect(pay).toBeEnabled());
});
```

```ts
it("ignores a stale search response", async () => {
  const slow = deferred<Result[]>();
  const fast = deferred<Result[]>();
  searchMock.mockReturnValueOnce(slow.promise).mockReturnValueOnce(fast.promise);

  const { rerender } = render(<Search query="a" />);
  rerender(<Search query="ab" />);
  fast.resolve([{ id: "new" }]);
  slow.resolve([{ id: "old" }]);

  await waitFor(() => expect(screen.getByText("new")).toBeInTheDocument());
  expect(screen.queryByText("old")).not.toBeInTheDocument();
});
```

For every async surface, assert all four states: loading, empty, error, success. Assert that empty is not rendered on error, and that error is not rendered on empty.

## 4. Manual edge cases

Run these against the real app when possible:

- **Slow network:** Chrome DevTools "Fast 3G" and "Slow 3G" presets, plus a custom 400 ms RTT profile. Interaction should acknowledge immediately; no blank screen.
- **Offline:** toggle offline mid-flow; input is preserved; pending state is visible; reconnect syncs or reports a conflict.
- **Flaky API:** fail the first two requests; verify automatic retry and eventual success, or a clear persistent-failure message.
- **Duplicate submit:** double-click and press Enter twice; exactly one record is created.
- **Race:** change filters quickly; only the latest result renders.
- **Back and refresh:** multi-step flow preserves data; no late required step appears.
- **Permission:** signed-out or unprivileged user sees an explanation, not an empty list or raw error.
- **Mobile viewport:** targets are at least 44 px; keyboard does not cover the active field; no hover-only action.

## 5. Performance measurement

State a number before and after. Do not claim "faster" without one.

```ts
// Interaction latency: entries over 100 ms are the ones users notice.
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, Math.round(entry.duration), "ms");
  }
}).observe({ type: "event", buffered: true, durationThreshold: 100 });
```

```ts
// Field metrics in production or a staging build.
import { onINP, onLCP, onCLS } from "web-vitals";
onINP(({ value, rating }) => report("inp", value, rating));
onLCP(({ value }) => report("lcp", value));
onCLS(({ value }) => report("cls", value));
```

| Metric | Target | Why |
|---|---|---|
| Input/click acknowledgement | Under 100 ms | Feels instant |
| Interaction to Next Paint (p75) | Under 200 ms | Core Web Vital; flow preserved |
| Perceived completion of common actions | Under 400 ms, or visible progress | Doherty Threshold |
| LCP | Under 2.5 s | Perceived load |
| CLS | Under 0.1 | No layout jump from skeletons or lazy content |
| Requests per interaction | One, or explain why more | Prevents waterfalls |
| Bundle-size delta | Justify any increase | Prevent regressions from new dependencies |

Also check the request panel: no duplicate requests, no request per keystroke, no waterfall that could be parallel or prefetched.

## 6. Accessibility checks

- Keyboard only: complete the flow with Tab, Shift+Tab, Enter, Space, Escape. Focus is always visible.
- Focus moves to the new heading after a step or route change; no focus trap without an escape.
- Screen reader: labels are announced, errors are associated with fields, async status is announced once, not on every keystroke.
- Automated scan with axe or the project's existing a11y test; fix violations in touched components.
- 200% zoom and 320 px width remain usable.
- `prefers-reduced-motion` disables non-essential animation.
- Color is not the only signal for state or errors.

## 7. Regression and compatibility

- Existing typecheck, lint, unit, and end-to-end suites pass.
- API contracts unchanged, or the change is additive and versioned.
- Old payload fixtures still parse; legacy aliases still work during the migration window.
- Visual diff for layout-sensitive changes; no unexpected shift.
- Feature flag or a rollback path for risky UI changes.
- If behaviour changes intentionally, update the test and record why in the report.

## 8. Product metrics

When instrumentation exists, verify the outcome, not only the mechanics:

- Task completion rate and time on task for the affected flow.
- Drop-off per step in multi-step flows.
- Error rate, retry rate, and abandonment after failure.
- p75/p95 latency for the changed interaction.
- Support tickets or rage clicks on the changed surface.

Compare under the same conditions. If no instrumentation exists, state the manual proxy used (for example, stopwatch timing of five runs).

## 9. Evidence format

End the verification section with what was actually proven:

```
Verified:
- Unit: normalizeEmail — 9 cases pass (whitespace, case, Unicode, limits).
- Component: optimistic rollback renders the reverted state and an alert.
- E2E: double-click Pay under 400 ms throttle → 1 POST, 1 order.
- Manual: keyboard-only checkout completed; focus lands on each step heading.
Unverified / residual risk:
- Safari 16 not available in this environment; verify optimistic rollback there.
```

A change is verified when it has at least one automated check **or** a precise manual reproduction with the observed result. Performance claims need a number. Accessibility claims need a keyboard or screen-reader check. Anything else is "implemented, not verified" and must be labelled as such.
