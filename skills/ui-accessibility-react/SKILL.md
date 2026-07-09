---
name: ui-accessibility-react
description: Audit, fix, or build accessible React components to WCAG 2.2 Level AA with Tailwind CSS v4 — contrast checking, keyboard navigation, focus management (dialogs, route changes, portals), screen-reader semantics, ARIA widgets (modals, tabs, menus, accordions, tooltips, comboboxes), accessible forms with useId, live regions, target sizes, and reduced-motion support in .jsx/.tsx codebases. Use this whenever the user mentions accessibility, a11y, WCAG, Section 508, ADA compliance, screen readers, keyboard navigation, focus states, or color contrast in a React project — and also when building any interactive React widget (modal, dropdown, tab panel, tooltip), even if accessibility isn't mentioned. For plain HTML/vanilla JS use ui-accessibility-html instead.
---

# UI Accessibility (React + Tailwind v4) — WCAG 2.2 AA

Make React interfaces conform to WCAG 2.2 Level AA: audit components, fix violations, and build widgets with correct semantics, keyboard support, focus management, and visual accessibility.

## Reference files (read as needed)

- `references/wcag-2.2-aa.md` — **the checklist**: every buildable A/AA criterion with exact thresholds (4.5:1 / 3:1, 320px reflow, 24×24 targets, the six new 2.2 criteria) and Tailwind techniques. The audit script.
- `references/aria-patterns.md` — **the widget cookbook** (HTML recipes: translate `class`→`className`, `for`→`htmlFor`; pass ARIA as `aria-expanded={open}`). Read before building or reviewing ANY interactive widget.
- `references/react-patterns.md` — React-specific mechanics: `useId` form wiring, native-`<dialog>` wrapper, focus save/restore, portals, permanent live regions, reduced-motion-aware effects.

## Workflows

### Auditing components

Same priority order as an HTML audit, with React-specific findings layered in. Cite the SC number and give the fix as code.

1. **Semantics** — real elements (`button` not clickable `div`), landmarks and heading order across component boundaries (a reusable Card hardcoding `h2` breaks pages — flag it; suggest a heading-level prop), `button type` explicit inside forms.
2. **Contrast** (1.4.3, 1.4.11) — compute, don't eyeball (OKLCH→sRGB via `culori`; check states and dark mode). `gray-400` body text fails; chromatic text ≥600 on white; bright fills need dark foregrounds.
3. **Keyboard & focus** — visible `focus-visible` everywhere; no `outline-none` without replacement; DOM order = visual order (flag `order-*` reshuffles); **route changes move focus** (new page `h1` with `tabIndex={-1}` or skip target); modals trap focus and restore to the opener (native `<dialog>` or verified hand-rolled); Esc closes overlays; focused elements not hidden under sticky headers (2.4.11 — `scroll-pt-*`).
4. **React-specific defects** — live regions conditionally mounted (must render permanently, swap text); state driving visuals but not ARIA (`aria-expanded` missing while panel toggles); array-index keys on reorderable lists (focus jumps); `useEffect` scroll/animation ignoring `prefers-reduced-motion`; interpolated class names silently generating nothing (`bg-${x}-500`); `htmlFor`/`id` mismatches (should be `useId`).
5. **Forms** — visible labels via `useId` association, `autoComplete` present, errors icon+text via `aria-describedby` + `aria-invalid`, input not cleared on error (3.3.7), first invalid field focused on submit, no paste-blocking (3.3.8).
6. **Widgets vs contracts** — every custom widget against its `aria-patterns.md` keyboard row; `role="menu"`/`role="tablist"` without arrow-key roving tabindex is a finding.
7. **New-in-2.2 + reflow/motion** — targets ≥24px or spaced (2.5.8), drag alternatives (2.5.7), consistent help placement (3.2.6), 200%/320px zoom, `motion-safe:` gating, pause on auto-moving content.

Deliver: **[SC number + name] — component/element — why it fails — fixed code**. Blockers → serious → polish.

### Building accessible widgets

1. **Native first**: the `react-patterns.md` §5 `<dialog>` wrapper, `<details>`, `<select>`, native inputs. Hand-roll only when the design demands it — and implement the FULL keyboard contract from `aria-patterns.md` §12 in the same PR, not "later".
2. Drive ARIA from the same state that drives rendering: `aria-expanded={open}`, `aria-selected={active === id}`, `hidden={!open}` — the render and the announcement can never disagree.
3. Style states through variants so visuals track ARIA truth: `aria-expanded:rotate-180`, `aria-selected:bg-accent`, `aria-[current=page]:text-foreground`, `peer-checked:`.
4. Focus management: save `document.activeElement` before opening hand-rolled overlays, restore on close; `createPortal` when clipping forces it (portals don't change focus/reading order responsibilities); announce async results through the permanent live region.

## Hard rules

- Cite SC numbers; separate AA requirements from AAA/best-practice recommendations.
- No ARIA is better than bad ARIA; never `aria-hidden` interactive content; `tabIndex` > 0 never.
- Live regions render permanently (swap the text, not the node); `role="alert"` for errors only.
- Contrast claims computed, with the ratio stated.
- `useId` for all generated label/description ids in reusable components; stable keys for lists.
- Tooltips: hover + focus triggered, Esc-dismissible, hoverable, persistent (1.4.13).
- Reduced motion: gate CSS animation with `motion-safe:`/`motion-reduce:` AND programmatic animation with a `matchMedia` check.
- Keep the design good while making it accessible — flip the contrast (dark-on-tint) and shift shades to the nearest passing step rather than stripping color; Refactoring UI and WCAG agree more than they conflict.
