# Week 02 — Deliverables

## Responsive UI Checklist
- [x] Inspected shared `Layout.jsx` shell and `GlobalEnvironment.jsx` background layers.
- [x] Reviewed `Navbar.jsx` desktop links, active underline indicator, `Request Quote` CTA, and mobile drawer toggle.
- [x] Reviewed `FooterSection.jsx` brand block, 3-column link structure, and GSAP reveal.
- [x] Verified typography (`Space Grotesk`, `Inter`) and color palette (`#FBF7F0`, `#3F6231`, `#DE510A`) in `tailwind.config.js` and `index.css`.
- [x] Verified focus-visible accessibility ring (`2px solid #DE510A`) in `index.css`.
- [x] Documented responsive breakpoints (`<= 640px`, `<= 420px`) and `overflow-x: hidden` handling.

## Key Component References
| Component | Path | Role |
|---|---|---|
| `Layout` | `frontend/src/components/Layout.jsx` | Shared public page wrapper, scroll reset, `.sec-head` styles |
| `Navbar` | `frontend/src/components/Navbar.jsx` | Fixed glass header, 9-link navigation, mobile drawer |
| `FooterSection` | `frontend/src/components/FooterSection.jsx` | Brand footer, 3 link columns, social links, GSAP reveal |
| `CTASection` | `frontend/src/components/CTASection.jsx` | Shared call-to-action band with Quote Modal trigger |
| `QuoteModal` | `frontend/src/components/QuoteModal.jsx` | Shared B2B quote request modal |
| `FloatingSocials` | `frontend/src/components/FloatingSocials.jsx` | Persistent floating social action bar |
| `PageBanner` | `frontend/src/components/PageBanner.jsx` | Reusable full-screen/hero page banner |
