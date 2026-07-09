# React Patterns for Tailwind v4 UI

How to turn the HTML recipes (component-recipes.md, aria-patterns.md) into well-factored React components. Everything there applies — `class` → `className`, `for` → `htmlFor`, `tabindex` → `tabIndex`, ARIA attributes keep their hyphenated names (`aria-expanded`, and pass booleans: `aria-expanded={open}`). This file covers what's genuinely different in React.

## Table of contents

1. [Component APIs and variants](#1-component-apis-and-variants)
2. [className composition](#2-classname-composition)
3. [Repetition strategy](#3-repetition-strategy)
4. [Forms: controlled inputs, ids, errors](#4-forms)
5. [Focus management and dialogs](#5-focus-management-and-dialogs)
6. [Live regions, lists, and misc a11y in React](#6-react-a11y-specifics)
7. [Dark mode toggle component](#7-dark-mode-toggle)
8. [File organization](#8-file-organization)

---

## 1. Component APIs and variants

Encode the design system's decisions as a closed set of props — variants map 1:1 to the hierarchy tiers and sizes in the design guide. Plain-object variant maps (no library needed):

```tsx
import { type ButtonHTMLAttributes } from "react";
import { cn } from "@/lib/cn";

const base =
  "inline-flex items-center justify-center gap-2 rounded-lg font-medium shadow-xs " +
  "focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring " +
  "disabled:pointer-events-none disabled:opacity-50";

const variants = {
  primary: "bg-primary text-primary-foreground hover:bg-primary/90",
  secondary: "border border-input bg-background text-foreground hover:bg-muted",
  ghost: "shadow-none text-muted-foreground hover:text-foreground hover:bg-muted",
  destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
} as const;

const sizes = {
  sm: "px-3 py-1.5 text-sm rounded-md",
  md: "px-4 py-2 text-sm",
  lg: "px-6 py-3 text-base",
} as const;

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: keyof typeof variants;
  size?: keyof typeof sizes;
}

export function Button({ variant = "primary", size = "md", className, type = "button", ...props }: ButtonProps) {
  return <button type={type} className={cn(base, variants[variant], sizes[size], className)} {...props} />;
}
```

Guidelines:
- Default `type="button"` (React doesn't; browsers default to `submit` — a classic form bug).
- Spread `...props` last so consumers can attach handlers/aria; accept `className` for layout-level overrides (margins, width) — not for redesigning the component. If teams need polymorphism ("button that's a link"), export a separate `ButtonLink` wrapping `<a>` with the same variant maps rather than an `as` prop, unless the project already uses a slot library.
- If the project standardizes on `class-variance-authority` (cva), use it — same idea with built-in types and compound variants. Don't add the dependency for one component.

## 2. className composition

Conditional classes: template strings get unreadable fast — use `clsx` (or a 5-line local helper) and, IF classes from props can conflict with internal classes, `tailwind-merge`:

```ts
// lib/cn.ts — the standard pairing
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs));
```

Without the deps, `const cn = (...c: (string | false | null | undefined)[]) => c.filter(Boolean).join(" ");` covers conditionals (but won't resolve `px-4` vs `px-6` conflicts — then don't create them: expose semantic props instead of relying on class overrides).

**Never build class names dynamically by string interpolation** — `bg-${color}-500` is invisible to Tailwind's scanner and generates nothing. Always map to complete literal strings:

```tsx
const tone = { success: "bg-green-50 text-green-800", danger: "bg-red-50 text-red-800" }[status];
```

## 3. Repetition strategy

Utility-first stays sane in React because **the component IS the abstraction**:
1. Repeated element + logic → component (`<Button>`, `<TextField>`, `<Card>`).
2. Repeated markup in one place → local `map()` over data.
3. Only-styles reuse → a shared constant string or tiny presentational component; NOT `@apply`.
Keep design-system primitives (button, input, badge…) in one directory; feature components compose them and add layout with plain utilities.

## 4. Forms

```tsx
import { useId, useState } from "react";

export function TextField({
  label, help, error, ...inputProps
}: { label: string; help?: string; error?: string } & React.InputHTMLAttributes<HTMLInputElement>) {
  const id = useId();
  const helpId = `${id}-help`;
  const errorId = `${id}-error`;
  const describedBy = [help && helpId, error && errorId].filter(Boolean).join(" ") || undefined;

  return (
    <div className="space-y-1.5">
      <label htmlFor={id} className="block text-sm font-medium text-foreground">{label}</label>
      <input
        id={id}
        aria-invalid={error ? true : undefined}
        aria-describedby={describedBy}
        className="block w-full rounded-lg border border-input bg-background px-3 py-2 text-sm shadow-xs
                   placeholder:text-muted-foreground
                   focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring
                   aria-invalid:border-destructive aria-invalid:focus-visible:outline-destructive
                   disabled:cursor-not-allowed disabled:opacity-50"
        {...inputProps}
      />
      {help && !error && <p id={helpId} className="text-sm text-muted-foreground">{help}</p>}
      {error && (
        <p id={errorId} className="flex items-center gap-1.5 text-sm text-destructive">
          <ExclamationIcon aria-hidden className="size-4 shrink-0" /> {error}
        </p>
      )}
    </div>
  );
}
```

- `useId()` for every label/description association — never hardcode ids in reusable components.
- Validate on blur or submit; on failed submit, focus the first invalid control (`ref` + `.focus()`) or an error-summary heading with `tabIndex={-1}`.
- Controlled vs uncontrolled both fine; don't clear user input on error (3.3.7 Redundant Entry).
- Keep `autocomplete` (JSX: `autoComplete`) on user-data fields.

## 5. Focus management and dialogs

Native `<dialog>` works well in React with a small wrapper:

```tsx
import { useEffect, useRef } from "react";

export function Modal({ open, onClose, title, children }: {
  open: boolean; onClose: () => void; title: string; children: React.ReactNode;
}) {
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dlg = ref.current;
    if (!dlg) return;
    if (open && !dlg.open) dlg.showModal();     // focus trap, Esc, top layer, inert bg — free
    if (!open && dlg.open) dlg.close();
  }, [open]);

  return (
    <dialog
      ref={ref}
      aria-labelledby="modal-title"
      onClose={onClose}                          // fires on Esc too — keeps state in sync
      onClick={(e) => e.target === ref.current && onClose()}  // optional backdrop light-dismiss
      className="m-auto w-full max-w-md rounded-xl bg-card p-6 text-card-foreground shadow-xl backdrop:bg-black/50"
    >
      <h2 id="modal-title" className="text-lg font-semibold">{title}</h2>
      {children}
    </dialog>
  );
}
```

Focus restoration to the opener is native. For hand-rolled overlays (popovers, drawers) you own: save `document.activeElement` on open, `focus()` it on close; trap Tab while open; close on Esc; render via `createPortal(…, document.body)` when ancestor `overflow`/stacking would clip. Move-focus-on-route-change: focus the new page's `h1` (`tabIndex={-1}`) or a skip target in SPA navigation.

Disclosure/menu/tabs state: drive ARIA from the same state that drives rendering —

```tsx
<button aria-expanded={open} aria-controls={panelId} onClick={() => setOpen(o => !o)}>…</button>
{open && <div id={panelId}>…</div>}
```

(Conditional render `{open && …}` is fine for disclosure; `hidden` attribute is fine too. For tab panels prefer keeping panels mounted with `hidden` when they hold form state.)

## 6. React a11y specifics

- **Live regions must pre-exist**: render `<div role="status" aria-live="polite" className="sr-only">{message}</div>` permanently and change `message` — conditionally mounting the whole region often fails to announce.
- Lists: stable `key`s (never array index for reorderable data) — also prevents focus jumping.
- `dangerouslySetInnerHTML` for CMS content: style with `@tailwindcss/typography` (`prose` classes) or `@apply` in a scoped block — the one legitimate `@apply` home.
- Icons: `aria-hidden` (JSX boolean) on decorative SVGs; icon-only buttons wrap `<span className="sr-only">Name</span>`.
- Fragments and headings: keep heading order logical across component boundaries — a reusable `Card` shouldn't hardcode `h2`; take a `headingLevel` prop or `as` for the heading element when nesting varies.
- `useEffect`-driven announcements/scrolls: gate motion with `window.matchMedia("(prefers-reduced-motion: reduce)")` when animating programmatically (e.g. `el.scrollIntoView({ behavior: reduce ? "auto" : "smooth" })`).

## 7. Dark mode toggle

```tsx
// Blocking script in index.html <head> prevents wrong-theme flash:
// <script>document.documentElement.classList.toggle("dark",
//   localStorage.theme === "dark" || (!("theme" in localStorage) &&
//   matchMedia("(prefers-color-scheme: dark)").matches));</script>

import { useEffect, useState } from "react";

type Theme = "light" | "dark" | "system";

export function useTheme() {
  const [theme, setTheme] = useState<Theme>(() => (localStorage.theme as Theme) ?? "system");

  useEffect(() => {
    const mq = matchMedia("(prefers-color-scheme: dark)");
    const apply = () => {
      const dark = theme === "dark" || (theme === "system" && mq.matches);
      document.documentElement.classList.toggle("dark", dark);
    };
    apply();
    if (theme === "system") { localStorage.removeItem("theme"); mq.addEventListener("change", apply); }
    else localStorage.theme = theme;
    return () => mq.removeEventListener("change", apply);
  }, [theme]);

  return { theme, setTheme };
}
```

Toggle UI: a real `<button>` cycling states with the current mode announced (`aria-label={\`Theme: ${theme}\`}`) or a 3-option radio group. With semantic tokens, components need no `dark:` classes.

## 8. File organization

```
src/
├── app.css              # @import "tailwindcss" + tokens (single source of truth)
├── lib/cn.ts
├── components/ui/       # design-system primitives: button, input, card, badge, dialog…
├── components/…         # feature components composing the primitives
└── main.tsx
```

Vite: `@tailwindcss/vite` plugin, import `app.css` once in the entry. One CSS file; no per-component CSS unless a genuinely un-utility-able pattern appears (then co-locate and still consume `var(--color-*)` tokens).
