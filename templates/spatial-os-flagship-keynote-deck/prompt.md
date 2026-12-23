# Spatial OS Flagship Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade **12-Slide 3D Hardware Launch Keynote Deck** for '[COMPANY_NAME]' unveiling '[PRODUCT_NAME]' ('[KEYNOTE_TAGLINE]', starting at '[PRICE_POINT]'). Instead of any wearable headset or goggles, the centerpiece hero hardware is a **100% original architectural tabletop holographic prism projector** — a sculpted faceted crystal octahedron seated on a milled anodized titanium circular plinth with concentric brass-and-glass aperture rings projecting luminous floating geometric UI rings above the table (built procedurally in Three.js with `OctahedronGeometry`, `TorusGeometry`, `CylinderGeometry`, physical transmission/clearcoat materials, and dramatic studio rim lighting). Every slide smoothly transitions the live 3D camera angle, exploded-view ring separation, and light color across **12 narrative slides**: (01) Hero Reveal, (02) The Flat-Screen Bottleneck, (03) Monolithic Quartz Optics (interactive exploded prism view), (04) Photon Core Architecture (animated wafer throughput chart), (05) Zero-Friction Gestural Field, (06) Acoustic Beamforming Plinth, (07) Spatial Canvas Workspace Preview, (08) Thermal & Silent Acoustics (live dB comparison), (09) Studio & Architecture Use Cases, (10) Developer SDK & Open Protocols, (11) Configurations & '[PRICE_POINT]' Pricing Tier, (12) Availability & Live Interactive 3D Sandbox Inspect Mode. Includes keyboard arrows/space navigation, slide filmstrip overview drawer (`G`), Presenter Notes & timer toggle (`N`), fullscreen toggle, Web Audio subtle slide transitions, clean 16:9 `@media print` sheet, and **strict responsive centering so both 1440x900 desktop and 390x844 mobile viewports frame the 3D sculpture and typography dead-center with zero overflow or right-shift**.

- Audience: Hardware founders, product marketers, and design leaders delivering flagship launch keynotes.
- Goal: Deliver a cinema-grade interactive 3D launch deck that runs effortlessly in any browser on desktop and mobile.
- Tone: Architectural photonics flagship keynote: obsidian void, precision brushed titanium, luminous refractive cyan-gold spectrum.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/scene/ (PrismCanvas.tsx Three.js WebGL renderer with graceful resize observer and centered camera framing for aspect < 1 mobile viewports, prismGeometry.ts octahedral crystal + milled titanium plinth + floating holographic rings, slideCameraPresets.ts 12 camera/explosion/lighting choreography states), src/slides/ (SlideContent.tsx + 12 structured slide definitions in slidesData.ts with presenter notes), and src/components/ (DeckControls.tsx, FilmstripDrawer.tsx, PresenterNotesPanel.tsx, PrintDeckView.tsx).
  - Crucial responsive rule: on viewports < 768px, stack the 3D PrismCanvas cleanly centered on top (width 100%, height 38vh, camera fov adjusted so prism is 100% centered horizontally) and render crisp slide typography below with 20px horizontal padding — zero horizontal clipping or right-aligned offset.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [PRODUCT_NAME] — Flagship hardware name (default: "Solis Prism"). Invented holographic tabletop projector name
- [COMPANY_NAME] — Maker brand name (default: "Vektor Optics"). Invented photonics company name
- [KEYNOTE_TAGLINE] — Hero keynote line (default: "A quiet prism that turns air into canvas"). Short poetic launch slogan
- [PRICE_POINT] — Starting price (default: "$1,690"). Display price on slide 11
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spatial-os-flagship-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/spatial-os-flagship-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spatial-os-flagship-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
