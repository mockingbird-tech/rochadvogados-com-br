# rochadvogados-com-br

Astro 5 + Tailwind 4 landing page for **Rocha Advogados** (Goiânia, GO).

## Run

```bash
bun install
bun run dev      # http://localhost:4321
bun run build    # static output to ./dist
bun run preview
```

## Stack

- Astro 5 (static, no SSR)
- Tailwind 4 via `@tailwindcss/vite`
- Bricolage Grotesque (display) + Inter Tight (body) + JetBrains Mono (eyebrow / numerals), all via Google Fonts

## Design direction

See `_design/direction.md`. Archetype: Brutally Minimal. Single chromatic accent (royal blue `#3457FF`) drawn from the lead's actual logo.

## Brand assets

Logos, favicons and marketing context are captured in `_context/`. The favicons in `public/` are the lead's real assets, copied verbatim.

## Em-dash discipline

Author-side text in components avoids em dashes (U+2014). Verbatim testimonial copy in `Testimonials.astro` preserves original spelling and punctuation as captured in `_context/copy.md`.
