# Implementation Patterns

Concrete patterns behind the five laws. Each pattern lists **when** to use it, the **shape** of the implementation, and the **pitfalls** that turn a good idea into a regression. Adapt names and frameworks; the invariants are what matter.

---

## 1. Normalize → validate → canonicalize

**When:** any human input, URL parameter, webhook payload, CSV import, or API response crossing a trust boundary.

```ts
type Parsed<T> =
  | { ok: true; value: T }
  | { ok: false; error: { field: string; code: string; message: string; hint?: string } };

function parseQuantity(raw: unknown): Parsed<number> {
  if (raw === null || raw === undefined || raw === "") {
    return { ok: false, error: { field: "quantity", code: "required", message: "Enter a quantity." } };
  }
  const normalized = String(raw).normalize("NFKC").trim().replace(/,/g, "");
  const value = Number(normalized);
  if (!Number.isFinite(value) || !Number.isInteger(value)) {
    return {
      ok: false,
      error: {
        field: "quantity",
        code: "format",
        message: "Quantity must be a whole number.",
        hint: "For example: 3",
      },
    };
  }
  if (value < 1 || value > 999) {
    return {
      ok: false,
      error: { field: "quantity", code: "range", message: "Choose between 1 and 999." },
    };
  }
  return { ok: true, value };
}
```

**Invariants**

- Normalize before validating, but never normalize away meaning: do not strip a leading `+` from a phone number before parsing, and do not guess `03/04/2025`.
- Validate at the boundary once. Internal code receives typed, canonical values.
- Keep the raw value for error messages and analytics when useful.
- Enforce limits (length, range, count) as part of validation.

**Pitfalls:** regex-only validation that rejects valid international input; silent coercion of `"1,000"` or `"1e3"`; normalizing on every render instead of at the edge.

---

## 2. Tolerant boundary mapper (backwards compatibility)

**When:** consuming an API or persisted payload that may contain legacy keys, optional fields, or several accepted shapes.

```ts
type Order = {
  id: string;
  totalMinor: number;
  currency: string;
  createdAt: string;
  note: string | null;
};

class ValidationError extends Error {
  constructor(public code: string, public detail: Record<string, unknown>) {
    super(code);
  }
}

function toIso(value: unknown): string | null {
  if (typeof value === "number") return new Date(value).toISOString();
  if (typeof value === "string") {
    const date = new Date(value);
    return Number.isNaN(date.getTime()) ? null : date.toISOString();
  }
  return null;
}

export function mapOrder(raw: Record<string, unknown>): Order {
  const id = String(raw.id ?? raw.order_id ?? "").trim();
  const totalRaw = raw.totalMinor ?? raw.total_minor;
  const totalMinor = typeof totalRaw === "number" ? Math.round(totalRaw) : Number.NaN;
  const currency = String(raw.currency ?? raw.currency_code ?? "").toUpperCase();
  const createdAt = toIso(raw.createdAt ?? raw.created_at);

  if (!id || !createdAt || !Number.isFinite(totalMinor) || !/^[A-Z]{3}$/.test(currency)) {
    throw new ValidationError("order.invalid", { id, totalMinor, currency, createdAt });
  }

  return {
    id,
    totalMinor,
    currency,
    createdAt,
    note: typeof raw.note === "string" && raw.note.trim() ? raw.note.trim() : null,
  };
}
```

**Rules**

- Accept old and new names during rollout; delete the alias after the migration window.
- Default optional fields explicitly; do not let `undefined` leak into the UI.
- Keep fixtures for every supported legacy shape and test them.
- Emit only the canonical shape from owned APIs.

**Pitfalls:** normalizing `null` into `""`; defaulting a missing money amount to `0`; accepting an unknown enum value silently instead of mapping it to an explicit `unknown` state.

---

## 3. Error taxonomy and messages

**When:** any operation that can fail in more than one way.

```ts
type AppError = {
  code: string;          // stable, machine-readable: "order.not_found"
  field?: string;        // form field when applicable
  message: string;       // what happened, in the user's language
  hint?: string;         // what to do next
  retryable: boolean;
};

function toAppError(error: unknown): AppError {
  if (error instanceof HttpError && error.status === 404) {
    return { code: "order.not_found", message: "That order no longer exists.", retryable: false };
  }
  if (error instanceof HttpError && error.status === 409) {
    return {
      code: "order.conflict",
      message: "Someone else changed this order.",
      hint: "Reload to see the latest version.",
      retryable: false,
    };
  }
  return {
    code: "network.unavailable",
    message: "We couldn't reach the server.",
    hint: "Check your connection and try again.",
    retryable: true,
  };
}
```

