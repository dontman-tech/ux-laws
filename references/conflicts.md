# Trade-Offs, Conflicts, and Edge Cases

The five laws disagree in predictable ways. Resolve the tension explicitly, record the decision, and verify the side that lost. Never let "best practice" override evidence about this product and its users.

## Decision procedure

For each tension:

1. **Name both laws and the concrete harm** in each direction ("hiding advanced filters removes the only way to find archived orders").
2. **Check reversibility.** Reversible action → optimize for speed and automation. Irreversible action → optimize for clarity and confirmation.
3. **Check frequency and audience.** Optimize the common path; keep the rare path reachable for the minority who need it.
4. **Check the cost of being wrong.** High stakes (money, deletion, publishing, permissions) → show, confirm, and make undo available.
5. **Choose and record** the trade-off in the report's section 2, plus a verification check for the side that lost (for example: "advanced filters still reachable in two clicks and via search").

## Priority order

When no product evidence decides it:

**Safety and data integrity → accessibility → user trust (no surprise or destructive action) → latency → choice reduction → motivation.**

Two tie-breakers:

- **Reversibility rule:** automate reversible work; confirm irreversible work.
- **Trust rule:** a slower truthful interface beats a fast one that hides failure or changes data silently.

## Conflict matrix

| Tension | Why it pulls | Wrong move | Resolution | Example |
|---|---|---|---|---|
| **Hick ↔ Tesler** | Fewer visible controls reduce decisions; hiding controls removes capability | Delete power features or bury them in an unlabeled menu | Progressive disclosure: essentials first, advanced on demand; keep capability within two interactions or search | Table bulk actions appear after row selection, plus a command-palette entry |
| **Doherty ↔ Postel** | Forgiving input needs checks; synchronous checks are slow | Validate every keystroke against the server and block the field | Normalize and check format locally; debounce async checks 300–500 ms; show non-blocking "checking…"; server stays authoritative | Username availability: instant local rules, debounced async check, submit allowed with server re-check |
| **Goal Gradient ↔ Hick** | Progress needs steps; steps add choices and fatigue | Split one decision into five micro-screens | 3–7 meaningful grouped steps, all visible upfront, optional steps collapsed, back never loses data | Checkout: Contact → Shipping → Payment → Review |
| **Tesler ↔ Postel** | Absorbing complexity means correcting input; users must know what was accepted | Silently rewrite values the user did not intend | Auto-recover safe, transient, reversible cases; show the interpreted value for ambiguous or irreversible ones; log the decision | Phone formatting is automatic; an ambiguous `03/04` date asks for confirmation |
| **Tesler ↔ Hick** | Smart defaults remove decisions; defaults can remove control | Pre-select an option and hide the control | Default plus a visible, one-click override; label the recommendation | Cheapest shipping preselected, all methods visible |
| **Doherty ↔ Goal Gradient** | Instant feedback motivates; real completion depends on the server | Show 100% and success before the server confirms | Optimistic progress with reconciliation; show "Finalizing…" until confirmed; roll back visibly | Upload shows progress immediately, success only after the 200 response |
| **Hick ↔ Goal Gradient** | Fewer choices per step vs enough progress to motivate | Show every optional choice inside the wizard | Defer optional choices until after the core flow, with defaults; show the main path only | Add-ons offered after checkout completes, not as step 2 of 3 |
| **Postel ↔ Safety** | Tolerance vs rejecting dangerous input | Accept and coerce anything to avoid errors | Accept format variation, reject ambiguity and out-of-range values with a specific message | Accept `+1 (555) 010-9999`, reject a 40-digit number |

## Pair playbooks

### Hick ↔ Tesler: hide without removing

1. Identify the primary job of the screen; make it the one visible primary action.
2. Group everything else by intent (secondary, destructive, advanced).
3. Move advanced or infrequent controls behind a labeled disclosure, a "More" menu, or search.
4. Verify discoverability: a keyboard user can reach every action; search finds hidden actions.
5. Record what was deliberately left hidden and why.

Never delete a capability, and never hide error recovery or required fields.

### Doherty ↔ Postel: fast validation without lying

1. Normalize and validate format locally on blur or after a short pause.
2. Debounce network checks (300–500 ms) and abort stale requests.
3. Show a non-blocking pending state ("Checking…") and keep the field editable.
4. Let the user continue; re-check on submit with the server as the authority.
5. If the check fails, keep the value, explain the conflict, and suggest a fix.

