# Aboubakr Biomedical v1.5 — Publish-ready edition

This edition is based directly on the selected Ultimate v1.5 portfolio. The original ZIP and earlier folders were not modified.

## Preserved

- Complete content, projects, certificates, internship evidence, CV files and recommendations
- Original hero portrait and composition
- Animated biomedical logo, ECG signal and name-color identity
- Existing navigation, galleries, modals, filters, touch gestures and keyboard controls
- Biomedical cyan, blue, violet and quality-gold visual system

## Publication improvements

- Added a final, isolated `publish.css` stabilization layer
- Ensured essential content remains visible if JavaScript or entrance animation initialization fails
- Improved mobile hero spacing while retaining the portrait-first composition
- Strengthened mobile modal sizing, complete-image display and touch controls
- Added explicit dialog semantics, descriptions and atomic live counters
- Added consistent keyboard focus visibility and touch behavior
- Reduced pointer-animation work by limiting updates to one per animation frame
- Expanded reduced-motion support
- Added long-lived cache headers for versioned static assets on Vercel

## Safe editing

Add or replace portfolio content in `index.html` and the matching folders under `assets/`. Keep `publish.css` linked after `release.css`; this allows future changes without reopening the historical CSS layers.
