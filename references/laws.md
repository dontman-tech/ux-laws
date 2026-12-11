# The Five Laws: Audit Guide

Use this file with the workflow in `SKILL.md`. For each law: ask the audit questions, look for the red flags, apply the smallest fix that removes the friction, and record "already strong" when the surface is fine.

A finding needs evidence. Acceptable evidence: `file:line`, a measured or profiled latency, a request count, a reproducible click path, or a screenshot. "Feels cluttered" alone is not evidence; "`Settings.tsx:88` renders 23 ungrouped toggles in one column" is.

---

## 1. Hick's Law

**Principle.** Decision time grows with the number and complexity of choices. Reduce, group, order, or defer options — do not remove capability.

### Audit questions

- How many primary actions compete on this screen? More than one is a risk.
- How many top-level navigation items exist? More than ~7 ungrouped items is a risk.
- Are options ordered by likelihood, and is there search for long lists?
- Are advanced options visible when they should be disclosed on demand?
- Does every screen have one obvious next step?
- Do selects exceed ~10 items without grouping or search?

### Red flags

- Four or more equal-weight buttons (`Submit`, `Save`, `Apply`, `Update`) with no hierarchy.
- A settings page with a flat wall of toggles and no sections.
- A 200-item country or timezone select in alphabetical order with no search.
- Nested menus deeper than two levels.
- Icon-only toolbars with no grouping or labels.
- Optional fields presented with the same weight as required ones.

### Fixes

- **One primary action per view.** Demote the rest to secondary, tertiary, or a "More" menu.
- **Group and label.** Sections, `optgroup`, segmented controls, or tabs.
- **Search or filter long lists.** Combobox, command palette, or type-ahead.
- **Progressive disclosure.** Essentials first; advanced settings behind a disclosure.
- **Smart defaults and ordering.** Pre-select the common case; sort by usage or recency.
- **Recommend one option.** A "Recommended" badge beats five equal cards.

### Code

```tsx
// One primary action; everything else is visibly secondary.
<div className="actions">
  <Button variant="primary" onClick={pay}>Pay $42.00</Button>
  <Button variant="ghost" onClick={saveDraft}>Save draft</Button>
  <Menu label="More options">{/* gift options, invoices, … */}</Menu>
</div>
```

```tsx
// Searchable long list with native primitives (no dependency).
<label htmlFor="country">Country</label>
<input id="country" list="countries" autoComplete="country-name" />
<datalist id="countries">
  {countries.map((c) => <option key={c.code} value={c.name} />)}
</datalist>
```

```tsx
// Grouped select when the options are few but heterogeneous.
<select aria-label="Export format">
  <optgroup label="Documents">
    <option>PDF</option>
    <option>DOCX</option>
  </optgroup>
  <optgroup label="Data">
    <option>CSV</option>
    <option>JSON</option>
  </optgroup>
</select>
```

```tsx
// Progressive disclosure: keep power features reachable, not visible by default.
<details className="advanced">
  <summary>Advanced settings</summary>
  <AdvancedSettings />
</details>
```

### Already strong when

- One primary action per view, secondary actions visually subordinate.
- Long lists have search, grouping, or sensible ordering.
- Power features exist and are discoverable within one or two clicks.

### Guardrail

Never reduce choice by deleting capability. If a feature is needed by a minority, move it to "Advanced", search, or a command palette, and keep it keyboard reachable.

---

## 2. Postel's Law

**Principle.** Be conservative in what is emitted and liberal in what is accepted. Accept messy human input and legacy payloads; emit canonical, strictly typed, deterministic output.

### Audit questions

- Does input parsing tolerate whitespace, case, Unicode variants, and common formats (phone, date, currency, country names and codes)?
- Are optional fields defaulted instead of rejected?
- Does the API accept legacy or alias field names during rollout?
- Are outputs canonical (ISO 8601 UTC, normalized enums, numbers, stable keys) and typed?
- Do errors name the field, the problem, and the fix?
- Are size, length, and allowlist limits enforced so "liberal" does not become unsafe?

### Red flags

