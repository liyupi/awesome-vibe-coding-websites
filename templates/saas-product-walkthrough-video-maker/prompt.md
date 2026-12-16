# SaaS Product Walkthrough Video Maker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-high-converting, buttery-smooth SaaS Product Walkthrough & Smart-Zoom Video Studio for [BRAND] preloaded with '[DEMO_TITLE]' showcasing '[PRODUCT_NAME]' ('[EXPORT_SPEC]'). Styled in crisp dark creator-studio slate (`#0F1117` edit deck, `#171B24` timeline/inspector) framing a radiant high-DPI Canvas2D commercial stage, it replicates the exact visual polish that makes SaaS launch videos go viral: (1) **Buttery Spring-Physics Cursor & Smart 2.2× Zoom-Pan Camera Engine** — models real spring-damped cursor velocity (`stiffness`, `damping`), crisp high-DPI arrow/pointer cursor with soft drop shadow, expanding concentric click ripple rings, smooth `1.0× → 2.3×` optical camera zoom-pan smoothly following clicked UI targets with subtle depth-of-field backdrop blur & subtle 3D tilt perspective (`0°–12°`) around a softly shadowed floating app window frame; (2) **4 Live Animated SaaS UI Demo Scenarios + Custom Screenshot Upload** — each built-in scenario renders a genuine crisp multi-state product UI on Canvas whose elements ACTUALLY respond when the automated cursor clicks them (`1. AI Command Bar & Instant Workflow Generation`, `2. SaaS Revenue & Retention Analytics Filter`, `3. Multi-Step Pricing & Checkout Conversion`, `4. Zero-Downtime Cloud Deploy Pipeline`), PLUS an instant **Upload Your Own Product Screenshot** button letting founders upload any local PNG/JPG and click directly on the canvas to drop custom cursor & zoom-pan focus points!; (3) **Curated Studio Backdrops & Window Framing** — 8 gorgeous procedural studio backgrounds (Warm Paper Linen, Nordic Dawn Mesh, Obsidian Ceramic, Cobalt Horizon, Terracotta Studio, Emerald Slate, Minimal White, Soft Architectural Grid) + editable Window Padding, Corner Radius (`0–24px`), Drop Shadow Intensity, Browser Chrome (`Minimal Dots / Clean Frameless / Address Bar`), and Animated Lower-Third Feature Caption Pill synced to each chapter!; (4) **Synchronized Procedural Web Audio Foley** — crisp mechanical mouse click ticks on every waypoint click, gentle soft air whoosh on zoom-in/out transitions, and optional soft minimal chord bed (toggleable Mute, captured straight into the exported WebM video!); (5) **Interactive Multi-Track Zoom & Cursor Timeline** — click/drag Zoom Blocks (`1.0x–2.5x`), Cursor Click Keyframes, and Feature Caption Clips across `00:00 → 00:16`, switch `16:9` / `9:16` / `1:1` aspect ratios, 50-step Undo/Redo; and (6) **Genuine Offline Exports** — real `MediaRecorder` **60fps `.webm` Video Capture** with live encoding progress modal, plus 2x High-DPI Promo Still `.png` and JSON project save/load.

- Audience: Indie hackers, SaaS founders, product marketers, developer advocates, and launch agencies.
- Goal: Build the ultimate browser-based SaaS demo video maker that instantly demonstrates silky smart-zoom cursor choreography on frame 1 and lets founders export viral WebM launch clips.
- Tone: Razor-sharp modern creator studio: ultra-clean visual craft, tactile motion polish, zero bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (demoTypes.ts, springCamera.ts genuine critically-damped spring interpolation for cursor XY, camera zoom scale & pan center, click-ripple emitters & motion-blur trail, mockUiCanvas.ts crisp vector Canvas2D renderers for all 4 animated interactive SaaS product apps whose UI state transitions smoothly when clicked by the virtual cursor — e.g. command palette opens, prompt types character-by-character, workflow cards animate in, revenue chart bars jump!, backdropRenderer.ts 8 lush procedural studio backgrounds & realistic multi-layer window shadows, foleyAudio.ts Web Audio crisp click/keystroke/whoosh synthesizer, webmRecorder.ts MediaRecorder 60fps canvas + audio capture), src/presets/ (demos.ts with 4 complete 16s launch walkthroughs), src/store/ (demoStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, DemoCinemaStage.tsx, ZoomTimeline.tsx, StyleKeyframeInspector.tsx, ExportModal.tsx), and src/exporters/ (exportDemo.ts).
  - Open pre-scrubbed to a dynamic zoomed-in moment (`t = 5.4s`, `1.65x` smooth camera focus on an open AI Command Bar inside the floating sunlit-framed SaaS window with the crisp cursor mid-click ripple and a sleek bottom caption pill 'Instant command workflows in one click') so frame 1 screams commercial launch polish!
  - Support interactive click-on-stage to add/reposition a Cursor + Zoom Target keyframe directly on any built-in mockup or uploaded screenshot.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 SaaS demos, backdrop switches, zoom-keyframe editing, Play/Scrub transport, 16:9/9:16 aspect switch, and Export modal with zero console errors.

## Variables
- [BRAND] — Demo studio name (default: "GlideCut"). Invented SaaS video studio name
- [DEMO_TITLE] — Default walkthrough preset (default: "AI Command Flow — 16s Demo"). Initial loaded SaaS demo title
- [PRODUCT_NAME] — Showcased SaaS app name (default: "PulseFlow Workspace"). App name displayed inside the animated SaaS UI
- [EXPORT_SPEC] — Video export spec badge (default: "60fps · Smart Zoom WebM"). Output format badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/saas-product-walkthrough-video-maker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/saas-product-walkthrough-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/saas-product-walkthrough-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
