# Week 02 — Implementation Notes (Shared Layout Review)

## 1. Shared Page Structure (`Layout.jsx` & `GlobalEnvironment.jsx`)
- **Wrapper:** `App.jsx` wraps all routes in `<StoryProvider>` and `<GlobalEnvironment>`, and public corporate routes render inside `<Layout />` (`frontend/src/components/Layout.jsx`).
- **Layout Composition:** `<Navbar />`, `<main className="page-enter"><Outlet /></main>`, `<FooterSection />`, `<FloatingSocials />`, `<QuoteModal />`, and a fixed `.back-top` button (visible when `window.scrollY > 600`).
- **Scroll Reset:** On `pathname` change, `Layout.jsx` resets scroll to top via `window.__lenis.scrollTo(0, { immediate: true })` (or `window.scrollTo`).
- **Shared Typography & Section Classes (`Layout.jsx`):**
  - `.sec-head` / `.sec-head.center`: Centered white card with `border-top: 4px solid #3F6231`, `border-radius: 24px`, `padding: 36px 40px`.
  - `.sec-title`: `Space Grotesk`, `clamp(1.9rem, 3vw, 2.7rem)`, `#3F6231`, weight `600`.
  - `.sec-sub`: `15.5px`, `rgba(20,20,20,0.68)`, `max-width: 720px`.
  - Responsive section padding: `120px 0` on desktop, `84px 0` (`<= 640px`), `64px 0` (`<= 420px`).

## 2. Header & Navigation (`Navbar.jsx`)
- **Positioning:** Fixed top glass header (`.nav-glass`, `z-index: 500`) that transitions to `.is-scrolled` when `window.scrollY > 30` (or always on non-home routes).
- **Navigation Links (9 routes):** Home (`/`), About Us (`/about`), Our Journey (`/our-journey`), Our Team (`/our-team`), Our Products (`/products`), Our Process (`/process`), Quality (`/quality`), Careers (`/careers`), Contact Us (`/contact`).
- **CTA & Mobile Drawer:** Includes `Request Quote` button triggering `useQuoteModalStore.openModal()`, plus a `.nav-mobile-toggle` hamburger button opening `.mobile-drawer` with full link list and mobile CTA.

## 3. Footer Pattern (`FooterSection.jsx`)
- **Background:** `#EEF2E6` soft sage tint with `80px 0 0` padding.
- **Structure:** Centered `.footer-brand` (logo in `#3F6231` pill box + tagline + Facebook/LinkedIn/X social links) and three link columns (`Company`, `Solutions`, `Resources`) sourced from `useCMSStore`.
- **Bottom Bar:** Copyright, locations (with `Malakand` normalized to `Peshawar`), developer credit, and a scroll-to-top button.
- **Motion:** GSAP `ScrollTrigger` animates `.footer-animate` elements (`y: 30 -> 0`, `stagger: 0.1`, `once: true`).

## 4. Typography, Color System & Tailwind CSS
- **Fonts (`index.html` & `tailwind.config.js`):**
  - Display: `'Space Grotesk', sans-serif`
  - Body: `'Inter', sans-serif`
  - Mono: `ui-monospace, SFMono-Regular, Menlo, monospace`
- **Color Tokens (`tailwind.config.js` & `index.css`):**
  - Background / Cream (`--primary`, `navy`): `#FBF7F0`
  - Primary Accent (`--accent`, `gold`): `#DE510A` / Dark `#B9320D` / Light `#FCF3D9`
  - Brand Green (`herb`): `#3F6231` / Soft `#55813F`
  - Body Text (`--text`): `rgba(20, 20, 20, 0.92)`
- **Styling Architecture:** Tailwind CSS v3 (`@tailwind base; @tailwind components; @tailwind utilities;`) is loaded in `src/index.css` alongside global CSS variables, focus-visible rings (`2px solid #DE510A`), and `.bg-base` / `.blueprint-grid` / `.ambient-glow` environment layers. Component-level styling is primarily implemented via inline `<style>{...}</style>` blocks inside each JSX component.

## 5. Observed Frontend Notes
- `body` sets `overflow-x: hidden` in `index.css` to prevent horizontal scrollbars.
- `Navbar.jsx` has 9 top-level links in `.nav-links-desktop`; on narrower laptop/tablet widths, link wrapping or crowding should be monitored against the mobile breakpoint.
- Duplicate `scroll-to-top` controls exist: `.back-top` in `Layout.jsx` (fixed bottom-right) and `.back-to-top` inside `FooterSection.jsx`.