- `if (email === "")` rejection without trimming.
- A 500 response when an optional field is missing.
- Dates accepted in four formats and echoed back exactly as typed.
- `any` or unvalidated JSON crossing a boundary.
- "Invalid input" or "Something went wrong" with no field or hint.
- Unbounded string or array input accepted from the network.
- Silent coercion of ambiguous values such as `"1,000"` or `"03/04/2025"`.

### Fixes

- **Normalize, then validate.** Trim, collapse whitespace, case-fold, Unicode-normalize, parse known formats, then validate strictly.
- **Tolerant DTO mappers.** Accept alias keys and legacy shapes at the boundary; emit one canonical internal type.
- **Canonical serializers.** ISO 8601 UTC timestamps, lowercase enum values, integers in minor units for money, stable field names.
- **Actionable errors.** `{ code, field, message, hint, retryable }`; say what to do next.
- **Limits.** Maximum length, allowed characters, and array bounds. Liberal does not mean unbounded.

### Code

```ts
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: { field: string; code: string; message: string; hint?: string } };

export function normalizeEmail(raw: unknown): Result<string> {
  if (typeof raw !== "string") {
    return { ok: false, error: { field: "email", code: "type", message: "Enter an email address." } };
  }
  const value = raw.normalize("NFKC").trim().toLowerCase();
  if (!value) {
    return { ok: false, error: { field: "email", code: "required", message: "Email is required." } };
  }
  if (value.length > 254 || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) {
    return {
      ok: false,
      error: {
        field: "email",
        code: "format",
        message: "That doesn't look like an email address.",
        hint: "Check for typos, for example name@example.com.",
      },
    };
  }
  return { ok: true, value };
}
```

```ts
// Accept legacy and alias keys at the boundary; emit one canonical type.
type User = { id: string; displayName: string; createdAt: string };

function parseUser(input: Record<string, unknown>): User {
  const id = String(input.id ?? input.user_id ?? "").trim();
  const displayName = String(input.displayName ?? input.display_name ?? input.name ?? "").trim();
  const createdAt = toIso(input.createdAt ?? input.created_at);

  if (!id || !displayName || !createdAt) {
    throw new ValidationError("user.invalid", { id, displayName, createdAt });
  }
  return { id, displayName, createdAt };
}

function toIso(value: unknown): string | null {
  if (typeof value === "number") return new Date(value).toISOString();
  if (typeof value === "string") {
    const date = new Date(value);
    return Number.isNaN(date.getTime()) ? null : date.toISOString();
  }
  return null;
}
```

```ts
// One error shape for UI, logs, and API consumers.
type AppError = {
  code: string;
  field?: string;
  message: string;
  hint?: string;
  retryable: boolean;
};
```

| Weak message | Actionable message |
|---|---|
| "Invalid input" | "Phone number must include 10 digits. Example: 555-010-9999." |
| "Request failed" | "We couldn't save your address. Check your connection and try again." |
| "Error 422" | "That promo code expired on March 1. Remove it or use another code." |

### Already strong when

- Inputs are trimmed and normalized before validation.
- Legacy payloads have fixtures and pass.
- Outputs are typed and canonical; errors are structured and specific.

### Guardrail

Postel's Law is about **format tolerance**, not weakened security or silent guessing. Normalize and show the interpreted value; reject ambiguous or dangerous input (money, IDs, dates with ambiguous day/month order) with a clear error. Never accept unbounded input.

---

## 3. Tesler's Law

**Principle.** Every system has irreducible complexity. Move it into code, not into the user's head: retries, rollbacks, state derivation, defaults, and edge cases.

### Audit questions

- What must the user do that code could do: retry, reconcile, re-enter, translate, or choose internals?
- Are transient failures presented as manual work?
- Is state duplicated or derived by hand?
- Are defaults sensible, visible, and overridable?
- Do users need to understand internal IDs, sync state, or implementation details?
- Is any absorbed complexity observable in logs or metrics?

### Red flags

