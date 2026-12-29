# Scroll-Driven Acoustic Earbuds Launch

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship scroll-driven industrial hardware product launch website for [BRAND] introducing [PRODUCT_NAME], an original spatial acoustic earbud system with a faceted chamfered housing and anodized titanium charging monolith. Combines a bright frosted-daylight hero, a deep studio-charcoal sticky Three.js exploded 3D cutaway, a live procedural Web Audio API Active Noise Cancellation lab, an interactive frequency response curve explorer, a live PBR finish switcher, an engineering spec matrix, and a slide-over reservation drawer.

- Audience: Discerning audiophiles, industrial design enthusiasts, sound engineers, and hardware early adopters evaluating precision wearable audio gear.
- Goal: Demonstrate internal acoustic engineering through scroll-driven 3D storytelling and hands-on audio simulation, driving visitors to configure a finish and complete a local pre-order reservation.
- Tone: Confident, measured, precision-engineered industrial minimalism with transparent technical telemetry and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets load reliably via relative paths without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx and map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Never apply overflow: hidden or overflow-x: hidden to html, body, #root, or any ancestor wrapping position: sticky containers; use overflow-x: clip on the top-level page wrapper so the sticky 3D cutaway remains pinned through the entire scroll runway on desktop and mobile.
  - Keep all copy, finishes, acoustic presets, chapter notes, engineering specifications, and reservation options in one single typed module src/content.ts derived from the template variables.
  - Synthesize Three.js studio lighting locally with three/examples/jsm/environments/RoomEnvironment.js and PMREMGenerator so metallic PBR surfaces reflect cleanly with zero external HDRI fetches; provide a clean interactive SVG architectural fallback only if WebGL context creation throws.
  - Build all Web Audio API soundscapes (Subway, Cafe, Studio Silence) strictly with procedural oscillators, noise buffers, and BiquadFilters in src/audio/ancEngine.ts, initializing AudioContext only on user click while animating the spectrum canvas in live preview mode on page load.
  - Respect prefers-reduced-motion across scroll animations, continuous 3D rotation, and canvas wave motion while keeping all interactive switches, chapter jumps, sliders, and finish previews fully responsive.

## Variables
- [BRAND] — Hardware studio name (default: "Auralis Studio"). Fictional acoustic hardware brand name used in the header, hero badge, and copy.
- [PRODUCT_NAME] — Flagship earbud model (default: "Auralis One"). Short product designation displayed across headings, spec sheet, and reservation drawer.
- [TAGLINE] — Hero engineering subtitle (default: "Sculpted Grade-5 titanium acoustics engineered for absolute spatial clarity."). Concise one-sentence technical positioning statement under the hero title.
- [PRICE] — Pre-order price (default: "$349"). Single unit retail price shown on CTAs and the reservation drawer.
- [HEADQUARTERS] — Studio location address (default: "418 Alder Precision Way, Portland, OR"). Fictional studio street address displayed in the industrial footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scroll-driven-acoustic-earbuds-launch in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/scroll-driven-acoustic-earbuds-launch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scroll-driven-acoustic-earbuds-launch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
