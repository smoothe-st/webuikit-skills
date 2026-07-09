---
name: design-system-react
description: Create a complete design system, design guide, style guide, or theme for a React (or Next.js/Remix/Vite+React) application using Tailwind CSS v4 — color palettes and semantic tokens, typography scales, spacing, elevation, dark mode with a useTheme hook, a components/ui primitive library plan, and a WCAG 2.2 AA contrast-audited app.css. Use this whenever the user wants to set up the visual foundation of a React/TSX/JSX project, define brand colors/fonts/tokens, create or update a Tailwind @theme configuration, build a style guide page or Storybook-style token docs, or asks "set up the design" / "make a design system" / "pick colors and fonts" for a React codebase. For plain-HTML sites use design-system-html instead; for building individual React components/pages on an existing system use ui-components-react.
---

# Design System Builder (React + Tailwind v4)

Build the visual foundation of a React app: design tokens in one `app.css`, a design-guide document, the seed of a `components/ui` primitive library, and a working theme toggle. Grounded in *Refactoring UI*, Tailwind CSS v4.3's CSS-first configuration, and WCAG 2.2 AA as a hard requirement.

## Reference files (read as needed)

- `references/design-tokens.md` — **read for every design-system task**: two-layer token model, semantic token set, OKLCH ramp construction, contrast-audit checklist, dark-mode flipping, design-guide outline.
- `references/react-patterns.md` — read when creating the primitive components, `cn()` helper, `useTheme` hook, or file layout.
- `references/tailwind-v4.md` — read when writing any `@theme`/CSS config or unsure about v4.3 syntax/defaults/breaking changes.
- `references/refactoring-ui-principles.md` — read when making aesthetic decisions (personality, color, type, spacing philosophy).
- `assets/starter.css` — the starting point for every new system. Copy it, then customize tokens.

## Workflow

Follow the same six steps as any design system, with React specifics folded in:

### 1. Personality
Decide and state: feel (serious ↔ neutral ↔ playful) via the four levers — font, primary color, `--radius` (0 formal / 0.375–0.5rem neutral / 0.75rem+ playful), copy tone. Never mix square and rounded corners. Extract from existing brand assets when available.

### 2. Palettes
Prefer Tailwind's built-in OKLCH ramps: ONE neutral family (slate/gray/zinc/neutral/stone/mauve/olive/mist/taupe), ONE primary hue, semantic hues (red/amber/green/sky). Custom OKLCH ramps only for genuinely unmatched brand colors (`design-tokens.md` §3). 8–10 shades per hue.

### 3. Tokens + wiring
1. Copy `assets/starter.css` → `src/app.css`; customize semantic tokens for both `:root` and `.dark` (dark from day one; dark ≠ inverted — see `design-tokens.md` §5).
2. Wire the build: Vite → `@tailwindcss/vite` plugin; Next.js → `@tailwindcss/postcss`; import `app.css` once at the entry. No `tailwind.config.js`.
3. Add `src/lib/cn.ts` (clsx + tailwind-merge, or the dependency-free variant) per `react-patterns.md` §2.
4. Theme toggle: blocking `<head>` script + `useTheme` hook (`react-patterns.md` §7). With semantic tokens, components need no `dark:` classes.

### 4. Contrast audit (non-negotiable)
Run `design-tokens.md` §4 against BOTH modes; verify computationally when node/Python is available (convert OKLCH→sRGB — `culori`/`coloraide` — then WCAG ratio), else use known-safe Tailwind pairings (chromatic text ≥600 on white; flip-the-contrast dark-on-bright for amber/yellow/lime/cyan fills). Fix by moving shades. Record results in the design guide.

### 5. Seed the primitive library
Create `components/ui/` with the system's core primitives so every future feature composes them instead of re-deciding styles:
- `button.tsx` — variant map: primary/secondary/ghost/destructive × sm/md/lg, `type="button"` default (`react-patterns.md` §1)
- `text-field.tsx` — label/help/error anatomy with `useId` wiring (`react-patterns.md` §4)
- `card.tsx`, `badge.tsx` as thin token-consuming components
Components consume ONLY semantic utilities (`bg-primary text-primary-foreground`, `text-muted-foreground`, `border-input`, `outline-ring`). Never interpolate class names (`bg-${color}-500` is invisible to the scanner).

### 6. Deliver + prove
Produce `DESIGN-GUIDE.md` per the outline in `design-tokens.md` §7 (personality → color + audit results → typography → spacing/layout → elevation → radius/borders → component standards → accessibility commitments). If asked for a living style guide, build a `/style-guide` route rendering token swatches (light/dark), the type scale, spacing bars, and every primitive in every variant/state. Then build one real page with the system — grayscale hierarchy first, color last.

## Hard rules

- Tailwind **v4.3** CSS-first. NEVER generate `tailwind.config.js` for a new project; NEVER emit `@tailwind base/components/utilities`; entry is `@import "tailwindcss"`. Class-dark-mode needs `@custom-variant dark (&:where(.dark, .dark *));`.
- v4 gotchas: borders/divides need explicit colors (default is `currentColor`), `ring` is 1px, `shadow-sm`/`rounded-sm` shifted one step from v3, `outline-none` ≠ `outline-hidden`.
- Components never reference primitive colors directly — semantic tokens only. Fills always pair with their `-foreground`.
- Never gray text on colored backgrounds (same-hue lighter shade instead); prefer tinted-bg + dark-same-hue-text over white-on-color for non-primary elements; no true black / pure white.
- Focus outline spec, `motion-safe`/`motion-reduce` policy, and ≥24px targets are part of the system — starter.css encodes them; keep them.
- Don't add cva/clsx/tailwind-merge unless the project warrants dependencies — `react-patterns.md` has dependency-free variants.
- For deeper a11y work (audits, ARIA widgets) consult `ui-accessibility-react`; for building features on the finished system, `ui-components-react`.
