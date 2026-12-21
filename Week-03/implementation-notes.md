# Week 03 — Implementation Notes (Homepage Review)

## 1. Homepage Composition (`frontend/src/pages/HomePage.jsx`)
`HomePage.jsx` renders three sequential sections inside `<Layout />`:
1. `<HeroSection />` — Full-viewport hero header (`id="home"`) + `.stat-strip` band.
2. `<SupplyChainSection />` — Egg Liquid Journey interactive showcase (covered in Week 04).
3. `<CTASection />` — Bottom conversion band with Quote Modal trigger and Contact link.

## 2. Hero Section (`frontend/src/components/HeroSection.jsx`)
- **Background Slideshow (`HeroSlideshow`):** Cycles every 6 seconds across 3 local `.webp` assets:
  - `/images/client-final/whole-egg-liquid-product.webp`
  - `/images/client-final/Process_line.webp`
  - `/images/client-final/cold-storage-products.webp`
  With a warm cream/orange radial gradient overlay (`.slide-overlay`) fading into `#FBF7F0`.
- **Left Column (Copy & CTA):**
  - Eyebrow pill: `Egg Trading & Poultry Farms — Since 1960`
  - `<h1>`: `{hero.h1Line1} / Built for {hero.h1Highlight}` (`Space Grotesk`, `clamp(2.6rem, 4.6vw, 4.3rem)`, gradient text on `<em>`).
  - Lead paragraph: `Yousafzai Agri Foods is a leading supplier and distributor of high-quality fresh eggs in KPK, Pakistan...`
  - Primary CTA: `<Link to="/contact">` (`Contact Us`) styled with `.btn-gold.btn-shine` and `[data-ripple]`.
  - Trust Row: Three hardcoded trust badges (`ISO 22000 Certified`, `PSQCA & Halal Compliant`, `25+ Cities Served`).
- **Right Column (`.hero-visual`):**
  - Mouse-parallax container (disabled when `prefers-reduced-motion: reduce` is active).
  - Central `.hv-core` with 2x2 Lucide icon grid (`Truck`, `Store`, `ChefHat`, `Factory`).
  - 3 floating KPI cards (`.hv-card.c1/c2/c3`) animated by `Counter` (`60+ Years of experience`, `100% Halal certified`, `500K+ Eggs traded weekly`).
- **Stat Strip (`.stat-strip`):**
  - 4-column grid (`repeat(4, 1fr)`): `60+` Years of experience, `500K+` Eggs traded weekly, `3` Provinces covered, `100%` Halal certified supply.

## 3. Call-to-Action Section (`frontend/src/components/CTASection.jsx`)
- Centered `.cta-band` card with subtle grid background (`.cta-bg-grid`) and green glow orb (`.cta-glow-orb`).
- GSAP `ScrollTrigger` entrance animation on `.cta-animate` (`start: 'top 85%'`, `once: true`).
- Dual actions: `Request a Quote` button (opens `QuoteModal` via `useQuoteModalStore`) and `Talk to Us` link (`/contact`).

## 4. Responsive Behavior
- **Desktop (`> 860px`):** 2-column `.hero-grid` (`1.05fr 0.95fr`, `gap: 60px`), 4-column `.stat-strip`.
- **Tablet / Mobile (`<= 860px`):** `.hero-grid` collapses to 1 column, `.hero-visual` is hidden (`display: none`), `.stat-strip` switches to 2 columns (`repeat(2, 1fr)`).
- **Small Mobile (`<= 480px`):** Hero padding tightens (`120px 0 60px`), `.lead` font-size `16px`, `.stat-strip` padding `32px 20px`.
