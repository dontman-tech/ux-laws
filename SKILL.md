---
name: ux-laws
description: This skill should be used when the user asks to "audit UX", "review UI/UX", "improve UX", "optimize the UI", "reduce friction", "why does this feel slow", "make this flow faster", "apply Hick's Law", "apply Postel's Law", "apply Tesler's Law", "apply the goal gradient effect", "apply the Doherty threshold", or when building or modifying UI screens, forms, navigation, state management, APIs or data fetching, or multi-step workflows. Applies five UX and product-engineering laws during design, implementation, and code or UI review, with concrete code patterns, explicit trade-off resolution, edge-case coverage, and a verification plan.
license: MIT
---

# UX & Product Engineering Laws

Apply five laws to reduce friction in software that is designed, implemented, or reviewed:

1. **Hick's Law** — more choices and complexity increase decision time.
2. **Postel's Law** — be conservative in what is emitted, liberal in what is accepted.
3. **Tesler's Law** — complexity is conserved; software should absorb it, not the user.
4. **Goal Gradient Effect** — motivation rises as completion approaches.
5. **Doherty Threshold** — feedback under ~400 ms sustains flow and productivity.

Treat this as an engineering checklist, not a design essay. Every finding cites evidence, every fix names a concrete pattern, and every change has a verification step.

Apply the skill automatically when building or modifying UI screens, forms, navigation, state management, APIs or data fetching, or multi-step workflows. No explicit request is needed; for an existing app, a user request to audit or optimize is enough.

## When this applies

- **Automatic:** building or modifying UI screens, forms, navigation, state management, APIs or data fetching, or multi-step workflows; designing an endpoint or payload that a UI depends on.
- **Explicit:** "audit UX", "review UI/UX", "improve UX", "reduce friction", "why does this feel slow", or a request to apply any of the five laws.
- **Skip:** changes with no user-visible or client-facing surface (for example, an internal cron job), pure copy edits, or a task where the user asked for no UX changes. Say so in one line.

## Choose a mode

| Mode | Use when | Behaviour |
|---|---|---|
| **Quick audit** | The user asks to "audit", "review", or asks why something feels slow or clunky | Read-only. Produce the four-section report. Do not edit unless asked. |
| **Implement** | The user asks to build, change, or refactor a screen, form, navigation, state, data fetching, or a multi-step flow | Audit the touched surface, implement P0/P1 fixes, verify, report. |
| **Review** | The user asks for a PR, diff, or code review | Findings only, anchored to changed lines. No edits. |

State the chosen mode in one line. Default to Implement for build/change requests and Quick audit for questions. Keep the change set proportional to the request: a one-line fix gets a one-line audit, not a refactor.

## The five laws

| Law | Principle | Audit signals | Default fixes |
|---|---|---|---|
| **Hick's Law** | More choices and complexity increase decision time | Competing primary buttons, flat menus over ~7 items, long ungrouped selects, settings walls | One primary action; group and label; searchable select; progressive disclosure; smart defaults and ordering |
| **Postel's Law** | Be conservative in what is emitted, liberal in what is accepted | Brittle parsing, rejection on whitespace/case/format, raw or untyped outputs, vague errors | Normalize then validate; tolerant DTO mappers; canonical typed outputs; actionable errors |
| **Tesler's Law** | Complexity is conserved; absorb it in code | Manual retries, duplicate fields, state users must reconcile, exposed internals | Auto-retry with backoff, optimistic updates with rollback, derived state, smart defaults, background work |
| **Goal Gradient Effect** | Motivation rises as completion approaches | No progress indicator, surprise late steps, data loss on back, no autosave | Labeled stepper, "Step 2 of 4", autosave and resume, prefills, early wins, no moving goalposts |
| **Doherty Threshold** | Feedback under ~400 ms sustains flow | Blank screens, blocking spinners, per-keystroke network checks, unpaginated lists, double submits | Optimistic UI, skeletons, caching, debounce, pagination or virtualization, async jobs with progress |

Audit questions, red flags, and code for each law: `references/laws.md`. For a fast pass, start with the cross-law scan at the end of that file.

Examples use TypeScript and React for brevity. Translate each pattern to the project's framework and existing primitives; do not introduce React, a state library, or a data-fetching library into a codebase that does not use one. The same principles apply to server-rendered and native UI.

## Workflow

1. **Scope the surface.** Identify routes, components, hooks, and API calls in play (`git diff`, route map, form components). Run the app or tests when the environment supports it; otherwise state that findings are static-analysis based.
2. **Audit each law.** Mark `Strong`, `Opportunity`, or `Risk` with evidence: `file:line`, a measured latency, or a reproducible step. Never write "improve UX" without a signal. Use the checklists in `references/laws.md`.
3. **Resolve conflicts before coding.** Name the tension and the chosen trade-off. Use `references/conflicts.md` and the priority order below.
4. **Implement the smallest effective change.** Reuse existing primitives, components, and libraries. Add a dependency only when the platform or stack cannot do the job cleanly. Patterns: `references/patterns.md`.
5. **Verify.** Run typecheck and tests, then the targeted checks in `references/verification.md`: input edge cases, slow or flaky network, double submit, races, keyboard, mobile.
6. **Report** using the output contract below.

## Guardrails

