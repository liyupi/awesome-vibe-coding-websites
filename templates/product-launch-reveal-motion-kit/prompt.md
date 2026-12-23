# Product Launch Reveal Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-impact **12-Scene Product Launch Video Motion Kit** showcasing '[PRODUCT_NAME]' ('[HERO_CLAIM]', key proof '[METRIC_BADGE]'). Features a 3-pane director workstation PLUS a **Multi-Scene Reel Sequencer** at the bottom so users can either inspect any single scene OR chain 3–4 scenes into a 12-second launch teaser with seamless transitions! Includes **12 deterministic 60fps procedural Canvas scenes** (rendering crisp mock app chrome, dashboards, mobile frames, cursor animations, and kinetic typography — zero broken images!): (1) **3D Perspective Browser Dolly-In**; (2) **Three-Phone Mobile Fan-Out**; (3) **Magnetic Cursor Click & Feature Spotlight Zoom**; (4) **Bento Feature Grid Cascade**; (5) **Split Before/After Speed Comparison**; (6) **Big Metric Proof Slam** (`[METRIC_BADGE]`); (7) **Command Palette Typing Demo**; (8) **Global Edge Network Pulse Map**; (9) **Testimonial Pull-Quote Kinetic Card**; (10) **Integration Orbit Ring**; (11) **Pricing Reveal Card Sweep**; (12) **Logo & URL End-Card Lockup**. Includes live Product Name/Claim/Accent customization, `16:9 / 9:16` switch, optional synthesized Web Audio whoosh/boom stingers, **Export 60fps WebM**, **Export 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy.

- Audience: Indie founders, Product Hunt launchers, SaaS marketers, and motion engineers.
- Goal: Let any founder generate a crisp, high-converting launch teaser video or pull deterministic scene code into Remotion/HyperFrames.
- Tone: Silicon Valley keynote trailer precision: deep obsidian velvet, crisp emerald/cobalt spotlight sweeps, razor-sharp UI mockups.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/scenes/ (launchScenes.ts 12 pure deterministic `renderSceneAt(ctx, w, h, t, cfg)` renderers with rich vector SaaS/mobile/dashboard graphics, reelSequencer.ts multi-scene crossfade engine, codeExport.ts GSAP & Remotion generators), src/audio/ (trailerSfx.ts subtle Web Audio risers/clicks), src/export/ (webmExport.ts), and src/components/ (SceneRack.tsx, DirectorMonitor.tsx, SequencerStrip.tsx, BrandInspector.tsx).
  - Start with a 3-scene default sequence queued and playhead on Scene 1 mid-reveal (`t=0.55`) so the initial viewport looks like a flagship SaaS trailer.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [PRODUCT_NAME] — Product name (default: "Veloce Cloud"). Brand showcased in all 12 launch scenes
- [HERO_CLAIM] — Main launch headline (default: "Ship edge apps in seconds"). Primary trailer claim
- [METRIC_BADGE] — Headline proof stat (default: "10x Faster Builds"). Featured metric badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/product-launch-reveal-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/product-launch-reveal-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/product-launch-reveal-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
