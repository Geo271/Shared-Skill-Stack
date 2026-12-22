---
name: ui-craft-stack
description: "Global anti-AI-slop UI engineering and design stack. Unifies Hallmark (design direction and browser linting), shadcn/ui (accessible owned components), Lucide icons, Motion (UI micro-interactions), and GSAP (scroll/timeline choreography). Use whenever creating, styling, or redesigning web apps, dashboards, landing pages, or UI components."
---

# UI Craft Stack (Anti-AI-Slop Standard)

This skill enforces one coherent, production-grade frontend stack across all new projects and UI redesigns. It combines **Hallmark** (design direction + automated browser linting) with **`shadcn/ui`**, **`lucide-react`**, and **`motion`** (the runtime UI stack).

---

## 1. Project Type Routing

Choose the right workflow before writing UI code:

- **Marketing sites, landing pages, portfolios, or full-page redesigns**
  - Read and follow `~/.gemini/config/skills/hallmark/SKILL.md`.
  - Use Hallmark's theme catalog (`scripts/theme.mjs deal`) or `custom` mode, then verify with `sloplint.mjs --render`.
- **Interactive web apps, SaaS, dashboards, and tools (React / Next.js / Vite)**
  - Bootstrap the runtime stack below (`shadcn/ui` + `lucide-react` + `motion`).
  - Apply the anti-AI-slop rules below and Hallmark's `custom` / `audit` floor checks.
  - Verify rendered output in a real browser with `sloplint.mjs --render` (or Playwright/DevTools).
- **Animated marketing blocks (optional)**
  - Use `magicui` only when explicitly building a showcase landing section. Do not pull decorative hero effects into dense app dashboards.

---

## 2. Standard Runtime Stack Setup

Run inside every new React, Next.js, or Vite project (the `shadcn` CLI is installed globally on `PATH`; `lucide-react` and `motion` must be installed per-project so bundlers resolve them):

```bash
shadcn init
npm install lucide-react motion gsap
```

Add only the `shadcn/ui` primitives the UI actually needs:

```bash
shadcn add button card dialog dropdown-menu input label select tabs tooltip
```

---

## 3. Library Usage Rules

### `shadcn/ui` (Components & Accessibility)
- Never hand-roll modals, popovers, selects, menus, drawers, or tabs when a `shadcn/ui` primitive exists.
- Customize CSS variables (`--background`, `--foreground`, `--primary`, `--border`, `--radius`) to fit the product's domain palette instead of shipping untouched default gray/black templates.
- Preserve built-in keyboard navigation, focus rings (`focus-visible:ring-2`), and ARIA attributes.

### `lucide-react` (Icons)
- Use `lucide-react` exclusively for UI iconography; do not mix multiple icon packs or use raw emojis as UI chrome.
- Keep stroke weight and sizing consistent across sibling controls (default `size={16}` or `className="size-4"` in buttons/nav, `strokeWidth={1.75}` or `2`).
- Mark decorative icons `aria-hidden="true"`. Always give icon-only buttons an `aria-label` or visually hidden `<span className="sr-only">`.
- Never add `Sparkles` icons unless the control triggers an actual generative AI action.

### `motion` (Purposeful Animation)
- Import from `"motion/react"` (not legacy `"framer-motion"`).
- Wrap the app root in `<MotionConfig reducedMotion="user">` so OS reduced-motion preferences are always respected.
- Animations must clarify state or spatial movement (drawer slide, tab indicator, modal enter/exit, list reorder) — never decorative floating, pulsing, or slow fade-ins.
- Keep UI micro-interactions snappy (`0.15s`–`0.25s`, `easeOut` or crisp spring like `{ type: "spring", stiffness: 420, damping: 32 }`).
- Animate GPU-composited properties only (`transform`, `opacity`). Never animate `width`, `height`, `top`, or `left` in hot paths unless using `layout` carefully.

### `gsap` (Scroll & Timeline Choreography)
- Use `gsap` (+ `ScrollTrigger` / `@gsap/react` `useGSAP`) for sequenced hero timelines, scroll-pinned sections, or scrubbed visual narratives where `motion` state transitions are not enough.
- Always clean up animations inside `useGSAP()` or `gsap.context()` so React strict-mode remounts never leak tweens.
- Always wrap scroll/timeline animations in `gsap.matchMedia()` checking `(prefers-reduced-motion: no-preference)` so reduced-motion users get static, readable layouts.
- Animate GPU-composited properties (`x`, `y`, `scale`, `rotation`, `opacity`) only; never fight `motion` on the same DOM node.

---

## 4. Anti-AI-Slop Floor (Non-Negotiable)

Reject these machine-generated UI tells on every build:
1. **No generic AI gradients**: no purple-to-cyan/indigo ambient glow meshes or neon dark-mode hero blobs.
2. **No slop card grids**: no repetitive `rounded-2xl bg-slate-900 border border-slate-800` cards padded with empty space.
3. **No eyebrow-over-every-heading**: do not stamp uppercase tracked kicker pills above every section title.
4. **No default-only Inter everywhere**: pair typography deliberately for the domain (editorial serif + clean sans, geometric display + crisp body, or high-legibility sans + monospace for technical/data apps).
5. **Tabular numeric alignment**: apply `tabular-nums` (`font-variant-numeric: tabular-nums`) to all metrics, prices, timestamps, IDs, counters, and tables.
6. **Real contrast & responsive layout**: meet WCAG AA contrast (`>= 4.5:1` body text, `>= 3:1` large text/UI), keep `overflow-x: clip` on `html, body`, and ensure zero horizontal scroll or clipped controls at `375px` mobile and `1440px` desktop.
7. **No dead controls or fake data**: every visible button, filter, form, and link must either work or be omitted.

---

## 5. Automated Browser Verification (Hallmark `sloplint`)

Before declaring any new page or UI redesign done, run Hallmark's browser linter against the HTML output or built page (`puppeteer-core` and `CHROME_PATH` are pre-configured globally):

```bash
node "C:\Users\Administrator\.gemini\config\skills\hallmark\scripts\sloplint.mjs" <path-to-html-or-dir> --render
```

For redesigns of existing pages, guard against dropped links, inputs, or handlers:

```bash
node "C:\Users\Administrator\.gemini\config\skills\hallmark\scripts\sloplint.mjs" <path> --before
# ... apply redesign ...
node "C:\Users\Administrator\.gemini\config\skills\hallmark\scripts\sloplint.mjs" <path> --kept --render
```

Resolve all **FAIL** (Floor) findings before shipping.
