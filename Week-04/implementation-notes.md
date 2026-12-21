# Week 04 — Implementation Notes (Egg Liquid Journey Review)

## 1. Location & Integration
- **Component:** `frontend/src/components/SupplyChainJourney/SupplyChainSection.jsx`
- **Data Source:** `frontend/src/components/SupplyChainJourney/StageData.js`
- **Mounted In:** `frontend/src/pages/HomePage.jsx` (immediately below `<HeroSection />`).

## 2. Four Processing Stages (`StageData.js`)
| # | ID | Heading | Key Description & Badge | Image Asset |
|---|---|---|---|---|
| 01 | `quality` | **Quality Laboratory** | Salmonella swabs, Haugh unit testing, candling, and USDA grading · `TRIPLE INSPECTION PROCESS` | `/images/client-final/Process_line.webp` |
| 02 | `cold_storage` | **Cold Storage** | Continuous 2–5°C controlled storage with IoT monitoring · `MAINTAINED AT 2-5°C` | `/images/client-final/cold-storage-products.webp` |
| 03 | `packaging` | **Packaging** | Client-specified liquid egg packaging with complete batch traceability labels · `BATCH TRACEABILITY` | `/images/client-final/whole-egg-liquid-product.webp` |
| 04 | `delivery` | **Delivery** | Refrigerated last-mile delivery with real-time GPS and temperature logging · `TEMPERATURE MONITORED FLEET` | `/images/placeholders/truck_delievry.webp` |

## 3. Desktop Layout & Motion (`window.innerWidth >= 768`)
- **50/50 Split:** `.journey-visual` (`width: 50%`, `position: sticky; top: 0; height: 100vh`) on the left, `.journey-content` (`width: 50%`, `padding: 140px 80px`) on the right.
- **Sticky Crossfade:** Each stage renders a `.visual-slide` with `opacity: 0; transform: scale(0.95)` transitioning to `.active` (`opacity: 1; transform: scale(1)`) over `0.8s ease-in-out`.
- **GSAP ScrollTrigger:** `gsap.context` creates a `ScrollTrigger` for each `.stage-block` (`start: 'top center+=100'`, `end: 'bottom center-=100'`) that updates `activeStageIndex` on `onToggle`. Active blocks transition from `opacity: 0.3; translateX(20px)` to `opacity: 1; translateX(0)` with a `#DE510A` left border.
- **Lenis Sync:** `App.jsx` binds `lenis.on('scroll', ScrollTrigger.update)` so ScrollTrigger stays synchronized with smooth scrolling.

## 4. Mobile Layout (`window.innerWidth < 768`)
- Switches via `isMobile` state to `.mobile-journey-panel` (`max-width: 560px`, `padding: 0 20px`).
- Displays `.mobile-story-intro`, a `4:3` `.mobile-stage-image` card (`min-height: 260px`, `max-height: 390px`), `.mobile-stage-content` (`aria-live="polite"`), and a horizontally scrollable `.mobile-stage-selector` with snap tabs (`01`–`04`, `min-height: 44px`).
- Clicking a tab updates `activeStageIndex` and calls `scrollIntoView({ behavior: 'smooth', inline: 'center' })`.
