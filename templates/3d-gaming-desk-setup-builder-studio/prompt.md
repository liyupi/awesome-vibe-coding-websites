# 3D Gaming Desk Setup Builder Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive Three.js 3D minimalist creator and gaming desk setup configurator storefront for [BRAND], showcasing the modular [STUDIO_SERIES] motorized standing desk, [CHAIR_SERIES] ergonomic task chair, acoustic slatted wall system, and [LIGHT_SYSTEM] ambient bias RGB backlighting. Visitors customize tabletop material and width, animate real-time sit-to-stand desk height, switch monitor layouts, tune bias RGB wall-wash presets, pick desk mat and chair colorways, compute ergonomic heights, and review a live itemized gear cart with instant bundle pricing.

- Audience: PC gamers, software engineers, video editors, streamers, and industrial desk-hardware brands looking for a high-conversion 3D product configurator.
- Goal: Drive high-intent modular desk and accessory bundle configurations by letting buyers visualize material contrast, monitor ergonomics, and ambient RGB wall lighting in real-time 3D before saving or exporting their itemized gear cart.
- Tone: Tactical, hardware-obsessed, crisp, and engineered—like an industrial CAD studio fused with a flagship peripheral launch.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment and zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them to font-display, font-sans, and font-mono in tailwind.config.js.
  - Keep all brand labels, hardware SKUs, prices, weights, curated presets, engineering blueprint specs, and FAQ items in a single src/content.ts module so changing variables updates all copy cleanly.
  - Encapsulate the Three.js studio room, acoustic wall slats, motorized standing desk assembly, procedural wood/carbon CanvasTextures, dynamic RGB wall-wash lights, monitor rig variants, and ergonomic chair in modular files under src/scene/, with full GPU disposal on unmount and an interactive isometric SVG fallback if WebGL is unavailable.
  - Apply tabular-nums to all prices, dimensions, weights, and heights; enforce overflow-x: clip on html/body and verify 0px horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Desk studio brand name (default: "Monolith Desk"). Fictional creator and gaming workstation brand name.
- [STUDIO_SERIES] — Motorized standing desk model (default: "Kestrel Pro-S"). Fictional motorized dual-leg desk frame series.
- [CHAIR_SERIES] — Ergonomic task chair model (default: "Vektor Mesh-9"). Fictional original geometric ergonomic chair name.
- [LIGHT_SYSTEM] — Ambient RGB backlighting system (default: "HaloWash Sync"). Fictional diffused desk-edge bias RGB light bar system.
- [CONTACT_EMAIL] — Studio support email (default: "studio@monolithdesk.example"). Fictional email shown in checkout confirmation and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-gaming-desk-setup-builder-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-gaming-desk-setup-builder-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-gaming-desk-setup-builder-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
