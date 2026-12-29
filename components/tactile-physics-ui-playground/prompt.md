# Tactile Physics UI Playground

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an irresistibly tactile, industrial-minimalist **Spring Physics & Haptics UI Playground** ('[LAB_NAME]') showcasing **16 live physics-driven interactive widgets** powered by a shared real-time spring-mass-damper engine. Palette channels precision Swiss hardware & Dieter-inspired warmth (`#EFECE6` matte warm aluminum studio ground, `#FAF9F6` ceramic widget tiles, `#141518` anodized dark ink, `#E85D04` international safety orange accent, `#1E2026` dark anodized hardware recess, `#10B981` live telemetry green). Architect 22+ modular TypeScript files: (1) **Shared Spring-Mass-Damper Engine & Live Tuning Header** — sticky sleek top bench with `[LAB_NAME]`, 4 one-tap feel presets (`Snappy`, `Bouncy`, `Weighted`, `Silky`), live `Stiffness`, `Damping`, `Mass` sliders, a crisp mini SVG **Real-Time Impulse Response Curve** (`x(t)` overshoot visualizer), and Mechanical Audio toggle; (2) **16 Playable Physics Widgets in a Crisp 4-Column Exhibition Grid** — `01 Magnetic Attract Button` ('[MAGNET_CTA]' pulling smoothly toward pointer with elastic release), `02 Throwable Spring Card Deck` (drag & flick cards off-axis to cycle deck with rotational inertia), `03 Inertia Ratchet Wheel Picker` (drag vertical drum with momentum + crisp ratchet tick audio), `04 Weighted Mechanical Toggle Breaker` (industrial lever switch with heavy spring snap), `05 Gravity Fluid Progress Bar` (drag slider and watch liquid meniscus slosh with wave physics), `06 Brushed-Metal 3D Tilt Badge` (anodized aluminum pass for '[BADGE_OWNER]' / '[BADGE_ROLE]' with live specular reflection & 3D spring tilt), `07 Elastic Rubber-Band Slider` (over-stretch resistance past endpoints), `08 Magnetic Orbital Dock`, `09 Acoustic Waveform Scrubber`, `10 Rotary Safe Combination Dial`, `11 Spring-Loaded Accordion`, `12 Tactile Mechanical Keycap Pin-Pad`, `13 Elastic Bubble-Pop Matrix`, `14 Holographic Foil Ticket`, `15 Pendulum Pull-Cord Switch`, and `16 Momentum Snap Carousel`; (3) **Widget Inspector Modal** — click any tile's `Code` icon to copy its tuned spring parameters (`stiffness / damping / mass`), React hook snippet, and AI build prompt!

- Audience: Interaction designers, creative technologists, and frontend engineers obsessed with tactile UI feel.
- Goal: Make visitors spend minutes physically playing with 16 responsive widgets while intuitively mastering spring physics tuning.
- Tone: Braun-inspired tactile hardware warmth: matte ceramic tiles, safety-orange accents, audible mechanical precision, and zero fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/space-grotesk (500, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 22+ modular files across src/physics/ (springSolver.ts clamped fixed-timestep RK4/semi-implicit spring hook + impulseCurve.ts for live SVG response graph), src/audio/ (hapticAudio.ts Web Audio mechanical switch, ratchet tick, keycap thock, liquid pop), src/widgets/ (16 dedicated physics component files), src/data/ (widgetMeta.ts code snippets & AI prompts), and src/components/ (PhysicsBenchBar.tsx, WidgetTile.tsx, CodeCopyModal.tsx).
  - Clamp physics `dt <= 0.032` and ensure every widget starts in a visually crisp resting state immediately visible above the 1440x900 fold (first 8 widgets cleanly framed).
  - Zero console errors, zero calendar years, zero trademarked company names, and zero <a href='./'> links.

## Variables
- [LAB_NAME] — Playground brand name (default: "Kinesis Studio"). Invented interaction physics studio name
- [BADGE_OWNER] — 3D metal badge name (default: "MARCUS CHEN"). Fictional engineer name etched on the 3D brushed-metal card
- [BADGE_ROLE] — 3D metal badge role (default: "INTERACTION LAB · 018"). Subtitle etched on the 3D metal pass
- [MAGNET_CTA] — Magnetic button label (default: "Pull & Release"). Copy on the signature magnetic attract CTA
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-physics-ui-playground in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/tactile-physics-ui-playground?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-physics-ui-playground · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