**Rules**

- Every error answers: what happened, is it my fault, what do I do now.
- Never show stack traces, status codes alone, or internal IDs.
- Retryable errors get a retry action; non-retryable errors get a recovery action.
- Log the technical cause with a correlation ID; show the friendly message.

**Pitfalls:** one generic toast for all failures; losing the field association; retrying a non-idempotent write.

---

## 4. Optimistic mutation with rollback

**When:** a reversible write where waiting would break flow (toggles, reordering, likes, drafts).

```tsx
function useToggleTodo(initial: Todo[]) {
  const [todos, setTodos] = useState(initial);

  async function toggle(id: string) {
    const snapshot = todos;
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
    try {
      await api.todos.toggle(id);
    } catch (error) {
      setTodos(snapshot);
      toast.error(toAppError(error).message, { action: { label: "Retry", onClick: () => toggle(id) } });
    }
  }

  return { todos, toggle };
}
```

React 19 equivalent, which reverts automatically when the action settles:

```tsx
// Render `optimistic` instead of `todos`; it reverts when the action settles.
const [optimistic, applyOptimistic] = useOptimistic(todos, (state, id: string) =>
  state.map((t) => (t.id === id ? { ...t, done: !t.done } : t)),
);
const [, startTransition] = useTransition();

function toggle(id: string) {
  startTransition(async () => {
    applyOptimistic(id);
    await api.todos.toggle(id);
  });
}
```

**Rules**

- Snapshot before mutating; restore exactly on failure.
- Show a pending state only where it helps; do not block the whole screen.
- Roll back with an explanation and a retry path, never silently.
- Reconcile with the server response when it returns authoritative data.
- Do not use optimistic UI for destructive or irreversible actions.

**Pitfalls:** rolling back to a stale snapshot that drops concurrent edits; optimistic UI for payments; success toast before the server confirms.

---

## 5. Request lifecycle: abort, sequence, idempotency

**When:** type-ahead search, filters, route changes, and any submit that can be repeated.

```ts
// Latest result wins; stale responses are ignored.
const seq = useRef(0);

async function load(query: string) {
  const current = ++seq.current;
  const data = await api.search(query);
  if (current === seq.current) setResults(data);
}
```

```ts
// Cancel in-flight work when the input or route changes.
useEffect(() => {
  const controller = new AbortController();
  api.search(debounced, { signal: controller.signal }).then(setResults).catch(ignoreAbort);
  return () => controller.abort();
}, [debounced]);
```

```tsx
// One logical submission, one idempotency key, one request at a time.
// Guard with a ref: two clicks in the same tick can both see stale `pending`.
const key = useRef(crypto.randomUUID());
const inFlight = useRef(false);
const [pending, setPending] = useState(false);

async function submit() {
  if (inFlight.current) return;
  inFlight.current = true;
  setPending(true);
  try {
    await api.orders.create(order, { idempotencyKey: key.current });
  } finally {
    inFlight.current = false;
    setPending(false);
  }
}
```

For concurrent edits, send `If-Match` with the version or ETag and handle `412` by refetching or asking the user. Pick a conflict policy explicitly: last-write-wins, merge, or manual resolution.

**Pitfalls:** generating a new idempotency key on every retry; disabling the button without a visible pending state; ignoring aborted requests as if they were failures.

---

## 6. Async UI state machine

**When:** every data-driven screen. Model the states explicitly so empty and error never collapse into each other.

```ts
type AsyncState<T> =
  | { status: "loading" }
  | { status: "empty" }
  | { status: "error"; error: AppError }
  | { status: "success"; data: T };
```

