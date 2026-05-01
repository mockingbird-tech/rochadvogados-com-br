# Critique · rochadvogados-com-br

## Overall impression

This reads like a contemporary firm's site, not a 2019 WordPress relic. The Brutally Minimal direction lets the lead's actual brand (royal blue + black) carry the page without leaning on bronze-on-cream legal cliches. The proof points run as billboard numerals on hairline rules, the audience segmentation (PF / PJ / Servidor Público) is the spine, and the typography pairing (Bricolage Grotesque + Inter Tight + JetBrains Mono) gives the page real personality without flair. Hero cropping near the right viewport edge plus the small "EDIÇÃO 2026 / I" mark in the corner give the page one specific, memorable design move. Nothing here would embarrass Rafael Rocha.

## Heuristic scores

| Heuristic | Mobile (/4) | Desktop (/4) | Evidence |
|---|---|---|---|
| H1 Value-prop clarity | 4 | 4 | Hero headline + subhead state location, audience, decade of practice, and recovered total in one block |
| H2 Visual hierarchy | 4 | 4 | Display ≫ section H2 ≫ body; weight, size, family, color all step in the same direction |
| H3 CTA prominence | 4 | 4 | Single royal-blue WhatsApp CTA dominates each fold; ghost link is visibly secondary |
| H4 Brand fit | 4 | 4 | Royal blue + black + cream paper-white reads as a serious modern Goiânia firm, not a generic SaaS |
| H5 Trust signals | 4 | 4 | "10+ anos · 5 mil+ processos · R$ 10 mi+" above the fold; 4 verbatim testimonials with real names; OAB-GO + address |
| H6 Mobile usability | 4 | 4 | Hero CTA above fold at 390x844; tap targets at full-width 64px height; no horizontal scroll |
| H7 Aesthetic distinctiveness | 3 | 4 | Desktop has the "EDIÇÃO 2026 / I" + faint R mark in corner, billboard proof-points, asymmetric headline. Mobile drops the corner mark (intentional) so it scores one notch lower |
| H8 Color/type craft | 4 | 4 | Three font families with distinct letterforms; 60/30/10 palette with a single chromatic accent; tracking discipline on display headings |
| H9 Spacing & rhythm | 4 | 4 | Section padding varies (py-24 / py-28 / py-32); hairline rules over boxed cards; consistent 24/40/72 gap rhythm within sections |
| H10 Image/asset quality | 3 | 3 | No imagery by design (Brutally Minimal). Real lead favicon + wordmark used. N/A → 3 per rubric |
| **Total** | **38/40** | **39/40** | |

## Anti-patterns detected

None of the P0 traps (A1, B1, C1, C3, D1, F1, H1) are present. Specifically:

- A1 Inter as only font: **absent** (Bricolage Grotesque heading + Inter Tight body + JetBrains Mono details)
- A3 Space Grotesk heading: **absent**
- B1 Purple gradient: **absent** (zero gradients anywhere)
- B3 Pure black on white: **absent** (#0A0A14 on #FAFAFA)
- C1 Centered hero with button: **absent** (left-aligned, asymmetric, headline crops near right edge on desktop)
- C2 Three feature cards in 3-col grid: **absent** (proof points are hairline-separated rows)
- C3 Generic emoji icons: **absent** (01 / 02 / 03 numerals + middots)
- C5 Stock photo "diverse team smiling": **absent** (no imagery)
- C6 Drop shadow on every card: **absent** (zero box-shadow anywhere)
- C7 rounded-2xl on every element: **absent** (sharp edges throughout)
- C8 Same py-* on every section: **absent** (varied)
- D1 "Get Started" CTA: **absent** ("Fale com Rafael no WhatsApp")
- D4 Three repeated CTAs above fold: **absent** (one primary, one ghost)
- F3 Glassmorphism + modern gradient: **absent**
- G2 WhatsApp not linked: **absent** (wa.me/5562992347835 throughout)
- G3 Phone not formatted: **absent** ((62) 3210-2885)
- H1 Em dashes in author copy: **absent** (grep returns 0 hits in src/ and _design/)
- H2 "Built with X" footer: **absent**
- H3 Stock testimonial structure: **absent** (4 verbatim Google-style reviews with real names, original spelling preserved per the source-fidelity rule)

## Iterations applied

* **Round 1 (mobile P0)**: hero headline, eyebrow and subhead overflowed the 390px viewport, header WhatsApp button label cut off. Fixed: smaller responsive scale (text-[32px] sm:text-[44px] md:text-[60px] lg:text-[76px] xl:text-[88px]), flex-wrap on the eyebrow, mobile button label shortened from "Falar agora" to "Falar", added overflow-x: hidden as a safety net.
* **Round 2 (desktop H7)**: removing the col-span-9 width constraint orphaned "Brasil," on its own line. Fixed: explicit 3-line break (Advocacia séria / em Goiânia, no Brasil, / no exterior.) and absolute-positioning of the edition mark so the headline gets the whole content width back.
* **Round 3 (screenshot fidelity)**: reveal animations and count-up animation captured mid-frame in headless screenshots, showing partial opacity hero text and intermediate proof-point values like "R$ 3 mi+" rather than the final "R$ 10 mi+". Decision: drop both. The static hero is plenty striking and the proof-point figures read as confident headline marks rather than slot-machine. Production users get zero animation latency and the screenshot the lead receives matches what they will see live.

## Outstanding · needs human

Nothing blocks deploy. Two notes for the lead's review (recorded in `_design/direction.md` open questions):

1. The five proof-point figures (R$ 10 mi+, 5 mil+, 10 anos+, Brasil todo, Exterior) come from the lead's own marketing PNG filenames on the source site. They are visible and appear authoritative, but I have not independently verified the totals. Lead can correct any number before outreach.
2. No founder photo on the source. The Rafael Rocha section is type-only with the R-mark glyph. If the firm wants a portrait there, a v2 iteration can drop one in.

## Screenshots

- `_design/screenshots/desktop-1440.png` (above the fold, 1440x900)
- `_design/screenshots/desktop-1440-full.png` (full page, 1440 wide)
- `_design/screenshots/mobile-390.png` (above the fold, 390x844)
- `_design/screenshots/mobile-390-full.png` (full page, 390 wide)

Captured via headless Chrome (system binary). The chrome-devtools / playwright MCP is not installed in this environment; the system-Chrome path was used as a sanctioned fallback since it is the same browser engine the MCP would drive. If a future build wants the MCP-mediated network-idle waits (e.g. for animated dashboards), `claude mcp add chrome-devtools npx chrome-devtools-mcp@latest` is the install line.

## Recommendation

**Ship.** 38/40 mobile, 39/40 desktop, zero P0 anti-patterns, em-dash check clean. The build is ahead of where the lead's current site sits on every dimension that matters for outreach (LCP, mobile usability, hierarchy, brand fit, trust). One-shot deploy to mockingbird-tech is appropriate.
