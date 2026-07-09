# WCAG 2.2 Level AA for UI Construction

The complete set of Level A + AA success criteria that visual UI work can pass or fail, with exact thresholds and Tailwind v4 techniques. WCAG 2.2 (W3C Recommendation, Oct 2023) has 86 criteria total — 31 A + 24 AA apply to conformance; 4.1.1 Parsing was removed. Criteria that are purely content/authoring concerns (captions, audio) are omitted here; everything below is buildable.

## Table of contents

1. [Contrast and color](#1-contrast-and-color)
2. [Text and reflow](#2-text-and-reflow)
3. [Keyboard and focus](#3-keyboard-and-focus)
4. [Pointer targets and gestures (new in 2.2)](#4-pointer-targets-and-gestures)
5. [Structure and semantics](#5-structure-and-semantics)
6. [Forms and input](#6-forms-and-input)
7. [Motion, animation, and preferences](#7-motion-animation-and-preferences)
8. [Media queries / user preference variants](#8-user-preference-variants)
9. [Testing workflow](#9-testing-workflow)

---

## 1. Contrast and color

**1.4.3 Contrast (Minimum) — AA.** Text and images of text: **≥ 4.5:1** against background. **Large text** (≥ 24px, or ≥ ~18.66px bold): **≥ 3:1**. Exempt: disabled controls, decorative text, logos.
- Tailwind ramp heuristics on white: chromatic text needs the 600 step or darker; `gray-500` ≈ 4.6:1 (borderline — prefer 600 for anything that must be read); `gray-400` FAILS for text.
- Placeholder text counts as text if it conveys required info — don't use placeholders as labels (see §6); style visible placeholders ≥ 4.5:1 (`placeholder:text-gray-500` on white) or treat as decorative hinting only.
- Text over images: contrast must hold over EVERY region the text can occupy → scrim/overlay required (`bg-black/50` overlay, gradient scrim, or reduced-contrast image).
- Gradients/hover states count: verify the worst point and every state (hover/active/focus/visited).

**1.4.11 Non-text Contrast — AA.** **≥ 3:1** against adjacent colors for (a) visual info identifying UI components and their states (input borders, focus indicators, checkbox boundaries, toggle states) and (b) parts of graphics required to understand content (chart lines, icon-only meaning).
- Form input borders: `gray-300` on white ≈ 1.5:1 — fails IF the border is the only thing identifying the field. Fix: darker border (`gray-500`≈), or a distinct background fill (`bg-gray-50`… then the boundary isn't the sole identifier), or persistent label+layout cues. The starter tokens use a dedicated `--input` value — set it with this in mind.
- Focus ring vs adjacent colors: ≥ 3:1 (see §3).
- Disabled controls are exempt.

**1.4.1 Use of Color — A.** Color is never the ONLY visual means of conveying information, indicating an action, prompting a response, or distinguishing an element.
- Error states: icon + message, not just a red border. Trends: arrows, not just red/green. Chart series: vary lightness/pattern/direct-label, not hue alone. Links inside body copy: underline (or another non-color cue), not color alone.
- Required-field indication: text or symbol with an accessible name, not red-only.

## 2. Text and reflow

**1.4.4 Resize Text — AA.** Fully usable at 200% browser zoom. Use `rem`-based sizing (Tailwind default). NEVER pure-viewport-unit font sizes (`text-[4vw]` alone fails — zoom won't scale it); fluid type must mix rem: `text-[clamp(1.5rem,1rem+2vw,3rem)]`.

**1.4.10 Reflow — AA.** No two-dimensional scrolling at **320 CSS px** width (≡ 1280px @ 400% zoom). Mobile-first responsive design passes this by construction; audit fixed-width elements, tables (wrap in `overflow-x-auto` — data tables are the sanctioned exception), and `min-w-*` on containers.

**1.4.12 Text Spacing — AA.** No loss of content/functionality when users override: line-height 1.5×, paragraph spacing 2×, letter-spacing 0.12em, word-spacing 0.16em. In practice: never fixed heights on text containers (`h-12` on a heading → clipping; use `min-h-*` or padding), avoid `overflow-hidden` on prose without care, let containers grow.

**1.3.4 Orientation — AA.** Don't lock portrait/landscape.

## 3. Keyboard and focus

**2.1.1 Keyboard — A / 2.1.2 No Keyboard Trap — A.** All functionality operable via keyboard; focus can always leave. Native elements (`button`, `a`, `input`, `select`, `details`, `dialog`) are keyboard-done-for-you — the strongest argument for semantic HTML. `div onclick` is a defect: no focus, no Enter/Space, invisible to AT.

**2.4.7 Focus Visible — AA.** Keyboard focus indicator must be visible. Plus **focus indicator contrast ≥ 3:1** vs adjacent colors (via 1.4.11).
- NEVER remove focus styles without replacement. `outline-none` (v4: real `outline: none`) without a `focus-visible:` replacement is a hard defect.
- Preferred pattern (starter.css sets it globally):
  ```css
  :focus-visible { outline: 2px solid var(--color-ring); outline-offset: 2px; }
  ```
  or per-element: `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring`.
- `outline` beats `ring` (box-shadow): follows border-radius, visible in forced-colors mode, doesn't collide with decorative shadows. Use `ring` when you need inset/soft/two-layer effects; on busy or colored backgrounds use a two-layer indicator: `focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 focus-visible:ring-offset-background`.
- `focus-visible:` (keyboard-only) for pointer-noisy controls like buttons/links; plain `focus:` is fine for text inputs where focus is always meaningful.

**2.4.11 Focus Not Obscured (Minimum) — AA (new in 2.2).** The focused element must not be ENTIRELY hidden by author content — sticky headers/footers, cookie banners, and toasts are the usual offenders. Fix: `scroll-padding-top` on the scroll container equal to sticky header height (`html { scroll-padding-top: 5rem; }` or `scroll-pt-20`), `scroll-margin` on anchor targets, keep overlays dismissible, and never make toasts cover focusable regions permanently.

**2.4.3 Focus Order — A.** Focus order preserves meaning. DOM order = visual order; beware `order-*`, `flex-row-reverse`, and absolute positioning reordering visually but not in the DOM. Never `tabindex` > 0.

**2.4.1 Bypass Blocks — A.** Skip link before the nav:
```html
<a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-background focus:px-4 focus:py-2 focus:text-foreground focus:outline-2 focus:outline-ring">
  Skip to main content
</a>
…
<main id="main" tabindex="-1">
```
Landmark elements (`header nav main footer aside`) count as complementary technique.

**2.4.13 Focus Appearance — AAA** (not required; best-practice target): indicator ≥ 2px perimeter, ≥ 3:1 change between focused/unfocused. The 2px outline + 2px offset pattern clears it.

## 4. Pointer targets and gestures

**2.5.8 Target Size (Minimum) — AA (new in 2.2).** Pointer targets ≥ **24×24 CSS px**, OR spaced so a 24px circle centered on each target doesn't intersect another target/circle. Exceptions: inline links in sentences, equivalent larger control elsewhere, user-agent defaults, essential presentations.
- Icon buttons: `size-9` (36px) comfortable floor; absolute minimum `size-6` (24px) with spacing. Small visual controls: pad the hit area (`p-2 -m-2`) or the starter `tap-target` utility.
- Dense lists of adjacent controls (icon rows, pagination): ensure `gap` keeps the 24px circles disjoint.
- AAA (2.5.5) is 44×44 — use for primary mobile actions when feasible.

**2.5.7 Dragging Movements — AA (new in 2.2).** Any drag operation (sliders, reorder, kanban) needs a single-pointer non-drag alternative (click-to-place, up/down buttons, menu "move to…"), unless dragging is essential.

**2.5.1 Pointer Gestures — A.** Multipoint/path gestures (pinch, swipe) need single-pointer alternatives. **2.5.2 Pointer Cancellation — A:** trigger on up-event (default for `click` — don't build `mousedown` actions). **2.5.4 Motion Actuation — A:** shake/tilt features need UI alternatives.

Also: hover-revealed content (**1.4.13 — AA**) must be dismissible (Esc), hoverable (pointer can move onto it), and persistent (no timeout). Applies to tooltips and hover menus. Don't make hover the ONLY path to essential functions (touch has no hover).

## 5. Structure and semantics

**1.3.1 Info and Relationships — A.** Structure conveyed visually must be programmatic: real `h1–h6` (one `h1`/page; no skipped levels; style headings small when hierarchy demands — semantics ≠ size), `ul/ol` for lists, `table/th scope` for data tables, `fieldset/legend` for input groups, landmarks (`header nav main aside footer`), `button` vs `a` (a `href` navigates; a `button` acts).
- Visual "labels" replaced by formatting (per Refactoring UI's "labels are a last resort") still need programmatic names where the element is interactive or the table needs headers — use `sr-only` text or `aria-label` to keep semantics while hiding visuals.

**1.1.1 Non-text Content — A.** Every `img` has `alt` (empty `alt=""` for decorative). Icon-only buttons: `aria-label` or `sr-only` text, and `aria-hidden="true"` + `focusable="false"` on the SVG. Inline meaningful SVG: `role="img"` + `<title>`.

**2.4.2 Page Titled — A**, **3.1.1 Language of Page — A** (`<html lang="en">`), **2.4.6 Headings and Labels — AA** (descriptive), **2.4.4 Link Purpose — A** (no naked "click here"; card patterns: one real link, stretch with pseudo-element `after:absolute after:inset-0`, don't nest interactive elements), **3.2.3 Consistent Navigation — AA** / **3.2.4 Consistent Identification — AA** (same order/labels across pages), **3.2.6 Consistent Help — A (new in 2.2)**: help mechanisms (contact link, chat) appear in the same relative order on every page.

**4.1.2 Name, Role, Value — A.** Custom widgets expose role/name/state via ARIA (see aria-patterns reference). **4.1.3 Status Messages — AA.** Status changes announce without focus: `role="status"` (polite: saves, toasts, results counts), `role="alert"` (assertive: errors). The live region container must exist in the DOM BEFORE content is injected.

## 6. Forms and input

**3.3.2 Labels or Instructions — A / 1.3.1.** Every input has a visible, programmatically associated label: `<label for>` + `id`. Placeholder is NEVER the label (vanishes on input, low contrast, breaks autofill review). Top-aligned labels scan best.

**1.3.5 Identify Input Purpose — AA.** User-data fields get `autocomplete`: `name`, `email`, `tel`, `street-address`, `postal-code`, `current-password`, `new-password`, `one-time-code`, …

**3.3.1 Error Identification — A / 3.3.3 Error Suggestion — AA.** Errors identified in TEXT (icon + message, not color-only), tied to the field: `aria-invalid="true"` + `aria-describedby="field-error"`; suggest fixes ("Password must be at least 12 characters"). Validate on blur/submit, not per-keystroke; move focus to the first error or an error summary on failed submit.

**3.3.4 Error Prevention (Legal/Financial/Data) — AA.** Submissions are reversible, checked, or confirmable.

**3.3.7 Redundant Entry — A (new in 2.2).** Don't force re-entering info already provided in the same process (auto-populate, or offer a "same as shipping" style selection). Exceptions: security (password re-entry), expired info.

**3.3.8 Accessible Authentication (Minimum) — AA (new in 2.2).** No cognitive function test (memorize/transcribe) without an alternative: never block paste in password fields, support password managers (correct `autocomplete`), offer non-puzzle paths (email link, passkeys, OAuth). Object-recognition CAPTCHAs are permitted at AA (not AAA) — but prefer alternatives.

**2.2.1 Timing Adjustable — A.** Session/interaction timeouts: warn, allow extend 10×, or make ≥ 20h.

## 7. Motion, animation, and preferences

**2.2.2 Pause, Stop, Hide — A.** Auto-moving/updating content lasting > 5s (carousels, tickers, auto-playing video) needs pause/stop/hide controls.
**2.3.1 Three Flashes — A.** Nothing flashes > 3×/second.
**Reduced motion (best practice + supports 2.3.3-AAA):** gate non-essential animation:
- `motion-safe:transition-transform motion-safe:duration-200 motion-safe:hover:-translate-y-0.5`
- or provide a calm fallback: `motion-reduce:transition-none motion-reduce:animate-none`
- Skeletons/spinners: `motion-safe:animate-pulse` with static fallback styling.
Prefer opacity/transform animations; avoid large parallax and scroll-jacking entirely.

## 8. User preference variants

| Preference | Tailwind variant | Use |
|---|---|---|
| `prefers-reduced-motion` | `motion-safe:` / `motion-reduce:` | gate all decorative animation |
| `prefers-color-scheme` | `dark:` (media strategy) | theme |
| `prefers-contrast: more` | `contrast-more:` | strengthen borders/text: `contrast-more:border-gray-600 contrast-more:text-gray-900` on subtle elements |
| Forced colors (Windows HCM) | `forced-colors:` | system replaces colors; ensure state isn't color-only; `outline`-based focus survives; `forced-color-adjust-none` only for color-meaningful widgets (swatches) |
| `prefers-reduced-transparency` | (custom variant) | reduce glass/blur effects |

## 9. Testing workflow

1. **Automated:** axe-core / Lighthouse accessibility pass (catches ~30–40%: contrast, names, ARIA validity, labels).
2. **Keyboard-only sweep:** Tab through every page — everything reachable? visible focus at all times? no traps? logical order? Esc closes overlays? skip link works? focused element never fully hidden under sticky chrome?
3. **Zoom:** 200% (text intact) and 400%/320px width (no 2-D scroll, nothing clipped).
4. **Contrast audit:** every token pair (design-tokens.md §4) in both modes — browser DevTools contrast checker or WebAIM; convert OKLCH → sRGB before measuring (OKLCH L is not WCAG contrast).
5. **Preference states:** reduced motion, forced colors, dark mode.
6. **Screen reader spot-check:** landmark navigation, form completion, one custom widget interaction (NVDA+Firefox or VoiceOver+Safari).
7. **Target-size pass:** anything visually < 24px gets padding/`tap-target` or spacing exemption verified.
