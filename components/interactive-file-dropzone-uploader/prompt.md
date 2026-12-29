## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) centering the luminous refractive file dropzone uploader.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Interactive File Dropzone Uploader

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a museum-grade standalone atomic UI component studio showcasing [COMPONENT_NAME]: a single generously scaled, centered interactive magnetic drag-and-drop file uploader tailored for [ACCEPT_DOMAIN]. The workspace presents the playable component immediately above the fold on a vivid architectural studio stage surrounded only by minimal backdrop, preset, trigger, and copyable code drawer controls—zero multi-section marketing clutter.

- Audience: Frontend developers, UI engineers, design-system maintainers, and indie builders who want to experience, test, and copy a tactile magnetic file dropzone with chunked transfer states.
- Goal: Provide an instant, deeply interactive sandbox featuring hover-levitating 3D file cards, real local file picking and OS drag-and-drop, simulated chunked upload progress with pause/cancel/retry recovery, Light/Dark/Glass backdrop modes, four visual surface themes, Web Audio feedback, and copyable TSX, Tailwind CSS v4, and shadcn-compatible code.
- Tone: Industrial-precision, luminous, tactile, and focused—like a clean physical inspection bench for one flagship interactive input component.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), tailwindcss (MIT), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' } so all static assets resolve cleanly on subpath hosting without source maps.
  - Import self-hosted @fontsource/outfit (500, 600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and map --font-display, --font-sans, and --font-mono inside src/index.css using Tailwind CSS v4 @theme.
  - Organize the project into at least 18 clean TypeScript/TSX modules: src/types/uploader.ts, src/content/studioContent.ts, src/lib/chunkSimulator.ts, src/lib/fileValidation.ts, src/lib/soundEngine.ts, src/lib/codeGenerator.ts, src/hooks/useUploadQueue.ts, src/hooks/useMagneticTilt.ts, src/hooks/useReducedMotion.ts, src/components/icons/FileTypeArtwork.tsx, src/components/studio/TopBar.tsx, src/components/studio/StudioBackdrop.tsx, src/components/studio/ActionDock.tsx, src/components/studio/PresetBar.tsx, src/components/studio/CodeDrawer.tsx, src/components/uploader/MagneticDropzone.tsx, src/components/uploader/LevitatingCardFan.tsx, src/components/uploader/UploadQueueList.tsx, and src/components/uploader/UploadQueueRow.tsx.
  - Centralize all default labels, sample queue file presets for [ACCEPT_DOMAIN], theme tokens, and validation messages inside src/content/studioContent.ts so changing variables adapts the entire studio automatically.
  - Support both genuine local file selection (<input type='file' multiple> plus dragenter/dragover/dragleave/drop with object-URL thumbnail preview and clean revocation on unmount/remove) and deterministic one-click synthetic sample file ingestion.
  - Implement a real client-side chunked transfer state machine in src/lib/chunkSimulator.ts supporting 256 KB chunks, live throughput readouts (MB/s), chunk progress counters (e.g. '24 / 58 chunks'), Pause, Resume, Cancel, Flaky-network error injection, and instant Retry recovery from the last acknowledged chunk.
  - Synthesize subtle tactile Web Audio API cues (hover soft click, magnetic lock hum, file drop thud, chunk completion chord, validation buzz) inside src/lib/soundEngine.ts with lazy gesture initialization and a top-bar mute/unmute switch.
  - Use semantic <button> controls or href='#' with event.preventDefault(); never emit href='./', bare directory links, or any external CDN URL anywhere in HTML, CSS, source files, or copyable code strings.
  - Guarantee zero horizontal overflow and responsive ergonomics at 390x844 mobile and 1440x900 desktop, zero console errors, and complete prefers-reduced-motion degradation.

## Variables
- [BRAND] — Studio brand name (default: "Quayline"). Invented design-engineering brand displayed in the slim studio top bar and document title.
- [COMPONENT_NAME] — Exported component name (default: "MagneticDropzone"). PascalCase React component name displayed in the studio chip and copyable code tabs.
- [ACCEPT_DOMAIN] — Accepted file domain (default: "Design Specs, RAW Stills & 3D Meshes"). Domain descriptor shown inside the dropzone subtitle and used to shape default sample filenames.
- [PRIMARY_ACCENT] — Primary accent hex color (default: "#FF4F2B"). Signature vivid accent color used for magnetic drag rings, active states, and highlight badges.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-file-dropzone-uploader in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/interactive-file-dropzone-uploader?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-file-dropzone-uploader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
