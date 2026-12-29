# Liquid Gooey Morphing FAB Menu

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Liquid Gooey Morphing FAB Menu UI component for [BRAND] centered on a pure studio light canvas (#F7F8FA). Using calibrated inline SVG feGaussianBlur + feColorMatrix gooey fusion physics paired with a synchronized unfiltered icon overlay, clicking the high-contrast ink-black central orb (#0F172A) splits viscous electric cobalt droplets (#2563EB) smoothly outward with spring overshoot into 4 contextual quick actions ([ACTION_ONE], [ACTION_TWO], [ACTION_THREE], [ACTION_FOUR]), complete with dramatic liquid meniscus bridges, hover tooltips, a live Radial / Arc / Linear morph switcher, and a minimal bottom-right Controls & Code pill.

- Audience: Design engineers, creative frontend developers, interaction designers, and app builders looking for a drop-in SVG gooey floating action menu with crisp iconography and fluid spring physics.
- Goal: Present a museum-grade SVG metaball floating action menu open in its signature liquid bloom state on a pure zero-chrome studio stage, supporting live layout morphing, tactile action feedback, physics customization, and one-click TSX copying.
- Tone: Tactile studio sculpture — razor-crisp optics over viscous fluid physics, high-contrast ink and electric cobalt on pure light.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize all 4 quick-action definitions (labels, keyboard shortcuts, feedback messages, and tooltip metadata) plus layout geometry presets in src/content.ts so swapping [BRAND] and [ACTION_ONE]–[ACTION_FOUR] updates every label consistently.
  - Implement the standalone reusable component in src/components/LiquidGooeyMenu.tsx using a dual-layer architecture: an SVG-filtered liquid body layer (feGaussianBlur + feColorMatrix alpha contrast + feComposite) driven by a 60fps requestAnimationFrame spring-physics loop, synchronized pixel-for-pixel with an unfiltered interactive button and crisp Lucide icon overlay.
  - Synthesize gentle organic water-droplet pops and tactile spring clicks purely via Web Audio API in src/audio.ts (starts only after user gesture, toggleable in Controls).
  - Provide a clean, copyable standalone LiquidGooeyMenu.tsx code snippet in src/codeSnippet.ts for the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional component studio label (default: "Vellum Fluid"). Displayed in the HTML <title> and inside the Code modal header comment.
- [ACTION_ONE] — First quick action label (default: "New Note"). Tooltip and status pill label for the first satellite droplet.
- [ACTION_TWO] — Second quick action label (default: "Voice Clip"). Tooltip and recording pill label for the second satellite droplet.
- [ACTION_THREE] — Third quick action label (default: "Share Link"). Tooltip and clipboard toast label for the third satellite droplet.
- [ACTION_FOUR] — Fourth quick action label (default: "Theme Mode"). Tooltip label for the fourth droplet toggling Pure Studio Light and Studio Dark.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-gooey-morphing-fab-menu in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/liquid-gooey-morphing-fab-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-gooey-morphing-fab-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
