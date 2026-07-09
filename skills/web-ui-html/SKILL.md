---
name: web-ui-html
description: Entry point for any web UI/design work in plain HTML + Tailwind CSS v4 — routes to the right specialized skill and carries the core design philosophy (Refactoring UI principles, WCAG 2.2 AA, Tailwind v4.3 correctness). Use this whenever the user wants to build, design, style, theme, polish, or audit any HTML/Tailwind website or interface and it's not yet clear whether the job is a design system, a page/component, or an accessibility task — including vague requests like "build me a site", "make this pretty", "modernize this page", or "help with my frontend". For React/JSX projects use web-ui-react instead.
---

# Web UI (HTML + Tailwind v4) — Router

One coherent system for building HTML/Tailwind interfaces that look designed and pass WCAG 2.2 AA. This skill decides which specialist to use and holds the non-negotiables that apply to ALL of them.

## Route the task

| The user wants… | Use skill |
|---|---|
| A new site's visual foundation: tokens, palette, fonts, theme, dark mode, style guide, "set up the design", brand → CSS | **design-system-html** |
| A page, section, or component built/styled/polished/reviewed: landing page, dashboard, form, card, table, nav, hero, "make it look better" | **ui-components-html** |
| Accessibility: audit, WCAG/508/ADA compliance, contrast, keyboard/focus problems, screen readers — or ANY interactive widget (modal, tabs, menu, tooltip, combobox) | **ui-accessibility-html** |

Compound tasks compose in that order: **system → pages/components → a11y verification**. "Build me a marketing site" = design-system-html (tokens + guide) then ui-components-html (pages), with the a11y checklist as the exit gate. When a task is small and self-contained (one button tweak), skip ceremony and apply the rules below directly.

## Core philosophy (applies everywhere)

1. **Hierarchy is everything.** Start with a feature, not the shell; design in grayscale first — spacing, size, and weight create the design; color confirms it. Emphasize by de-emphasizing.
2. **Systematize everything.** Tailwind's default scales ARE the Refactoring UI scales — spacing steps 1/2/3/4/6/8/12/16/24/32, type steps text-xs…text-7xl, ~5 shadows, 8–10 shades per hue. Choose from the scale; don't hand-tune pixels.
3. **Accessibility is a build-quality bar, not a feature.** 4.5:1 text / 3:1 UI contrast, visible focus, 24px targets, semantic HTML, keyboard everything, `motion-safe`. "Accessible doesn't have to mean ugly" — flip the contrast (dark text on light tint) instead of stripping color.
4. **Tailwind v4.3, CSS-first.** `@import "tailwindcss"` + `@theme`; no `tailwind.config.js`, no `@tailwind` directives, explicit border colors (v4 defaults to `currentColor`), v4 scale names (`shadow-sm` = v3 `shadow`), `outline-hidden` ≠ `outline-none`, class-dark-mode via `@custom-variant dark`.
5. **Fewer borders, honest depth.** Separate with shadows, background shifts, or spacing before borders; shadows express z-position (button xs → card sm → dropdown md → modal lg/xl).
6. **Every state exists.** Hover, focus-visible, active, disabled, loading, empty, error, overflow, dark, reduced-motion — a component without them is unfinished.

## Universal never-list

- Never gray text or reduced-opacity white on colored backgrounds (same-hue shade instead)
- Never color as the only carrier of meaning
- Never `outline-none` without a visible focus replacement
- Never placeholder-as-label; never clickable `div`s
- Never font weights < 400 for UI text; never center >3 lines of text; never `em` font sizes
- Never mix square and rounded corners; never true-black backgrounds or pure-white body text
- Never scale small icons up to fill big spaces (enclose in a shape); never let user images set their own aspect ratio
- Never `@apply` to build component classes
