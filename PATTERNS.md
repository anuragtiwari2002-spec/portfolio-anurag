# Portfolio — build patterns

Conventions this site is built on. Follow these so new sections/pages match the
existing look and ship fast. **Build in this direction only.**

## 1. Design tokens (never hardcode colors)

Theme-aware CSS vars in `globals.css` (`:root` light, `.dark` dark). Always use
the Tailwind token classes so dark mode + theme transitions keep working:

| Purpose            | Tailwind class                          |
| ------------------ | --------------------------------------- |
| Page background    | `bg-background`                         |
| Primary text       | `text-foreground`                       |
| Secondary text     | `text-muted`                            |
| Borders / hairlines| `border-border`                         |
| Chip surface       | `bg-badge-bg`                           |
| Chip text          | `text-badge-text`                       |
| Inverted surface   | `bg-foreground text-background`         |
| Frosted glass      | `glass-header` + `backdrop-blur-2xl backdrop-saturate-150` |

Opacity tweaks are fine (`text-foreground/85`, `border-foreground/50`).
**Don't** write raw hex in components, and **don't** put `backdrop-filter` in
CSS (Lightning CSS strips it — use Tailwind `backdrop-blur-*` utilities).

## 2. Typography

- Font: `--font-sans` = Inter (default). `--font-mono` for meta/labels/years/chips.
- **Page title:** `text-2xl font-semibold tracking-tight`
- **Section title:** `text-xl font-semibold tracking-tight`
- **Body:** `text-[15px] leading-relaxed text-foreground/85`
- **Meta / labels / years / chips:** `font-mono text-[11px] uppercase tracking-wider text-muted` (or `text-badge-text`)
- Headings already get tight letter-spacing globally.

## 3. Page layout

```tsx
<div className="no-gradient flex min-h-screen flex-col items-center bg-background">
  <div className="w-full max-w-[640px] px-6 py-12 md:py-16">
    <header className="reveal rv-1 relative z-50 flex items-center justify-between">
      <h1 className="text-lg font-medium tracking-tight">Anurag</h1>
      <div className="flex items-center gap-3"><NavMenu /><ThemeToggle /></div>
    </header>
    {/* sections */}
    <footer className="reveal pb-8"><Clock /></footer>
  </div>
</div>
```

- Column width: `max-w-[640px]` for home/sub-pages, `max-w-[720px]` for case studies.
- Home wrapper uses `home-gradient`; other pages use `no-gradient`.
- Header gets `relative z-50` so hover dropdowns layer above later sections.
- For placeholder routes use `<ComingSoon title description />`.

## 4. Section pattern

```tsx
<section className="reveal mt-16">
  <div className="flex items-center justify-between">
    <h2 className="text-xl font-semibold tracking-tight">Title</h2>
    <button className="link-underline text-sm text-muted hover:text-foreground">View all</button>
  </div>
  {/* content, usually mt-8 */}
</section>
```

- **`mt-16`** between major sections, `mt-8`–`mt-10` from a header to its content.
- Optional right-aligned "View all" mirrors the Work section.

## 5. Motion

- **One easing everywhere:** `cubic-bezier(0.22, 1, 0.36, 1)`. Durations 0.2–0.5s.
- **Entrance:** add `reveal` to any section; add `rv-1`…`rv-8` for above-the-fold
  stagger order. A `RevealController` adds `reveal--in` on mount/scroll.
- Respect `prefers-reduced-motion` for anything beyond a simple fade.

## 6. Chips & badges

- **Static chip/badge:** `inline-flex items-center rounded border border-border bg-badge-bg px-2 py-0.5 font-mono text-[11px] text-badge-text`
- **Filter / tab pill:** `rounded-full border px-3 py-1 font-mono text-[11px] uppercase tracking-wider`
  - active → `border-foreground bg-foreground text-background`
  - idle → `border-border text-muted hover:border-foreground/50 hover:text-foreground`
- **Status line** (e.g. "Currently reading"): small flex row, `text-[12px] font-medium`, icon + label; green = `text-emerald-600`, neutral = `text-muted`.

## 7. Hover preview cards (reusable recipe)

Used by `work-list` and `company-mention`. To add another:

1. Client component, **keep one persistent card element** mounted.
2. Drive visibility with a `data-visible` attribute + a CSS class
   (`opacity 0→1`, `translateY/scale`, the standard easing). See `.work-preview`
   / `.company-card` in `globals.css`.
3. Position by measuring rects in `useLayoutEffect` (anchor) or on mouse-move
   (cursor-follow); clamp to the viewport.
4. **Portal into `usePortalContainer()`** (`src/lib/use-portal-container.ts`),
   not `document.body` directly, and not inline.
5. Card is `pointer-events-none`.

### Stacking gotcha (important)

`.reveal` sets `will-change: transform`, which creates a **stacking context**
and a **containing block for `position: fixed`**. Consequences:

- A `fixed`/`absolute` overlay rendered *inside* a `.reveal` section gets
  clipped or stacked under later sections → **portal it to `<body>`** (above).
- For a dropdown attached to the header, give the header `relative z-50`.

## 8. Misc

- `next/image` with an **SVG** source needs `unoptimized`.
- Active nav state: compare `usePathname()` to the item href; active = bold.
- Inline text links: `link-underline` (animated underline). "View all": muted link.
- Reuse: `ThemeToggle`, `NavMenu`, `Clock`, `SectionNav`, `CaseStudyHeader`,
  `usePortalContainer`, `slugify`.
