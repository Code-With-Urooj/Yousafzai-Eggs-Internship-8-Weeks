# Week 05 — Challenges and Solutions

1. **External `encrypted-tbn0.gstatic.com` Image URLs**
   - *Observation:* Five of the six certificate icons in `CERTS` load from `encrypted-tbn0.gstatic.com` rather than local `public/images/certificates/`, whereas only `Islamabad Chamber of Commerce` uses a local `.webp` asset.
   - *Risk:* External Google thumbnail URLs can break or fail under strict CSP/offline conditions. Documented for future asset localization.

2. **Small Badge Label Size on Mobile**
   - *Observation:* At `<= 700px`, `.tok-name` drops to `10px` and `.cert-hub small` drops to `8.5px`, which is below typical 12px mobile readability guidelines.
