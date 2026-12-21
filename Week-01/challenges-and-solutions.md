# Week 01 — Challenges and Solutions

1. **Full-Stack Repository Without Local MySQL/Backend Running**
   - *Observation:* The root `README.md` documents a MySQL + Express backend (`backend/`) for CMS and admin features.
   - *Resolution:* Verified that `frontend/src/store/useCMSStore.js` initializes from `frontend/src/data/defaultContent.js` and safely falls back when the API is unavailable, allowing full frontend verification without starting the backend or database.

2. **Locating the Three Approved Internship Screens**
   - *Observation:* The repository contains 11+ public routes plus `/egg-traders/*` and `/admin/*`.
   - *Resolution:* Inspected `App.jsx`, `HomePage.jsx`, `AboutPage.jsx`, `SupplyChainSection.jsx`, and `SceneCertificates.jsx` to map the exact file paths for the three approved screens:
     - Corporate Homepage: `frontend/src/pages/HomePage.jsx`
     - Egg Liquid Journey: `frontend/src/components/SupplyChainJourney/SupplyChainSection.jsx`
     - Certificates / Legal Attachments: `frontend/src/components/scenes/SceneCertificates.jsx`

3. **Distinguishing Active vs. Unused Files in `SupplyChainJourney/`**
   - *Observation:* `frontend/src/components/SupplyChainJourney/` contains `GuideCharacter.jsx`, `JourneyStage.jsx`, `StickyScene.jsx`, and `animations.js` alongside `SupplyChainSection.jsx` and `StageData.js`.
   - *Resolution:* Verified that `HomePage.jsx` imports `SupplyChainSection.jsx`, which directly imports `StageData.js` and `gsap`/`ScrollTrigger`.