- "Sync failed. Click retry." for a transient network error.
- Users re-entering data after a timeout.
- Two fields that must agree, with no automatic sync.
- Asking for timezone, locale, or currency that can be detected.
- Raw error codes, stack traces, or internal IDs in the UI.
- A manual refresh button for data that could revalidate automatically.
- The same derived value stored in three places.

### Fixes

- **Auto-retry transient failures** with exponential backoff, jitter, and an idempotency key.
- **Optimistic updates with rollback** so a slow save does not block the interface.
- **Derive state** instead of storing copies; one source of truth.
- **Smart defaults with override.** Detect locale, timezone, currency, and last-used values.
- **Background work.** Sync, prefetch, revalidate, and batch without asking.
- **Hide internals, keep observability.** Users see outcomes; logs see the mechanism.

### Code

```ts
async function withRetry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  let lastError: unknown;
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      if (!isRetryable(error) || i === attempts - 1) break;
      await new Promise((r) => setTimeout(r, 300 * 2 ** i + Math.random() * 100));
    }
  }
  throw lastError;
}
```

```ts
// Derive; do not store a second copy that can drift.
const total = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
```

```ts
// Default to what the platform already knows; keep the value editable.
const [timezone, setTimezone] = useState(
  () => Intl.DateTimeFormat().resolvedOptions().timeZone,
);
```

### Already strong when

- Transient errors recover without user action.
- Mutations feel instant and roll back cleanly.
- Users never see internal identifiers or implementation state.
- Defaults match the common case and are easy to change.

### Guardrail

Do not absorb **irreversible or high-stakes** decisions. Never auto-delete, auto-charge, or auto-publish without confirmation. Keep an escape hatch, and never silently discard user input. Absorbed complexity must be logged so failures are debuggable.

---

## 4. Goal Gradient Effect

**Principle.** Effort and motivation increase as people perceive progress toward a goal. Make progress visible, front-load quick wins, and never move the finish line.

### Audit questions

- Is progress visible in multi-step flows?
- Are all steps known upfront, or do new steps appear late?
- Is work saved and resumable after refresh, navigation, or error?
- Is there an early quick win or endowed progress?
- Are steps meaningful and grouped (3–7 rather than 12)?
- Can users go back without losing data?

### Red flags

- No step count, or "Step 3" with an unknown total.
- Account creation or verification appearing after payment or submission.
- Form data lost on back, refresh, or validation error.
- A progress bar that jumps backwards or is decorative.
- Twelve tiny steps that each ask one field.
- A final "review" step that reveals new required input.

### Fixes

- **Labeled stepper** with current, completed, and remaining states.
- **"Step 2 of 4"** in text, not only a bar; progress must be perceivable without color.
- **Autosave and resume.** Persist drafts locally and server-side; restore on return.
- **Prefill and early wins.** Start with known or easy fields; show something completed.
- **Endowed progress.** Acknowledge work already done ("2 of 6 complete").
- **Review before commit.** Summary with edit links, then a single confirm.
- **No moving goalposts.** If a new step is unavoidable, explain why and keep prior data.

### Code

```tsx
const steps = ["Account", "Details", "Review"] as const;

<ol className="stepper" aria-label="Checkout progress">
  {steps.map((label, i) => (
    <li key={label} aria-current={i === step ? "step" : undefined}>
      <span aria-hidden="true">{i < step ? "✓" : i + 1}</span>
      {label}
    </li>
  ))}
</ol>
<p className="sr-only">Step {step + 1} of {steps.length}</p>
```

```ts
// Draft survives refresh and accidental navigation.
useEffect(() => {
  const id = setTimeout(() => {
    localStorage.setItem(draftKey, JSON.stringify(values));
  }, 400);
  return () => clearTimeout(id);
}, [values, draftKey]);
```

### Already strong when

- Users always know where they are and how much remains.
- Back and refresh never lose work.
- No step appears without warning after commitment.
- Each step is meaningful, not artificially small.

### Guardrail

Do not fabricate progress or add filler steps to look thorough. Do not trap users in a wizard; allow back, skip for optional steps, and exit with the draft saved. Progress must be exposed to assistive technology (`aria-current`, `aria-valuenow`), not only drawn.

