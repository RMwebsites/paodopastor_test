---
name: Pão do Pastor — Padaria artesanal — design system
based_on: Oura DESIGN.md (https://getdesign.md/oura/design-md)
colors:
  char: #26221F (charcoal — primary)
  crust: #A8743F / text #8A5C2E
  flour: #F8F3EA
  flour-2: #EFE6D6
  ink: #26221F
typography: Libre Caslon Display + Libre Caslon Text (italics) + Public Sans
---

## Concept
**Pão da semana** — the hero is a charcoal menu board with dotted leaders (the weekly menu lives here); 'Com tempo' is a four-stage process timeline that fills with scroll; workshops/encomendas tiles; near-square radii (4–6px) for a crafted, bakery-paper feel. Live open/closed status.

## Kept from Oura
Warm paper canvas, high-contrast serif display, earth accent used for details only, dark band for the baker.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Charcoal #121110 · crust orange #E0702A · flour white. No beige, cream or pastel backgrounds.
- **Typography:** IM Fell English (letterpress) + Inter Tight.
- **Slogan policy:** only the client's own words from Instagram. Real bio slogan verbatim: "Um lugar para ficar mais um pouco".
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @paodopastor):** charcoal #121110 · logo terracotta #C9745D (logo #C26C55) / light #DB957C · olive #313B22 (process section) · sage #A3B28F muted text. Replaces crust orange.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).
