# Component Recipes — HTML + Tailwind v4

Canonical, accessible recipes using the semantic tokens from `starter.css` (`bg-background`, `text-foreground`, `bg-primary`, `text-muted-foreground`, `border-border`, `border-input`, `outline-ring`, …). Every recipe already encodes the Refactoring UI hierarchy rules and WCAG 2.2 AA requirements — adapt spacing/personality, keep the semantics and states.

If a project doesn't use semantic tokens, substitute primitives consistently (`bg-background`→`bg-white dark:bg-gray-950`, `text-muted-foreground`→`text-gray-600 dark:text-gray-400`, `border-border`→`border-gray-200 dark:border-white/10`, etc.).

## Table of contents

1. [Buttons](#1-buttons)
2. [Form fields](#2-form-fields)
3. [Cards](#3-cards)
4. [Badges and pills](#4-badges)
5. [Alerts and callouts](#5-alerts)
6. [Navigation: header, sidebar, breadcrumb](#6-navigation)
7. [Tables](#7-tables)
8. [Empty states](#8-empty-states)
9. [Loading states](#9-loading-states)
10. [Modals, dropdowns, tooltips, toasts](#10-overlays)
11. [Page scaffolds](#11-page-scaffolds)
12. [Landing-page sections](#12-landing-page-sections)

---

## 1. Buttons

One primary action per view. Hierarchy first, semantics second.

```html
<!-- Primary: solid, high contrast -->
<button type="button"
  class="inline-flex items-center justify-center gap-2 rounded-lg bg-primary px-4 py-2 text-sm font-medium text-primary-foreground shadow-xs
         hover:bg-primary/90 active:bg-primary/95
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring
         disabled:pointer-events-none disabled:opacity-50">
  Save changes
</button>

<!-- Secondary: outline -->
<button type="button"
  class="inline-flex items-center justify-center gap-2 rounded-lg border border-input bg-background px-4 py-2 text-sm font-medium text-foreground shadow-xs
         hover:bg-muted focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring
         disabled:pointer-events-none disabled:opacity-50">
  Preview
</button>

<!-- Secondary alt: soft fill -->
<button type="button" class="… rounded-lg bg-secondary px-4 py-2 text-sm font-medium text-secondary-foreground hover:bg-secondary/80 …">Duplicate</button>

<!-- Tertiary: ghost/link -->
<button type="button"
  class="inline-flex items-center gap-1.5 rounded-lg px-2 py-1.5 text-sm font-medium text-muted-foreground
         hover:text-foreground hover:bg-muted
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring">
  Cancel
</button>

<!-- Destructive, NOT the page's primary action → quiet treatment -->
<button type="button" class="text-sm font-medium text-destructive hover:underline underline-offset-4 …focus-visible…">
  Delete account…
</button>
<!-- Destructive AS primary (confirmation dialog only) -->
<button type="button" class="… bg-destructive text-destructive-foreground hover:bg-destructive/90 …">Delete project</button>

<!-- Icon-only: 24px+ target, sr-only name -->
<button type="button"
  class="inline-flex size-9 items-center justify-center rounded-lg text-muted-foreground hover:bg-muted hover:text-foreground
         focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring">
  <svg aria-hidden="true" class="size-5">…</svg>
  <span class="sr-only">Copy link</span>
</button>
```

**Sizes** — padding scales disproportionately (Refactoring UI): sm `px-3 py-1.5 text-sm rounded-md` · md `px-4 py-2 text-sm rounded-lg` · lg `px-6 py-3 text-base rounded-lg`. Loading state: keep width stable (`disabled` + spinner replacing the icon, `aria-busy="true"` on the form/region, announce via live region if the wait is long).

## 2. Form fields

Anatomy: visible top label → control → help text and/or error. Space within a group < space between groups.

```html
<form class="space-y-6" novalidate>
  <div class="space-y-1.5">
    <label for="email" class="block text-sm font-medium text-foreground">Work email</label>
    <input type="email" id="email" name="email" autocomplete="email" required
           aria-describedby="email-help"
           class="block w-full rounded-lg border border-input bg-background px-3 py-2 text-sm text-foreground
                  placeholder:text-muted-foreground shadow-xs
                  focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring
                  aria-invalid:border-destructive aria-invalid:focus-visible:outline-destructive
                  disabled:cursor-not-allowed disabled:opacity-50" 
           placeholder="you@company.com" />
    <p id="email-help" class="text-sm text-muted-foreground">We'll only use this for receipts.</p>
  </div>

  <!-- Error state: aria-invalid + described-by + icon + text (never color alone) -->
  <div class="space-y-1.5">
    <label for="pw" class="block text-sm font-medium text-foreground">Password</label>
    <input type="password" id="pw" name="password" autocomplete="new-password"
           aria-invalid="true" aria-describedby="pw-error" class="…same input classes…" />
    <p id="pw-error" class="flex items-center gap-1.5 text-sm text-destructive">
      <svg aria-hidden="true" class="size-4 shrink-0">…</svg>
      Password must be at least 12 characters.
    </p>
  </div>

  <!-- Grouped choices: fieldset/legend -->
  <fieldset class="space-y-3">
    <legend class="text-sm font-medium text-foreground">Notification frequency</legend>
    <label class="flex items-start gap-3">
      <input type="radio" name="freq" value="daily" class="mt-0.5 size-4 accent-primary" />
      <span>
        <span class="block text-sm font-medium text-foreground">Daily digest</span>
        <span class="block text-sm text-muted-foreground">One summary email per day.</span>
      </span>
    </label>
    …
  </fieldset>
</form>
```

Rules: label always visible and `for`-associated (placeholder ≠ label); `autocomplete` on all user-data fields (3.3.8: never block paste on passwords); validate on blur/submit; on failed submit, focus the first invalid field; input widths hint expected length (ZIP shorter than address); prefer native controls (`date`, `select`, `range`) before custom.
**Radio cards** (important choices): `<label class="flex … rounded-lg border border-input p-4 has-checked:border-primary has-checked:bg-primary/5 has-focus-visible:outline-2 has-focus-visible:outline-ring"><input type="radio" class="sr-only" …/>…</label>` — keep an explicit checked indicator (dot/check icon), not border-color alone.

## 3. Cards

Separate with shadow or background difference, not borders (or a border alone — not all three).

```html
<div class="rounded-xl bg-card text-card-foreground shadow-sm ring-1 ring-black/5 dark:ring-white/10">
  <div class="p-6">
    <div class="flex items-baseline justify-between gap-4">
      <h3 class="text-base font-semibold">Monthly revenue</h3>
      <a href="/reports" class="text-sm font-medium text-primary hover:underline underline-offset-4">View report</a>
    </div>
    <p class="mt-2 text-3xl font-semibold tracking-tight">$48,210</p>
    <p class="mt-1 flex items-center gap-1 text-sm text-muted-foreground">
      <svg aria-hidden="true" class="size-4 text-success">…arrow-up…</svg>
      <span class="font-medium text-success">12%</span> vs last month  <!-- icon + text, not color alone -->
    </p>
  </div>
</div>
```

Variants: accent border top (`border-t-4 border-primary` — flatten top radius or inset the bar), clickable card = ONE stretched link (`relative` card, `<a class="after:absolute after:after:inset-0 focus-visible:…">` on the title; other controls `relative z-10`; never nest links in links). Media card: `<img class="aspect-video w-full rounded-t-xl object-cover" …>`. Consistent internal padding from the scale (`p-4` dense / `p-6` default).

## 4. Badges

Tinted (flipped-contrast) beats solid for quiet metadata:

```html
<span class="inline-flex items-center gap-1 rounded-full bg-green-50 px-2.5 py-0.5 text-xs font-medium text-green-800
             dark:bg-green-500/15 dark:text-green-300">
  <svg aria-hidden="true" class="size-3">…</svg> Active
</span>
<span class="… bg-amber-50 text-amber-900 dark:bg-amber-400/15 dark:text-amber-300">…Pending</span>
<span class="… bg-red-50 text-red-800 dark:bg-red-500/15 dark:text-red-300">…Failed</span>
<span class="… bg-muted text-muted-foreground">Draft</span>
```

Status meaning must not be color-only when it matters — pair icon or distinct text. Count badges: `rounded-full bg-primary px-2 py-0.5 text-xs font-semibold text-primary-foreground tabular-nums`.

## 5. Alerts

Tinted background + accent edge + icon + title/body hierarchy:

```html
<div class="flex gap-3 rounded-lg border-l-4 border-amber-400 bg-amber-50 p-4 dark:bg-amber-400/10">
  <svg aria-hidden="true" class="size-5 shrink-0 text-amber-500">…</svg>
  <div class="space-y-1">
    <h3 class="text-sm font-semibold text-amber-900 dark:text-amber-200">Payment method expiring</h3>
    <p class="text-sm text-amber-800 dark:text-amber-300/90">Your card ending in 4242 expires next month.
      <a href="/billing" class="font-medium underline underline-offset-4 hover:no-underline">Update it now</a>.
    </p>
  </div>
</div>
```

Same shape with red/green/sky families for error/success/info. `role="alert"` ONLY when injected dynamically for errors; `role="status"` for dynamic non-errors; static markup needs no role.

## 6. Navigation

**Header (app):**
```html
<a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-background focus:px-4 focus:py-2 focus:outline-2 focus:outline-ring">Skip to main content</a>
<header class="sticky top-0 z-40 border-b border-border bg-background/95 backdrop-blur supports-backdrop-filter:bg-background/80">
  <nav aria-label="Primary" class="mx-auto flex h-14 max-w-7xl items-center gap-6 px-4 sm:px-6">
    <a href="/" class="flex items-center gap-2 font-semibold">…logo…</a>
    <ul class="hidden items-center gap-1 md:flex">
      <li><a href="/dashboard" aria-current="page"
             class="rounded-md px-3 py-2 text-sm font-medium text-foreground
                    aria-[current=page]:bg-muted">Dashboard</a></li>
      <li><a href="/projects" class="rounded-md px-3 py-2 text-sm font-medium text-muted-foreground hover:text-foreground hover:bg-muted">Projects</a></li>
    </ul>
    <div class="ms-auto flex items-center gap-2">…actions…</div>
    <!-- Mobile: disclosure button (aria-expanded/aria-controls) revealing the menu -->
  </nav>
</header>
```
Active item: emphasized (darker text/fill/accent border) with inactive items de-emphasized — emphasize by de-emphasizing. Sticky header ⇒ set `scroll-pt-*`/`scroll-padding-top` ≈ header height on `html` so focused/anchored elements aren't obscured (2.4.11).

**Sidebar (fixed width, main flexes):**
```html
<div class="flex min-h-dvh">
  <aside class="hidden w-64 shrink-0 border-r border-border bg-background lg:block">
    <nav aria-label="Sidebar" class="flex h-full flex-col gap-1 p-4">
      <span class="px-3 pb-1 text-xs font-medium uppercase tracking-wide text-muted-foreground">Workspace</span>
      <a href="/dashboard" aria-current="page"
         class="flex items-center gap-3 rounded-lg px-3 py-2 text-sm font-medium
                aria-[current=page]:bg-muted aria-[current=page]:text-foreground
                text-muted-foreground hover:bg-muted hover:text-foreground">
        <svg aria-hidden="true" class="size-5 shrink-0">…</svg> Dashboard
      </a>
      …
    </nav>
  </aside>
  <main id="main" tabindex="-1" class="min-w-0 flex-1">…</main>
</div>
```

## 7. Tables

See aria-patterns §11 for the full accessible skeleton. Design rules: de-emphasized headers (`text-xs font-medium uppercase tracking-wide text-muted-foreground` or `text-sm font-medium text-muted-foreground`); row separation by `divide-y divide-border` + `hover:bg-muted/50`, not gridlines; numbers `text-right tabular-nums`; merge related columns into hierarchical cells (name bold over email muted, avatar alongside) instead of one-datum-per-column; status as tinted badges; row actions right-aligned as icon buttons or a menu button; wrap in `overflow-x-auto` (reflow). Empty table → render the §8 empty state, not a bare "No rows".

## 8. Empty states

A feature, not an afterthought — first-run experience:

```html
<div class="flex flex-col items-center justify-center rounded-xl border border-dashed border-border px-6 py-16 text-center">
  <div class="flex size-12 items-center justify-center rounded-lg bg-primary/10">
    <svg aria-hidden="true" class="size-6 text-primary">…</svg>
  </div>
  <h3 class="mt-4 text-base font-semibold">No projects yet</h3>
  <p class="mt-1 max-w-sm text-sm text-muted-foreground">Projects keep your team's work organized. Create your first one to get started.</p>
  <button type="button" class="mt-6 …primary button classes…">
    <svg aria-hidden="true" class="size-4">…plus…</svg> New project
  </button>
</div>
```

Hide filters/tabs/search that operate on content that doesn't exist yet. Distinguish "no data yet" (CTA) from "no results for this filter" (offer to clear filters).

## 9. Loading states

- **Skeletons** for content-shaped waits — mirror the eventual layout dimensions to avoid shift:
```html
<div class="space-y-3" role="status" aria-label="Loading projects">
  <div class="h-4 w-3/5 rounded bg-muted motion-safe:animate-pulse"></div>
  <div class="h-4 w-4/5 rounded bg-muted motion-safe:animate-pulse"></div>
  <div class="h-4 w-2/5 rounded bg-muted motion-safe:animate-pulse"></div>
  <span class="sr-only">Loading…</span>
</div>
```
- **Spinner** for short indeterminate waits: `<svg class="size-5 motion-safe:animate-spin" aria-hidden="true">…</svg>` inside a `role="status"` with sr-only text.
- Buttons: disable + inline spinner, keep label ("Saving…") and width stable. Announce completion via the live region.

## 10. Overlays

Dialogs, menu buttons, tooltips, toasts: full accessible recipes live in the aria-patterns reference (§3, §5, §7, §9) — use those verbatim. Styling defaults: popover surfaces `bg-popover text-popover-foreground border border-border rounded-lg shadow-md`; modal `shadow-xl` + `backdrop:bg-black/50`; z-scale kept minimal (sticky header 40 · dropdown 10-within-context · toast 50; native `<dialog>` uses the top layer, no z-index needed).
Elevation ↔ shadow mapping (Refactoring UI): raised control `shadow-xs/sm` → dropdown `shadow-md` → modal `shadow-lg/xl`. Enter/exit transitions: `motion-safe:` + `starting:` variant (`transition-[opacity,transform] starting:opacity-0 starting:translate-y-1`), or `@starting-style` in CSS.

## 11. Page scaffolds

**App page:**
```html
<body class="bg-background text-foreground antialiased">
  <!-- skip link, header/sidebar from §6 -->
  <main id="main" tabindex="-1" class="mx-auto w-full max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
    <div class="flex flex-wrap items-end justify-between gap-4">
      <div>
        <h1 class="text-2xl font-semibold tracking-tight">Projects</h1>
        <p class="mt-1 text-sm text-muted-foreground">Everything your team is working on.</p>
      </div>
      <button type="button" class="…primary…">New project</button>
    </div>
    <div class="mt-8">…content…</div>
  </main>
</body>
```
App `h1` stays modest (`text-2xl`, not `text-5xl`) — visual hierarchy ≠ document hierarchy. Section titles below: `text-sm font-medium text-muted-foreground` or `sr-only`.

**Content/article:** `max-w-prose` (65ch) for the text column even inside a wider shell; `text-base/relaxed sm:text-lg/relaxed`; generous `mt-12 mb-4` heading rhythm (more above than below).

## 12. Landing-page sections

Marketing pages get more expressive personality (larger type, decoration, motion) but the same system. Section rhythm: `py-16 sm:py-24`; alternate `bg-background` / `bg-muted/50` (or a decorated background: subtle low-contrast pattern, one geometric accent shape, ≤30° gradient) instead of borders between sections.

**Hero:**
```html
<section class="relative overflow-hidden">
  <div class="mx-auto max-w-3xl px-4 py-24 text-center sm:py-32">
    <p class="text-sm font-semibold uppercase tracking-wide text-primary">Announcing Atlas 2.0</p>
    <h1 class="mt-3 text-4xl font-bold tracking-tight text-balance sm:text-6xl">
      Ship features, <span class="text-primary">not busywork</span>
    </h1>
    <p class="mx-auto mt-6 max-w-xl text-lg/relaxed text-muted-foreground text-pretty">
      Atlas turns scattered tasks into a single source of truth your whole team can move on.
    </p>
    <div class="mt-10 flex flex-wrap items-center justify-center gap-4">
      <a href="/signup" class="…primary button, lg size…">Start free trial</a>
      <a href="/demo" class="…secondary/tertiary…">Watch demo <span aria-hidden="true">→</span></a>
    </div>
  </div>
</section>
```
Headline: `tracking-tight`, `text-balance`; supporting copy `text-pretty text-muted-foreground`, centered blocks ≤ 3 lines. Feature grids: icon-in-shape (`size-12 rounded-lg bg-primary/10` around a `size-6` icon — never scale small icons up), `grid gap-8 sm:grid-cols-2 lg:grid-cols-3`. Screenshots at honest scale (crop or smaller-viewport capture, `ring-1 ring-black/10 rounded-xl shadow-2xl`). Supercharged lists: icon bullets (`flex gap-3` + check icon `text-success`). Social proof/logos: grayscale at reduced contrast so they don't compete.
