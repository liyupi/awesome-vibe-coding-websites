# Whip Pan Speed Ramp Transition FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps studio stage and browser export tool for [BRAND] that demonstrates and exports cinema-grade directional whip-pan speed ramp transitions between three bold editorial lookbook scenes, complete with realistic directional motion blur smear, custom speed-ramp curves, procedural Web Audio whoosh synthesis, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Motion designers, video editors, creative directors, and founders producing product launch films, lookbook reels, and short-form social cuts.
- Goal: Deliver an immediately striking, production-ready whip-pan speed ramp asset that previews smoothly at 60fps on desktop and mobile, customizes live, exports clean local video and stills, and drops directly into Web, HyperFrames, or Remotion pipelines.
- Tone: High-fashion runway editorial—razor-sharp contrast, architectural precision, kinetic authority, and tactile optical craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/cormorant-garamond (600, 700, 600-italic), @fontsource/space-grotesk (500, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx and await document.fonts.ready before re-rendering the initial canvas frame.
  - Keep all default editorial copy, scene configurations, palette presets, and code-snippet generators centralized in src/content.ts so changing variables updates the entire studio cleanly.
  - Expose window.__vfRenderAt = (t: number) => void on mount, synchronously rendering the deterministic 60fps Canvas 2D frame at timestamp t (seconds) with zero asynchronous frame delay.
  - Configure Tailwind theme font families: display ('Cormorant Garamond', serif), sans ('Space Grotesk', sans-serif), and mono ('JetBrains Mono', monospace).

## Variables
- [BRAND] — Editorial studio or label name (default: "Maison Solis"). Fictional fashion house, creative studio, or product label shown in the lookbook scene captions.
- [SCENE_ONE_TITLE] — Scene 1 display title (default: "SILHOUETTE"). Short uppercase 1-2 word headline for the opening alabaster-bone editorial scene.
- [SCENE_TWO_TITLE] — Scene 2 display title (default: "MONOLITH"). Short uppercase 1-2 word headline for the deep obsidian night editorial scene.
- [SCENE_THREE_TITLE] — Scene 3 display title (default: "SCARLET CUT"). Short uppercase 1-2 word headline for the bold vermilion gallery editorial scene.
- [ACCENT_COLOR] — Primary editorial accent hex (default: "#E63928"). Vivid editorial vermilion accent used for the runway frame lines, scene three backdrop, and kinetic edge flash.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/whip-pan-speed-ramp-transition-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/whip-pan-speed-ramp-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/whip-pan-speed-ramp-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
