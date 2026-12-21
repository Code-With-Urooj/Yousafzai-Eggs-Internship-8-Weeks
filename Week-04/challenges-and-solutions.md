# Week 04 — Challenges and Solutions

1. **Minor Copy Typo in `StageData.js`**
   - *Observation:* Line 12 of `StageData.js` (`cold_storage`) reads `"Continuous 2–5°C controlled storage across nationwide  with IoT monitoring."` (missing noun after "nationwide" and double space).
   - *Approach:* Documented as an observed copy issue for future refinement; preserved original file per strict non-modification policy.

2. **Placeholder Asset Path in Stage 04 (`Delivery`)**
   - *Observation:* Stage 04 references `/images/placeholders/truck_delievry.webp` (note spelling `delievry` and `placeholders/` directory).
   - *Approach:* Verified the file path exists in `StageData.js` and documented it for asset hygiene tracking.

3. **Comment vs. Actual Stage Count**
   - *Observation:* Line 12 of `SupplyChainSection.jsx` comments `// Track active stage by index (0 to 4)`, while `StageData.js` exports 4 stages (indices `0` to `3`).
