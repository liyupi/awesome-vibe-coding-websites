# 3D Tilt Holographic Cards Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade **10-Card 3D Tilt & Holographic Foil Component Workbench** for '[STUDIO_NAME]' personalized live with holder '[HOLDER_NAME]' and edition '[MEMBER_NO]'. Deep obsidian gallery stage (`#07090F`) paired with an optional Warm Gallery Light toggle. Top control bar lets users adjust live **Max Tilt Angle (5°–28°)**, **Foil Dispersion Intensity**, **Specular Glare Softness**, **Auto-Float Ambient Sway**, **Holder Name**, and toggle subtle Web Audio metallic micro-clicks. Displays **10 radically distinct, tactile 3D cards** with real multi-layer `translateZ` depth, pointer-angle-driven prismatic rainbow foil, anisotropic brushed metal sheen, embossed deboss typography, and click-to-flip back faces: (1) Obsidian & Gold Founder Pass (`[MEMBER_NO]`); (2) Iridescent Prism Collector Ticket; (3) Brushed Titanium Vertical Debit Card; (4) Limited Edition Vinyl Record Sleeve (disc slides out on hover!); (5) Swiss Architectural Museum Member Badge; (6) Holographic Botanical Postage Stamp; (7) Translucent Frosted Acrylic Studio ID; (8) Midnight Sapphire Boarding Pass; (9) Copper-Foil Letterpress Event Invite; (10) Kinetic Cyber-Mesh Developer Keycard. Clicking `Inspect & Code` isolates any card in a centered 3D studio lightbox with flip toggle, live physics sliders, and 1-click Copy React/CSS TSX & AI Prompt.

- Audience: Design engineers, SaaS teams building membership/referral cards, and creative developers.
- Goal: Deliver 10 jaw-dropping pointer-responsive 3D holographic cards that feel physically weighted and drop cleanly into React/Tailwind apps.
- Tone: Tactile luxury object photography translated into real-time CSS 3D optical shaders.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/physics/ (useTilt3D.ts spring-smoothed pointer tilt + glare coordinates + mobile gyro/auto-sway fallback), src/audio/ (foilTicks.ts Web Audio crisp click/flip sounds), src/components/cards/ (10 distinct multi-layer 3D card components with front & back flip faces), src/data/ (cardSnippets.ts TSX & prompt exports), and src/components/ (StudioBar.tsx, CardLightbox.tsx).
  - Ensure the first 6 holographic 3D cards have luminous, legible specular depth immediately visible at initial render (even before cursor hover) via gentle resting tilt angle.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Showcase studio name (default: "FoilLab"). Invented design studio brand
- [HOLDER_NAME] — Sample cardholder name (default: "Elena Vance"). Displayed on membership & payment cards
- [MEMBER_NO] — Edition number (default: "#0108"). Collector serial number shown on badges
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-tilt-holographic-cards-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-tilt-holographic-cards-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-tilt-holographic-cards-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
