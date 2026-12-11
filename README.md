# UX & Product Engineering Laws

A reusable skill that makes an AI software-engineering agent apply five UX and product-engineering laws while it designs, implements, and reviews software:

| Law | What it prevents |
|---|---|
| **Hick's Law** | Choice overload, competing primary actions, crowded menus |
| **Postel's Law** | Brittle input parsing, untyped output, vague errors |
| **Tesler's Law** | Users doing work the software should absorb |
| **Goal Gradient Effect** | Invisible progress, surprise steps, lost drafts |
| **Doherty Threshold** | Blocking spinners, per-keystroke requests, sluggish flows |

The skill is deliberately operational: every finding cites evidence (`file:line`, a measurement, or a reproduction), every fix names a concrete implementation pattern, and every change carries a verification step. It also states when a surface is already strong and should be left alone.

## Modes

- **Quick audit** — read-only review with the four-section report.
- **Implement** — audit the touched surface, apply P0/P1 fixes, verify.
- **Review** — findings anchored to a diff or PR, no edits.

## Triggers

Activates when the agent builds or modifies UI screens, forms, navigation, state management, APIs or data fetching, or multi-step workflows, and when the user asks to "audit UX", "review UI/UX", "improve UX", "reduce friction", "why does this feel slow", or to apply any of the five laws.

Slash commands:

- `/ux-audit` — read-only audit.
- `/ux-optimize` — implement and verify improvements.

## Output structure

1. **Law-by-Law Audit & Opportunities** — status and evidence for all five laws.
2. **Trade-Offs & Guardrails** — law tensions, compatibility limits, deliberate non-changes.
3. **Concrete Improvements & Code Changes** — prioritized P0–P2 with snippets.
4. **Verification Plan** — checks, edge cases, accessibility, metrics.

## Contents

```
.
├── SKILL.md                    # Workflow, laws, guardrails, output contract
├── references/
│   ├── laws.md                 # Per-law audit questions, red flags, code
│   ├── patterns.md             # Normalization, optimistic UI, caching, async states
│   ├── conflicts.md            # Trade-off matrix and edge-case playbook
│   └── verification.md         # Tests, metrics, network and a11y checks
├── assets/
│   └── audit-template.md       # Fill-in report template
├── commands/
│   ├── ux-audit.md
│   └── ux-optimize.md
├── .plugin/plugin.json
└── LICENSE
```

## Design principles

- Evidence over opinion; no generic "improve UX" advice.
- Minimal, proportional changes; no refactor for a one-line fix.
- Capability is disclosed or moved, never deleted.
- Irreversible actions are confirmed, never silently automated.
- Accessibility is part of done.
- Verification is required, including empty, slow, offline, duplicate-submit, and race cases.

## License

MIT
