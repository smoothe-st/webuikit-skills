# Design Token Architecture for Tailwind v4

How to structure a project's color, type, spacing, and elevation tokens so the design system is enforceable, dark-mode-ready, and WCAG-verifiable. Pairs with `assets/starter.css`.

## Table of contents

1. [Two-layer token model](#1-two-layer-token-model)
2. [Semantic color tokens](#2-semantic-color-tokens)
3. [Building color ramps in OKLCH](#3-building-color-ramps-in-oklch)
4. [Contrast requirements per token pair](#4-contrast-requirements-per-token-pair)
5. [Dark mode token flipping](#5-dark-mode-token-flipping)
6. [Non-color tokens](#6-non-color-tokens)
7. [Documenting the system (the design guide)](#7-documenting-the-system-the-design-guide)

---

## 1. Two-layer token model

**Layer 1 — Primitive (palette) tokens:** raw scales. `--color-blue-600`, `--color-gray-100`. Defined in `@theme`. These name *what a color is*.

**Layer 2 — Semantic (alias) tokens:** purpose-named references to primitives. `--color-primary`, `--color-background`. These name *what a color is for*. Components use ONLY semantic tokens; only the token definitions reference primitives.

Why: dark mode, theming, and rebranding become single-file edits; contrast auditing becomes a finite checklist of pairs; markup stays intention-revealing (`bg-surface` vs `bg-gray-50`).

Implementation in v4 — semantic values live on `:root`/`.dark` and are exposed to utilities via `@theme inline`:

```css
:root {
  --background: var(--color-white);
  --foreground: var(--color-gray-950);
  --primary: var(--color-blue-600);
  --primary-foreground: var(--color-white);
}
.dark {
  --background: var(--color-gray-950);
  --foreground: var(--color-gray-50);
  --primary: var(--color-blue-500);
  --primary-foreground: var(--color-blue-950);
}
@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
}
```

Now `bg-background`, `text-foreground`, `bg-primary`, `text-primary-foreground` all exist and flip automatically under `.dark`.

## 2. Semantic color tokens

Use the base/`-foreground` pair convention (popularized by shadcn/ui — a background color and the text color guaranteed readable on it). Standard set; add pairs, don't invent one-offs:

| Token pair | Purpose |
|---|---|
| `background` / `foreground` | page background / default text |
| `card` / `card-foreground` | raised surface (cards, panels) |
| `popover` / `popover-foreground` | floating surfaces (dropdowns, tooltips) |
| `primary` / `primary-foreground` | primary actions, active states, brand emphasis |
| `secondary` / `secondary-foreground` | secondary button fill |
| `muted` / `muted-foreground` | subdued backgrounds / secondary text |
| `accent` / `accent-foreground` | hover fills, subtle highlights |
| `destructive` / `destructive-foreground` | dangerous actions |
| `success` / `success-foreground`, `warning` / `warning-foreground`, `info` / `info-foreground` | status communication (always pair with icon/text, never color alone) |
| `border` | default border color |
| `input` | form-control border |
| `ring` | focus indicator color |

**Iron rules:**
- Fills always pair: `bg-primary text-primary-foreground`. NEVER `bg-primary text-primary` (same hue on itself) and never a fill without its foreground.
- Components never reference primitives directly (`bg-blue-600` in a button is a defect; `bg-primary` is correct). Exceptions: decorative/marketing one-offs and data-visualization series (`chart-1…chart-5` tokens if charts matter).
- Secondary text = `text-muted-foreground`, not an ad-hoc gray.

## 3. Building color ramps in OKLCH

If Tailwind's default hues fit the brand, **use them** — they're professionally balanced, perceptually even, and every skill recipe assumes 50–950 steps. Pick: one neutral family (slate cool / gray / zinc / neutral / stone warm / mauve / olive / mist / taupe), one primary hue, and semantic hues (usually red, amber or yellow, green, sky or blue).

When a brand color demands a custom ramp, build it in OKLCH (`oklch(L C H)` — Lightness 0–1, Chroma ~0–0.37, Hue 0–360):

1. **Anchor the base (500/600)** on the brand color — the "button background" shade.
2. **Fix hue**, vary lightness in roughly even steps. Tailwind's own ramps land near: 50≈0.98L, 100≈0.95, 200≈0.90, 300≈0.83, 400≈0.72, 500≈0.62, 600≈0.55, 700≈0.49, 800≈0.42, 900≈0.37, 950≈0.28 (varies by hue — compare against a Tailwind ramp of similar hue).
3. **Taper chroma at the extremes** (the book's "don't let lightness kill your saturation" inverts in OKLCH terms: very light/dark steps need *proportionally* more chroma to avoid washing out, but absolute chroma still peaks mid-ramp; extreme-L high-chroma values can fall out of gamut).
4. Optional **hue drift** for warm hues: rotate darker yellows/oranges toward red-orange (≤ 20–30° total across the ramp) so dark shades stay rich instead of muddy.
5. **Verify contrast in sRGB.** OKLCH lightness ≠ WCAG contrast. Convert and measure every pair you intend to use (see §4).

Register the ramp in `@theme`:

```css
@theme {
  --color-brand-50: oklch(0.98 0.013 250);
  /* … */
  --color-brand-950: oklch(0.28 0.07 255);
}
```

## 4. Contrast requirements per token pair

Bake WCAG into the tokens so every component inherits compliance. Minimum audit checklist (light AND dark values):

| Pair | Requirement |
|---|---|
| `foreground` on `background` | ≥ 4.5:1 (aim 7:1+) |
| `card-foreground` on `card`, `popover-foreground` on `popover` | ≥ 4.5:1 |
| `muted-foreground` on `background` AND on `muted` AND on `card` | ≥ 4.5:1 — the most commonly failed pair; a 400-level gray fails on white (gray-500+ needed) |
| `primary-foreground` on `primary` (same for secondary/destructive/success/warning/info) | ≥ 4.5:1 |
| `primary` on `background` (button fill vs page) | ≥ 3:1 (non-text contrast for component boundaries) |
| `border`/`input` on `background` | ≥ 3:1 IF the boundary is the only indicator of the control (form inputs); decorative dividers exempt |
| `ring` on `background` (and on adjacent fills it will surround) | ≥ 3:1 |
| Link color vs body text (if underline omitted outside prose) | ≥ 3:1 vs surrounding text AND ≥ 4.5:1 vs background |

Rules of thumb on white with Tailwind ramps: text needs **≥ 600** for chromatic hues (blue-600, red-600…) and **≥ 500 neutral** (gray-500 ≈ 4.6:1, borderline — prefer 600 for body-secondary); `*-foreground` for a 600-fill is safely `white` for blue/indigo/violet but **check ambers/yellows/limes/cyans** — bright hues usually need dark foregrounds (`amber-950` on `amber-400`) — the "flip the contrast" pattern.

Tinted alternative (from Refactoring UI, usually beats white-on-color for non-primary elements): `bg-{hue}-50 text-{hue}-800/900` — quieter and higher-contrast simultaneously. Use for badges, alerts, secondary emphasis.

## 5. Dark mode token flipping

- Dark mode is **not inverted colors**. Backgrounds: very dark neutral (gray-950/900), NOT pure black. Text: gray-50/100, NOT pure white (glare). Elevation: dark surfaces get *lighter* as they rise (`card` = gray-900 on gray-950 background; shadows are weak signals in the dark — pair with lighter surface + subtle border).
- Primary shades typically shift one step lighter in dark mode (blue-600 → blue-500) to hold contrast against dark backgrounds; foregrounds may flip to dark-on-light-hue (`primary-foreground: blue-950` when `primary: blue-400`-ish).
- Reduce large-area chroma slightly in dark mode; saturated fills glow harshly on dark.
- Borders: white at low alpha (`--border: oklch(1 0 0 / 12%)`) often works better than a gray step.
- Re-run the ENTIRE §4 contrast audit against dark values.
- Set `color-scheme: dark` on `.dark` (starter.css does this) so scrollbars/native controls match.

## 6. Non-color tokens

- **Typography:** default `--font-sans` for UI; optional `--font-display` for a personality headline face. Type scale: keep Tailwind's (`text-xs`…`text-7xl`); add named steps only via `--text-*` with paired `--text-*--line-height`.
- **Radius:** define ONE personality knob `--radius` (e.g. 0.5rem) plus derived steps; components use `rounded-lg` etc. consistently — inputs and buttons share a radius; cards one step larger; never mix square and round in one UI.
- **Spacing:** keep `--spacing: 0.25rem`. Discipline is using scale steps, not redefining the unit.
- **Shadows:** Tailwind's `shadow-xs…2xl` is already a 5+-step elevation system; document which elevation each component category uses (button xs/sm · card sm · dropdown md · modal lg/xl) rather than adding tokens.
- **Breakpoints/containers:** defaults unless the product demands otherwise; add `--container-*` steps rather than magic `max-w-[…]` values.

## 7. Documenting the system (the design guide)

A full design guide deliverable = `DESIGN-GUIDE.md` (or HTML style-guide page) containing:

1. **Personality statement** — 2–3 sentences + the four levers (font/color/radius/language) with chosen values.
2. **Color** — palette swatches (primitive ramps used), the semantic token table with light/dark values, and the §4 contrast audit results.
3. **Typography** — families, the type scale with usage (display/h1/h2/body/small/caption), line-height and letter-spacing rules, measure (45–75ch).
4. **Spacing & layout** — scale, page container widths, grid strategy (fixed sidebar + fluid main), density stance.
5. **Elevation** — shadow ↔ component mapping, light-source rules, dark-mode elevation strategy.
6. **Radius & borders** — radius per component category; the fewer-borders policy (shadow → background-difference → spacing → border, in that order).
7. **Component standards** — button hierarchy, form field anatomy, card anatomy, feedback patterns (link the component recipes).
8. **Accessibility commitments** — WCAG 2.2 AA; focus style spec; motion policy (`motion-safe`/`motion-reduce`); target sizes.
9. **The `app.css`** — the tokens themselves, treated as the single source of truth.
