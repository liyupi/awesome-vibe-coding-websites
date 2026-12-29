# 3D Glass Browser Stage Reveal Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps motion studio for [BRAND] focused exclusively on one signature 3D translucent glass browser reveal. On load, a frameless optical glass viewport featuring [VIEWPORT_URL] and [STAGE_HEADLINE] sweeps seamlessly through 3D perspective space at 60fps with traveling glossy specular light, layered parallax UI cards, and subtle floor caustics. Users customize the in-viewport UI scene, copy, glass chromatic palette, and 3D sweep physics, export real offline 60fps WebM video or 2x transparent PNG frames, and copy clean multi-engine motion code.

- Audience: Product designers, SaaS founders, motion creators, and indie developers crafting 3D hero browser reveals for launch films, social promos, and pitch decks.
- Goal: Deliver an instant, deterministic 60fps 3D glass viewport studio where creators can art-direct the camera sweep, swap in-viewport UI scenes, export transparent PNG or 60fps WebM clips offline, and grab clean multi-engine code in seconds.
- Tone: Optical darkroom cinema instrument — luminous glass refraction, razor-clean studio ergonomics, zero landing-page bloat.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, minify: 'esbuild' } for self-contained static CDN hosting.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready so offscreen UI canvas textures paint with exact bundled typography.
  - Organize the app across at least 18 modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/motion.ts, src/engine/easings.ts, src/engine/matrix3d.ts, src/engine/uiTexturePainter.ts, src/engine/glassShaders.ts, src/engine/webglGlassRenderer.ts, src/engine/canvasFallbackRenderer.ts, src/engine/exporter.ts, src/engine/codeGenerator.ts, src/engine/soundEngine.ts, src/hooks/useMotionClock.ts, src/components/TopBar.tsx, src/components/CinemaStage.tsx, src/components/TimelineScrubber.tsx, src/components/ParameterSidebar.tsx, and src/components/CodeDrawer.tsx.
  - Paint the crisp 2x translucent browser UI layer onto an offscreen Canvas2D buffer (uiTexturePainter.ts) and render the 3D perspective sweep, beveled chromatic glass rim, diagonal glossy specular reflection, Z-parallax inner cards, and floor caustic glow via WebGL2 (initialized with alpha: true, antialias: true, preserveDrawingBuffer: true) with an automatic deterministic Canvas2D 3D projective fallback if WebGL2 is unavailable.
  - Drive every visual calculation purely from deterministic normalized progress t in [0, 1] so live 60fps playback, manual playhead scrubbing, real-time 60fps WebM recording, and 2x transparent PNG capture stay frame-exact.
  - Centralize all default copy, UI scene presets, and chromatic glass palettes inside src/content.ts; use href="#" (never href="./") for any anchor element and keep zero external CDN URL strings across both app code and generated code snippets.

## Variables
- [BRAND] — Studio brand name (default: "Prismstage"). Displayed in the top bar geometric mark and HTML title
- [VIEWPORT_URL] — Glass browser URL label (default: "app.prismstage.io/workspace"). Text shown inside the frosted glass address capsule at the top of the 3D viewport
- [STAGE_HEADLINE] — In-viewport hero headline (default: "Deploy Spatial Releases in Seconds"). Primary headline rendered inside the 3D translucent browser canvas
- [STAGE_BADGE] — In-viewport status pill (default: "REALTIME BUILD ENGINE"). Uppercase micro-tag positioned above the viewport headline
- [STAGE_SUBTITLE] — In-viewport subtitle (default: "Preview branch builds across edge nodes with zero config"). Supporting copy shown beneath the headline inside the glass browser
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-glass-browser-stage-reveal-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-glass-browser-stage-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-glass-browser-stage-reveal-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
