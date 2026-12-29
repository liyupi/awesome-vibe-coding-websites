# Mobile Pull-to-Refresh Elastic Header

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Pull-to-Refresh Elastic Header inside a sleek compact mobile feed card centered on a solid frosted-daylight studio backdrop (#F5F6F8). Users drag downward directly on the feed (via mouse pointer or touch) or tap [SIMULATE_LABEL] to stretch a parametric SVG electric cobalt elastic liquid droplet with logarithmic resistance physics, snap it into a smooth rotating loader, complete with a crisp emerald check-burst and live feed item insertion, and spring cleanly back to rest. All tuning controls, copyable TSX code, and optional credit live strictly inside a compact floating bottom-right Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile web developers, and UI craft teams prototyping tactile pull-to-refresh gestures and fluid SVG micro-interactions.
- Goal: Deliver a museum-grade, immediately draggable standalone mobile pull-to-refresh liquid header primitive with genuine 60fps spring-wave SVG kinematics and copyable React + Tailwind TSX code.
- Tone: Expressive tonal craft, luminous daylight precision, playful yet disciplined physical elasticity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx and map them to Tailwind sans and mono families.
  - Store [BRAND], [FEED_TITLE], [SIMULATE_LABEL], [LIQUID_HEX], elasticity physics presets (Taut, Fluid, Gooey), initial 4 feed rows, and an 8-item rotating pool of fresh refresh items in src/content.ts using strictly relative timestamps (e.g. 'Just now', '2m ago', '6m ago', '14m ago') and zero calendar dates or years.
  - Implement a 60fps requestAnimationFrame spring-and-wave physics solver in src/lib/elastic.ts driving logarithmic drag damping, parametric cubic-Bezier SVG meniscus + neck pinch paths, damped top-edge rebound waves, and prefers-reduced-motion instant fallback.
  - Implement procedural Web Audio synthesis in src/lib/audio.ts (lazy AudioContext unlocked on first pointer/keyboard gesture) producing soft rubber-tension micro-ticks during pull, a crisp liquid snap pop at release threshold, and a bright harmonic completion chime on check-burst.
  - Set document <title> to '[BRAND] — Mobile Pull-to-Refresh Elastic Header' and embed an inline geometric droplet SVG favicon in index.html.

## Variables
- [BRAND] — App or workspace brand name (default: "Brim"). Fictional workspace name used in the document title, accessibility labels, and the generated TSX snippet inside the Code drawer.
- [FEED_TITLE] — Compact feed card header label (default: "Studio Activity"). Short 2-word title rendered inside the sleek compact mobile feed card header.
- [SIMULATE_LABEL] — One-tap refresh simulation button label (default: "Simulate Pull"). Concise action label allowing desktop and mobile users to trigger the full elastic pull-to-refresh sequence with one tap.
- [LIQUID_HEX] — Primary elastic liquid hex color (default: "#2563EB"). Primary vivid liquid pigment driving the SVG elastic droplet header, pull progress glow, and new-item indicator dot.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-pull-to-refresh-elastic-header in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-pull-to-refresh-elastic-header?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-pull-to-refresh-elastic-header · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
