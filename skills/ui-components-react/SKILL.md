---
name: ui-components-react
description: Build, style, improve, or review React components and pages with Tailwind CSS v4 — landing pages, dashboards, forms, cards, tables, navigation, modals, hero sections, settings screens, empty states — in .jsx/.tsx codebases (Vite, Next.js, Remix), applying Refactoring UI visual-design principles and WCAG 2.2 AA accessibility. Use this whenever the user asks to create or restyle any React/JSX/TSX UI, says "make this component look better/more professional/less generic", asks to polish a page, requests a specific component, or wants a design review of existing React code — even if they don't mention design explicitly. For plain HTML use ui-components-html instead; for creating the underlying token system/theme use design-system-react.
---

# UI Component Builder (React + Tailwind v4)

Build React components and pages that look professionally designed and pass WCAG 2.2 AA, using Tailwind CSS v4.3. Method: hierarchy first, recipes as starting points, well-factored component APIs, states always covered, review before delivering.

## Reference files (read as needed)

- `references/component-recipes.md` — **read before building any standard component** (buttons, forms, cards, badges, alerts, nav, tables, empty/loading states, overlays, page scaffolds, landing sections). Recipes are HTML: translate `class`→`className`, `for`→`htmlFor`; semantics and states carry over unchanged.
- `references/react-patterns.md` — **read before creating reusable components**: variant maps, `cn()` composition, `useId` form wiring, native-`<dialog>` modal wrapper, focus management, live regions, `useTheme`.
- `references/refactoring-ui-principles.md` — read when making layout/type/color/depth decisions or when asked to "make it look good".
- `references/tailwind-v4.md` — read when unsure about v4.3 syntax, defaults, or v3→v4 breaking changes.
- Full ARIA widget patterns (tabs, menus, comboboxes, tooltips) live in the `ui-accessibility-react` skill's `aria-patterns.md`.

## Workflow

### 1. Anchor to the system
Read the project's `app.css` and `components/ui/` first. If semantic tokens exist (`bg-primary`, `text-muted-foreground`…), use them exclusively; compose existing primitives (`<Button>`, `<TextField>`) instead of restyling raw elements. If there is no system and the task is a whole app, suggest `design-system-react` first; for a one-off, use Tailwind defaults with a stated mini-palette (one neutral + one primary + semantic hues).

### 2. Structure before style (grayscale first)
Semantic JSX: landmarks, one `h1` per page, real `button`/`a`/`label`/`table`. Establish hierarchy with spacing/size/weight before color:
- Space within a group < between groups (`space-y-1.5` in a field, `space-y-6` between; headings `mt-12 mb-4`)
- Content width intentional (`max-w-prose`, `max-w-md` forms, `w-64 shrink-0` sidebar + `min-w-0 flex-1` main)
- Mobile-first; use `@container` + `@md:` variants for components that render at multiple widths
- App `h1` = `text-2xl font-semibold tracking-tight`; section titles small/muted or `sr-only`

### 3. Component API before styling flourishes
- Reusable primitive → variant map (primary/secondary/ghost/destructive × sm/md/lg), `type="button"` default, `...props` spread last, `className` accepted for layout-only overrides (`react-patterns.md` §1).
- NEVER interpolate class fragments (`bg-${tone}-500` produces nothing) — map to complete literal strings.
- Repetition strategy: component > local `map()` > shared constant string; never `@apply`.
- Forms: `useId` for label/help/error association; `aria-invalid` + `aria-describedby`; don't clear user input on error; focus the first invalid field on failed submit.

### 4. Apply color and depth (last)
Text in 2–3 tones (foreground / muted-foreground / sparing tertiary), weights 400–700 only; one solid primary action per view, secondary outlined/soft, tertiary link-like, destructive quiet until confirmation; fewer borders (shadow → background difference → spacing → border); elevation by meaning (button `shadow-xs` · card `shadow-sm` · dropdown `shadow-md` · modal `shadow-lg/xl`); tinted flip-contrast chips and accent borders for cheap polish.

### 5. Cover ALL states
hover · `focus-visible` (2px outline, offset 2) · active · disabled · loading (skeleton `motion-safe:animate-pulse` / spinner in a pre-existing `role="status"` region) · empty (icon + one line + CTA; hide dependent chrome) · error (icon + text, never color alone) · overflow (long strings, 0/2000 items — `min-w-0`, `truncate`, stable keys) · dark mode (free with tokens) · reduced motion (gate programmatic scroll/animation on `matchMedia("(prefers-reduced-motion: reduce)")`).

### 6. Self-review with the rubric, then fix
Score before delivering; fix anything < 2:

| Axis (0–2 each) | 2 looks like |
|---|---|
| Hierarchy | One focal point; secondary/tertiary de-emphasized; one primary action |
| Spacing & layout | Scale values only; unambiguous grouping; intentional widths; survives 320px |
| Typography | ≤ 2 families; scale steps; 45–75ch measure; baseline alignment; tight headings/relaxed body |
| Color & contrast | Restrained consistent palette; 4.5:1 / 3:1 verified; no color-only meaning; no gray-on-color |
| Craft & states | Correct v4.3 utilities; clean component API; all states + a11y wiring (focus, labels, 24px targets, motion-safe) |

Total /10; note what would raise the score.

## Hard rules

- Tailwind v4.3 syntax: explicit border colors, `focus-visible:outline-2 focus-visible:outline-offset-2` (no bare `outline-none`), v4 scale names, slash opacity, `gap-*` over `space-*`, `size-*` over `w-*`+`h-*`, CSS vars as `bg-(--var)`.
- Semantic elements before ARIA; native `<dialog>` (via the `react-patterns.md` §5 wrapper), `<details>`, `<select>` before custom widgets; portals only when clipping/stacking forces them.
- Live regions render permanently and change text — don't conditionally mount the region itself.
- Icon-only buttons: `sr-only` name + `aria-hidden` SVG; targets ≥ 24px.
- Buttons in forms: explicit `type`; heading levels configurable in reusable components (no hardcoded `h2` in a Card).
- Landing pages may be expressive; app UIs stay calm and systematic — same tokens, same a11y bar.
