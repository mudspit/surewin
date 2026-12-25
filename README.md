# Sherwin Martin in halftone

An interactive 3D profile. About 8,600 metal pins, one per dot of the ArtXtreme mark, rebuild themselves into each chapter: identity, career, the SUREWIN Method, AI systems, apps, work and contact.

- `index.html`: the page, its content lists and the Three.js scene
- `engine.js`: Three.js 0.170 (MIT) and its post-processing passes, bundled so the 3D needs no outside server
- `portrait.webp`: the cut-out portrait on the opening scene and full profile
- `systems.js`: the animated explainers for each AI system (sample data only)
- `work-images.js`: project and app screenshots, embedded

No build step. Serve the folder with any static server, for example `npx serve`.
Pushing to `main` updates the live site.

Typefaces: Turret Road (headlines) and Oxanium (text), both under the SIL Open Font License and served from this folder (`turret-road-*.woff2`, `oxanium.woff2`).