Do not block typing, disable the field during a check, or show a red error while the user is still typing.

### Goal Gradient ↔ Hick: meaningful steps, not micro-steps

1. Group fields by user intent, not by data model.
2. Aim for 3–7 steps; collapse optional or rarely used groups.
3. Show all steps and the total upfront.
4. Put a quick win or known data first.
5. Keep back navigation lossless and autosave the draft.
6. Never add a step after commitment without an explanation.

### Tesler ↔ Postel: absorb safely, surface honestly

| Case | Handle by |
|---|---|
| Whitespace, case, Unicode width | Normalize silently |
| Common format variant (phone, currency grouping) | Normalize silently and show the formatted result |
| Ambiguous date, ID, or amount | Ask or reject with a specific message |
| Value outside limits | Reject with the limit and an example |
| Destructive or irreversible change | Confirm explicitly; never auto-apply |

Log every silent correction with enough context to debug a complaint.

### Tesler ↔ Hick: default with an escape hatch

1. Choose the default from evidence (locale, history, most common value).
2. Show the current value, not just the control.
3. Make the override one interaction away.
4. Never re-apply the default after the user has chosen.
5. If the default is consequential, label it and explain it.

### Doherty ↔ Goal Gradient: optimistic, then reconcile

1. Acknowledge the action immediately.
2. Show optimistic progress only for steps the client controls.
3. Mark server-dependent steps as pending, not complete.
4. On failure, roll back to the last confirmed state and explain.
5. On success, reconcile with the server's authoritative result.

## Edge-case playbook

| Situation | Required behaviour | Implementation note |
|---|---|---|
| **First-use empty state** | Explain what will appear and offer the first action | Do not show "no results" before the first query |
| **No-results empty state** | Preserve filters and offer "Clear filters" | Distinguish from first use and from error |
| **No permission** | Explain the missing access and offer a path (request, switch account) | Do not render an empty list or a raw 403 |
| **Slow network** | Skeleton, timeout, retry with backoff, keep last data visible | Mark stale data; never spin forever |
| **Flaky network** | Retry transient failures automatically; surface only persistent failure | Jittered exponential backoff; idempotency key |
| **Offline** | Queue writes, show pending state, sync on reconnect, keep input | Resolve conflicts explicitly; do not drop edits |
| **Duplicate submit** | One request per logical action | Disable while pending, stable idempotency key, server dedupe |
| **Race between reads** | Latest request wins | Abort previous, sequence guard |
| **Concurrent writes** | Detect conflict and choose a policy | `If-Match`/ETag; merge or ask; never silently overwrite |
| **Partial failure** | Per-item status; retry only failures; keep successes | Summarize "7 saved, 3 failed" |
| **Session expiry** | Preserve the draft, re-authenticate, resume | Do not lose form state on redirect |
| **i18n and RTL** | Locale-aware parsing and formatting; logical CSS properties | Store UTC and ISO; display local; avoid hardcoded copy |
| **Mobile** | Correct input types, autocomplete, 44 px targets, keyboard avoidance | No hover-only actions; respect safe areas |
| **Accessibility** | Labels, focus management, `aria-live`, keyboard path | Test with keyboard only and a screen reader |
| **Large datasets** | Server-side pagination or filtering; virtualization only when needed | Keep filters and scroll position |

## Anti-patterns that look like fixes

- **Infinite spinner** → add a timeout, an error state, and retry.
- **Disabled submit with no explanation** → show why and what to fix.
- **Hiding errors to look fast** → surface them; speed does not excuse silence.
- **Removing features to reduce choices** → disclose, group, or search instead.
- **A wizard for a one-field form** → keep it on one screen.
- **Global state for local UI** → keep it local.
- **Cache without invalidation** → stale data is a correctness bug.
- **Debouncing everything** → debounce network and heavy work only.
- **Fake progress or fake success** → reconcile with the server.
- **Silent auto-correction** → show the interpreted value and log it.

## When not to change anything

Stop and report "already strong" when:

- The surface has no evidence of friction, or the task is too small to justify the change.
- The existing pattern is intentional and works (for example, eight nav items with search and grouping).
- The fix would add a dependency, global state, or abstraction disproportionate to the benefit.
- The change is outside the requested scope: list it as optional instead of doing it.

The skill succeeds when it removes real friction, not when it applies all five laws to every screen.
