# Week 06 — Challenges and Solutions

1. **Discrepancy Between UI Affordance Text and Implemented Click Behavior**
   - *Observation:* The hub label says `"click a badge"` and modal CSS exists in `SceneCertificates.jsx`, yet clicking a badge does nothing because no `onClick` handler or modal JSX is wired up.
   - *Resolution:* Documented as a verified gap in the interaction audit without modifying the original repository, adhering strictly to the non-fabrication and non-modification rules.

2. **Touch Device Interaction Limitation**
   - *Observation:* `showPreview` returns early when `canHoverRef.current` is `false` (touchscreens), meaning mobile/tablet users cannot trigger the floating preview tooltip or view the `.sub` description.
   - *Resolution:* Recorded in Week 06 behavior checklist and Week 08 future recommendations.
