# Humanoid Robotics Launch Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive flagship keynote presentation deck for [BRAND] unveiling [PRODUCT_CODE], a fictional general-purpose embodied-AI humanoid robot engineered for industrial multi-shift operations. Combines dark aerospace visual craft, full presenter controls (keyboard navigation, overview thumbnail grid, speaker notes with live timer, fullscreen, and 16:9 print-to-PDF), and four genuinely interactive engineering and financial sandbox slides powered by procedural Three.js / Canvas graphics and reactive SVG charts.

- Audience: Series B/C deep-tech investors, industrial automation executives, factory operations VPs, and robotics hardware partners attending a keynote launch or reviewing an interactive web deck.
- Goal: Deliver a persuasive, high-density executive keynote that proves hardware maturity, tactile dexterity, neural control architecture, BOM scale-down economics, and clear factory ROI without leaving the 16:9 presentation canvas.
- Tone: Authoritative, precise, aerospace-grade engineering rigor; concise keynote headlines paired with verifiable-feeling fictional telemetry and restrained executive cadence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all static bundles resolve cleanly under any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Centralize all brand variables, 12 slide texts, speaker notes, joint telemetry specs, actuator benchmark datasets, dexterous hand grasp presets, fleet unit telemetry, BOM volume tiers, and ROI calculator defaults inside a single typed src/content.ts module.
  - Build the procedural articulated humanoid renderer (used on Slide 01 and Slide 03) using Three.js WebGLRenderer with antialias: true and preserveDrawingBuffer: true, AND include an automatic high-DPI 2D Canvas 3D-projection fallback using the identical kinematic skeleton matrices whenever WebGL context creation is unavailable so the wireframe rig renders crisply in every browser environment.
  - Implement a dedicated @media print stylesheet using @page { size: 16in 9in; margin: 0; } and print-color-adjust: exact that hides all interactive HUD chrome and renders an off-screen print stack of all 12 slides (one crisp 16:9 slide per page with break-after: page).
  - Honor prefers-reduced-motion: reduce by disabling idle 3D auto-spin, slide fade transforms, and telemetry pulse loops while keeping all interactive controls and static wireframe visuals fully visible.

## Variables
- [BRAND] — Robotics Company Name (default: "Kineton Dynamics"). Invented robotics company name used in the header badge, wordmark, and speaker notes.
- [PRODUCT_CODE] — Flagship Robot Model Name (default: "Kineton A4"). Fictional hardware model designation displayed across slides, benchmarks, and ROI tables.
- [TAGLINE_SUB] — Keynote Subtitle (default: "General-Purpose Embodied Autonomy for Industrial Floors"). Short positioning line displayed on Slide 01 and Slide 12.
- [HQ_CITY] — Engineering Hubs (default: "Zurich & Austin"). Fictional headquarters or lab locations shown on the closing pilot slide.
- [CONTACT_EMAIL] — Pilot Reservation Contact (default: "pilots@kineton-dynamics.example"). Fictional inquiry email shown on the closing partnership slide.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/humanoid-robotics-launch-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/robotics-humanoid-launch-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/robotics-humanoid-launch-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
