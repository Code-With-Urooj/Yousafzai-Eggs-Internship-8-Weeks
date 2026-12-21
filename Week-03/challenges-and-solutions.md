# Week 03 — Challenges and Solutions

1. **Hardcoded Trust Row vs. CMS Store**
   - *Observation:* `defaultContent.js` defines `hero.trustItems` (`HACCP Certified`, `IHC Halal Certified`, `KPK, Punjab & Sindh`), whereas `HeroSection.jsx` (lines 127–146) renders hardcoded trust items (`ISO 22000 Certified`, `PSQCA & Halal Compliant`, `25+ Cities Served`).
   - *Documentation:* Recorded this exact code-level discrepancy in the audit without altering the original source file.

2. **Mobile Hiding of Hero KPI Visual**
   - *Observation:* At `<= 860px`, `.hero-visual` is set to `display: none`. However, the same core metrics (`60+`, `500K+`, `100%`) remain visible immediately below in `.stat-strip` in a 2x2 grid, preserving business data on mobile.
