## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) centering the elastic stacked glass toast notification deck.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Elastic Stacked Toast Notifier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a museum-grade standalone atomic UI component studio showcasing [COMPONENT_NAME]: a single generously scaled, centered interactive 3D stacked toast notification controller tailored for [APP_DOMAIN]. The experience opens immediately above the fold onto a breathtaking live studio canvas surrounded only by minimal backdrop, preset, trigger, and copyable code drawer controls—no multi-section marketing fluff.

- Audience: Frontend developers, design engineers, product designers, and indie builders inspecting, stress-testing, and copying production-grade tactile toast physics.
- Goal: Let visitors immediately play with depth-stacked 3D toast motion (hover fan-out, drag-to-dismiss spring physics, async promise morphing, undo countdowns, and subtle Web Audio feedback), test Light/Dark/Glass backdrops and four surface themes, and copy clean TSX, Tailwind CSS v4, and shadcn-compatible source code.
- Tone: Architectural, tactile, razor-sharp, and restrained—like a Swiss precision instrument bench dedicated to a single interactive UI primitive.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), tailwindcss (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' } so all assets resolve cleanly under static subpaths without source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) inside src/main.tsx and define --font-display, --font-sans, and --font-mono in src/index.css via Tailwind CSS v4 @theme.
  - Organize the codebase into at least 16 focused TypeScript/TSX modules: src/types/toast.ts, src/content/studioContent.ts, src/lib/springPhysics.ts, src/lib/soundEngine.ts, src/lib/codeGenerator.ts, src/hooks/useToastStore.ts, src/hooks/useReducedMotion.ts, src/hooks/useKeyboardShortcuts.ts, src/components/icons/StudioIcons.tsx, src/components/studio/TopBar.tsx, src/components/studio/StageBackdrop.tsx, src/components/studio/TriggerDock.tsx, src/components/studio/PresetControls.tsx, src/components/studio/CodeDrawer.tsx, src/components/toast/ElasticToastStack.tsx, src/components/toast/ElasticToastItem.tsx, and src/components/toast/ToastStatusVisual.tsx.
  - Keep every default copy string, sample toast scenario for [APP_DOMAIN], preset label, and brand metadata centralized inside src/content/studioContent.ts so changing variables updates the entire studio cleanly.
  - Implement real damped spring calculations (stiffness/damping presets: Snappy 420/32, Bouncy 310/18, Silky 210/26) and pointer-event horizontal and vertical drag-to-dismiss physics with velocity tracking, rubber-band resistance, and snap-back recovery.
  - Synthesize all UI sounds (hover tick, toast pop-in, drag dismiss swoosh, promise resolve harmonic chime, error low pulse, undo click) purely through the browser Web Audio API in src/lib/soundEngine.ts, starting audio context only after the first user gesture and exposing a prominent mute/unmute toggle.
  - Ensure all interactive navigation controls use semantic <button> elements or href='#' with event.preventDefault(); never use href='./' or bare directory links, and never include external CDN URLs anywhere in HTML, CSS, TypeScript, or generated copyable code snippets.
  - Verify zero horizontal overflow and crisp touch ergonomics at 390x844 mobile and 1440x900 desktop with zero console errors and complete prefers-reduced-motion fallbacks.

## Variables
- [BRAND] — Studio brand name (default: "Kinetra"). Invented design-engineering studio name displayed in the slim top bar and page title.
- [COMPONENT_NAME] — Exported component name (default: "ElasticStackToast"). PascalCase React component name shown in the badge and copyable TSX/shadcn snippets.
- [APP_DOMAIN] — Notification domain context (default: "Build Pipeline & Asset Sync"). Product workflow domain used to generate realistic sample toast titles, metrics, and undo actions.
- [PRIMARY_ACCENT] — Primary accent hex color (default: "#5B5BFF"). Signature vivid accent color used for focus rings, active pills, promise spinners, and stage spotlight.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/elastic-stacked-toast-notifier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/elastic-stacked-toast-notifier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/elastic-stacked-toast-notifier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
