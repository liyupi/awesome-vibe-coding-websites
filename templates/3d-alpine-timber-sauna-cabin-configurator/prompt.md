# 3D Alpine Timber Sauna Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Nordic luxury Three.js 3D panoramic cliffside timber sauna cabin configurator and thermal comfort simulator for [BRAND] ([CITY]). The centerpiece is a full-viewport real-time WebGL architectural sauna cabin cantilevered over a faceted alpine granite promontory, featuring procedural charred-cedar and pale-aspen PBR timber textures, frameless triple-glazed panoramic windows, L-tiered slatted benches with warm indirect backrest light, a glowing volcanic-rock stove (switchable between Wood-Fired Hearth with chimney flue and Architectural Electric Pillar), continuous rising animated steam plumes with an interactive Cast Löyly Water ladle trigger, a smooth vertical removable cutaway roof view, and an optional cantilevered cedar cold-plunge deck add-on. Tactile minimal birch-paper HUD panels let architects and homeowners customize exterior cladding, interior wood species, stove power (kW), outdoor alpine temperature, panoramic window orientation, and cutaway inspection mode while driving a real-time heat-up time, kWh/wood consumption, and thermal stratification calculator. Include an optional procedural Web Audio API crackling hearth and steam-hiss soundscape (strictly gesture-gated with a visible mute toggle), offline 2x framed PNG render export, print-ready architectural quote PDF layout, and an editorial thermodynamics dossier below the stage. Keep all brand strings, timber specifications, physics constants, pricing tiers, and FAQs inside one src/content.ts module so swapping [BRAND], [CITY], [TAGLINE], [PRIMARY_CTA], and [STUDIO_EMAIL] updates every view cleanly.

- Audience: Luxury alpine homeowners, boutique hospitality and wellness resort developers, Scandinavian residential architects, and landscape specifiers evaluating prefabricated timber sauna structures.
- Goal: Enable visitors to inspect exterior timber craft and interior sauna bench/stove ergonomics via 3D cutaway viewing, model real sub-zero heat-up thermodynamics, and export a studio-grade visual snapshot or itemized architectural quote.
- Tone: Architectural, tactile, serene, and physically grounded—combining Scandinavian material restraint with verifiable building-physics rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so all static assets resolve cleanly from any CDN subpath.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/fraunces/400.css, 500.css, 600.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono families in tailwind.config.js.
  - Centralize all editable studio copy, variable defaults, cladding and interior wood catalogs, stove options, thermal physics constants, pricing schedules, and FAQs inside a single src/content.ts module.
  - Organize the procedural Three.js engine cleanly under src/three/ (textures.ts for offscreen Canvas2D PBR wood-batten, knot-free aspen slat, granite cliff, snow, brushed steel, glowing volcanic rock, and soft volumetric steam puff maps; saunaGeometry.ts for the cantilevered alpine cliff promontory, standing-seam removable cutaway roof with visible timber rafters and insulation layer, frameless triple-glazed panoramic windows supporting three orientations, slatted L-tier benches, wooden bucket/ladle, Wood-Fired Hearth with firebox + chimney + birch firewood cubby, Electric Pillar cage stove, and optional cantilevered cedar cold-plunge deck with rippling glacial water; steamSystem.ts for rising animated volcanic-stone steam plumes, interactive Cast Löyly Water bursts, chimney wood-smoke wisps, and subtle drifting alpine snow motes; SaunaScene.ts for lifecycle, OrbitControls, smooth camera preset lerps, cutaway roof elevation animation, and clean dispose).
  - Initialize WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping, and PCFSoftShadowMap (1024x1024 tight orthographic shadow frustum). Do NOT use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, or EffectComposer post-processing so headless Chromium SwiftShader renders cleanly and responsively with zero black-screen failures.
  - Build src/audio/saunaAudio.ts using pure Web Audio API synthesis (warm low-passed birch fire crackle loop for Wood-Fired mode, subtle electric element hum for Electric mode, and realistic filtered white-noise steam hiss when Cast Löyly Water is triggered), strictly initialized after a user gesture with an always-visible mute/unmute toggle.
  - Implement offline 2x PNG snapshot export in src/utils/exportSnapshot.ts compositing the live WebGL canvas onto an offscreen 2D canvas with a refined birch-paper architectural title block showing [BRAND], configured cladding/interior/stove/deck specs, and live heat-up telemetry, plus include a clean @media print stylesheet for architectural quote PDF export.

## Variables
- [BRAND] — Studio name (default: "Fjor Sauna Works"). Fictional Nordic architectural sauna studio name displayed in the header, 3D snapshot title block, and quote dossier.
- [CITY] — Studio locations (default: "Tromsø & Zurich"). Operating studio cities shown in the masthead and architectural footer.
- [TAGLINE] — Studio positioning line (default: "Prefabricated alpine timber saunas engineered for sub-zero stillness"). Concise architectural positioning line used in section intros and print dossiers.
- [PRIMARY_CTA] — Primary export action (default: "Export Architect Quote"). Primary CTA button label for exporting or printing the configured sauna quote.
- [STUDIO_EMAIL] — Studio specification email (default: "architects@fjorsauna.example"). Fictional studio email pre-filled inside the site assessment inquiry modal and printed dossier.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-alpine-timber-sauna-cabin-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-alpine-timber-sauna-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-alpine-timber-sauna-cabin-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
