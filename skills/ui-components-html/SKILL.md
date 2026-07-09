---
name: ui-components-html
description: Build, style, improve, or review individual web pages, sections, and components with plain HTML and Tailwind CSS v4 — landing pages, dashboards, forms, cards, tables, navigation, modals, hero sections, pricing pages, settings screens, empty states — applying Refactoring UI visual-design principles and WCAG 2.2 AA accessibility. Use this whenever the user asks to create or restyle any piece of HTML/Tailwind UI, says "make this look better/more professional/less generic", asks to "polish" a page, requests a specific component, or wants a design review/critique of existing HTML — even if they don't mention design explicitly. For React/JSX components use ui-components-react instead; for creating the underlying token system/theme use design-system-html.
---

# UI Component Builder (HTML + Tailwind v4)

Build pages and components that look professionally designed and pass WCAG 2.2 AA, using Tailwind CSS v4.3. The method: hierarchy first, recipes as starting points, states always covered, review before delivering.

## Reference files (read as needed)

- `references/component-recipes.md` — **read before building any standard component** (buttons, forms, cards, badges, alerts, nav, tables, empty/loading states, overlays, page scaffolds, landing sections). Start from the recipe; adapt, don't reinvent.
- `references/refactoring-ui-principles.md` — read when making layout/type/color/depth decisions or when asked to "make it look good"; it is the design brain of this skill.
- `references/tailwind-v4.md` — read when unsure about v4.3 syntax, defaults, or v3→v4 breaking changes.
- For ARIA widgets (dialogs, tabs, menus, comboboxes, tooltips) the full accessible patterns are in the `ui-accessibility-html` skill's `aria-patterns.md`; component-recipes.md points at the essentials.

## Workflow

### 1. Anchor to the system
If the project has design tokens (semantic utilities like `bg-primary`, an `app.css` with `@theme`), USE them exclusively — read the project's `app.css`/design guide first. If there is no system and the task is a full site, suggest `design-system-html` first. For a one-off page/component with no system, use Tailwind defaults with a consistent, stated mini-palette (one neutral family + one primary + semantic hues) — don't scatter ad-hoc hues.

### 2. Structure before style (grayscale first)
Write semantic HTML for the feature: landmarks, one `h1`, real `button`/`a`/`label`/`table` elements. Establish hierarchy and layout with spacing/size/weight only — as if in grayscale. Rules that do the heavy lifting:
- Space within a group < space between groups (`space-y-1.5` in a field, `space-y-6` between fields; headings `mt-12 mb-4`)
- Content width: what it needs, not what's available (`max-w-prose` text, `max-w-md` forms, fixed `w-64` sidebar + `flex-1 min-w-0` main)
- Mobile-first at ~400px, then enhance with `sm:`/`md:`/`lg:` (or `@container` + `@md:` for reusable components)
- Visual hierarchy ≠ document hierarchy: app `h1` = `text-2xl font-semibold tracking-tight`; section titles small/muted or `sr-only`

### 3. Apply color and depth (last, not first)
- Text: 2–3 tones (`text-foreground` / `text-muted-foreground` / sparing tertiary). Weights 400–700 only.
- One primary action per view (solid); secondary outlined/soft; tertiary link-like; destructive quiet until it's the confirming action.
- Fewer borders: shadow (`shadow-sm ring-1 ring-black/5`) → background difference → spacing → border, in that order.
- Elevation from meaning: button `shadow-xs` · card `shadow-sm` · dropdown `shadow-md` · modal `shadow-lg/xl`.
- Emphasis without noise: tinted flip-contrast chips (`bg-blue-50 text-blue-800`), accent borders (`border-l-4`), icon-in-shape (`size-12 rounded-lg bg-primary/10` around `size-6` icon).

### 4. Cover ALL states
A component isn't done with the happy path: hover, `focus-visible` (2px outline, offset 2), active, disabled (`disabled:opacity-50 disabled:pointer-events-none`), loading (skeleton `motion-safe:animate-pulse` or spinner in `role="status"`), empty (icon + one line + CTA; hide dependent filters/tabs), error (icon + text + `aria-invalid`/`aria-describedby`, never color alone), overflowing content (long names, 0 items, 2000 items, `min-w-0`/`truncate`/`line-clamp-*`), dark mode (free if tokens are used), reduced motion.

### 5. Self-review with the rubric, then fix
Score honestly before delivering; anything < 2 on any axis gets fixed:

| Axis (0–2 each) | 2 looks like |
|---|---|
| Hierarchy | One clear focal point; secondary/tertiary visibly de-emphasized; one primary action |
| Spacing & layout | Scale values only; group spacing unambiguous; content widths intentional; survives 320px |
| Typography | ≤ 2 families; scale steps only; measure 45–75ch; baseline alignment; correct line-heights (tight headings, relaxed body) |
| Color & contrast | Consistent restrained palette; 4.5:1 text / 3:1 UI verified; no color-only meaning; no gray-on-color |
| Craft & states | Correct v4.3 utilities; all states + a11y wiring present (focus visible, labels, 24px targets, motion-safe) |

Total /10; say what would raise it if the user wants more.

## Hard rules

- Tailwind v4.3 syntax: explicit border colors (`border border-border`), `focus-visible:outline-2 focus-visible:outline-offset-2` (never bare `outline-none` — use `outline-hidden` if suppressing, and only with a replacement), v4 scale names (`shadow-xs` is v3's `shadow-sm`), slash opacity (`bg-black/50`), `gap-*` over `space-*` in flex/grid, `size-*` over `w-*`+`h-*`.
- Semantic HTML before ARIA; native `<dialog>`, `<details>`, `<select>` before custom widgets.
- Every image has `alt`; icon-only buttons have `sr-only` names + `aria-hidden` SVGs; targets ≥ 24px (`size-9` icon buttons, or `tap-target`).
- Forms: visible associated labels (placeholder is never the label), `autocomplete`, error text tied via `aria-describedby`.
- No `@apply` for components — recipes live in markup; repetition across files is fine in plain HTML (consistency comes from tokens + recipes).
- Landing pages may be expressive (bigger type, decorated backgrounds, `text-balance` heroes); app UIs stay dense-calm, muted, systematic. Both obey the same tokens and a11y bar.
- Never fake screenshots at unreadable scale, scale small icons up 3–4×, or let user-uploaded images set their own aspect ratio (`object-cover` + subtle inner ring).
