# Direction · rochadvogados-com-br

## Concept
- archetype: **Brutally Minimal**
- one-line concept: *"A Goiânia firm typeset like a court ruling: royal-blue verdict marks on near-white, 'R$ 10 milhões' set at billboard scale, no decorative ornament."*
- niche: legal-pro
- niche confidence: high (16 practice areas, 3 audience segments PF / PJ / Servidor Público, single named founder Rafael Rocha, quantitative proof points)

## Why this archetype, not the others

* **Luxury/Refined** is the safe pick for legal-pro, but the previous lawyer build (`advogadogoiano-com-br`) already shipped that direction (cream + bronze + Lora). The variety rule applies.
* **Editorial/Magazine** would suit a long-form firm bio. Rocha's tone is shorter, more transactional, WhatsApp-first. The proof points are numerical, not narrative.
* **Brutally Minimal** lets the actual brand colors (royal blue + black) earn their place as the *only* chromatic moment, and lets the proof points carry the page typographically. It is the inverse of the 2019-era WordPress + Elementor sprawl the lead is replacing, which is the point.

## Palette
- surface: `#FAFAFA` (60% of pixels, near-white with a hair of warmth so it does not strobe)
- ink: `#0A0A14` (body text, near-black with the slightest blue shift to harmonize with the accent)
- muted: `#737373` (secondary copy, captions, footer)
- primary: `#0A0A14` (dark sections, the contact band)
- primary-fg: `#FAFAFA` (text on primary)
- accent: `#3457FF` (royal blue from the actual logo · CTAs, stat verdict marks, active states only · single chromatic moment)
- soft: `#F0F1F4` (hairline rules, dividers, optional card surfaces)
- inferred: `false`
- source-note: "primary + accent pulled from the lead's own logo (PNG inspection) and from the `<meta name='theme-color' content='#111236'>` declaration in the rendered HTML. Royal blue is the actual brand mark color, not a Tailwind default."

## Typography
- heading family: **Bricolage Grotesque** (variable, lean into the wdth and opsz axes for the billboard numbers)
- body family: **Inter Tight**
- @import URL: `https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,500;12..96,600;12..96,700;12..96,800&family=Inter+Tight:wght@400;500;600&display=swap`
- heading scale ratio: **1.333** (Perfect Fourth) for prose · proof-point numerals break the scale and run to `clamp(6rem, 18vw, 16rem)`
- body size: 17px desktop / 16px mobile
- line-height: 1.55 body, 1.05 display headings
- tracking: `-0.025em` on all headings ≥ `text-5xl`, normal on body. Eyebrows in all-caps with `+0.14em`.

## Layout
- density: **low**
- section vertical padding: `py-32` hero · `py-28` proof + practice + about · `py-24` testimonials · `py-32` contact · `py-12` footer
- hero pattern: **left-aligned, no image, no symmetry**. Eyebrow / huge headline broken to two lines / tight subhead / single primary CTA. The headline crops near the right viewport edge on desktop. No hero photo, no decorative background.
- grid notes: container is `max-w-7xl` with `px-6 md:px-10`. Internal grids use 12-column with deliberately off-balance splits (e.g. proof-points run 7/5; practice areas chip-cloud not card grid; testimonials stack as long single-column rather than 2x2 grid). Hairline rules (1px, color `soft`) separate sections, no boxed cards.

## Motion
- page load: staggered hero reveal, eyebrow → headline first line → headline second line → subhead → CTA, **80ms** offsets, opacity + 6px translate-y. One pass only.
- one scroll-triggered moment: the proof-point numerals count up the first time they enter viewport (R$ counts to 10.000.000+, processos to 5.000+, anos to 10+). After the count, they freeze. No parallax, no marquee, no hover-scale on cards.
- hover archetype: links shift color from ink to accent in 120ms, no underline animation. Buttons darken `accent` by 8% on hover, no lift, no shadow. WhatsApp CTA on the hero gets a single trailing chevron that slides 4px right on hover.

