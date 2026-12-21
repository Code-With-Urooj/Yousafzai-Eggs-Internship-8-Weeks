# Week 01 — Implementation Notes (Repository Orientation Report)

## 1. Repository & Project Purpose
- **Source Repository:** `https://github.com/YUET-944/Yousafzai_Eggs_Trader_Website_5.0`
- **Live Deployment:** `https://yousafzai-eggs-trader-website-5-0.vercel.app/`
- **Purpose:** Corporate and B2B web application for **Yousafzai Agri Foods (Pvt) Ltd**, showcasing farm-to-market egg trading, pasteurized liquid egg processing, quality assurance, and a custom CMS admin portal (`/admin`).

## 2. Top-Level Repository Structure
```text
Yousafzai_Eggs_Trader_Website_5.0/
├── README.md
├── frontend/                 # React 19 + Vite 8 SPA, Tailwind CSS, GSAP, Lenis, R3F
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── vite.config.js
│   ├── vercel.json
│   ├── public/               # Static images (.webp/.png), SVGs, and PDF certificates
│   └── src/
│       ├── main.jsx          # ReactDOM createRoot entry
│       ├── App.jsx           # BrowserRouter routes, Lenis + GSAP ScrollTrigger setup
│       ├── index.css         # Tailwind directives + global CSS custom properties
│       ├── components/       # Shared layout, sections, SupplyChainJourney/, scenes/, admin/, egg-traders/
│       ├── pages/            # Public pages, egg-traders sub-pages, admin/ pages
│       ├── data/             # defaultContent.js, locations.js, teamData.js
│       ├── hooks/            # useMagneticHover.js, usePinSection.js, useReveal.js
│       ├── lib/              # api.js, careersApi.js, formatJobContent.jsx
│       ├── motion/           # GlobalEnvironment.jsx, MotionLibrary.js, StoryEngine.jsx
│       ├── story/            # StoryEngine.jsx
│       └── store/            # useCMSStore.js, useAuthStore.js, useQuoteModalStore.js
└── backend/                  # Express 5 + Sequelize (MySQL) + Mongoose + JWT + Cloudinary API
    ├── server.js
    ├── seed.js
    ├── package.json
    └── src/                  # Config/, Controllers/, Middleware/, Model/, Routes/, Utils/
```

## 3. React Single-Page Application (SPA) Architecture
- **Entry Point:** `frontend/index.html` mounts `<div id="root"></div>` and loads `/src/main.jsx`.
- **Root Rendering:** `frontend/src/main.jsx` renders `<App />` inside `<StrictMode>`.
- **Routing (`frontend/src/App.jsx`):**
  - Public corporate layout (`<Layout />`): `/`, `/about`, `/our-journey`, `/products`, `/solutions`, `/process`, `/quality`, `/our-team`, `/careers`, `/careers/:id`, `/contact`.
  - Secondary marketplace layout (`<EggTradersLayout />`): `/egg-traders/*`.
  - Admin routes (excluded from internship public scope): `/admin/login`, `/admin`.
- **Smooth Scrolling & Motion:** `App.jsx` initializes `Lenis` (`window.__lenis`), syncs it with `gsap.ticker`, and binds `lenis.on('scroll', ScrollTrigger.update)`.

## 4. UI Components, Scenes, and Admin Structure
- **Shared Public UI:** `Layout.jsx`, `Navbar.jsx`, `FooterSection.jsx`, `FloatingSocials.jsx`, `QuoteModal.jsx`, `PageBanner.jsx`.
- **Story / Scene Components (`src/components/scenes/`):** `SceneAboutHero.jsx`, `SceneChairman.jsx`, `SceneVisionMission.jsx`, `SceneEcosystem.jsx`, `SceneLegacy.jsx`, `SceneOurStory.jsx`, `SceneCertificates.jsx`, `SceneCTA.jsx`.
- **Egg Liquid Journey (`src/components/SupplyChainJourney/`):** `SupplyChainSection.jsx`, `StageData.js`, `JourneyStage.jsx`, `StickyScene.jsx`, `GuideCharacter.jsx`, `animations.js`.
- **Admin Panel (`src/components/admin/`, `src/pages/admin/`):** `AdminLogin.jsx`, `AdminApp.jsx`, `AdminDashboard.jsx`, `AdminJobs.jsx`, `AdminApplications.jsx`, `AdminQuotes.jsx`, `HeroEditor.jsx`, `ImageUpload.jsx`, etc. (marked supplementary only).

## 5. Three Approved Public Screens
1. **Corporate Homepage:** `frontend/src/pages/HomePage.jsx` (composes `HeroSection`, `SupplyChainSection`, `CTASection` inside `Layout`).
2. **Egg Liquid Journey:** `frontend/src/components/SupplyChainJourney/SupplyChainSection.jsx` + `StageData.js` (4 stages: *Quality Laboratory*, *Cold Storage*, *Packaging*, *Delivery*).
3. **Certificates / Legal Attachments:** `frontend/src/components/scenes/SceneCertificates.jsx` (rendered on `AboutPage.jsx` at `/about#certificates`, displaying 6 certification badges).

## 6. Frontend / Backend Separation
- **Frontend (`frontend/src/lib/api.js`):** Communicates via `fetch` to `VITE_API_BASE` (defaults to `http://localhost:4000` in dev, `https://main-api.yousafzaiagrifoods.com` in prod).
- **Resilience Fallback (`frontend/src/store/useCMSStore.js`):** Hydrates Zustand store with `defaultContent.js` so all public screens render without a running backend.
- **Backend (`backend/`):** Express 5 server with MySQL/Sequelize, MongoDB/Mongoose, JWT auth, and Cloudinary media upload — strictly outside the frontend internship scope.