```tsx
function OrderList({ state, onRetry }: { state: AsyncState<Order[]>; onRetry: () => void }) {
  switch (state.status) {
    case "loading":
      return <ListSkeleton rows={5} />;
    case "error":
      return <ErrorPanel error={state.error} onRetry={state.error.retryable ? onRetry : undefined} />;
    case "empty":
      return (
        <EmptyState
          title="No orders yet"
          body="Orders you place will appear here."
          action={<Link to="/orders/new">Create an order</Link>}
        />
      );
    case "success":
      return <OrderTable orders={state.data} />;
  }
}
```

**Empty states to distinguish**

| State | Copy | Action |
|---|---|---|
| First use | "No orders yet" | Create the first one |
| No results | "No orders match these filters" | Clear filters |
| Error | "We couldn't load your orders" | Retry |
| No permission | "You don't have access to these orders" | Request access or switch account |

**Pitfalls:** a spinner forever when the response is empty; showing "no results" on a failed request; losing the filter context in the empty state.

---

## 7. Caching and invalidation

**When:** repeated reads, navigation back to a screen, and slow or expensive queries.

```ts
type Entry<T> = { data: T; at: number };
const cache = new Map<string, Entry<unknown>>();

export async function swr<T>(key: string, fetcher: () => Promise<T>, maxAge = 30_000): Promise<T> {
  const hit = cache.get(key) as Entry<T> | undefined;
  if (hit) {
    if (Date.now() - hit.at >= maxAge) {
      void fetcher()
        .then((data) => cache.set(key, { data, at: Date.now() }))
        .catch(() => undefined);
    }
    return hit.data;
  }
  const data = await fetcher();
  cache.set(key, { data, at: Date.now() });
  return data;
}

export function invalidate(prefix: string) {
  for (const key of cache.keys()) if (key.startsWith(prefix)) cache.delete(key);
}
```

**Rules**

- Cache keys include every parameter that changes the result.
- Invalidate or update after mutations; never show stale data as fresh without a marker.
- Scope caches per user or tenant; clear on logout.
- Prefer the project's existing data layer (TanStack Query, SWR, Apollo) over a new one.

**Pitfalls:** global cache leaking data across users; no invalidation; caching errors; unbounded growth without eviction.

---

## 8. Debounce, throttle, and deferred rendering

**When:** search input, resize and scroll handlers, expensive filtering, and non-urgent renders.

```ts
function useDebounced<T>(value: T, ms = 250): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), ms);
    return () => clearTimeout(id);
  }, [value, ms]);
  return debounced;
}
```

```tsx
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => filter(rows, deferredQuery), [rows, deferredQuery]);
```

**Rules**

- Debounce network work (200–300 ms); throttle visual work (scroll, resize) to animation frames.
- Debounce validation that hits the network, not local format checks.
- Keep the input controlled and responsive; debounce the derived request, not the keystrokes.
- Do not debounce the submit button; disable it while pending instead.

**Pitfalls:** debouncing a value that drives an error message, so errors lag; using `setTimeout` without cleanup; deferring content that must stay in sync with the input.

---

## 9. Pagination, virtualization, lazy loading

**When:** lists over ~100 rows, heavy routes, images, charts, editors.

```tsx
const Reports = lazy(() => import("./Reports"));

<Suspense fallback={<ReportsSkeleton />}>
  <Reports />
</Suspense>
```

```tsx
// Prefetch on intent, not on mount.
const prefetch = () => import("./Reports");
<Link to="/reports" onMouseEnter={prefetch} onFocus={prefetch}>Reports</Link>
```

```css
/* Moderate lists: skip layout and paint for offscreen rows. */
.row { content-visibility: auto; contain-intrinsic-size: 44px; }
```

**Rules**

- Prefer server-side pagination or filtering when the dataset can grow.
- Keep previous page data visible while the next page loads.
- Preserve filters, sort, and scroll position across navigation.
- Virtualize only when measurement is stable; test keyboard and screen-reader access.

**Pitfalls:** infinite scroll with no accessible "load more"; virtualization breaking focus order; lazy loading above-the-fold content and causing layout shift.

---

## 10. Long-running jobs

**When:** exports, imports, reports, bulk edits, anything over ~1–2 seconds.

```ts
type Job = { id: string; status: "queued" | "running" | "done" | "failed"; progress: number };

async function waitForJob(id: string, onProgress: (p: number) => void): Promise<Job> {
  for (;;) {
    const job = await api.jobs.get(id);
    onProgress(job.progress);
    if (job.status === "done" || job.status === "failed") return job;
    await new Promise((r) => setTimeout(r, 1000));
  }
}
```

