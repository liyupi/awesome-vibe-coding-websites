# Low-Earth Optical Satellite Mesh Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 aerospace deep-tech Series B investor deck for [BRAND] ('[ROUND_BADGE]', '[ORBIT_SPEC]', '[HERO_METRIC]'). Pairs precision orbital-mechanics schematics with an interactive LEO Altitude & Vacuum-Laser vs Subsea Fiber Latency Explorer SVG and live Enterprise Terminal ARR Simulator.

- Audience: Deep-tech aerospace VCs, sovereign infrastructure funds, maritime/aviation telecom carriers, and institutional Series B investors.
- Goal: Prove why vacuum-speed free-space laser routing across low-Earth orbit beats glass subsea cables on intercontinental latency and reaches unserved oceanic/polar corridors with compelling satellite payback math.
- Tone: Orbital aerospace engineering monograph — deep space clarity, crisp cyan laser vectors, Kapton gold focal metrics, and bankable constellation economics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build all orbital shell rings, inter-satellite laser mesh topologies, latency comparison curves, and terminal ARR waterfalls in crisp deterministic inline SVG.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — LEO optical satellite company name (default: "HeliosLink Orbit"). Invented space-comms constellation brand
- [BRAND_SLUG] — Lowercase domain handle (default: "helioslink"). Used in IR contact email
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $95M Optical Constellation"). Confidential deck badge
- [ORBIT_SPEC] — Orbital shell & laser link spec (default: "120-Sat 550 km Mesh · 100 Gbps Vacuum Laser Links"). Hero engineering subtitle
- [HERO_METRIC] — Lead latency & commercial proof (default: "32% Lower RTT vs Subsea Fiber · $54M Carrier LOIs"). Hero traction proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/low-earth-optical-satellite-mesh-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/low-earth-optical-satellite-mesh-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/low-earth-optical-satellite-mesh-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
