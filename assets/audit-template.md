# UX & Product Laws Audit — <surface or feature>

- **Mode:** Quick audit / Implement / Review
- **Scope:** <routes, components, flows, commits reviewed>
- **Evidence basis:** static analysis / app run / tests / measurements
- **Date:** <YYYY-MM-DD>

## 1. Law-by-Law Audit & Opportunities

Status: `Strong` (low risk, already strong — no change), `Opportunity` (worth doing), `Risk` (errors, delay, abandonment).

| Law | Status | Evidence | Opportunity |
|---|---|---|---|
| Hick's Law | | | |
| Postel's Law | | | |
| Tesler's Law | | | |
| Goal Gradient Effect | | | |
| Doherty Threshold | | | |

Cross-cutting observations: <one or two lines, only if they do not fit a single law>

## 2. Trade-Offs & Guardrails

- **Law tensions:** <e.g. Hick ↔ Tesler: advanced filters hidden but reachable via "More" and search>
- **Backwards compatibility:** <old payloads, API shapes, feature flags>
- **Accessibility constraints:** <focus order, live regions, motion>
- **Deliberately not changing:** <out-of-scope items and why>

## 3. Concrete Improvements & Code Changes

Severity: **P0** blocks the task, loses data, duplicates a charge, or breaks accessibility. **P1** causes measurable friction or errors. **P2** polish.

### P0

- [ ] **[P0][<Law>] <title>**
  - Where: `<file:line>`
  - Change: <pattern and behaviour>
  - Snippet: `<short code or diff>`
  - Risk: <compatibility, performance, scope>

### P1

- [ ] **[P1][<Law>] <title>**
  - Where: `<file:line>`
  - Change: <pattern and behaviour>
  - Snippet: `<short code or diff>`
  - Risk: <compatibility, performance, scope>

### P2 (optional, out of scope unless requested)

- [ ] **[P2][<Law>] <title>** — <one line>

## 4. Verification Plan

| Change | Check | Method | Expected |
|---|---|---|---|
| | | | |

Edge cases covered: empty / slow network / offline / duplicate submit / race / permission.

Accessibility check: <keyboard path, focus target, live region, labels>.

Performance target: <metric, current value, target>.

### Evidence

```
Verified:
- <automated check and result>
- <manual reproduction and observed result>
Unverified / residual risk:
- <what could not be checked and how to check it>
```
