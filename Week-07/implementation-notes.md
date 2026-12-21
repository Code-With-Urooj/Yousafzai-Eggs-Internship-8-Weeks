# Week 07 — Implementation Notes (UI Testing Report)

## 1. Viewport Matrix & Overflow Results
Tested on local Vite dev server (`http://localhost:5173/` and `http://localhost:5173/about#certificates`):

| Screen | Desktop (`1440×900`) | Tablet (`768×1024`) | Mobile (`390×844`) |
|---|---|---|---|
| **Corporate Homepage** (`/`) | Pass (`1440px`, 0 overflow) | Pass (`768px`, 0 overflow) | Page `390px` (0 horizontal scroll); **UI issue:** `FloatingSocials` overlaps hero paragraph text on right edge |
| **Egg Liquid Journey** (`/` `.sc-journey-wrapper`) | Pass (50/50 sticky visual + 4 stages) | Pass (`768px` desktop split) | Pass (`< 768px` switches to `.mobile-journey-panel` with `4:3` image + horizontal stage tabs) |
| **Certificates / Legal Attachments** (`/about#certificates`) | Pass (orbital stage + hover/focus tooltip) | Pass (no page overflow) | Page `390px` (clipped by `overflow: hidden`); **UI issue:** inner orbital container measures `396.10px`, center hub overlaps `HACCP Certification` / `ISO 22000` labels |

## 2. Navigation, Buttons & Readability
- **Navbar:** Desktop links and `Request Quote` CTA render cleanly at `1440px`; mobile drawer toggle (`Menu`) displays cleanly at `390px`.
- **Buttons:** Primary Hero CTA (`Contact Us`), `CTASection` buttons (`Request a Quote`, `Talk to Us`), and Egg Liquid Journey mobile tabs (`min-height: 44px`) are readable and clickable.
- **Image Scaling:** Hero background slideshow, Egg Liquid Journey `4:3` mobile stage images, and desktop sticky `.visual-slide` images scale cleanly with `object-fit: cover`.

## 3. Motion & Smooth Scrolling
- **Lenis + GSAP:** Smooth scrolling via `Lenis` (`duration: 1.2`) and `ScrollTrigger.update` operates smoothly across `HomePage` and `AboutPage`.
- **Egg Liquid Journey Storytelling:** Scrolling through `.stage-block` elements on desktop updates `activeStageIndex` and crossfades the sticky left image across `Quality Laboratory`, `Cold Storage`, `Packaging`, and `Delivery`.
- **Certificates:** CSS orbit pauses on hover; hover/focus displays the portal tooltip, while click opens no modal (`0` dialogs).

## 4. Documented UI Issues
1. **Mobile Homepage (`390×844`):** `FloatingSocials` fixed right-edge bar slightly overlaps the right end of `.hero p.lead` text (`KPK,`), and the top eyebrow pill sits very close to the fixed navbar.
2. **Mobile Certificates (`390×844`):** `.cert-stage` / orbital ring (`396.10px` bounding box) exceeds `390px` width (clipped by `.cert-section { overflow: hidden }`), and `.cert-hub` overlaps adjacent badge labels (`HACCP Certification`, `ISO 22000`).
3. **Certificates Click Affordance:** Clicking a badge does not open a PDF modal despite `"click a badge"` copy.
4. **Backend API Network Call:** `GET http://localhost:4000/api/cms/all` fails with `net::ERR_CONNECTION_REFUSED` when backend is offline; frontend falls back to `defaultContent.js` without crashing.
