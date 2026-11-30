# FORENSIC SPEC — Agrumea Farm (reference) → Wildstem Florist (rebuild)

## Reference identity (verified 2026-11-30)
- Awwwards page: https://www.awwwards.com/sites/agrumea-farm
  - SOTD Nov 5, 2026 — score 7.33/10 (Design 7.4, Usability 7.29, Creativity 7.23, Content 7.4)
  - Dev Award 7.58/10. Product Honors Oct 2026. By Studio K95 (username studio_k95).
  - Awwwards element videos: Hover (tags: hover, product, matter.js), Loading (tags: loading, gravity, vector),
    Hero – Home (tags: slider, slider products, carousell, scroll), Product Page.
- Live site: https://www.agrumeafarm.it/ → 301 → https://www.agrumeafarm.it/en (fetched 200, 149,275 bytes, 2026-11-30)
  - Title: "Agrumea Farm | Jams, pestos and flavours of Sicily"
  - Description (SEO): "Agrumea Farm transforms Sicilian citrus fruits, other fruits and produce into
    artisanal jams, pestos and preserves with an authentic flavour"
- CMS: Prismic (`cms:home:en-gb`, `cms:products:en-gb`, `cms:navigation:en-gb`, `cms:footer:en-gb`),
  images on `images.prismic.io` / `agrumea-site.cdn.prismic.io`, payload at `/en/_payload.json`.

## Stack (verified from fetched HTML/CSS/JS)
- Framework: Nuxt (SSR, `_nuxt/*.js` chunks, `_payload.json`). Prismic headless CMS.
- Motion: GSAP + ScrollTrigger (58× "gsap", 19× "scrollTrigger" in main bundle `B5Ey9qla.js`, 569 KB),
  Lenis smooth scroll (34× "lenis" in same bundle; `html.lenis` CSS rules in inline `<style>`).
- Physics: matter-js (4 mentions in main bundle; Awwwards "Hover" element tagged matter.js,
  "Loading" tagged gravity) — used for the loader's falling/gravity elements and hover physics.
- Three.js: claimed in the Awwwards description ("blending Sicilian heritage with Three.js, Nuxt, GSAP
  and smooth Lenis interactions") but **NOT found** in any home-page JS chunk fetched (no "three" string
  in the 12 `_nuxt/*.js` files). Unverified — possibly in a product-page chunk or the WebGL is CSS/canvas.
- Fonts: Adobe Typekit `use.typekit.net/yey3ruw.css` — **Ivystyle Sans** (`--font-sans`, fallbacks
  "Avenir Next", "Helvetica Neue", Helvetica, Arial) and **Ivymode** serif (`--font-serif`, fallbacks
  "Iowan Old Style", "Palatino Linotype", "Book Antiqua", Palatino, serif).
- No external CSS framework; hand-rolled 12-column grid, CSS custom properties in an inline `<style>`.

## Design tokens (verbatim from the live site's inline `:root`)
- `--color-orange: #e94e1b` — primary accent / CTA text
- `--color-border: #762530` — deep maroon; body text colour, borders
- `--color-white: #fdf3eb` — warm cream page background
- `--color-yellow: #f39200`
- `--border-round: 15px`
- `--container-padding: clamp(30px, 2vw, 40px)`
- `--grid-columns: 12`, `--grid-gap-x: clamp(12px, 1.45vw, 30px)`
- `--header-logo-width: clamp(126px, 10vw, 152px)`; `--header-pad-y: 30px`
- Type scale: `--text-small: .875rem`, `--text-base: 1rem`,
  `--text-medium: clamp(1.125rem, 1.085rem + .165vw, 1.25rem)`, `--text-large: 2rem`,
  `--text-hero: clamp(4.1rem, 2.65rem + 5.95vw, 999999px)`,
  `--text-display: clamp(4rem, 2.9rem + 11vw, 999999px)`; line-heights 1 / 1.3
- Spacing: `--space-s: 2.5rem`, `--space-xs: 3.75rem`, `--space-l: 6.25rem`,
  `--space-xl: clamp(6rem, 12.5rem, 999999px)`; `.product-section { padding-top: var(--space-xl) }`
