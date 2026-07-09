# Tailwind CSS v4 Reference (v4.0 → v4.3)

Working knowledge for building UIs with Tailwind CSS v4.3. Focus: what changed from v3, the CSS-first configuration model, and the defaults you'll build design systems on.

## Table of contents

1. [Setup and CSS-first configuration](#1-setup-and-css-first-configuration)
2. [The @theme directive and token namespaces](#2-the-theme-directive-and-token-namespaces)
3. [Default theme values](#3-default-theme-values)
4. [Breaking changes from v3 — guardrails](#4-breaking-changes-from-v3--guardrails)
5. [Custom utilities and variants](#5-custom-utilities-and-variants)
6. [Dark mode](#6-dark-mode)
7. [Container queries](#7-container-queries)
8. [New in v4.1–v4.3](#8-new-in-v41v43)
9. [Component extraction philosophy](#9-component-extraction-philosophy)

---

## 1. Setup and CSS-first configuration

There is **no `tailwind.config.js`** by default. Configuration lives in CSS. The entire entry point:

```css
@import "tailwindcss";
```

This replaces v3's `@tailwind base; @tailwind components; @tailwind utilities;` and loads the default theme, preflight (base styles), and utilities in native cascade layers (`theme`, `base`, `components`, `utilities`).

Install: `npm install tailwindcss @tailwindcss/vite` (Vite), `@tailwindcss/postcss` (PostCSS), `@tailwindcss/cli` (standalone CLI), or `@tailwindcss/webpack` (v4.2+, webpack loader).

- **Content detection is automatic.** No `content: [...]` array. Add non-detected sources with `@source "../node_modules/some-lib";` and safelist classes with `@source inline("underline");`.
- Legacy JS config can still be loaded explicitly with `@config "./tailwind.config.js"` — avoid in new projects.
- Browser floor: Chrome 111, Safari 16.4, Firefox 128. For older targets, stay on v3.4.

**Recommended file organization** (one entry CSS file):

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *)); /* only if using class-based dark mode */

@theme { /* design tokens */ }

@layer base { /* element defaults, CSS resets additions */ }
@layer components { /* rare: third-party overrides, prose styles */ }

@utility tap-target { /* custom utilities */ }
```

## 2. The @theme directive and token namespaces

Every variable declared in `@theme` becomes (a) a real CSS custom property on `:root` and (b) the source for generated utilities/variants. Namespaces:

| Namespace | Generates | Example |
|---|---|---|
| `--color-*` | `bg-*`, `text-*`, `border-*`, `ring-*`, `fill-*`, `stroke-*`, … | `--color-brand-500: oklch(0.62 0.19 260);` → `bg-brand-500` |
| `--font-*` | `font-*` (families) | `--font-display: "Fraunces", serif;` → `font-display` |
| `--text-*` | `text-*` (sizes) | `--text-md: 1.0625rem;` → `text-md` |
| `--text-*--line-height` etc. | paired size metadata | `--text-md--line-height: 1.5;` (also `--letter-spacing`, `--font-weight`) |
| `--font-weight-*` | `font-*` | `--font-weight-medium: 500;` |
| `--tracking-*` | `tracking-*` | letter-spacing |
| `--leading-*` | `leading-*` | line-height |
| `--spacing` | ALL spacing/sizing utilities | `--spacing: 0.25rem;` → `p-4` = `calc(0.25rem * 4)`; any integer works (`p-17`) |
| `--breakpoint-*` | responsive variants | `--breakpoint-3xl: 120rem;` → `3xl:` |
| `--container-*` | container-query variants + `max-w-*` | `--container-8xl: 96rem;` |
| `--radius-*` | `rounded-*` | `--radius-lg: 0.5rem;` |
| `--shadow-*`, `--inset-shadow-*`, `--drop-shadow-*`, `--text-shadow-*` | `shadow-*` etc. | |
| `--ease-*`, `--animate-*` | `ease-*`, `animate-*` (define `@keyframes` inside `@theme`) | |
| `--blur-*`, `--aspect-*`, `--z-*`, `--opacity-*` | corresponding utilities | |

**Overriding and clearing:**

```css
@theme {
  --color-gray-500: oklch(0.55 0.02 260);   /* override one default */
  --color-lime-*: initial;                   /* remove a whole family */
  --color-*: initial;                        /* remove ALL default colors (then define your own) */
}
```

**`@theme inline`** — use when a token's *value* is another runtime CSS variable (the semantic-token pattern). `inline` makes utilities reference the underlying var directly so `.dark` re-definitions work:

```css
:root  { --background: oklch(1 0 0); }
.dark  { --background: oklch(0.15 0.01 260); }

@theme inline {
  --color-background: var(--background);   /* → bg-background responds to .dark */
}
```

**Referencing tokens in custom CSS:** always `var(--color-gray-200)`, or the `--spacing()` / `--alpha()` functions: `margin: --spacing(4); color: --alpha(var(--color-primary) / 10%);`

## 3. Default theme values

- **Colors:** OKLCH, wide-gamut. 17 chromatic hues (red, orange, amber, yellow, lime, green, emerald, teal, cyan, sky, blue, indigo, violet, purple, fuchsia, pink, rose) + 5 classic neutrals (slate cool → gray → zinc → neutral pure → stone warm) + 4 personality neutrals added in v4.2 (mauve, olive, mist, taupe). Each hue: **11 steps, 50–950**. Plus `white`, `black`, `transparent`, `current`, `inherit`.
- **Spacing:** `--spacing: 0.25rem` (4px unit). `1`=4px, `2`=8px, `4`=16px, `6`=24px, `8`=32px … halves exist (`0.5`, `1.5`, `2.5`, `3.5`). Any bare integer is valid in v4.
- **Breakpoints:** `sm` 40rem/640px · `md` 48rem/768px · `lg` 64rem/1024px · `xl` 80rem/1280px · `2xl` 96rem/1536px. Mobile-first: unprefixed = all sizes, `md:` = 768px and up. Max variants: `max-md:`.
- **Font sizes (px / default line-height):** `xs` 12/16 · `sm` 14/20 · `base` 16/24 · `lg` 18/28 · `xl` 20/28 · `2xl` 24/32 · `3xl` 30/36 · `4xl` 36/40 · `5xl` 48/1 · `6xl` 60/1 · `7xl` 72/1 · `8xl` 96/1 · `9xl` 128/1. Shorthand to override line-height: `text-2xl/8`, `text-5xl/none`.
- **Radii:** `xs` 2px · `sm` 4px · `md` 6px · `lg` 8px · `xl` 12px · `2xl` 16px · `3xl` 24px · `full`.
- **Shadows:** `2xs`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl` (sm+ are layered two-part shadows). Inset: `inset-shadow-2xs`/`xs`/`sm`.
- **Fonts:** `--font-sans` (system stack), `--font-serif`, `--font-mono`.
- **Container query sizes:** `@3xs` 16rem → `@7xl` 80rem.

## 4. Breaking changes from v3 — guardrails

These silently break designs (and LLM habits trained on v3). Treat as MUST rules:

1. **Border/divide/outline default color is now `currentColor`** (was `gray-200`). ALWAYS pair `border`/`divide-*` with an explicit color: `border border-gray-200`, `divide-y divide-gray-200`. (A base-layer reset restoring gray-200 is acceptable for migrations, but explicit colors are clearer.)
2. **`ring` is now 1px `currentColor`** (was 3px blue-500). For focus rings, be explicit: `focus-visible:ring-2 focus-visible:ring-blue-500` (or use `outline-*` — see accessibility reference).
3. **Renamed scales** — each shadow/radius/blur name shifted down:
   - v3 `shadow-sm` → v4 `shadow-xs`; v3 `shadow` → v4 `shadow-sm`
   - v3 `rounded-sm` → v4 `rounded-xs`; v3 `rounded` → v4 `rounded-sm`
   - v3 `blur-sm` → `blur-xs`; v3 `blur` → `blur-sm`
   - v3 `outline-none` → v4 `outline-hidden` (suppresses visually but keeps forced-colors outline). v4 `outline-none` = real `outline-style: none` — almost never what you want.
4. **Removed opacity utilities:** `bg-opacity-50` → `bg-black/50`; same for `text-`, `border-`, `ring-`, `placeholder-`.
5. **Renames:** `flex-shrink-*`→`shrink-*`, `flex-grow-*`→`grow-*`, `overflow-ellipsis`→`text-ellipsis`, `decoration-slice`→`box-decoration-slice`.
6. **Variant stacking order is left-to-right:** `dark:hover:bg-…` (v3's right-to-left is gone).
7. **CSS variables in arbitrary values use parens:** `bg-(--brand-color)` not `bg-[--brand-color]`.
8. **`space-y-*`/`space-x-*` selector changed** (now `:not(:last-child)` margin-bottom); prefer flex/grid + `gap-*` for new work anyway.
9. Placeholder text is now `currentColor` at 50% opacity (was gray-400); buttons default `cursor: default`; `size-*` sets both width and height (`size-10` ≡ `w-10 h-10` — prefer it).
10. Deprecated in v4.3: `start-*`/`end-*` positional utilities → use `inset-s-*`/`inset-e-*`.

## 5. Custom utilities and variants

```css
/* Static utility — works with every variant automatically */
@utility scrollbar-hidden {
  &::-webkit-scrollbar { display: none; }
}

/* Functional utility with theme-driven values + default (--default() is v4.3+) */
@utility tab-* {
  tab-size: --value(--tab-size-*, integer, [integer], --default(4));
}

/* Custom variant */
@custom-variant theme-midnight (&:where([data-theme="midnight"] *));

/* Apply an existing variant inside authored CSS */
.card {
  background: var(--color-white);
  @variant dark { background: var(--color-gray-900); }
}
/* v4.3: stacked and compound @variant */
@variant hover:focus { … }
@variant hover, focus { … }

/* Load a legacy JS plugin */
@plugin "@tailwindcss/typography";
```

`@apply` in scoped styles (Vue SFC, CSS modules, Svelte) needs `@reference "../app.css";` at the top of that style block to see the theme.

## 6. Dark mode

Default `dark:` variant follows `prefers-color-scheme` — zero setup, no JS.

**Class-based toggle** (needed for a user-controlled switch) — `darkMode: 'class'` no longer exists; define the variant yourself:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

```js
// toggle + persist + respect system when unset
document.documentElement.classList.toggle(
  "dark",
  localStorage.theme === "dark" ||
    (!("theme" in localStorage) && matchMedia("(prefers-color-scheme: dark)").matches),
);
```

Run that snippet in a blocking `<head>` script to avoid a flash of wrong theme. With semantic tokens (`@theme inline` pattern), most markup needs **zero `dark:` prefixes** — the tokens flip.
Also set `color-scheme` so native form controls/scrollbars match: `<html class="dark scheme-dark">` or `@layer base { :root { color-scheme: light dark; } }`.

## 7. Container queries

Core in v4 (no plugin). Size component internals to their **container**, viewport breakpoints for page layout:

```html
<div class="@container">
  <article class="grid grid-cols-1 @md:grid-cols-2 @xl:grid-cols-3 gap-4">…</article>
</div>

<!-- named containers -->
<aside class="@container/sidebar">
  <nav class="@lg/sidebar:flex-row flex flex-col">…</nav>
</aside>
```

Variants: `@sm:` … `@7xl:`, `@max-md:`, ranges `@sm:@max-md:`, arbitrary `@min-[400px]:`. Container units available in arbitrary values (`w-[50cqw]`). v4.3 adds `@container-size` (and `@container-size/{name}`) enabling block-size/height queries (`cqb`, `cqh`).

## 8. New in v4.1–v4.3

- **v4.1:** `text-shadow-*` utilities; `mask-*` utilities; `overflow-wrap` (`wrap-break-word`); colored `drop-shadow-*`; `input-safe`/`safe` alignment; `details-content` variant; `inverted-colors:` variant; `noscript:` variant; `user-valid:`/`user-invalid:` variants; baseline improvements to `items-baseline-last`.
- **v4.2:** logical-property utilities (`mbs-*`/`mbe-*`/`pbs-*`/`pbe-*` block-start/end margin & padding; `border-bs-*`/`border-be-*`; `inline-*`/`block-*`/`min-inline-*`/`max-block-*` sizing; `inset-s-*`/`inset-e-*`/`inset-bs-*`/`inset-be-*`); `font-features-*` for OpenType features; new neutral palettes **mauve, olive, mist, taupe**; `@tailwindcss/webpack`.
- **v4.3:** first-party **scrollbar** utilities (`scrollbar-auto`/`scrollbar-thin`/`scrollbar-none`, `scrollbar-thumb-*`, `scrollbar-track-*`, `scrollbar-gutter-auto`/`stable`/`both`); **`@container-size`**; `zoom-*`; `tab-*`; stacked/compound `@variant`; `--default()` in functional utilities.

Also since v4.0 and useful in components: `@starting-style` variant (`starting:`) for JS-free enter transitions, `not-*` variant, `in-*` variant, `inert:` variant, `nth-*`, `has-*` / `group-has-*` / `peer-has-*`, `field-sizing-content` for auto-growing textareas, `scheme-light`/`scheme-dark` for `color-scheme`, 3D transforms (`rotate-x-*`, `perspective-*`, `transform-3d`), gradient APIs (`bg-linear-45`, `bg-radial`, `bg-conic`, `/oklch` interpolation modifiers).

## 9. Component extraction philosophy

Utility-first: styles live in markup. When repetition appears:

1. **First choice — template/component reuse:** partials, includes, loops, web components, or framework components. Repetition in a loop body is not duplication.
2. **Second choice — `@utility`** for genuine low-level primitives used everywhere (e.g. a `tap-target` helper).
3. **Last resort — `@apply`.** Adam Wathan (Tailwind's creator) actively discourages `@apply` for component classes: it recreates the premature-abstraction problem utilities exist to solve, hides styles from the markup, and creates naming burden. Legitimate uses: styling HTML you don't control (CMS/Markdown output), tiny global element defaults.

Multi-class strings for repeated components in plain HTML are fine — consistency comes from the design tokens and from copying canonical recipes, not from CSS abstraction.
