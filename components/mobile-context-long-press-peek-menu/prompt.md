# Mobile Context Long-Press Peek Menu

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Long-Press / Tap-to-Peek Context Menu UI component for [BRAND] inside '[LIBRARY_TITLE]' (spotlighting '[FEATURED_ASSET]' · [ASSET_SPEC]) centered cleanly on a sleek obsidian studio canvas (#090B10). Opens directly in its signature active Peek state lifting the focused media tile with spring elevation, blurred frosted backdrop, subtle haptic ripple + Web Audio micro-thump, and a translucent smoked-glass grouped action sheet (Pin / Share / Duplicate / Archive / Delete), paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile interaction designers, dark-mode frontend engineers, and design-system teams building native-feeling long-press peek overlays and translucent grouped context menus.
- Goal: Present one singular, museum-grade precision obsidian-glass mobile long-press peek context menu at authentic reusable proportions, opening directly in its elevated Peek state with zero outer page chrome and clean copyable TSX/CSS snippets.
- Tone: Sleek obsidian glass, precision dark SaaS craft, crisp specular rim lighting, tactile spring elevation, and restrained haptic feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all configurable defaults ([BRAND], [LIBRARY_TITLE], [FEATURED_ASSET], [ASSET_SPEC], [COLLECTION_META]), the 4 procedural dark-studio media tiles (with custom artwork IDs, specs, durations, and tags), trigger mode presets (Long-Press + Tap, Long-Press Only), hold-duration presets (220ms, 350ms, 550ms), backdrop blur intensity presets, and clean copyable TSX & CSS snippets inside src/content.ts.
  - Implement a zero-dependency Web Audio API subtle haptic pulse synthesizer in src/lib/hapticPulse.ts (ultra-soft low-frequency 115Hz tactile pop on peek lift, crisp micro-click on action select, and optional navigator.vibrate fallback; lazy-initialized strictly after the first user gesture and guarded by mute state).
  - Build 4 bespoke procedural luminous dark-studio SVG media tile artworks in src/components/MediaTileArt.tsx, the long-press + tap-to-peek media grid and elevated spring peek overlay + grouped smoked-glass action sheet in src/components/PeekContextWorkspace.tsx, and the floating bottom-right dark-glass Controls & Code chrome (tagged strictly with data-vf-stage-chrome) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented mobile media vault brand (default: "KinoVault"). Fictional precision media studio brand shown subtly in the compact dark library header.
- [LIBRARY_TITLE] — Media library collection heading (default: "Color Grading Reels"). Primary heading inside the dark mobile media workspace container.
- [FEATURED_ASSET] — Default peek-focused media filename (default: "Nocturne Horizon.mov"). Filename of the first media tile lifted in the active Peek state on initial load.
- [ASSET_SPEC] — Focused media technical spec (default: "4K RAW · 01:42 · 186 MB"). Concise monospace format, duration, and file size readout (no calendar dates).
- [COLLECTION_META] — Library summary caption (default: "4 Studio Clips · Local Cache"). Short secondary status caption beneath the library heading.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-context-long-press-peek-menu in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-context-long-press-peek-menu · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
