# Week 08 — Implementation Notes (Final Frontend Review & Evidence)

## 1. Repository Reference
- **GitHub Repository:** `https://github.com/YUET-944/Yousafzai_Eggs_Trader_Website_5.0`
- **Live URL:** `https://yousafzai-eggs-trader-website-5-0.vercel.app/`
- **Local Clone:** `INTERNSHIP-8-WEEKS/Yousafzai_Eggs_Trader_Website_5.0` (branch `main`, clean working tree)

## 2. Final Walkthrough of the Three Approved Public Screens
1. **Corporate Homepage (`frontend/src/pages/HomePage.jsx`, route `/`):**
   - Hero section (`HeroSection.jsx`), 3-image slideshow, KPI counters, 4-column `.stat-strip`, and `CTASection.jsx` render cleanly with `defaultContent.js` fallback.
   - Consistent navigation via `Navbar.jsx` and `FooterSection.jsx`.
2. **Egg Liquid Journey (`frontend/src/components/SupplyChainJourney/SupplyChainSection.jsx` + `StageData.js`):**
   - Desktop (`>= 768px`) renders 50/50 sticky visual crossfade driven by GSAP `ScrollTrigger` + Lenis smooth scroll across 4 stages (*Quality Laboratory*, *Cold Storage*, *Packaging*, *Delivery*).
   - Mobile (`< 768px`) renders `.mobile-journey-panel` with `4:3` stage image and horizontal snap tabs.
3. **Certificates / Legal Attachments (`frontend/src/components/scenes/SceneCertificates.jsx`, route `/about#certificates`):**
   - Renders `"Our Certificates / Legal Attachments"` with 6 orbital certification badges (`HACCP Certification`, `ISO 22000`, `Halal Certification`, `SECP`, `Chamber of Commerce`, `Islamabad Chamber of Commerce`).
   - Hover/focus triggers the `createPortal` floating preview tooltip; clicking a badge does not open a modal (verified `0` dialogs).

## 3. Three Approved Public-Screen Evidence Entries
1. **Screen 1 — Corporate Homepage:** `evidence/01-corporate-homepage.png` (`http://localhost:5173/`, `1440×900`)
2. **Screen 2 — Egg Liquid Journey:** `evidence/02-egg-liquid-journey.png` (`http://localhost:5173/` scrolled to `.sc-journey-wrapper`, `1440×900`)
3. **Screen 3 — Certificates / Legal Attachments:** `evidence/03-certificates-legal-attachments.png` (`http://localhost:5173/about#certificates`, `1440×900`)

## 4. Supplementary Admin-Interface Evidence (Not an Internship Task Screen)
- **Supplementary Only:** `evidence/supplementary-admin/admin-login-supplementary.png` (`http://localhost:5173/admin/login`, `1440×900`).
- Included solely as supplementary repository context; `/admin` and `/admin/login` are outside the three-screen public frontend internship scope.

## 5. Project Scope & Limitations
- **Scope:** Strictly frontend-only audit and verification of the three approved public screens.
- **Limitations:**
  - Backend API (`http://localhost:4000`), MySQL/Sequelize, MongoDB, JWT admin auth, and Cloudinary uploads were not run or modified (`GET /api/cms/all` returned `ERR_CONNECTION_REFUSED`, handled by `defaultContent.js`).
  - No source files in the original repository were modified.

## 6. Future Improvement Recommendations (Based Strictly on Observed Issues)
1. **Wire Certificate Click-to-View Modal (`SceneCertificates.jsx`):** Connect `onClick` / `onKeyDown` handlers on `.cert-token` to render the already-styled `.cert-backdrop` / `.cert-viewer` PDF modal (or update `"click a badge"` copy if hover-only is intended), and add touch-friendly preview support.
2. **Fix Mobile Orbital Overlap (`SceneCertificates.jsx`):** At `390×844`, adjust `.cert-stage` / `--ring` / `.cert-hub` sizing so the orbital ring fits within `390px` and `.cert-hub` does not overlap adjacent badge labels, and increase `.tok-name` from `10px` to `>= 12px`.
3. **Avoid Mobile Hero Text Overlap (`FloatingSocials.jsx` / `HeroSection.jsx`):** At `390×844`, adjust `FloatingSocials` placement or right padding on `.hero` so fixed social icons do not overlap the hero lead paragraph (`KPK,`).
4. **Localize Certificate Icons (`SceneCertificates.jsx`):** Replace the 5 external `encrypted-tbn0.gstatic.com` icon URLs in `CERTS` with local `.webp` assets in `public/images/certificates/` (matching `islamabad-chamber-commerce.webp`).
5. **Fix Minor Copy & Asset Naming (`StageData.js` & `HeroSection.jsx`):** Fix `"across nationwide  with IoT monitoring"` in `StageData.js` line 12, rename `truck_delievry.webp` out of `placeholders/`, and align `HeroSection.jsx` trust badges with `defaultContent.js` `hero.trustItems`.
