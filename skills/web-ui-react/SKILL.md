---
name: web-ui-react
description: Entry point for any web UI/design work in React + Tailwind CSS v4 — routes to the right specialized skill and carries the core design philosophy (Refactoring UI principles, WCAG 2.2 AA, Tailwind v4.3 correctness) for .jsx/.tsx codebases (Vite, Next.js, Remix). Use this whenever the user wants to build, design, style, theme, polish, or audit any React interface and it's not yet clear whether the job is a design system, a component/page, or an accessibility task — including vague requests like "build me an app UI", "make this component pretty", "modernize this dashboard", or "help with my React frontend". For plain-HTML sites use web-ui-html instead.
---

# Web UI (React + Tailwind v4) — Router

One coherent system for building React interfaces that look designed and pass WCAG 2.2 AA. This skill decides which specialist to use and holds the non-negotiables that apply to ALL of them.

## Route the task

| The user wants… | Use skill |
|---|---|
| App-wide visual foundation: tokens, palette, fonts, theme, dark mode + useTheme, components/ui primitives, style guide | **design-system-react** |
| A component or page built/styled/polished/reviewed: dashboard, form, card, table, nav, landing page, "make it look better" | **ui-components-react** |
| Accessibility: audit, WCAG/508/ADA, contrast, keyboard/focus problems, screen readers — or ANY interactive widget (modal, tabs, menu, tooltip, combobox) | **ui-accessibility-react** |

Compound tasks compose: **system → components/pages → a11y verification**. "Build me a SaaS app UI" = design-system-react (tokens + primitives) then ui-components-react (features), with the a11y checklist as the exit gate. Small self-contained tweaks: apply the rules below directly.

## Core philosophy (applies everywhere)

1. **Hierarchy is everything.** Start with a feature, not the shell; grayscale first — spacing/size/weight create the design, color confirms it. Emphasize by de-emphasizing.
2. **Systematize everything.** Tailwind's default scales ARE the Refactoring UI scales; semantic tokens (`bg-primary text-primary-foreground`, `text-muted-foreground`) over raw hues; the component IS the abstraction — variant maps, not `@apply`, not interpolated class strings (`bg-${x}-500` generates nothing).
3. **Accessibility is a build-quality bar.** 4.5:1 / 3:1 contrast, visible focus, 24px targets, semantic JSX, keyboard everything, focus managed across dialogs and route changes, permanent live regions, `motion-safe`. Flip the contrast rather than strip color.
4. **Tailwind v4.3, CSS-first.** `@import "tailwindcss"` + `@theme` in one `app.css`; no `tailwind.config.js`, explicit border colors, v4 scale names, `@custom-variant dark` for class dark mode, `@tailwindcss/vite` or `@tailwindcss/postcss` wiring.
5. **Fewer borders, honest depth.** Shadows/background shifts/spacing before borders; shadow = z-position (button xs → card sm → dropdown md → modal lg/xl).
6. **Every state exists.** Hover, focus-visible, active, disabled, loading, empty, error, overflow, dark, reduced-motion.

## Universal never-list

- Never gray text or reduced-opacity white on colored backgrounds (same-hue shade instead)
- Never color as the only carrier of meaning
- Never `outline-none` without a visible focus replacement
- Never placeholder-as-label; never clickable `div`s; never missing `type` on form buttons
- Never font weights < 400 for UI text; never `em` font sizes; never center >3 lines of text
- Never mix square and rounded corners; never true-black backgrounds or pure-white body text
- Never interpolate Tailwind class fragments; never `@apply` for components
- Never conditionally mount live regions; never array-index keys on reorderable lists
