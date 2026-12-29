# 3D CoverFlow Media Carousel

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade, zero-chrome standalone 3D perspective CoverFlow media carousel UI component for [BRAND] ([COLLECTION_TITLE]), centered on a pure obsidian studio stage (#090A0D) with spring-damped drag, wheel, click, and keyboard navigation, glossy floor reflections, subtle Web Audio tactile ticks, and a minimal bottom-right floating Controls & Code pill.

- Audience: Frontend engineers, design engineers, and creative studios dropping a tactile 3D showcase carousel into music apps, media catalogs, editorial lookbooks, or product galleries.
- Goal: Present one crisp, immediately interactive 3D CoverFlow component in its signature center-focused active state with realistic reusable proportions, smooth 60fps CSS 3D physics, zero surrounding marketing chrome, and effortless copyable integration code.
- Tone: Precision dark studio craft — restrained, tactile, atmospheric, and razor-sharp.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve cleanly from a static subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external font links.
  - Centralize all edition data, variable defaults, and copyable component code string in src/content.ts so swapping [BRAND], [COLLECTION_TITLE], [ACCENT_COLOR], and [CATALOG_THEME] updates every sleeve and metadata readout cleanly.
  - Implement the critically damped spring physics engine in a dedicated hook (src/hooks/useSpringCarousel.ts) using requestAnimationFrame and honoring prefers-reduced-motion.
  - Implement optional tactile tick and subtle ambient chord preview purely via the browser Web Audio API in src/utils/sound.ts, initializing AudioContext strictly on first user gesture.
  - Attach the HTML attribute data-vf-stage-chrome to the outer fixed bottom-4 right-4 floating Controls/Code/Credit wrapper so automated thumbnail and video capture hides stage chrome cleanly.

## Variables
- [BRAND] — Studio or catalog brand name (default: "Kestrel Soundworks"). Used in the page title and subtle catalog metadata eyebrow.
- [COLLECTION_TITLE] — Collection series name (default: "Spatial Archive"). Short 2-word collection label displayed alongside the active catalog number.
- [ACCENT_COLOR] — Primary UI highlight hex (default: "#38BDF8"). Controls focus rings, active scrubber indicator, and interactive slider accents.
- [CATALOG_THEME] — Edition catalog subject (default: "Analog Synth & Ambient Vinyl Editions"). Guides the fictional titles, creators, formats, and geometric artwork when adapting the 7 cards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-coverflow-media-carousel in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/3d-coverflow-media-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-coverflow-media-carousel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