## Sections (in order)
1. **Hero** · left-aligned, two-line display headline ("Advocacia em Goiânia. No Brasil. No mundo." or proof-point flex variant), one-line subhead in muted, primary WhatsApp CTA + ghost "Ver áreas" anchor link. Tiny eyebrow `Rocha Advogados · OAB-GO` with the firm mark inline.
2. **Proof-points strip** · 5 numerals at billboard scale on hairline-separated rows. Each row: huge number (accent color), small caption (ink/muted) right-aligned to the number, hairline below. No cards. Numbers count up on first scroll into view.
3. **Audience segments** · three rows, hairline separated, edge-to-edge. *Pessoa Física · Pessoa Jurídica · Servidor Público.* Each row: ID number (01, 02, 03) in monospace numerals, segment name in display, one-line description in body, and the matching practice areas listed inline as comma-separated text (not chips). Royal blue active rule on hover.
4. **Practice areas** · chip cloud, 16 items, all rendered as text spans separated by middots (`·`) on desktop and as wrap-flow chips on mobile. No icons, no boxes, no hover-fill. The 3 segment headers float as small sticky labels above their cluster.
5. **Founder · Rafael Rocha** · single column, max-w-3xl, generous py-28. Eyebrow "Quem responde por você", H2 "Rafael Rocha", body paragraph with credential and approach (synthesised from `_context/site.json.team_members[0]` + `differentials`). Pull-quote at the end: *"Sua satisfação é nossa missão"* set at `text-4xl` italic Bricolage. No founder photo (the source site has none); the logo's R-mark sits as a small svg above the eyebrow.
6. **Testimonials** · 4 reviews stacked vertically, each occupying max-w-3xl, hairline divided. Review text in `text-2xl` Bricolage 500, attribution underneath in monospace muted. **Verbatim from `_context/copy.md`, original Portuguese spelling preserved**, including the "resoluçoes" typo, since these are real Google-style review voice.
7. **Contact** · dark band (`primary` background), two-column on desktop. Left: address, hours, phone, email, all four channels with explicit one-tap links. Right: large royal-blue WhatsApp button "Fale com Rafael agora" + the four social icons (Instagram, Facebook, Twitter/X, YouTube) as inline text links, not icon-only.
8. **Footer** · single hairline strip. Wordmark + current year (auto) + practice-area listing in muted comma-separated text + a tiny "developed by mockingbird" attribution. No big logos, no nav re-listing.

## Hero copy (proposed, author-side, em-dash-free)

Eyebrow: `ROCHA ADVOGADOS · GOIÂNIA, GOIÁS · OAB-GO`

Headline (two lines):
```
Advocacia séria
em Goiânia, no Brasil, no exterior.
```

Subhead (one line, ≤22 words):
```
Mais de 10 anos defendendo pessoas físicas, empresas e servidores públicos. Mais de 5 mil processos. R$ 10 milhões recebidos para nossos clientes.
```

Primary CTA: `Fale com Rafael no WhatsApp`
Secondary anchor: `Ver áreas de atuação`

(Verbatim source line "Sua satisfação é nossa missão" reserved for the Rafael Rocha pull-quote, where it lands harder.)

## Anti-patterns deliberately avoided

* **A1** Inter as the only font · using Bricolage Grotesque (variable, distinctive) for display + Inter Tight for body. Two different letterform structures (geometric grotesk + neo-grotesk).
* **B1 / B5** purple gradient on white · zero gradients anywhere. Single solid surface, single chromatic accent (royal blue), nothing else.
* **C1** centered hero with text + button · hero is left-aligned, headline crops near the right viewport edge, no symmetry.
* **C2** three feature cards in a 3-column grid · proof points are stacked rows with billboard numerals; audience segments are stacked rows; practice areas are a chip cloud; no card grid anywhere.
* **C3** generic emoji icons · numerals (01, 02, 03), middots (`·`), and the firm's actual R-mark svg.
* **C5** stock photo of "diverse team smiling outdoors" · no photography at all. Type carries the page. Honors the reality that the source site has no real hero image.
* **D1** "Get Started" / "Learn More" CTAs · primary CTA is `Fale com Rafael no WhatsApp`, anchored verb to the founder.
* **F3** "modern" gradient + glassmorphism for serious niches · zero glassmorphism, zero gradients, zero shadow on cards.
* **H1** em dashes in author-side copy · scrubbed from headline, subhead, eyebrow, CTA, section labels. Verbatim testimonials are exempt per the writing rule.

## Open questions (do not block, surface to the user)

* The 5 differential figures ("R$ 10 milhões recebidos", "5 mil processos") are scraped from the lead's own marketing PNG filenames. They are visible on the original site but I have not independently verified the totals. Build skill should use them as-shown; lead can correct before contact.
* WhatsApp number `5562992347835` is the canonical contact. We use `https://wa.me/5562992347835` (shorter than `api.whatsapp.com/send?phone=...` and equally valid).
* No Google Maps URL was on the source. The address is verifiable, so we will construct a `https://www.google.com/maps/search/?api=1&query=...` link. Lead may want to swap for an embedded place ID later.
* No founder photo on source. Build leaves Rafael's section type-only with the R-mark svg. Lead may want to send a portrait for the next iteration.
