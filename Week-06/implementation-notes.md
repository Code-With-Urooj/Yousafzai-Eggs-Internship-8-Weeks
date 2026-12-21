# Week 06 — Implementation Notes (Certificate Interactions Review)

## 1. Client-Side State (`SceneCertificates.jsx`)
- `previewIdx` (`useState(null)`): Stores the index (`0`–`5`) of the currently hovered or focused certificate badge.
- `previewRect` (`useState(null)`): Stores `{ left, top }` coordinates from `target.getBoundingClientRect()` to position the floating tooltip.
- `canHoverRef` (`useRef(false)`): Tracks `window.matchMedia('(hover: hover) and (pointer: fine)')` so floating hover previews only activate on pointer devices.
- `previewTimerRef` (`useRef(null)`): Manages a `180ms` close delay (`schedulePreviewClose`) so moving the pointer onto the floating tooltip does not immediately dismiss it.

## 2. Implemented Interactions
1. **Orbital Animation & Hover Pause:**
   - `.cert-orbit` rotates continuously (`certSpin 26s linear infinite`), while `.tok-inner` counter-rotates (`certSpinRev 26s linear infinite`) to keep badges upright.
   - Hovering `.cert-stage` pauses both animations (`animation-play-state: paused`).
2. **Badge Hover / Focus Scale & Shadow:**
   - `.cert-token:hover .cert-seal-wrap` applies `transform: scale(1.07) rotate(-4deg)` and an orange shadow (`rgba(222,81,10,0.35)`).
   - `.cert-token:focus-visible .cert-seal-wrap` renders a `3px solid rgba(222,81,10,0.45)` focus outline.
3. **Floating Preview Tooltip (`createPortal`):**
   - `onMouseEnter` and `onFocus` call `showPreview(i, e.currentTarget)`, rendering `.cert-preview-floating` into `document.body` with `CERTS[previewIdx].title` and `CERTS[previewIdx].sub`.
   - Note: The floating tooltip has `aria-hidden="true"`.

## 3. Critical Verification Finding: Click / Modal Viewing Affordance
- Although the UI copy states `"Select a certificate to view it."` (`.sec-sub`) and `"click a badge"` (`.cert-hub small`), **and** lines 411–611 of `SceneCertificates.jsx` contain unused CSS for `.cert-backdrop`, `.cert-viewer`, `.cert-modal-head`, `.cert-frame`, and `.cert-close`:
  - `.cert-token` is a `<div tabIndex={0}>` with **no `onClick` handler** and **no `onKeyDown` (`Enter`/`Space`) handler**.
  - No modal or PDF viewer JSX is rendered when a badge is clicked.
- This is documented accurately rather than assuming a click-to-view modal is active.

## 4. Accessibility & Frontend/Backend Boundary
- **Accessibility:** Badges are keyboard-focusable (`tabIndex={0}`, `aria-label={c.title}`), but lack `role="button"` and keyboard activation, and the floating tooltip is `aria-hidden="true"` and disabled on touch devices (`(hover: hover) and (pointer: fine)`).
- **Backend Boundary:** No backend verification or certificate authenticity API exists; all behavior is 100% client-side UI state.
