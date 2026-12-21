# Week-06 — Source Map

**Task:** Certificate Page Interactions and Frontend Behavior

All files in `code/` are exact, unmodified copies from `Yousafzai_Eggs_Trader_Website_5.0/`, preserving original relative paths. Every copy was verified via SHA-1 checksum against the original repository.

| Original Source Path | Copied Destination Path | SHA-1 (prefix) | Purpose / Task Support |
|---|---|---|---|
| `frontend/src/components/scenes/SceneCertificates.jsx` | `Week-06/code/frontend/src/components/scenes/SceneCertificates.jsx` | `5594505174` | Hover/focus portal preview state, CSS orbit pause, and unused modal CSS. |
| `frontend/src/index.css` | `Week-06/code/frontend/src/index.css` | `9114bce58b` | Global :focus-visible outline styles. |
| `frontend/src/hooks/useReveal.js` | `Week-06/code/frontend/src/hooks/useReveal.js` | `9690d2c04d` | Existing IntersectionObserver reveal hook reference. |
| `frontend/src/motion/StoryEngine.jsx` | `Week-06/code/frontend/src/motion/StoryEngine.jsx` | `482b2d6a73` | Motion context provider wrapping the SPA. |

> **Note on Existing Behavior:** In `SceneCertificates.jsx`, hover/focus triggers a floating `createPortal` preview tooltip and pauses the CSS orbit. Despite UI copy (`"click a badge"`) and existing modal CSS rules, no `onClick` / `onKeyDown` handler or modal JSX is wired in the original source.
