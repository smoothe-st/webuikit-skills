# Refactoring UI Principles → Tailwind v4

Distilled from *Refactoring UI* (Adam Wathan & Steve Schoger), mapped to Tailwind CSS v4 utilities.
Apply these principles in order of leverage: **hierarchy → spacing → typography → color → depth → polish**.

## Table of contents

1. [Process: starting from scratch](#1-process-starting-from-scratch)
2. [Hierarchy is everything](#2-hierarchy-is-everything)
3. [Layout and spacing](#3-layout-and-spacing)
4. [Typography](#4-typography)
5. [Color](#5-color)
6. [Depth](#6-depth)
7. [Images](#7-images)
8. [Finishing touches](#8-finishing-touches)

---

## 1. Process: starting from scratch

**Start with a feature, not a layout.** Never begin with the shell (nav, sidebar, logo placement). An app is a collection of features; design one real feature first (e.g. for a flight-booking app: departure field, destination field, dates, search button). Layout decisions become obvious after a few features exist.

**Detail comes later.** Work low-fidelity first. In code, that means block out structure with semantic HTML and spacing utilities before touching color or shadows. **Design in grayscale first**: force spacing, contrast, and size to do the heavy lifting, then add color at the end. A design that works in grayscale gets stronger with color; a design that leans on color from the start is usually hiding weak hierarchy.

**Don't design too much.** Ship the smallest useful version. Don't mock up functionality (attachments, filters, tabs) you aren't ready to build. Work in short design→build cycles.

**Choose a personality** and make it explicit before styling. Personality is determined by four concrete levers:

| Lever | Serious / professional | Neutral | Playful / friendly |
|---|---|---|---|
| Font | serif (`font-serif`) or neutral sans | system sans (`font-sans`) | rounded sans |
| Color | blue = safe/familiar; gold = sophisticated | grays + one restrained accent | pink/teal/bright hues |
| Border radius | `rounded-none` | `rounded-sm`/`rounded-md` | `rounded-xl`+, `rounded-full` pills |
| Language | formal, impersonal copy | plain | casual, contraction-heavy copy |

**Consistency rule:** never mix square and rounded corners in the same interface. Pick one radius scale position for each component category and hold it everywhere.

**Limit your choices — systematize everything.** Define constrained scales in advance for: font size, font weight, line height, color, margin, padding, width, height, box shadows, border radius, border width, opacity. Tailwind's default theme IS such a system — the book's recommended scales are what Tailwind ships. Decide by process of elimination: guess a value, compare against neighbors on the scale, keep the winner. Two adjacent scale values should differ by ≥ ~25% at the small end, so a linear "everything is a multiple of 4" rule is not itself a system.

---

## 2. Hierarchy is everything

Visual hierarchy — how important elements *appear* relative to one another — is the single biggest factor in making something look designed. When everything competes for attention, the result is noise.

**Size isn't everything.** Don't create hierarchy with font size alone (primary too big, secondary too small). Use the three levers together:

- **Size** — `text-sm` … `text-xl`
- **Weight** — two weights suffice for UI: normal (`font-normal`/`font-medium`, 400–500) for most text, heavier (`font-semibold`/`font-bold`, 600–700) for emphasis. **Never use weights under 400 for UI text** — de-emphasize with a lighter color or smaller size instead, not `font-light`.
- **Color** — stick to two or three text colors:
  - Dark for primary content (e.g. `text-gray-900`)
  - Medium gray for secondary (e.g. `text-gray-600`)
  - Lighter gray for tertiary (e.g. `text-gray-400`) — decorative/tertiary only; verify 4.5:1 contrast for anything that must be read

**Don't use gray text on colored backgrounds.** Gray-on-white works because of *reduced contrast*, not because gray is special. On a colored background, gray (or white at reduced opacity) looks dull, washed out, or disabled — and opacity lets the background bleed through. Instead **hand-pick a color with the same hue as the background, adjusting saturation and lightness**. Tailwind: on `bg-blue-600`, use `text-blue-200` for secondary text, not `text-gray-300` or `text-white/60`.

**Emphasize by de-emphasizing.** If a primary element won't stand out, mute its competitors instead of amplifying it. Soften inactive nav items rather than decorating the active one; remove a sidebar's background color so the main content owns the page.

**Labels are a last resort.** Don't render data as `label: value` rows — it flattens hierarchy.
- Format often speaks for itself: `jane@example.com`, `(555) 765-4321`, `$19.99`.
- Combine label and value: "12 left in stock", "3 bedrooms" — not "In stock: 12".
- When a label is needed (scannable dashboards), treat it as *supporting* content: smaller, lighter color (`text-xs text-gray-500`), with the value emphasized.
- Exception: on spec/reference pages where users scan for the *label* ("Depth"), emphasize the label slightly and keep the value readable.

**Separate visual hierarchy from document hierarchy.** An `h1` doesn't need to be huge. In app UIs, section titles usually act like labels — make them small (`text-sm font-medium text-gray-500`), or visually hide them entirely (`sr-only`) when the content speaks for itself. Pick elements for semantics; style them for hierarchy.

**Balance weight and contrast.** Bold text feels emphasized because it covers more surface area. Solid icons are "heavy" the same way — next to text they shout. You can't lighten an icon's weight, so lower its contrast instead (`text-gray-400` icon beside `text-gray-700` text). Inversely, when a low-contrast element (a 1px border) is too subtle but darkening looks harsh, add weight instead: `border-2` with the soft color.

**Semantics are secondary (button hierarchy).** Every page has roughly one primary action, a few secondary, and some tertiary:

- **Primary** — obvious: solid, high-contrast fill. `bg-primary text-primary-foreground` (or `bg-blue-600 text-white`).
- **Secondary** — clear but not prominent: outline or subtle fill. `border border-input bg-transparent` or `bg-gray-100 text-gray-900`.
- **Tertiary** — discoverable, unobtrusive: styled like links. `text-gray-600 hover:text-gray-900 underline-offset-4 hover:underline`.

**Destructive ≠ big red button.** If deleting isn't the page's primary action, give it secondary/tertiary treatment (e.g. red *text* link). Save the solid red primary treatment for the confirmation step, where destruction *is* the primary action.

---

## 3. Layout and spacing

**Start with too much white space, then remove.** White space should be removed to a good design, not added to a bad one. If you only add space until things stop looking cramped, you land at the minimum. Dense UIs (dashboards) are legitimate — but density must be a deliberate decision, not the default.

**The spacing scale.** The book's recommended scale is exactly Tailwind's spacing scale (base 16px = `4`; values pack tightly at the small end and spread out at the large end):

| px | 4 | 8 | 12 | 16 | 24 | 32 | 48 | 64 | 96 | 128 | 192 | 256 | 384 | 512 | 640 | 768 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tailwind | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 16 | 24 | 32 | 48 | 64 | 96 | (arbitrary) | | |

Stick to scale values (`p-4`, `gap-6`, `mt-12`). Tailwind v4 accepts any number (`p-17`), but arbitrary steps defeat the system — reach off-scale only with cause.

**You don't have to fill the whole screen.** If content needs 600px, use 600px (`max-w-xl mx-auto`). Constrain line-length-sensitive content even when the shell is wide. If a narrow layout feels unbalanced in a wide canvas, split into columns (form + supporting text) rather than widening the form. Design mobile-first at ~400px, then expand — you'll change less than you think.

**Grids are overrated.** Percentage-based widths for everything is a trap:
- Sidebars deserve **fixed widths** optimized for their content (`w-64 shrink-0`), with the main area flexing (`flex-1`).
- Don't shrink an element until you need to: give components `max-w-*` and let them shrink only when the viewport forces it — not fluid percentages that make a card *narrower on large screens than medium ones*.

**Relative sizing doesn't scale.** Don't encode "headline = 2.5× body" in `em` and expect it to survive breakpoints. Large elements must shrink *faster* than small ones on small screens (45px desktop headline → 24px mobile, while body 18px → 14px). Same within components: a large button wants disproportionately generous padding, a small button disproportionately tight padding — size button variants independently (`px-2.5 py-1.5 text-sm` / `px-4 py-2 text-base` / `px-6 py-3 text-lg`), don't scale one design.

**Avoid ambiguous spacing.** Space *within* a group must be visibly smaller than space *between* groups — this is the #1 cause of "hard to parse" layouts. Label + input: `space-y-1.5` inside the pair, `space-y-6` between form groups. Headings: more space above than below (`mt-12 mb-4`). List items: spacing between items must exceed the line-height inside an item. Applies horizontally too (icon-text pairs in a row of actions).

---

## 4. Typography

**Establish a type scale — hand-crafted beats modular.** Modular ratio scales (1.25×, 1.333×…) yield fractional pixels and missing middle sizes. The book's hand-picked scale is Tailwind's:

| px | 12 | 14 | 16 | 18 | 20 | 24 | 30 | 36 | 48 | 60 | 72 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Tailwind | text-xs | text-sm | text-base | text-lg | text-xl | text-2xl | text-3xl | text-4xl | text-5xl | text-6xl | text-7xl |

Use `rem`-based sizes (Tailwind's defaults), **never `em` for font-size** — nested `em` compounds and silently produces off-scale values.

**Use good fonts.**
- Safest: a neutral sans — the system stack (`font-sans`) is always defensible.
- Heuristic: prefer families with **5+ weights (10+ styles)** — a proxy for craftsmanship.
- Fonts have intended sizes: headline faces (tight spacing, short x-height) fail at small sizes; UI text needs taller x-heights and wider spacing. Never use condensed/short-x-height faces for body UI text.
- Limit to ~2 families per project.

**Line length: 45–75 characters.** Tailwind: `max-w-prose` (65ch) or `max-w-[65ch]`. Keep paragraph measure constrained even when surrounding content (images, tables) is wider.

**Baseline, not center.** When mixing font sizes on one line (card title + small action link), align to baseline: `flex items-baseline`, not `items-center`.

**Line-height is proportional — inversely to font size, directly to line length.**
- Small/body text: 1.5+ (`leading-normal`, `leading-relaxed`)
- Wide columns: up to 2 (`leading-loose`)
- Large headlines: 1–1.1 (`leading-none`, `leading-tight`)
- Tailwind v4 `text-*` utilities ship correct default line-heights; override with `text-5xl/none` syntax when needed.

**Not every link needs a color.** In link-dense UIs, emphasize links with weight or a darker shade (`font-medium text-gray-900`) instead of loud blue+underline. Ancillary links may reveal affordance only on hover (`hover:underline`) — but body-copy links surrounded by plain text still need a non-color signal (underline) for accessibility.

**Align with readability in mind.**
- Left-align nearly everything (in LTR languages). Never center text longer than 2–3 lines — shorten the copy or left-align.
- **Right-align numbers in tables** (`text-right tabular-nums`) so decimals line up.
- If you justify (`text-justify`), always hyphenate (`hyphens-auto`).

**Letter-spacing.** Trust the typeface designer by default. Two exceptions:
- Tighten large headlines: `tracking-tight` (especially with legibility-optimized faces like Open Sans used large).
- **Widen all-caps text**: `uppercase tracking-wide text-xs font-medium` — caps lack ascender/descender variety and need the help. Never letter-space a headline face into a body face; it doesn't work in reverse.

---

## 5. Color

**Think in HSL/OKLCH, not hex.** Perceptual components (hue, saturation/chroma, lightness) make relationships between colors visible in code. Tailwind v4's palette is OKLCH (perceptually uniform lightness — even better than HSL for building shades). Browsers understand both; prefer OKLCH for new tokens.

**You need more colors than you think.** Five hex codes is a logo palette, not a UI palette. A real UI needs:
- **Grays: 8–10 shades** — text, backgrounds, panels, borders; most of the UI is gray. Never true black (`#000` looks unnatural) — start near-black and step to white.
- **Primary: 1–2 hues × 5–10 shades** — ultra-light shades tint alert/badge backgrounds; dark shades work as text.
- **Accents/semantic: a few hues × multiple shades** — red (destructive), yellow (warning), green (positive), plus categorical accents for charts/tags/calendars. A complex UI legitimately uses up to ten hues with 5–10 shades each. Tailwind's default 22-hue × 11-step palette covers this; **choose a subset, don't invent colors ad hoc**.

**Define shades up front.** Never generate shades on the fly with `lighten()`/opacity tweaks — that's how you get 35 nearly-identical blues. Process (maps to Tailwind's 50–950 convention):
1. Pick the **base** (≈500/600): "would it work as a button background?"
2. Pick the **edges**: darkest (≈900, works as text on light tint) and lightest (≈50, works as tinted background) — an alert component exercises both.
3. Fill gaps by bisection: pick 700 and 300 as perceptual midpoints, then 800/600/400/200.
Trust your eyes over the math, but stop adding shades once defined.

**Don't let lightness kill your saturation.** Saturation reads weakest near 0%/100% lightness — increase saturation (chroma) as shades move away from mid-lightness or they wash out.

**Perceived brightness & hue rotation.** Hues differ in inherent brightness (yellow ≫ blue at equal L). To lighten a color without desaturating toward white, rotate hue toward the nearest bright hue (60° yellow, 180° cyan, 300° magenta); to darken, rotate toward 0° red, 120° green, 240° blue. Keep rotation ≤ 20–30° or it reads as a different color. Classic use: dark yellows rotate toward orange to stay warm instead of going muddy brown.

**Grays don't have to be gray.** Saturate grays slightly blue for a cool feel (Tailwind `slate`), or toward yellow/orange for warmth (`stone`); `gray`/`zinc`/`neutral` sit between, and v4.2 adds `mauve`, `olive`, `mist`, `taupe`. Pick ONE neutral family per project. Boost saturation on the extreme shades to keep temperature consistent.

**Accessible doesn't have to mean ugly.**
- WCAG floors: **4.5:1** for normal text, **3:1** for large text (≥24px, or ≥18.66px bold). Treat these as hard requirements, not suggestions.
- **Flip the contrast:** white-on-color needs a *dark* background, which screams for attention. For non-primary elements, invert: dark colored text on a light tint of the same hue (`bg-blue-50 text-blue-800` instead of `bg-blue-600 text-white`). Quieter AND higher contrast.
- **Rotate the hue for colored-on-colored:** secondary text on a dark colored panel can gain contrast by rotating toward a brighter hue (cyan/magenta/yellow) instead of creeping toward white.

**Don't rely on color alone.** Colorblind users can't split red/green. Pair color with an icon, text, or shape (trend arrows next to red/green deltas). For multi-series charts, vary *lightness*, not just hue. Color supports what the design already says; it is never the only channel. (This is also WCAG 1.4.1.)

---

## 6. Depth

**Emulate a light source — light comes from above.** Raised elements: lighter top edge (inset highlight: `shadow-[inset_0_1px_0_rgb(255_255_255/0.15)]` or a hand-picked lighter top border — not semi-transparent white, which desaturates) + small dark shadow *below* (`shadow-sm`). Inset elements (wells, inputs, checkboxes): dark inner shadow at top (`shadow-inner`/`inset-shadow-2xs`) + lighter bottom edge. Keep blur tight for these edge shadows. Don't chase photorealism — small doses.

**Use shadows to convey elevation.** Shadow size = virtual z-position = attention. System of ~5:
- `shadow-xs`/`shadow-sm` — buttons, slightly raised cards
- `shadow-md` — dropdowns, popovers
- `shadow-lg`/`shadow-xl` — modals, dialogs (closest to user)
Don't decide "which shadow looks nice"; decide *where the element sits on the z-axis* and assign accordingly. Interaction: raise on drag (`shadow-lg` while dragging), press-in on click (`active:shadow-none`).

**Shadows can have two parts.** The polished look layers: (1) larger, softer shadow with vertical offset — direct light; (2) tighter, darker, less-offset shadow — ambient occlusion under the element. The second shadow should fade as elevation rises (invisible at modal height). Tailwind v4 default `shadow-*` values already combine two layers; custom: `shadow-[0_4px_6px_rgb(0_0_0/0.07),0_1px_3px_rgb(0_0_0/0.1)]`.

**Even flat designs have depth.** Lighter = closer, darker = further (`bg-gray-50` card on `bg-gray-100` page feels raised; darker well feels inset). Solid offset shadows with zero blur (`shadow-[0_4px_0_rgb(0_0_0)]`) keep the flat aesthetic.

**Overlap elements to create layers.** Pull a card across a background transition (`-mt-16`), make an element taller than its parent (`-my-4`), overlap avatars (`-space-x-2`). Overlapping images need an "invisible border" ring in the background color (`ring-4 ring-white`) to prevent clashing.

---

## 7. Images

**Use good photos.** Professional or high-quality stock (e.g. Unsplash). Never design around placeholders expecting phone snapshots to slot in later.

**Text over images needs consistent contrast.** Photos are dynamic — text fails somewhere. Fixes (combine as needed):
- Overlay/scrim: `<div class="absolute inset-0 bg-black/50">` (black for light text, white for dark text), or a directional gradient scrim under the text region.
- Lower the image contrast itself (adjust brightness to compensate).
- Colorize: desaturate + multiply a brand color.
- Text shadow as subtle glow: large blur, zero offset — `[text-shadow:0_0_24px_rgb(0_0_0/0.6)]` or v4.1 `text-shadow-*`.

**Everything has an intended size.**
- Don't scale 16–24px icons up 3–4× — they get chunky and amateur. Fill large slots by enclosing the icon at near-intended size in a shape: `flex size-12 items-center justify-center rounded-lg bg-primary/10` with a `size-6` icon.
- Don't scale icons *down* either (favicons: redraw simplified).
- Don't shrink full screenshots to 30% — 16px app text becomes unreadable 4px mush. Screenshot a smaller viewport, crop a portion, or draw a simplified UI illustration.

**Beware user-uploaded content.**
- Lock shape and size: fixed-ratio containers with `object-cover` (`aspect-square w-full object-cover`), never intrinsic ratios that break the grid.
- Prevent background bleed: subtle inner ring instead of a border — `ring-1 ring-inset ring-black/10` (borders clash with photo colors; nobody notices the ring).

---

## 8. Finishing touches

**Supercharge the defaults.** Replace list bullets with icons (checkmarks, arrows, padlocks for security features); promote testimonial quotes into large colored quote marks; style links with custom thick/partially-overlapping underlines; use brand-colored custom checkboxes/radios (`accent-primary` at minimum).

**Add color with accent borders.** A flat colored rectangle adds "designed" feel with zero graphic-design skill: top of a card (`border-t-4 border-primary`), left edge of an alert (`border-l-4 border-yellow-400`), under a headline (short `h-1 w-12 bg-primary rounded`), active nav item (`border-b-2 border-primary`), top of the entire layout.

**Decorate your backgrounds.** Break monotony: alternate section background colors (or a subtle ≤30° two-hue gradient); low-contrast repeating patterns (keep contrast very low; can repeat along one edge only); a single geometric shape or illustration anchored to a corner. Never let decoration compete with content.

**Don't overlook empty states.** The empty state is the first thing a new user sees — treat it as a feature: illustration or icon, one sentence of explanation, and an emphasized primary CTA. Hide supporting chrome (tabs, filters, search) that does nothing until content exists.

**Use fewer borders.** Borders everywhere = busy and cluttered. To separate elements, prefer in order:
1. **Box shadow** — outlines like a border, subtler (`shadow-sm ring-1 ring-black/5`)
2. **Different background colors** — adjacent surfaces distinguish themselves (`bg-white` vs `bg-gray-50`); if you have both a border and distinct backgrounds, try deleting the border
3. **Extra spacing** — separation by distance, no new UI at all
Reserve visible borders for where shadows/spacing genuinely fail (dense tables, form inputs).

**Think outside the box.** A dropdown can be a multi-column panel with icons and supporting text; a table can merge related columns into cells with hierarchy (name over email, avatar beside) and colored badges; radio buttons for important choices can be selectable cards (`has-checked:border-primary has-checked:bg-primary/5`). Question component conventions.

**Leveling up.** Study designs you admire and hunt for decisions you wouldn't have made (inverted datepicker backgrounds, buttons inside inputs, two-tone headlines). Rebuild favorite interfaces without dev tools to discover the details — tight heading line-height, letter-spaced caps, layered shadows — firsthand.
