# ARIA Patterns for Common Components

WAI-ARIA Authoring Practices (APG) patterns as buildable recipes: role/state wiring + required keyboard behavior. Classes shown are illustrative Tailwind v4 using semantic tokens.

**First rule of ARIA: don't use ARIA** when a native element exists. `<button>`, `<a href>`, `<select>`, `<details>`, `<dialog>`, `<input type="checkbox|radio|range">`, `<progress>` ship keyboard support, focus behavior, and AT semantics for free. No ARIA is better than bad ARIA — a wrong `role` actively breaks AT. Reach for these patterns only when native elements genuinely can't express the design.

## Table of contents

1. [Disclosure (show/hide)](#1-disclosure)
2. [Accordion](#2-accordion)
3. [Dialog (modal)](#3-dialog-modal)
4. [Tabs](#4-tabs)
5. [Menu button (action menu)](#5-menu-button)
6. [Listbox / custom select / combobox](#6-listbox-select-combobox)
7. [Tooltip](#7-tooltip)
8. [Switch](#8-switch)
9. [Alert, status, and toast](#9-alert-status-toast)
10. [Breadcrumb, pagination, current-page](#10-navigation-patterns)
11. [Data table](#11-data-table)
12. [Keyboard interaction summary](#12-keyboard-summary)

---

## 1. Disclosure

Prefer native `<details>/<summary>` when styling allows. Custom version — a button controlling visibility:

```html
<button type="button" aria-expanded="false" aria-controls="filters-panel"
        class="flex items-center gap-2 text-sm font-medium text-foreground">
  Advanced filters
  <svg aria-hidden="true" class="size-4 transition-transform in-aria-expanded:rotate-180">…</svg>
</button>
<div id="filters-panel" hidden>…</div>
```

JS toggles `aria-expanded` ("true"/"false" strings) and `hidden`. Keyboard: Enter/Space (free on `<button>`).

## 2. Accordion

Stack of disclosures; headings wrap the buttons so heading-navigation works:

```html
<div class="divide-y divide-border rounded-lg border border-border">
  <h3>
    <button type="button" aria-expanded="true" aria-controls="sect1"
            id="acc1"
            class="flex w-full items-center justify-between px-4 py-3 text-left text-sm font-medium hover:bg-muted">
      Shipping details
      <svg aria-hidden="true" class="size-4 shrink-0">…</svg>
    </button>
  </h3>
  <div id="sect1" role="region" aria-labelledby="acc1" class="px-4 py-3 text-sm text-muted-foreground">…</div>
  <!-- repeat -->
</div>
```

Don't force-collapse siblings unless the design demands it. `role="region"` only when panels are few (landmark noise otherwise).

## 3. Dialog (modal)

Prefer native `<dialog>` + `showModal()`: focus trap, Esc, `::backdrop`, top-layer, `inert` background — all free.

```html
<dialog id="confirm" aria-labelledby="confirm-title" aria-describedby="confirm-desc"
        class="m-auto w-full max-w-md rounded-xl bg-card p-6 text-card-foreground shadow-xl
               backdrop:bg-black/50 open:motion-safe:animate-in">
  <h2 id="confirm-title" class="text-lg font-semibold">Delete project?</h2>
  <p id="confirm-desc" class="mt-2 text-sm text-muted-foreground">
    This permanently deletes “Atlas” and all of its data.
  </p>
  <div class="mt-6 flex justify-end gap-3">
    <button type="button" data-close
            class="rounded-lg border border-border px-4 py-2 text-sm font-medium hover:bg-muted">Cancel</button>
    <button type="button"
            class="rounded-lg bg-destructive px-4 py-2 text-sm font-medium text-destructive-foreground hover:bg-destructive/90">
      Delete project
    </button>
  </div>
</dialog>
```

```js
const dlg = document.getElementById("confirm");
opener.addEventListener("click", () => dlg.showModal());          // NOT .show()
dlg.querySelector("[data-close]").addEventListener("click", () => dlg.close());
// Optional light-dismiss on backdrop click:
dlg.addEventListener("click", (e) => { if (e.target === dlg) dlg.close(); });
```

Requirements either way (hand-rolled `role="dialog" aria-modal="true"` must implement ALL of these manually): labelled by its title; focus moves into the dialog on open (first sensible control — for destructive confirms, the CANCEL button); Tab cycles inside only; Esc closes; focus returns to the opener on close (native `<dialog>` does this). Non-modal panels (drawers that don't block) use `.show()`/no `aria-modal`.

## 4. Tabs

```html
<div role="tablist" aria-label="Account settings" class="flex gap-1 border-b border-border">
  <button role="tab" id="tab-profile" aria-selected="true" aria-controls="panel-profile"
          class="border-b-2 border-primary px-4 py-2 text-sm font-medium text-foreground">
    Profile
  </button>
  <button role="tab" id="tab-security" aria-selected="false" aria-controls="panel-security" tabindex="-1"
          class="border-b-2 border-transparent px-4 py-2 text-sm font-medium text-muted-foreground hover:text-foreground">
    Security
  </button>
</div>
<div role="tabpanel" id="panel-profile" aria-labelledby="tab-profile" tabindex="0" class="py-4">…</div>
<div role="tabpanel" id="panel-security" aria-labelledby="tab-security" tabindex="0" hidden class="py-4">…</div>
```

**Roving tabindex:** exactly one tab has `tabindex="0"` (the selected one); others `-1`. Arrow Left/Right moves focus between tabs (wrapping); Home/End jump; activate on focus (simple panels) or on Enter/Space (heavy panels). Active tab: NOT color-only — the border + color pair here satisfies 1.4.1. If tabs are really page navigation, use links styled as tabs instead (`<nav>` + `aria-current="page"`), no tablist roles.

## 5. Menu button

For a dropdown of ACTIONS (not navigation — nav dropdowns are disclosure + list of links; not form input — that's listbox/combobox):

```html
<button type="button" id="row-menu-btn" aria-haspopup="true" aria-expanded="false"
        class="tap-target rounded-md p-1.5 text-muted-foreground hover:bg-muted hover:text-foreground">
  <svg aria-hidden="true" class="size-5">…</svg>
  <span class="sr-only">Actions for Atlas</span>
</button>
<div role="menu" aria-labelledby="row-menu-btn" hidden
     class="absolute right-0 z-10 mt-1 w-48 rounded-lg border border-border bg-popover p-1 text-popover-foreground shadow-md">
  <button role="menuitem" tabindex="-1" class="flex w-full items-center gap-2 rounded-md px-3 py-2 text-sm hover:bg-accent focus-visible:bg-accent focus-visible:outline-none">Rename</button>
  <button role="menuitem" tabindex="-1" class="…">Duplicate</button>
  <hr role="separator" class="my-1 border-border" />
  <button role="menuitem" tabindex="-1" class="… text-destructive">Delete</button>
</div>
```

Keyboard: Enter/Space/ArrowDown opens + focuses first item (ArrowUp opens + last); Up/Down move (wrap); Home/End; Esc closes and returns focus to button; Tab closes and moves on; type-ahead optional. Items are `role="menuitem"` with roving tabindex. Because `role="menu"` promises this full contract, only use it when you'll implement it — otherwise a simple disclosure panel of regular buttons/links is more honest and equally accessible.

## 6. Listbox / select / combobox

**Strong default: native `<select>`** styled with Tailwind — zero-JS, mobile-native pickers:

```html
<select class="w-full appearance-none rounded-lg border border-input bg-background px-3 py-2 pr-9 text-sm
               focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring">
  …
</select> <!-- wrap with a relative container + absolutely-positioned chevron svg (aria-hidden) -->
```

Custom combobox (filterable autocomplete) minimum wiring, if a library isn't available:

```html
<label for="assignee" class="text-sm font-medium">Assignee</label>
<input id="assignee" role="combobox" aria-expanded="false" aria-controls="assignee-list"
       aria-autocomplete="list" autocomplete="off" class="…input classes…" />
<ul id="assignee-list" role="listbox" hidden class="…popover classes…">
  <li role="option" id="opt-1" aria-selected="false" class="… aria-selected:bg-accent">Ada Lovelace</li>
</ul>
```

Focus stays in the input; ArrowDown/Up move a *virtual* highlight communicated via `aria-activedescendant="opt-1"` on the input; Enter selects; Esc closes then clears. This pattern is genuinely hard — prefer native `<select>`, `<datalist>`, or a proven library.

## 7. Tooltip

Icon buttons should usually have visible text or an `aria-label`; tooltips are supplementary. 1.4.13 requirements: shows on hover AND focus, dismissible with Esc, pointer can move onto the tooltip, no timeout.

```html
<button type="button" aria-describedby="tip-refresh" class="tap-target rounded-md p-1.5 hover:bg-muted">
  <svg aria-hidden="true" class="size-5">…</svg>
  <span class="sr-only">Refresh data</span>
</button>
<div role="tooltip" id="tip-refresh" hidden
     class="absolute z-20 rounded-md bg-foreground px-2.5 py-1.5 text-xs text-background shadow-md">
  Refresh data (R)
</div>
```

Never put interactive content in a tooltip (that's a popover/dialog). Don't use `title=""` attributes as the mechanism (mouse-only).

## 8. Switch

Prefer a real checkbox with switch semantics:

```html
<label class="flex items-center gap-3">
  <input type="checkbox" role="switch" class="peer sr-only" />
  <span aria-hidden="true"
        class="relative h-6 w-11 rounded-full bg-muted transition-colors peer-checked:bg-primary
               peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring
               after:absolute after:top-0.5 after:left-0.5 after:size-5 after:rounded-full after:bg-white after:shadow-sm
               after:transition-transform peer-checked:after:translate-x-5"></span>
  <span class="text-sm font-medium">Email notifications</span>
</label>
```

State must not be color-only where meaning is critical — position of the thumb carries it; add on/off glyphs for high-stakes toggles. Instant effect (that's what distinguishes a switch from a checkbox in a form).

## 9. Alert, status, toast

- Inline alert (static): `role="alert"` only if injected dynamically; pre-rendered alerts need no role.
- Dynamic announcements (4.1.3): render an EMPTY live region on page load, inject text later —

```html
<div id="toast-region" role="status" aria-live="polite" class="pointer-events-none fixed inset-x-0 bottom-4 z-50 flex flex-col items-center gap-2"></div>
```

`role="status"` (polite) for saves/success/info; `role="alert"` (assertive) for errors only. Toasts: dismiss button (`aria-label="Dismiss"`), generous auto-dismiss (≥ 5–8s) or persist on hover/focus, never the only record of critical info, and never steal focus (exception: a toast with required action should be a dialog instead).

## 10. Navigation patterns

```html
<nav aria-label="Breadcrumb">
  <ol class="flex items-center gap-2 text-sm text-muted-foreground">
    <li><a href="/projects" class="hover:text-foreground hover:underline">Projects</a></li>
    <li aria-hidden="true">/</li>
    <li><a href="/projects/atlas" aria-current="page" class="font-medium text-foreground">Atlas</a></li>
  </ol>
</nav>
```

- `aria-current="page"` on the active nav link (site nav + breadcrumb + pagination); style through `aria-current:` variant: `aria-[current=page]:text-foreground aria-[current=page]:border-primary` (arbitrary variant) or the shorthand `aria-current-page:` if defined.
- Multiple `<nav>`s each get `aria-label` ("Primary", "Breadcrumb", "Pagination").
- Pagination: `<nav aria-label="Pagination">` + list of links/buttons, `aria-current="page"` on the current, disabled prev/next as `aria-disabled="true"` links or disabled buttons; targets ≥ 24px.

## 11. Data table

```html
<div class="overflow-x-auto rounded-lg border border-border">
  <table class="w-full text-sm">
    <caption class="sr-only">Invoices, sorted by date descending</caption>
    <thead>
      <tr class="border-b border-border bg-muted/50 text-left">
        <th scope="col" aria-sort="descending" class="px-4 py-3 font-medium text-muted-foreground">
          <button type="button" class="inline-flex items-center gap-1 hover:text-foreground">
            Date <svg aria-hidden="true" class="size-4">…</svg>
          </button>
        </th>
        <th scope="col" class="px-4 py-3 font-medium text-muted-foreground">Client</th>
        <th scope="col" class="px-4 py-3 text-right font-medium text-muted-foreground">Amount</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-border">
      <tr class="hover:bg-muted/50">
        <td class="px-4 py-3">Jun 12, 2026</td>
        <td class="px-4 py-3">…</td>
        <td class="px-4 py-3 text-right tabular-nums">$1,250.00</td>
      </tr>
    </tbody>
  </table>
</div>
```

Real `<table>` for data (never CSS-grid fake tables); `th scope="col|row"`; `caption` (visually hidden ok); numbers right-aligned + `tabular-nums`; sortable headers = buttons inside `th` with `aria-sort` on the `th`; horizontal overflow wrapper for reflow.

## 12. Keyboard summary

| Component | Keys |
|---|---|
| Button | Enter, Space |
| Link | Enter |
| Disclosure/Accordion | Enter/Space toggle |
| Dialog | Esc close; Tab trapped; focus in on open, restored on close |
| Tabs | ←/→ move (roving tabindex), Home/End, Enter/Space activate (if manual) |
| Menu | Enter/Space/↓ open; ↑/↓ move; Esc close+restore; Home/End; Tab exits |
| Listbox/Combobox | ↓/↑ highlight (aria-activedescendant), Enter select, Esc close |
| Switch/Checkbox | Space toggle |
| Radio group | ←/→/↑/↓ move+select within group (native) |
| Slider | ←/→ step, Home/End, PgUp/PgDn (native `input type=range`) |
| Table sort | Enter/Space on header button |

Any custom widget must implement its full row above before shipping — or be replaced with a native element.
