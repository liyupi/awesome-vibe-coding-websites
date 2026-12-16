# Brand Logo Motion Sting Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-refined Brand Logo Motion Sting Studio for [STUDIO_NAME], preloaded with the invented flagship mark '[DEMO_BRAND]' ('[DEMO_TAGLINE]', '[STING_COUNT]'). Styled like a Swiss darkroom brand-motion suite (`#0B0C10` deep matte obsidian, `#15171E` control deck, luminous silver-champagne `#E2C98F` & pure white highlights): (1) **8 Signature Broadcast Logo Reveal Engines on 60fps Canvas2D** — `Optical Lens Sweep` (anamorphic golden-white flare sweeping across dark matte metal to carve out the emblem & letter-spaced wordmark), `Liquid Ink Wipe` (organic high-contrast fluid metaball/wave mask revealing stark editorial typography), `Swiss Kinetic Grid` (architectural hairline rules intersecting, snapping bounding boxes, and sliding emblem + wordmark into place), `3D Metallic Extrude` (layered pseudo-3D rotated metallic emblem beveling flat with crisp specular rim glint), `Airport Split-Flap` (tactile mechanical flip tiles cycling rapidly before locking onto the brand name), `Broadcast Glitch Lock` (RGB chromatic channel splits, scan-slices, and tight magnetic snap), `Geometric Origami Fold` (faceted triangular polygon planes unfolding to form the emblem), and `Precision Vector Line-Draw` (animated hairline stroke blueprints tracing the emblem before filling with luminous ink); (2) **Live Brand Identity Customizer** — edit Brand Wordmark, Tagline, Letter Tracking, choose from **12 bespoke geometric vector emblems** (Compass Star, Mobius Ribbon, Prism Aperture, Architectural Arch, Orbital Rings, Monolith Cube, Wave Crest, Hex Core, Horizon Sun, Kinetic Slash, Diamond Grid, Acoustic Fork) OR upload a local PNG/SVG mark cleanly onto the canvas, plus 5 curated Brand Kits (`Kestrel Optics`, `Solis Architecture`, `Vektor Labs`, `Aurelia Atelier`, `Norden Audio`); (3) **5 Studio Surface Finishes** (`Obsidian Glass`, `Swiss Alabaster`, `Deep Cobalt`, `Warm Champagne`, `Alpha Checker / Chroma Green` for NLE compositing!); (4) **Procedural Web Audio Sonic-Logo Synthesizer** — 5 bespoke audio stings (`Harmonic Glass Bloom`, `Cinema Sub-Impact`, `Warm Synth Triad`, `Tactile Mechanical Clicks`, `Crisp Optical Shimmer`) dynamically timed to peak right at the visual lock-up timestamp; (5) **Interactive 3s–8s Motion Timeline & 16:9 / 1:1 / 9:16 Aspect Reflow** — scrub any millisecond of the sting, inspect Intro / Reveal / Lock-up / Hold phase markers, toggle Loop; and (6) **Genuine Offline Export** — real `MediaRecorder` `.webm` video (visuals + sonic logo!), 2x High-DPI Lock-Up `.png`, and JSON sting preset export.

- Audience: Brand designers, startup founders, YouTube creators, creative agencies, and video editors.
- Goal: Let anyone craft and export a broadcast-caliber animated brand opener in 30 seconds with jaw-dropping visual polish and authentic sonic-logo audio.
- Tone: High-craft broadcast identity studio: surgical optical precision, poised negative space, undeniable luxury finish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/syne (600, 700, 800), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/motion/ (emblems.ts 12 crisp procedural vector emblems drawn onto Canvas2D with stroke-progress support, reveals.ts all 8 multi-stage broadcast choreography renderers, surfaces.ts 5 studio backdrops including subtle grain & chroma-key/alpha checker, stingEngine.ts 60fps high-DPI playback & aspect-ratio manager), src/audio/ (sonicLogo.ts 5 procedural Web Audio sonic stings with MediaStreamDestination), src/presets/ (brandKits.ts 5 complete original brand kits), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, StingStage.tsx, BrandInspector.tsx, RevealGrid.tsx, StingTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed right at the iconic lock-up climax moment (t=2.85s of 5.0s) where the emblem and KESTREL wordmark gleam with a crisp anamorphic lens flare sweep across deep obsidian glass, ensuring an unforgettable hero QA frame!
  - Verify all 8 reveals, all 12 emblems, custom image upload handling, all 5 surfaces, 16:9/1:1/9:16 modes, sonic audio triggers, and Export modal across 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "StingLab"). Invented logo-sting studio name
- [DEMO_BRAND] — Default logo wordmark (default: "KESTREL"). Invented brand name shown in canvas
- [DEMO_TAGLINE] — Default logo tagline (default: "PRECISION OPTICAL INSTRUMENTS"). Short sub-label under wordmark
- [STING_COUNT] — Choreography badge (default: "8 Broadcast Reveals · 3–8s"). Reveal count summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/brand-logo-motion-sting-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/brand-logo-motion-sting-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/brand-logo-motion-sting-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
