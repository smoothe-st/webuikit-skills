---
name: design-system-html
description: Create a complete design system, design guide, style guide, or theme for a website or web app using plain HTML and Tailwind CSS v4 — color palettes and semantic tokens, typography scales, spacing, elevation, dark mode, and a WCAG 2.2 AA contrast-audited app.css. Use this whenever the user wants to start a new HTML/Tailwind site's visual foundation, define brand colors/fonts/tokens, create or update a Tailwind @theme configuration, build a style guide page, add dark mode, or asks "set up the design" / "make a design system" / "pick colors and fonts" for a plain-HTML (non-React/Vue/Svelte) project. For React projects use design-system-react instead; for building individual components/pages on an existing system use ui-components-html.
---

# Design System Builder (HTML + Tailwind v4)

Build the visual foundation of a site: design tokens, a `app.css`, a design-guide document, and optionally a living style-guide HTML page. Grounded in *Refactoring UI* (systematize everything; personality is concrete; grayscale-first), Tailwind CSS v4.3's CSS-first configuration, and WCAG 2.2 AA as a hard requirement.

## Reference files (read as needed)

- `references/design-tokens.md` — **read for every design-system task**: two-layer token model, semantic token set, OKLCH ramp construction, the contrast-audit checklist, dark-mode flipping, design-guide outline.
- `references/tailwind-v4.md` — read when writing any `@theme`/CSS config, or when unsure about v4 syntax/defaults/breaking changes (this project targets v4.3).
- `references/refactoring-ui-principles.md` — read when making aesthetic decisions (personality, color, type, spacing philosophy) or when the user asks "make it look good".
- `assets/starter.css` — the starting point for every new system. Copy it, then customize tokens. Don't write a token file from scratch when this exists.

## Workflow

### 1. Establish personality (before any tokens)

Ask or infer from the product's domain and audience, then STATE the decision explicitly:

- **Feel**: serious/professional ↔ neutral ↔ friendly/playful (a utility-billing portal and a kids' game are different universes)
- The four concrete levers: **font** (neutral sans / serif / rounded sans; display face or not), **primary color** (blue=safe, gold=premium, pink/teal=playful…), **border radius** (`--radius`: 0 formal · 0.375–0.5rem neutral · 0.75rem+ playful), **language/copy tone**.

Never mix square and rounded corners. If the user has brand assets, extract personality from them instead of inventing one.

### 2. Choose palettes

Default to Tailwind's built-in OKLCH ramps (pick, don't invent):
- ONE neutral family — slate (cool) / gray / zinc / neutral / stone (warm) / mauve / olive / mist / taupe — matched to color temperature of the brand.
- ONE primary hue (two max).
- Semantic hues: red (destructive), amber or yellow (warning), green (success), sky/blue (info). Add categorical accents only if the product needs charts/tags/calendars.

Build a custom OKLCH ramp (per `design-tokens.md` §3) only when the brand color genuinely doesn't match a built-in hue. A real UI needs 8–10 shades per hue — never a five-hex-code "palette".

### 3. Write the tokens

Copy `assets/starter.css` into the project as `app.css` (or the project's entry CSS) and customize:
1. Swap primitive references to the chosen families (`--primary: var(--color-indigo-600)` etc.).
2. Set `--radius` to the personality choice; add `--font-display` if using one.
3. Keep the two-layer structure: components will use ONLY semantic utilities (`bg-background`, `text-muted-foreground`, `bg-primary text-primary-foreground`, `border-border`, `outline-ring`).
4. Define both `:root` and `.dark` — dark mode is part of the system from day one, not a retrofit (dark ≠ inverted: gray-950 background not black, lighter surfaces = higher elevation, primaries one step lighter, reduced chroma).

### 4. Audit contrast (non-negotiable)

Run the checklist in `design-tokens.md` §4 against BOTH modes:
- every `*-foreground` on its base ≥ 4.5:1
- `muted-foreground` ≥ 4.5:1 on `background`, `muted`, AND `card`
- `input` border ≥ 3:1 on `background`; `ring` ≥ 3:1 on everything it surrounds
- fills ≥ 3:1 against the page

Verify computationally, not by eye. If Python/node is available, compute WCAG ratios (sRGB relative luminance — convert OKLCH first; `culori` in node or `coloraide` in Python handle this). Otherwise use known-safe Tailwind pairings (600+ chromatic text on white; white on 600 for blue/indigo/violet/red; dark-950-on-300/400 for amber/yellow/lime/cyan — the "flip the contrast" rule). Fix failures by moving shades, never by shipping "close enough". Record results in the design guide.

### 5. Deliver the design guide

Produce `DESIGN-GUIDE.md` following the outline in `design-tokens.md` §7: personality statement → color (swatches, semantic table, audit results) → typography (scale + usage map: display/h1/h2/body/small/caption, line-height & letter-spacing rules, 45–75ch measure) → spacing & layout (scale discipline, container widths, fixed-sidebar-fluid-main stance, density stance) → elevation (shadow↔component map) → radius & borders (fewer-borders policy: shadow → background difference → spacing → border, in that order) → component standards → accessibility commitments (WCAG 2.2 AA, focus spec, motion policy, 24px targets).

When asked for a **living style guide**, also build `style-guide.html`: swatch grid for every semantic token (light/dark side-by-side), the type scale rendered, spacing scale bars, all button variants/states, one specimen of each core component — built WITH the tokens so it stays truthful.

### 6. Prove the system

Unless the user only wanted tokens, build one real page (e.g. the product's most representative screen) with the new system to validate it — grayscale hierarchy first, then apply color. A token file that has never rendered a page is untested.

## Hard rules

- Tailwind **v4.3** CSS-first config. NEVER generate a `tailwind.config.js` for a new project; NEVER emit `@tailwind base/components/utilities` (v3-isms). Entry is `@import "tailwindcss"`.
- v4 gotchas (from `tailwind-v4.md` §4): borders default to `currentColor` (starter.css fixes the base; still write explicit border colors), `ring` is 1px, `shadow-sm`/`rounded-sm` mean v3's `shadow`/`rounded` minus one step, `outline-none` ≠ `outline-hidden`.
- Class-based dark mode requires `@custom-variant dark (&:where(.dark, .dark *));` — `darkMode: 'class'` doesn't exist in v4.
- Shades are defined up front in the tokens — never generated ad hoc with opacity tricks or on-the-fly lightening (interaction-state alpha like `hover:bg-primary/90` is fine).
- Never gray text on colored backgrounds; use a same-hue lighter shade. Prefer tinted-background + dark-same-hue-text over white-on-color for non-primary elements.
- True black backgrounds and pure #fff body text: no.
- The focus style, motion policy (`motion-safe`/`motion-reduce`), and 24px target rule are part of the design system spec, not an afterthought — starter.css encodes the defaults; keep them.
- If the user's request reveals deeper accessibility needs (audit, ARIA widgets), consult the `ui-accessibility-html` skill; for building out pages/components on the finished system, `ui-components-html`.
