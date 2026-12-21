# Week 08 — Challenges and Solutions

1. **Separating Documented Claims from Actual Implementation**
   - *Challenge:* Several UI labels (e.g., `"click a badge"` in `SceneCertificates.jsx`) and unused CSS blocks suggested a click-to-open PDF modal existed.
   - *Solution:* Verified both JSX source code and live browser click behavior, confirming `0` modals open on click and documenting this accurately.

2. **Maintaining Zero Modifications to the Original Clone**
   - *Challenge:* Running `npm install` and `npm run build` inside `frontend/` for verification without dirtying Git status.
   - *Solution:* Confirmed `node_modules` and `dist` are in `.gitignore`; `git status` remains completely clean (`nothing to commit, working tree clean`).