**Rules**

- Return a job handle immediately; do not hold the request open.
- Show progress, allow navigation away, and notify on completion.
- Make the job idempotent and resumable; expose a result link.
- Stop polling on unmount and after a terminal state; prefer SSE or WebSocket when available.

**Pitfalls:** polling forever with no backoff; losing the job ID on refresh; blocking the UI with a modal.

---

## 11. Derived state and smart defaults

**When:** any value that can be computed from existing state, or any setting the platform can detect.

```ts
// Derive instead of storing a second copy.
const total = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
const canSubmit = name.trim().length > 0 && items.length > 0 && !pending;
```

```ts
// Detect, then let the user override.
const defaults = {
  timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
  currency: detectCurrency(),
  country: detectCountry(),
};
```

**Rules**

- One source of truth per fact. Derive everything else.
- Defaults must be visible and editable; never silently commit a guessed value.
- Recompute derived values on read; memoize only measured hot paths.
- Persist user overrides, not computed values.

**Pitfalls:** storing `total` and `items` separately and letting them drift; `useMemo` everywhere; defaults that cannot be changed.

---

## 12. Multi-step progress, autosave, resume

**When:** onboarding, checkout, setup wizards, multi-page forms.

```ts
// Step in the URL so refresh and back work.
const [params, setParams] = useSearchParams();
const step = Math.min(Number(params.get("step") ?? 0), steps.length - 1);
```

```ts
// Autosave locally; mirror to the server when signed in.
useEffect(() => {
  const id = setTimeout(() => {
    localStorage.setItem(draftKey, JSON.stringify(values));
    void api.drafts.save(draftKey, values).catch(() => queueForRetry(draftKey, values));
  }, 500);
  return () => clearTimeout(id);
}, [values, draftKey]);
```

```ts
// Restore on mount, before rendering the form.
useEffect(() => {
  const saved = localStorage.getItem(draftKey);
  if (saved) setValues((current) => ({ ...current, ...JSON.parse(saved) }));
}, [draftKey]);
```

**Rules**

- Show every step upfront; label the current one and the total.
- Back never discards data; optional steps can be skipped.
- Review step summarizes input with edit links before the final commit.
- If a step is added late, explain why and preserve prior input.

**Pitfalls:** progress that resets on refresh; validation that clears the form; a "review" step that introduces new required fields.

---

## 13. Progressive disclosure

**When:** advanced or infrequent options that must remain available.

```tsx
<details className="advanced">
  <summary>Advanced settings</summary>
  <AdvancedSettings />
</details>
```

```ts
// Command palette: keep every action reachable without showing every action.
const matches = useMemo(() => actions.filter((a) => fuzzyMatch(a.label, query)), [query]);
```

**Rules**

- Essentials visible; advanced one interaction away.
- Search covers hidden actions so capability is not lost.
- Remember the last expanded state when it helps.
- Label the disclosure by what is inside, not "More".

**Pitfalls:** burying required fields; hiding error recovery; disclosure that resets on every render.

---

## 14. Accessibility wiring

**When:** every interactive change. Accessibility is part of "done", not a follow-up.

```tsx
<label htmlFor="email">Email</label>
<input
  id="email"
  type="email"
  autoComplete="email"
  aria-invalid={Boolean(error)}
  aria-describedby={error ? "email-error" : undefined}
/>
{error && <p id="email-error" role="alert">{error.message}</p>}
```

```tsx
// Announce async status without stealing focus.
<div role="status" aria-live="polite">
  {saving ? "Saving…" : justSaved ? "Saved" : ""}
</div>
```

```ts
// Move focus to the new step heading after navigation.
useEffect(() => {
  headingRef.current?.focus();
}, [step]);
```

**Rules**

- Every input has a label; errors are programmatically associated.
- Focus moves to the new context after step or route changes.
- Async status is announced with `aria-live`; do not rely on color alone.
- Targets are at least 44×44 px; hover-only actions have keyboard equivalents.
- Respect `prefers-reduced-motion`; keep focus visible.

**Pitfalls:** `role="alert"` on every keystroke; disabling zoom; focus traps without an escape; icon-only buttons without accessible names.
