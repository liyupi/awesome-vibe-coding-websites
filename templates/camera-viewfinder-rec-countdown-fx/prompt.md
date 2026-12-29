# Camera Viewfinder REC Countdown FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-viewport 60fps cinema optical viewfinder HUD and 3-2-1 rack-focus REC countdown motion studio built with deterministic HTML5 Canvas 2D rendering, procedural Web Audio mechanical shutter synthesis, live parameter editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Motion designers, creative developers, product marketers, and independent filmmakers who need a customizable cinema viewfinder countdown opener for launch videos, reels, and title cards.
- Goal: Deliver an immediately alive, museum-grade industrial cinema viewfinder motion piece occupying 85%+ of the viewport on load, paired with deterministic scrubbing, live visual customization, offline WebM/PNG export, and framework-ready code export.
- Tone: Precision industrial cinema instrument: matte obsidian, razor-sharp optical hairlines, restrained emerald lock telemetry, crimson tally energy, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static output works under any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-mono (400, 500, 600), and @fontsource/inter (400, 500, 600) in src/main.tsx and await document.fonts.ready before initial high-DPI canvas capture so canvas text renders with bundled self-hosted fonts.
  - Centralize all default brand, title, lens, clip ID, LUT presets, and initial camera parameters in src/content.ts so swapping template variables rewrites the viewfinder defaults and generated code snippets automatically.
  - Implement the entire animation as a pure deterministic renderer function renderViewfinderFrame(ctx, width, height, timeSec, config) in src/engine/renderViewfinder.ts so real-time 60fps playback, manual timeline scrubbing, 2x PNG export, and 60fps WebM capture share identical frame-accurate output.
  - Implement procedural Web Audio API sound synthesis (mechanical shutter snap, autofocus lock double-chirp, subtle countdown pulse) in src/engine/shutterAudio.ts with zero audio files, unlocked strictly after the first pointer or keyboard gesture and gated by an accessible mute toggle.
  - Implement Web, HyperFrames, and Remotion code template generators in src/engine/codeExport.ts that interpolate the live customized config into clean, self-contained, copyable code.

## Variables
- [BRAND] — Optical slate brand (default: "KESTREL OPTICS"). Short fictional studio or camera house name shown in the viewfinder slate.
- [TITLE_TEXT] — Reveal title (default: "FIRST LIGHT"). Bold headline revealed right after the 3-2-1 countdown and mechanical shutter snap.
- [SUBTITLE_TEXT] — Reveal subtitle (default: "REEL 04 · DIRECTOR CUT"). Secondary monospaced line beneath the main title (no dates or years).
- [LENS_READOUT] — Lens telemetry readout (default: "50MM T1.4 ANAMORPHIC"). Fictional lens focal length and aperture readout shown in the lower-left HUD.
- [CLIP_ID] — Reel clip identifier (default: "A004_C019"). Short camera roll and clip code shown next to the REC tally.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/camera-viewfinder-rec-countdown-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/camera-viewfinder-rec-countdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/camera-viewfinder-rec-countdown-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