- Eases: `--ease-premium: cubic-bezier(.645,.045,.355,1)`, `--ease-soft: cubic-bezier(.22,1,.36,1)`,
  `--ease-out-expo: cubic-bezier(.16,1,.3,1)`, `--ease-don-expo: cubic-bezier(.19,1,.22,1)`
- Page transition: `--page-transition-duration: 1.8s`, `--page-cover-duration: .9s`,
  `--page-lift-duration: 975ms`, `--page-jar-exit-duration: .42s`, `--page-jar-fade-duration: .35s`
- Hero jar vars: `--ph-jar-w: clamp(380px, 24vw, 99999px)`, jar aspect 630:1013,
  `--ph-jar-peek: .3`, `--ph-jar-bottom` negative offset (jar peeks from below the fold)
- Global: `scrollbar-width: none`, scrollbars hidden; cream body, maroon text, antialiased;
  skip-link orange; focus ring maroon on cream.

## Routes (from nav payload + HTML links)
- `/en` Home · `/en/dispensa` Pantry (product index) · `/en/produzione` Production ·
  `/en/experience` Experience · `/en/chi-siamo` About · `/en/contatti` Contacts ·
  Shop → external https://www.riblo.it/agrumea-farm/ (new tab) · `/en/privacy`
- Product pages: `/en/dispensa/<slug>` — 10 products (below). Language switch IT / EN,
  auto-redirect script (bot-safe, localStorage `agrumea:lang`).

## Home page structure (verified)
The home payload's `hero` object has title/subtitle/description/image/cta/items all `null` and
theme `light` — the hero is **not** a copy block. It is the product slider, driven by the 10-product list.
1. **Loader** — full-screen cream overlay, gravity/falling vector shapes (matter.js), % counter
   ("0%" visible in SSR HTML). Exits into the hero.
2. **Header** — fixed; wordmark logo left, primary nav (Home / Pantry / Production / Experience),
   secondary (About / Contacts / Shop), IT·EN switch. Full-screen overlay menu on mobile with huge
   vertically-stacked letter-spaced links (SSR shows "m m e e n n u u c c l l o o s s e" menu/close).
3. **Hero — jar slider** (`CmsHomePage` CSS, class `.jar-slider`, `data-v-a006feed`):
   - Full viewport height (`height: var(--app-height)` = 100svh), cream bg, `overflow: hidden`.
   - Angled marquee: `.jar-slider__marquee` — `top: 55%` (43% ≤1024px, 45% ≤480px), `width: 100vw`,
     `height: 560px`, `transform: rotate(10deg)`; items 200×320px (24.33vw × 39.13vw on mobile).
   - Draggable track (`cursor: grab/grabbing`, `touch-action: none`), infinite loop of the 10 product
     jars; parallax on pointer (`--jar-parallax-x/y` shift the shape layer −14px/−10px and badge −10px/−8px).
   - Bottom shape layer: huge SVG arch/backdrop (`back-slider-home.svg`, `width: clamp(750px, 80vw, 9999px)`,
     120vw on mobile), intro fade/translate.
   - Rotating circular text badge (`circle-text-en.svg`, `width: 90%`, top 20%, rotation
     `--jar-circle-rotation`, intro rotation −18deg).
   - Circular CTA bottom-centre: cream pill 94–112px, orange text, soft maroon shadow
     (`0 18px 38px color-mix(border 16%)`).
   - Prompt "Scroll to discover" (serif, uppercase, letterspaced, fades/slides in with .18s delay).
   - Fly-out state: `.is-flying-out` fades/scales items to .94 over .42s (page transition: jar exits,
     cover .9s, lift 975ms, total 1.8s).
   - Each jar card: product photo (unlabelled jar, 995×1600) + fruit SVG illustration + per-product
     `themeColor` pastel background tint.
4. **Below the hero (site-wide, verified via product data + Communication Arts slide tour):**
   - Featured product story (e.g. "SICILIAN CAPONATA — savoury, made in Sicily, Italy").
   - "THE OTHER PRODUCTS" grid — product cards with theme-colour backgrounds.
   - "FLAVOUR WORKSHOP (FROM PLANT TO JAR)" experience banner with photo.
   - Footer: logo, company "Azienda Agricola Sebastiano Piazza", VAT, two addresses (Catania +
     Floridia), Instagram, contact line "Do you have a question… Drop us a line, we'd be delighted
     to tell you all about Agrumea Farm." + `info@agrumeafarm.it`, "©2026 | Agrumea Farm".

