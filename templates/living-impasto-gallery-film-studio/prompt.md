# Living Impasto Gallery Film Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an unforgettable, museum-grade Three.js + WebGL2 Living Impasto Gallery Film Studio for [STUDIO_NAME], presenting '[EXHIBITION_TITLE]' ('[DURATION_LABEL]', '[CURATOR_TAG]'). Stage a dimly lit, architectural museum exhibition room (`#090A0E` deep darkroom atmosphere, warm museum track-spotlight pools `#F7D794`, textured board-formed concrete gallery wall & subtly reflective waxed-concrete floor, minimalist gallery bench, brass floor stanchion, and a graceful silhouetted viewer admiring the artwork): (1) **Custom GLSL Living Impasto Shader Canvas** — a monumental ornate bronze-wood framed canvas (`4.8m × 3.2m`) running a real-time procedural multi-layer impasto fragment shader that renders directional thick oil brushstrokes, curling nocturnal vortexes, warm glowing crescent orbs, rolling ridges, and micro-ridge specular highlights that gently swirl and breathe continuously at 60fps; (2) **Luminous Particle Spill Physics** — hundreds of glowing golden, cobalt, and pearlescent starlight motes detach organically from bright impasto crests on the painting plane, curl forward in 3D space past the frame bevel, drift down in soft air currents, and pool gently with mirror-like reflections on the dark gallery floor; (3) **5 Original Living Paintings** (`Nocturne Swirl`, `Crimson Harbor Dusk`, `Gilded Alpine Storm`, `Emerald Lily Lagoon`, `Amber Wheat Horizon`) with distinct GLSL swirl topologies, color palettes, and particle hues; (4) **Automated 18s Museum Camera Choreography** — interactive scrubbable timeline (`00:00 → 00:18`) smoothly transitioning through 4 director shots (`00:00 Wide Gallery Approach`, `00:05 Impasto Relief Macro Pan`, `00:10 Starlight Spill Side-Tracking`, `00:14 Grand Contemplative Pullback`), plus free OrbitControls inspection when paused; (5) **Procedural Classical Piano Arpeggio Synth** — warm Web Audio hammer-felt acoustic piano chords & gentle shimmer reverb tailored to each painting's mood with mute/volume controls; and (6) **Real Offline Video & Frame Export** — `canvas.captureStream(60)` + Web Audio `MediaRecorder` `.webm` exhibition film exporter with progress ring, plus 2x Gallery Still `.png` and JSON scene state export.

- Audience: Art directors, museum exhibition teams, experiential designers, creative coders, and music-visual creators.
- Goal: Create an emotionally arresting museum-darkroom 3D painting film studio that looks like an award-winning gallery installation the instant it loads and exports genuine WebM cinema clips.
- Tone: Reverent, luminous fine-art cinema: deep architectural quietude punctured by glowing impasto warmth and drifting starlight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/scene/ (impastoShader.ts rich procedural GLSL curl-flow thick-paint shader with relief lighting & 5 artwork palettes, galleryRoom.ts architectural concrete wall/floor procedural normal+roughness textures, tracklights, museum bench, brass frame & viewer silhouette, spillParticles.ts 3D GPU particle system detaching from painting into room air and floor pools, cameraDirector.ts 18s smooth spline dolly keyframes + OrbitControls handoff, galleryEngine.ts Three.js lifecycle & preserveDrawingBuffer), src/audio/ (pianoSynth.ts procedural warm felt-piano Web Audio arpeggiator with MediaStreamDestination), src/exporters/ (webmExporter.ts), src/presets/ (paintings.ts), and src/components/ (TopBar.tsx, GalleryViewport.tsx, TimelineDeck.tsx, CuratorDrawer.tsx, ExportModal.tsx).
  - Open pre-composed on an unforgettable hero museum framing at t=3.2s with the illuminated Nocturne Swirl impasto canvas glowing boldly against architectural concrete and golden particles already cascading onto the floor, with gentle live animation running.
  - Verify WebGL rendering, graceful fallback, zero console errors across 1440x900, 1920x1080, 390x844 mobile, all 5 painting worlds, timeline scrub, and export modal in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "PleinFrame"). Invented art-cinema studio name
- [EXHIBITION_TITLE] — Default exhibition title (default: "Nocturne Swirl · Gallery Room IV"). Initial artwork exhibition label
- [DURATION_LABEL] — Reel duration badge (default: "18s Gallery Dolly · 60fps"). Film sequence spec
- [CURATOR_TAG] — Curator subtitle (default: "Living Impasto Cinema"). Short descriptor tag
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/living-impasto-gallery-film-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/living-impasto-gallery-film-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/living-impasto-gallery-film-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
