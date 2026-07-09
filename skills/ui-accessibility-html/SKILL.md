---
name: ui-accessibility-html
description: Audit, fix, or build accessible HTML/Tailwind CSS v4 interfaces to WCAG 2.2 Level AA — contrast checking, keyboard navigation, focus management, screen-reader semantics, ARIA widgets (dialogs, tabs, menus, accordions, tooltips, comboboxes), accessible forms, skip links, target sizes, and reduced-motion support. Use this whenever the user mentions accessibility, a11y, WCAG, Section 508, ADA compliance, screen readers, keyboard navigation, focus states, color contrast, or asks to audit/fix accessibility issues in plain-HTML pages — and also when building any interactive widget (modal, dropdown, tab panel, tooltip) in plain HTML/vanilla JS, even if accessibility isn't mentioned. For React codebases use ui-accessibility-react instead.
---

# UI Accessibility (HTML + Tailwind v4) — WCAG 2.2 AA

Make HTML/Tailwind interfaces conform to WCAG 2.2 Level AA: audit existing markup, fix violations, and build interactive widgets with correct semantics, keyboard support, and visual accessibility. Accessibility here is a build-quality bar, not a bolt-on.

## Reference files (read as needed)

- `references/wcag-2.2-aa.md` — **the checklist**: every buildable A/AA criterion with exact thresholds (4.5:1 / 3:1, 320px reflow, 24×24 targets, the six new 2.2 criteria) and Tailwind techniques. Read §-by-§ as the audit script.
- `references/aria-patterns.md` — **the widget cookbook**: APG-correct markup + keyboard contracts for disclosure, accordion, dialog, tabs, menu button, listbox/combobox, tooltip, switch, live regions, breadcrumb, data table. Read before building or reviewing ANY interactive widget.

## Workflows

### Auditing a page or codebase

Work through this order (highest-yield first), citing the criterion number for each finding and providing the concrete fix, not just the diagnosis:

1. **Semantics sweep** — landmarks present (`header nav main footer`), one `h1`, no skipped heading levels, real `button` vs `a` (`href` navigates, `button` acts), lists are `ul/ol`, data tables are `table` + `th scope`, `html lang`, page `title`. Clickable `div`/`span` = automatic finding (2.1.1, 4.1.2).
2. **Contrast audit** (1.4.3, 1.4.11) — compute ratios, don't eyeball. Convert OKLCH→sRGB first (Python `coloraide` or node `culori`; a small script beats guessing). Check text, placeholder, states (hover/focus/visited), input borders (3:1 if boundary is the sole identifier), focus indicators, and text-over-images at the worst point. Tailwind heuristics: `gray-400` text fails on white; chromatic text needs ≥600; bright fills (amber/yellow/lime/cyan) need dark foregrounds.
3. **Keyboard sweep** — Tab through: everything reachable, visible focus everywhere (no `outline-none` without replacement), logical order (DOM = visual; flag `order-*`/`flex-row-reverse` reordering), no traps, Esc closes overlays, skip link exists and works, focused elements not hidden under sticky chrome (2.4.11 — check `scroll-padding-top`).
4. **Forms** — visible `label for` on every control (placeholder-as-label = finding), `autocomplete` on user-data fields (1.3.5), errors as icon+text tied via `aria-invalid`+`aria-describedby` (3.3.1/3), no paste-blocking or memory puzzles in auth (3.3.8), no forced re-entry (3.3.7).
5. **Widgets** — every custom widget against its `aria-patterns.md` contract (role/name/state + FULL keyboard row). A `role="menu"` without arrow-key support is worse than no role.
6. **New-in-2.2 pass** — target sizes ≥24px or spaced (2.5.8), drag operations have non-drag alternatives (2.5.7), help mechanisms consistently placed (3.2.6), focus not obscured (2.4.11).
7. **Zoom/reflow/motion** — 200% zoom intact (rem sizing; no pure-vw type), 320px no 2-D scroll (tables in `overflow-x-auto`), fixed heights on text containers (1.4.12), animations gated `motion-safe:`/`motion-reduce:`, auto-moving content >5s has pause (2.2.2).

Deliver findings as: **[SC number + name] — element — why it fails — the fix (code)**. Prioritize: blockers (keyboard traps, missing labels, failing text contrast) → serious (focus, targets, reflow) → polish.

### Building accessible widgets

1. **Native first.** `<dialog>.showModal()`, `<details>`, `<select>`, `<input type=checkbox|radio|range>`, `<progress>` — these pass by construction. Only hand-roll when the design genuinely can't be expressed natively, and say so.
2. Copy the relevant `aria-patterns.md` recipe (markup + JS keyboard contract) and adapt styling — never adapt the semantics away.
3. Wire states with Tailwind's state variants so visuals can't drift from ARIA truth: `aria-expanded:rotate-180`, `aria-[current=page]:bg-muted`, `aria-selected:bg-accent`, `peer-checked:`, `has-checked:`.
4. Verify the keyboard summary table (aria-patterns §12) for the widget before calling it done.

### Retrofitting focus styles

Global default (recommended): `:focus-visible { outline: 2px solid var(--color-ring); outline-offset: 2px; }` in `@layer base`. Per-element: `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring`. Replace every `outline-none`: if suppressing the native ring, use `outline-hidden` AND provide a visible replacement. On busy/colored backgrounds use the two-layer ring (`ring-2 ring-ring ring-offset-2 ring-offset-background`). Indicator vs adjacent colors ≥ 3:1.

## Hard rules

- Cite SC numbers; distinguish AA requirements from best-practice suggestions (e.g. 2.4.13 Focus Appearance is AAA — recommend, don't demand).
- Never "fix" by hiding from AT (`aria-hidden` on interactive content is a new violation).
- No ARIA is better than bad ARIA: don't add roles without their full keyboard contract; prefer removing a broken role and using native elements.
- Contrast claims must be computed (state the ratio), not asserted.
- `tabindex` > 0 never; `tabindex="-1"` only for programmatic focus targets (`main`, error summaries, headings).
- Live regions exist before content is injected; `role="alert"` for errors only, `role="status"` otherwise.
- Tooltips/hover content: hoverable, dismissible (Esc), persistent (1.4.13); `title` attributes are not a tooltip mechanism.
- Don't remove visual design in the name of access — Refactoring UI's "accessible doesn't have to mean ugly": flip the contrast (dark-on-tint) and rotate hues to keep both beauty and ratios. If a wanted color fails, propose the nearest passing shade rather than dropping color.
