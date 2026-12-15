# 3D Desk Setup Workspace Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile industrial-design 3D Standing Desk & Ergonomic Workspace Configurator for [BRAND] ('[TAGLINE]', default build '[SETUP_NAME]', priced in [CURRENCY]). Rendered in a warm architectural studio room (anodized charcoal, warm walnut, brushed aluminum, tungsten amber glow), visitors orbit a richly detailed procedural Three.js workstation, animate the dual-motor steel frame smoothly between Sit (73 cm) and Stand (112 cm) with optional muted-by-default Web Audio servo hum/detent clicks, input their height (150–205 cm) to verify live ergonomic angles (elbow 90°, eye-to-top-bezel alignment, viewing distance, knee clearance), swap desktop wood/linoleum finishes and width/depth sizes, configure monitor layouts (Single 38" Ultrawide, Dual 27" Landscape, 32" + Vertical 27" Code Stack), toggle modular accessories (Walnut Desk Riser, Nearfield Studio Monitors, Custom 75% Mechanical Keyboard + Felt Mat, Monitor Lightbar, Wall Pegboard, Under-Desk Cable Tray, Ergonomic Mesh Chair), switch Daylight / Golden Dusk / Late-Night Studio lighting + bias LED Kelvin temperature, inspect the live BOM total, and export a studio 3D PNG or printable hardware spec sheet.

- Audience: Software engineers, UI/UX designers, audio/video creators, ergonomic office furniture brands, and remote teams.
- Goal: Combine jaw-dropping 3D industrial hardware realism with genuinely useful ergonomic posture math and itemized BOM planning so users immediately want to configure and save their dream desk.
- Tone: Tactile Scandinavian industrial design, engineered ergonomic authority, quiet warm studio atmosphere.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a procedural Three.js workstation engine (src/engine/deskScene.ts) with real beveled tabletop geometry, procedural canvas wood-grain/linoleum PBR textures (American Walnut, Smoked Oak, Matte Charcoal Linoleum, Birch Ply), telescoping dual-motor steel legs that smoothly animate vertical height, realistic monitor bezels + crisp code-drawn Canvas textures displaying clean IDE code & design canvas UIs on the screens, articulated monitor arms, walnut shelf riser, bookshelf nearfield speakers with woven cones, 75% mechanical keyboard with sculpted keycaps + wool felt deskmat, overhead asymmetrical lightbar, wall pegboard, under-desk cable spine, architectural backdrop wall + floor, and soft shadows.
  - Implement live ergonomic posture math (src/engine/ergonomics.ts) computing ideal sitting desk height, ideal standing desk height, monitor top-edge eye alignment, optimal viewing distance (cm), elbow bend score, and an interactive Ergonomic Side-Profile Elevation SVG overlay or camera preset.
  - Include subtle optional Web Audio API tactile clicks and gentle motorized desk servo whirr (strictly muted by default until user enables Sound toggle in header).
  - Provide 4 one-click curated builds (Staff Engineer Dual-Stack, Creative Director Walnut, Minimalist 38" Ultrawide, Audio Producer Studio), full localStorage persistence, offline 3D Studio PNG export, JSON build export, and clean @media print Build & Ergonomic Spec PDF.
  - Centralize [BRAND], [SETUP_NAME], [TAGLINE], [CURRENCY], finishes, gear specs, and presets in src/content.ts. Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Workspace configurator brand (default: "KronoDesk"). Invented ergonomic hardware studio name
- [SETUP_NAME] — Default desk setup title (default: "Staff Engineer Walnut Setup"). Initial active configuration preset name
- [TAGLINE] — Short studio tagline (default: "Precision workstations tuned to your posture."). Concise industrial design thesis
- [CURRENCY] — BOM currency code (default: "USD"). Currency code for live desk BOM pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-desk-setup-workspace-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-desk-setup-workspace-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-desk-setup-workspace-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
