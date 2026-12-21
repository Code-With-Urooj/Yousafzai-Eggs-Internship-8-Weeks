# Week 02 — Challenges and Solutions

1. **Hybrid Tailwind + Component `<style>` Architecture**
   - *Observation:* While `tailwind.config.js` defines brand tokens (`herb`, `gold`, `navy`, `display`, `body`), most shared layout components (`Layout.jsx`, `Navbar.jsx`, `FooterSection.jsx`) use inline `<style>` tags with custom CSS classes rather than Tailwind utility classes exclusively.
   - *Approach:* Documented both the Tailwind theme tokens and the custom CSS class hierarchy so future refinements stay consistent without breaking existing styles.

2. **Duplicate Back-to-Top Controls**
   - *Observation:* `Layout.jsx` renders a fixed `.back-top` button (`window.scrollY > 600`) while `FooterSection.jsx` also renders a `.back-to-top` button in `.footer-bottom`.
   - *Approach:* Documented both controls as an observed UI redundancy; preserved original behavior per strict non-modification rules.
