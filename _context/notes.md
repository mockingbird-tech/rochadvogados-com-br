# Notes — rochadvogados.com.br

## What the current site is

A 2019-era WordPress + Elementor build for a mid-size Goiânia law firm. Loads a 175 KB HTML doc, lazy-loads images via a placeholder swap (visible flash), no hero photo (placeholder shows then never resolves a real image), missing H1, 22 images without alt text, LCP 4.8s. Footer copyright says 2019. The branding (logo, palette) is actually solid; the implementation is what dates it.

## What to keep

* The logo. The black diamond R mark with the blue cuboid stroke is distinctive and reads "law firm" without being generic.
* The royal blue + black + white palette. Don't drift to navy + gold (the default "law firm" cliché).
* The three-audience segmentation: Pessoa Física / Pessoa Jurídica / Servidor Público. This is the spine of the site, not the long practice-area list.
* The five proof-points: 10+ anos, 5k+ processos, R$ 10mi+ recebidos, atendimento em todo Brasil, atendimento internacional.
* The phrase "Sua satisfação é nossa missão". Strong, owned line.
* Practice-area list (16 items). Worth showing as a chip grid or accordion, not 16 cards.

## What to fix or drop

* No real hero image. Replace with typographic + geometric hero, possibly an abstract treatment of the R mark, or a confident gradient.
* No H1, no og:image, no meta description of the right length. Build skill must set these in `<head>`.
* "Para contratar um advogado, chame no Whatsapp abaixo" is functional but flat. Stronger hero copy: lead with authority + the audience segmentation, or with a proof point.
* No team page, only Rafael Rocha is identifiable as founder. Don't fabricate other team members. Show one founder card or skip the team section entirely.
* Testimonials are real but rough. Keep verbatim with the original spelling (people respond to authentic Google-review-style voice), don't over-polish.
* Copyright 2019 is a trust killer. New site footer should show a current year auto-derived.

## Stack-specific gotchas

* The current site has a heavy stack (WP + Elementor + jQuery + GA + GTM). Strip all of that. The Astro rebuild should ship < 50 KB JS.
* WhatsApp number `5562992347835`: API URL works (`api.whatsapp.com/send?phone=…`). `wa.me/5562992347835` is shorter and equally valid; build skill can pick.
* No Google Maps URL was visible on the homepage. Address is verifiable (Setor Marista, Goiânia). Build skill can construct a maps query URL: `https://www.google.com/maps/search/?api=1&query=Avenida+D+419+Setor+Marista+Goiânia`.

## Open questions for the user

1. Three-audience segmentation as the primary IA hook (Pessoa Física / Jurídica / Servidor Público), or flat practice-area grid?
2. Lead Hero with proof-point ("R$ 10 milhões recuperados em 10+ anos de atuação") or with positioning ("Advocacia séria em Goiânia, no Brasil e no exterior")?
3. Founder profile prominence: dedicated About section with Rafael Rocha named, or keep impersonal "nossa equipe"?
