# Bento Feature Cascade Opener Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps keynote motion studio for [BRAND] dedicated to a staggered Bento feature grid cascade opener showcasing [PRODUCT_NAME]. Users edit tile titles, metrics, visual motifs, stagger choreography, spring physics, and visual themes, scrub the deterministic timeline, switch between 16:9, 9:16, 1:1, and transparent Alpha modes, export real 60fps WebM video or 2x transparent PNG keyframes offline, and copy ready-to-use HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Product marketers, launch video creators, design engineers, and founders producing keynote feature highlight loops and transparent motion overlays.
- Goal: Auto-play a crisp, broadcast-ready 60fps Bento feature grid cascade on first load while offering instant tactile parameter editing, real offline WebM and 2x PNG exports, and multi-engine code snippets with zero backend.
- Tone: Architectural anodized titanium keynote precision, tactile spring elasticity, vivid cobalt-amber luminance, concise instrument ergonomics.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, outDir: 'dist' }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready before initial Canvas 2D text metrics.
  - Organize the codebase into 18 clean modular TypeScript and React files: src/content.ts, src/types.ts, src/engine/spring.ts, src/engine/layoutSolver.ts, src/engine/tileVisuals.ts, src/engine/bentoRenderer.ts, src/engine/presets.ts, src/engine/audioSynth.ts, src/engine/exporter.ts, src/engine/codeSnippets.ts, src/components/StudioHeader.tsx, src/components/CinemaStage.tsx, src/components/TransportBar.tsx, src/components/TileEditorAccordion.tsx, src/components/InspectorPanel.tsx, src/components/CodePanel.tsx, src/components/StatusToast.tsx, and src/components/StudioFooter.tsx.
  - Implement a pure deterministic Canvas 2D renderer renderBentoCascadeFrame(ctx, width, height, t, state) where normalized progress t in [0, 1] completely determines every tile spring transform, staggered reveal delay, diagonal anodized specular rim-sweep highlight, inner micro-visual animation, and clean transparent alpha compositing in Alpha mode.
  - Keep all default variables, tile copy, keynote presets, theme definitions, and exported filename prefixes centralized in src/content.ts so changing [BRAND], [PRODUCT_NAME], [KEYNOTE_KICKER], [PRIMARY_METRIC], or [ACCENT_TAG] updates the live cinema canvas, UI controls, and copied code panels automatically.

## Variables
- [BRAND] — Motion studio brand name (default: "CadenceGrid"). Short invented brand name displayed in the studio instrument header and exported filenames.
- [PRODUCT_NAME] — Featured launch product title (default: "VERA CORE"). Hero Bento tile display headline showcased during the keynote cascade.
- [KEYNOTE_KICKER] — Top eyebrow badge label (default: "ARCHITECTURE RELEASE · BUILD 04"). Short monospaced eyebrow tag rendered above the Bento grid; avoid calendar years or dates.
- [PRIMARY_METRIC] — Hero KPI odometer value (default: "0.4ms"). High-impact numeric metric animated inside the primary performance Bento tile.
- [ACCENT_TAG] — Signature capability pill (default: "ZERO-COPY SYNC"). Concise uppercase technical badge highlighted on the flagship Bento card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-feature-cascade-opener-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bento-feature-cascade-opener-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bento-feature-cascade-opener-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