- **Evidence or silence.** No finding without a file, line, measurement, or reproduction step.
- **Pattern or no finding.** Pair each problem with an implementation pattern, not generic advice.
- **Do not force all five laws.** Mark "already strong" and move on. A clean surface may need zero changes.
- **Do not delete capability to reduce choice.** Disclose, group, search, or defer instead.
- **Do not hide irreversible actions** behind automation or optimistic UI. Confirm destructive actions; make automation reversible or visible.
- **Do not break contracts.** Preserve public types, API shapes, and existing tests. Support old payloads during rollout.
- **Respect the stack and design system.** Match existing components, tokens, and state patterns; no parallel UI system.
- **Accessibility is a floor, not an enhancement.** Keyboard paths, labels, focus, and `aria-live` are part of "done".
- **Make absorbed complexity observable.** Log retries, rollbacks, and normalization decisions; silence hides bugs.
- **No speculative infrastructure.** Do not add a cache, global store, state machine, or abstraction for a single use; prefer local state and platform APIs.
- **Cap scope.** Implement P0/P1. List P2 as optional and out of scope unless asked.

## Conflict resolution

| Tension | Wrong move | Resolution |
|---|---|---|
| Hick ↔ Tesler | Hide power features to simplify the screen | Progressive disclosure: essentials first, advanced on demand; keep capability reachable via "More", search, or a command palette |
| Doherty ↔ Postel | Validate every keystroke against the server | Normalize and check format locally; debounce async checks 300–500 ms; show non-blocking "checking…"; keep the server authoritative |
| Goal Gradient ↔ Hick | Split work into many tiny wizard steps | 3–7 meaningful grouped steps, all visible upfront, optional steps collapsed, back never loses data |
| Tesler ↔ Postel | Silently auto-correct anything | Auto-recover safe, transient, reversible cases; surface ambiguous or irreversible ones and show the normalized value |
| Tesler ↔ Hick | Smart default with no escape hatch | Default plus a visible, one-click override |
| Doherty ↔ Goal Gradient | Fake instant completion | Optimistic progress with reconciliation and a clear rollback state |

Priority when laws conflict: **safety and data integrity → accessibility → user trust (no surprise or destructive action) → latency → choice reduction → motivation.** Automate reversible work; confirm irreversible work.

Full matrix, decision procedure, and edge-case playbook: `references/conflicts.md`.

## Output contract

Use these four sections in order. Keep it scannable; omit empty subsections rather than padding.

### 1. Law-by-Law Audit & Opportunities

One row per law:

| Law | Status | Evidence | Opportunity |
|---|---|---|---|
| Hick's Law | Risk | `CheckoutActions.tsx:42` renders four equal-weight buttons | One primary "Pay"; move "Save draft" and "Gift options" to a secondary menu |
| Postel's Law | Strong | `parseOrder.ts:12` already trims, accepts legacy keys, and emits ISO dates | None |

Status values: `Strong` (low risk, already strong — no change), `Opportunity` (worth doing), `Risk` (causes errors, delay, or abandonment).

### 2. Trade-Offs & Guardrails

List law tensions, backwards-compatibility constraints, accessibility limits, and anything deliberately not changed. One line each.

### 3. Concrete Improvements & Code Changes

Ordered P0 → P2. Each item follows this shape:

```
[P1][Doherty] Debounce order search and cancel stale requests
- Where: src/orders/SearchBar.tsx:18, src/api/orders.ts:64
- Change: 250 ms debounce + AbortController; keep last results visible while loading
- Snippet: <short diff or code>
- Risk: none; response shape unchanged
```

Severity: **P0** blocks the task, loses data, duplicates a charge, or breaks accessibility; **P1** causes measurable friction or errors; **P2** polish.

### 4. Verification Plan

| Change | Check | Method | Expected |
|---|---|---|---|
| Debounced search | No request per keystroke; stale responses ignored | Fake timers and mocked fetch; type "abc" quickly | One request after 250 ms; only the latest response renders |

Include at least one edge case (empty, slow, offline, duplicate submit, race) and one accessibility check per UI change. For performance work, state the metric and target (for example p75 interaction under 400 ms, INP under 200 ms).

## Surface quick checks

| Surface | Check first |
|---|---|
| Forms | Trim, case, and format tolerance; inline errors linked to fields; submit disabled while pending; draft autosave |
| Navigation | At most ~7 top-level items; current location visible; keyboard reachable; no dead ends |
| Lists and data | Loading, empty, error, and no-permission states distinct; pagination or virtualization; filters preserved |
| Async actions | Optimistic update with rollback; idempotency key; double-click guard; `aria-live` status |
| Multi-step flows | Step count visible; back preserves data; no late surprise steps; review before commit |
| Slow or flaky network | Skeleton, timeout, retry with backoff, stale-while-revalidate, offline queue |

## Resources

- `references/laws.md` — per-law audit questions, red flags, fixes, and code.
- `references/patterns.md` — implementation patterns: normalization, optimistic updates, caching, async states, progress.
- `references/conflicts.md` — trade-off matrix, priority order, edge-case playbook.
- `references/verification.md` — test matrix, metrics, network and accessibility checks.
- `assets/audit-template.md` — fill-in report template.
- `commands/ux-audit.md`, `commands/ux-optimize.md` — slash-command entry points.
