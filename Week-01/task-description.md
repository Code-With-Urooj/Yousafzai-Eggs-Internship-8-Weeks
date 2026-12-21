# Week 01 — Task Description

## Assigned Task
Review the **Yousafzai Eggs Trader Website 5.0** repository and establish the frontend development environment.

## Required Activities
1. Review the original repository `README.md`.
2. Understand the project purpose (corporate & B2B egg trading and liquid egg processing platform for Yousafzai Agri Foods & Poultry Farms).
3. Inspect the complete repository structure (`frontend/` and `backend/`).
4. Identify the dedicated frontend directory (`frontend/`).
5. Examine the React single-page application (SPA) structure (`index.html`, `src/main.jsx`, `src/App.jsx`).
6. Identify UI components, 3D scenes / scene components, and admin-panel structure.
7. Review the documented frontend setup sequence (`cd frontend && npm install && npm run dev`).
8. Identify the three approved public interface screens:
   - **Screen 1:** Corporate Homepage (`frontend/src/pages/HomePage.jsx`, route `/`)
   - **Screen 2:** Egg Liquid Journey (`frontend/src/components/SupplyChainJourney/SupplyChainSection.jsx` + `StageData.js`, rendered on `/`)
   - **Screen 3:** Certificates / Legal Attachments (`frontend/src/components/scenes/SceneCertificates.jsx`, rendered on `AboutPage.jsx` at `/about#certificates`)
9. Document the frontend/backend separation.

## Scope Boundary
- **Frontend Only:** No backend database, authentication, or Cloudinary services are modified or required for public frontend verification because `useCMSStore.js` provides `defaultContent.js` fallbacks.
