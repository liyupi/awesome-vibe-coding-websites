# 3D Custom Standing Desk Ergonomics Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion warm-paper industrial minimal e-commerce storefront featuring a real-time Three.js 3D motorized standing desk configurator where shoppers slide desk height live from 68 cm sitting to 122 cm standing watching 3-stage telescopic legs extend smoothly, customize solid oak, walnut, and architectural linoleum tabletops, desktop widths, frame finishes, cable tray, monitor arm, under-desk drawer, and standing mat in 3D, calculate personalized ergonomic posture heights, and complete orders via an instant slide-over checkout drawer.

- Audience: Architectural furniture DTC founders, workspace hardware brands, interior studio designers, and product makers selling configurable physical goods online.
- Goal: Deliver a fast, zero-backend Three.js 3D standing desk storefront with realistic procedural PBR wood and linoleum materials, smooth telescopic height animation, ergonomic posture calculator, engineering schematics, and persistent slide-over checkout drawer that works cleanly at 1440x900 desktop and 390x844 mobile.
- Tone: Warm architectural paper editorial minimalism fused with tactile Japanese-Nordic industrial engineering: calm parchment surfaces, machined graphite ink, precision millimeter telemetry, and restrained kiln-terracotta accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500, 600) locally in src/main.tsx.
  - Centralize all storefront copy, product pricing, tabletop/frame/size/accessory catalog definitions, posture calculator formulas, engineering specs, customer stories, FAQ items, and showroom info in src/content.ts.
  - Generate high-resolution procedural PBR wood grain (Solid White Oak, Oiled American Walnut), architectural matte linoleum (Forest Moss, Charcoal Matte), exposed birch-ply bevel edge, and powder-coated steel roughness textures purely via HTML5 Canvas in src/three/materials.ts — zero external texture or HDRI URLs.
  - Build a modular Three.js motorized standing desk 3D scene in src/three/DeskViewport.tsx using Three.js RoomEnvironment via PMREMGenerator, soft PCFSoftShadowMap studio lighting, OrbitControls with damped inertia and smooth camera-view presets, and smoothly interpolated 3-stage telescopic legs (68 cm to 122 cm) plus live-toggled 3D cable tray, articulated monitor arm with minimalist frameless display, under-desk utility drawer, and anti-fatigue floor mat.
  - Synthesize an optional subtle whisper-quiet actuator hum while height changes and crisp tactile switch clicks in src/audio/sound.ts via Web Audio API unlocked strictly after user interaction, with a visible mute/unmute toggle in the top header.

## Variables
- [BRAND] — Furniture studio name (default: "Kanso Ergonomics"). Fictional architectural ergonomic furniture brand name displayed in the header, hero, and footer.
- [MODEL_NAME] — Flagship desk model name (default: "Kanso Frame 01"). Model designation for the flagship 3D motorized standing desk.
- [TAGLINE] — Hero editorial subheadline (default: "Whisper-quiet dual-motor architecture milled for lifelong posture."). One crisp industrial-editorial sentence below the flagship desk headline.
- [SHOWROOM_ADDRESS] — Invented studio showroom address (default: "418 Alder Foundry Way, Portland, OR"). Fictional street address shown in the architectural footer.
- [WARRANTY_TERM] — Mechanical warranty promise (default: "10-Year Frame Warranty"). Warranty duration badge displayed in trust strip and FAQ (duration only, no calendar years).
- [ACCENT_COLOR] — Industrial signal accent hex (default: "#C4552D"). Warm kiln-terracotta accent used for active elevation markers, posture indicators, and primary interactive highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-standing-desk-ergonomics-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-standing-desk-ergonomics-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-standing-desk-ergonomics-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
