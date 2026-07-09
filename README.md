# web-ui-kit

Eight Claude Code skills for building web UIs with **Tailwind CSS v4.3**, in **plain HTML** and **React** flavors:

| Skill | What it does |
|---|---|
| `web-ui-html` / `web-ui-react` | Router + core philosophy: picks the right specialist, holds the universal rules |
| `design-system-html` / `design-system-react` | Full design systems: semantic tokens, OKLCH palettes, typography/spacing/elevation scales, dark mode, contrast-audited `app.css` + design guide (React adds a `components/ui` primitive seed and `useTheme`) |
| `ui-components-html` / `ui-components-react` | Pages & components: recipes for buttons/forms/cards/tables/nav/overlays/empty & loading states, hierarchy-first workflow, 0–10 design review rubric |
| `ui-accessibility-html` / `ui-accessibility-react` | WCAG **2.2 Level AA** audits & accessible widget construction: full criterion checklist with thresholds, ARIA pattern cookbook, keyboard contracts |

Built from a full read of *Refactoring UI* (Wathan & Schoger) — grayscale-first hierarchy, systematized scales, flip-the-contrast color, fewer borders, two-part shadows — fused with Tailwind v4.3's CSS-first `@theme` model and WCAG 2.2 AA as a hard requirement rather than an afterthought.

## Install

### Option 1 — as a plugin (recommended)

From a clone or a git host:

```
/plugin marketplace add <path-or-url-to-this-repo>
/plugin install web-ui-kit@web-ui-kit-marketplace
```

Plugins are available across all your projects and can be toggled per project.

### Option 2 — project-level skills (shared with your team via git)

Copy the skill folders you want into your repo:

```bash
mkdir -p .claude/skills
cp -r path/to/web-ui-kit/skills/* .claude/skills/
```

### Option 3 — personal/global skills (all your projects, just you)

```bash
mkdir -p ~/.claude/skills
cp -r path/to/web-ui-kit/skills/* ~/.claude/skills/
```

Install only the flavor you need (HTML *or* React) if you prefer a leaner skill list — each skill is self-contained. Claude Code discovers skills on launch; verify with `/skills` or just ask Claude to "list your web UI skills".

## Usage

You don't invoke these directly — Claude triggers them from your request:

- "Set up the design system for my new site — something professional, blue-ish" → `design-system-*`
- "Build a pricing page" / "make this dashboard look less generic" → `ui-components-*`
- "Audit this page for WCAG compliance" / "add a modal" → `ui-accessibility-*`

## Layout

```
web-ui-kit/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # lets this repo act as its own marketplace
├── skills/
│   ├── web-ui-html/SKILL.md
│   ├── web-ui-react/SKILL.md
│   ├── design-system-html/      SKILL.md · references/ · assets/starter.css
│   ├── design-system-react/     SKILL.md · references/ · assets/starter.css
│   ├── ui-components-html/      SKILL.md · references/
│   ├── ui-components-react/     SKILL.md · references/
│   ├── ui-accessibility-html/   SKILL.md · references/
│   └── ui-accessibility-react/  SKILL.md · references/
└── README.md
```

Shared reference documents (`refactoring-ui-principles.md`, `tailwind-v4.md`, `design-tokens.md`, `component-recipes.md`, `wcag-2.2-aa.md`, `aria-patterns.md`, `react-patterns.md`) are duplicated into each skill that needs them so every skill is installable standalone.

## Versioning note

The Tailwind reference targets **v4.3** (CSS-first `@theme`, OKLCH palette, v4.2 logical properties + mauve/olive/mist/taupe, v4.3 scrollbar utilities / `@container-size` / stacked `@variant`). When Tailwind ships new minors, update `references/tailwind-v4.md` in the four skills that carry it.