## Products (all 10, from the payload — name / category / themeColor / note)
1. Smeraldo — Pistachio Pesto / Savoury / #E6FFC7 / "Enveloping pesto… pistachios (65%)…"
2. Orange Marmalade / Marmelade and Jams / #FFE9D7 / "Fresh and citrusy, perfectly balancing sweet and bitter notes."
3. Sicilian Caponata / Savoury / #F0CFE5 / "Rich in notes and flavors, like Baroque music: sweet and sour, and irresistible!"
4. Iblean Red Pesto / Savoury / #F8C8D0 / "All the warmth of Sicily in a rich, enveloping pesto."
5. Strawberry and Goji Berry Jam / Marmelade and Jams / #FFC6B8 / "With a fresh, exotic flavor. Bright ruby color and a smooth texture."
6. Smeralda — Pistachio Cream / Spreadable Creams / (no themeColor in payload; green) / "Sweetly flavored and enveloping. Bright green color, spreadable texture."
7. Extra Black Mulberry Jam / Marmelade and Jams / #D7DEF2 / "Intense and deep flavor… brilliant deep purple color."
8. Sweet and Sour Onions / Savoury / (no themeColor) / "Soft, fragrant, and perfectly balanced between sweet and tangy."
9. Mennullata — Almond Spread / Spreadable Creams / #F0D6C5 / "Sweetly flavored and enveloping. Spreadable texture." (almonds 40%)
10. Pear and Cinnamon Jam / Marmelade and Jams / #F1FBBF / "Delicate and enveloping, the natural sweetness of the pear is balanced by the spicy warmth of cinnamon."
- Each product also carries: weights (190g / 1kg / 3kg etc.), ingredients, tips/pairings, conservation,
  gallery (3 photos), fruit SVG illustration, hero title with `<br>`, labelled + unlabelled jar images.

## Motion system (verified)
- Lenis smooth scroll + GSAP ScrollTrigger reveals; `[data-text-reveal]` word/line masked reveals
  (`.is-text-reveal-pending` hidden until ready).
- Hero: intro choreography (shape fades up 24px, badge fades/rotates in from −18deg, prompt rises 28px),
  pointer parallax, drag inertia on the marquee, scroll-linked rotation of the circular badge.
- Page transitions: 1.8s total — jar fly-out (.42s), cover wipe (.9s), content lift (975ms).
- Loader: gravity-falling vector shapes + % counter.

## What was NOT verified
- Exact below-hero home section order/copy (home SSR renders only nav + loader; content is
  client-rendered from Prismic; the grid/workshop sections are confirmed to exist on the site via the
  Communication Arts slide tour and the pantry/experience routes, but their home-page order is inferred).
- Three.js usage (claimed by Awwwards, absent from home JS chunks).
- Exact Typekit font files (licence-gated); rebuild uses locally vendored lookalike fonts.
- Exact SVG artwork (fruit illustrations, arch shape, circular text) — recreated as original SVGs.
- Mobile menu internals beyond the SSR letter-spaced labels.

## Rebuild mapping — Wildstem Florist (imaginary, Hyderabad)
- Same tokens (cream #fdf3eb, maroon #762530, orange #e94e1b, yellow #f39200, 15px radius,
  12-col grid, same type scale, same eases, same 1.8s transition language).
- Jar slider → **bouquet slider**: same 100svh, 10° angled draggable marquee, arch shape layer,
  rotating circular badge, circular CTA, "Scroll to discover" prompt, per-bouquet pastel themeColor.
- Pantry → **Collection** (bouquet index) · Production → **Grown** · Experience → **Workshop**
  ("STEM-TO-VASE WORKSHOP — FROM FIELD TO BOUQUET") · About · Contacts · Shop → "Order" (in-page).
- 10 products → 10 invented bouquets with the same pastel theme colours, weights → stem counts,
  ingredients → stem lists, tips → care notes. No real prices, address, phone, or staff names.
- Product page → in-page detail overlay with the same fly-out/cover/lift transition language.
- Stack: static single-file `index.html` + locally vendored Lenis + GSAP/ScrollTrigger
  (`vendor/`), locally vendored fonts, Local JPEGs in `images/` (downloaded from Unsplash, each verified 200 before download). No CDN at runtime.
