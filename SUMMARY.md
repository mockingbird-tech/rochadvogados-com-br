# SUMMARY · rochadvogados-com-br

- **Lead `_id`**: `69f51053a012719bd023a533`
- **Domain**: `rochadvogados.com.br`
- **Business**: Rocha Advogados (Goiânia, GO)
- **Founder**: Rafael Rocha
- **Status flow**: APPROVED-equivalent (DISCOVERED, no ranking_priority) → DEVELOPING

## What this build fixes vs the original site

- Sub-50KB static page replaces a 175KB WordPress + Elementor + jQuery + GA + GTM stack. Real LCP target ≈ <1s, vs the source's measured 4.8s.
- Adds the missing H1 (the source had none), tight title (45 chars), proper meta description (~160 chars), og:image, semantic landmarks.
- Mobile-first (proven at 390x844, with header CTA, hero CTA and tap targets all reachable above the fold).
- Reuses the lead's actual brand: black geometric R mark + royal blue (#3457FF) accent + the firm's three-audience segmentation (Pessoa Física / Pessoa Jurídica / Servidor Público) as the IA backbone.
- Surfaces the lead's own proof points (10+ anos, 5 mil+ processos, R$ 10 milhões+ recebidos, atuação Brasil + exterior) at billboard scale.
- Verbatim Google-style testimonials preserved, original spelling intact.
- WhatsApp one-tap CTA is the dominant action on every fold (`https://wa.me/5562992347835`).

## Stack

- Astro 5 (static, no SSR adapter)
- Tailwind 4 via `@tailwindcss/vite`
- Bricolage Grotesque (display) + Inter Tight (body) + JetBrains Mono (eyebrows / numerals), all via Google Fonts
- Zero JS frameworks, zero hydration, zero runtime dependencies

## Build output

- `dist/index.html`: 31 KB (gzip target ≈ 7 KB)
- Total `dist/`: 184 KB (includes downloaded favicon + logo PNGs)
- 1 page generated, 8 files total

## What to test

Open `results/rochadvogados-com-br/dist/index.html` (or run `bun run dev`) and verify:

1. WhatsApp CTA in header and hero opens `https://wa.me/5562992347835` (mobile + desktop)
2. The royal blue "exterior" word in the headline is the only chromatic moment in the hero
3. Three audience-segment rows (PF / PJ / Servidor Público) read cleanly
4. Five proof-point rows render the static labels (R$ 10 mi+ etc), no count-up jitter
5. Footer copyright uses the current year (auto, not hardcoded 2019)
6. Address link opens Google Maps to "Avenida D, 419 Setor Marista Goiânia"
7. Em-dash check (`grep -nR — src/`) returns zero hits

## Files of note

- `_context/site.json` (structured scrape)
- `_context/copy.md` (verbatim source copy, source spelling preserved)
- `_context/notes.md` (scrape observations and open questions)
- `_design/direction.md` (Brutally Minimal direction proposal)
- `_design/critique.md` (review scores: 38/40 mobile, 39/40 desktop, zero P0 anti-patterns)
- `_design/screenshots/` (4 PNGs, above-the-fold + full-page x mobile + desktop)