---

## 5. Doherty Threshold

**Principle.** Productivity and flow stay high when system response feels under ~400 ms. Perceived speed matters as much as actual speed.

| Latency | User perception | Required treatment |
|---|---|---|
| 0–100 ms | Instant | None |
| 100–300 ms | Slightly noticeable | Keep the current view stable; no spinner |
| 300–1000 ms | Flow breaks | Immediate feedback: optimistic state, skeleton, or inline pending |
| 1–10 s | Attention drifts | Progress indicator and the ability to keep working |
| Over 10 s | Task abandoned | Background job with status, notification, and resume |

### Audit questions

- Does every interaction give feedback within ~100 ms and complete within ~400 ms perceived?
- Are whole pages replaced by blocking spinners?
- Is input validated synchronously over the network on every keystroke?
- Are lists paginated or virtualized? Are routes, images, and heavy components lazy?
- Are mutations optimistic? Is submit guarded against double fire?
- Is long work asynchronous with progress and a way to leave?

### Red flags

- Blank screen or layout shift while loading.
- Three sequential fetches that could run in parallel or be prefetched.
- A search request per keystroke with no debounce.
- A 10,000-row table rendered at once.
- A submit button that stays enabled during the request.
- A full-page reload when a filter changes.
- Spinners with no timeout or retry.

### Fixes

- **Optimistic UI** for reversible mutations, with rollback and an error message.
- **Skeletons that match final layout** to avoid shift.
- **Cache and revalidate.** Stale-while-revalidate, prefetch on hover or intent.
- **Debounce input** 200–300 ms; abort stale requests.
- **Paginate, virtualize, or lazy-load** long lists and heavy routes.
- **Background jobs** for slow work, with progress and completion notification.
- **Guard submits.** Disable while pending, send an idempotency key, dedupe server-side.
- **Defer non-urgent rendering** with `useDeferredValue` or `startTransition`.

### Code

```tsx
// Optimistic toggle with rollback.
async function toggle(id: string) {
  const snapshot = items;
  setItems((prev) => prev.map((i) => (i.id === id ? { ...i, done: !i.done } : i)));
  try {
    await api.toggle(id);
  } catch {
    setItems(snapshot);
    announce("Couldn't save that change. It was reverted.");
  }
}
```

```tsx
// Skeleton with the final dimensions to prevent layout shift.
function RowSkeleton() {
  return <div className="skeleton" style={{ height: 44 }} aria-hidden="true" />;
}
```

```ts
// Debounce plus abort: one request, latest result wins.
const debounced = useDebounced(query, 250);
useEffect(() => {
  if (!debounced) return;
  const controller = new AbortController();
  search(debounced, controller.signal);
  return () => controller.abort();
}, [debounced]);
```

```tsx
// Keep typing responsive while a heavy list re-renders.
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => filter(rows, deferredQuery), [rows, deferredQuery]);
```

```css
/* Skip rendering offscreen rows without a virtualization library. */
.row { content-visibility: auto; contain-intrinsic-size: 44px; }
```

```ts
// Long work belongs in the background, not in a blocking spinner.
const job = await api.startExport(filters);
for await (const update of pollJob(job.id)) setProgress(update.progress);
```

### Already strong when

- Interactions acknowledge immediately; no blank screens.
- Inputs never block on the network per keystroke.
- Lists stay responsive at realistic data volumes.
- Slow work is backgrounded and resumable.

### Guardrail

Never fake speed by hiding errors or showing success before the server confirms. Optimistic UI must reconcile with the server and roll back visibly. Do not add caching without invalidation; stale data presented as fresh is worse than a short spinner.

---

## Cross-law scan

When time is short, check these five signals first:

1. More than one primary action on the main screen (Hick).
2. Input rejected for whitespace, case, or a common format (Postel).
3. A transient failure turned into manual retry (Tesler).
4. A multi-step flow with no step count or no autosave (Goal Gradient).
5. A blocking spinner or per-keystroke request (Doherty).
