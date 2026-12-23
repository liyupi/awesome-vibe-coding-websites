# Vibe Motion Transitions Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a sleek, cinema-grade **Deterministic Motion Primitives & Video Transitions Studio** ('[KIT_BRAND]') showcasing **24 frame-accurate 60fps motion blocks** with default headline '[HERO_HEADLINE]', subtitle '[SUB_TAGLINE]', and badge '[ACCENT_LABEL]'. Palette uses pro colorist dark studio discipline (`#090A0E` NLE chassis, `#12141C` inspector panels, `#1E2230` timeline rails, `#F4F5F8` crisp UI ink, `#F59E0B` amber playhead & Export CTA, `#38BDF8` keyframe telemetry cyan). Architect 24+ modular TypeScript files: (1) **Deterministic Pure-Time Canvas2D Engine (`renderPreset(ctx, presetId, t, params)`)** — strict seeded PRNG & pure math functions of normalized `t ∈ [0, 1]` so scrubbing backwards/forwards or exporting frame-by-frame is 100% identical! Implements all **24 distinct presets**: 8 Transitions (`Liquid Lens Wipe`, `Chromatic Radial Split`, `Origami Fold Cut`, `Kinetic Curtain`, `RGB Glitch Slice`, `Radial Iris Bloom`, `35mm Film Burn`, `Glass Prism Shatter`), 8 Kinetic Titles (`Slingshot Split-Word`, `Mask-Rise Editorial`, `Brutalist Stomp`, `Refractive Glass Title`, `Terminal Type Decode`, `Perspective Ribbon`, `Outline-to-Fill Impact`, `Beat-Sync Flash`), and 8 Data/Overlays (`KPI Counter Grid`, `Bar Chart Race`, `Clean Lower-Third`, `Waveform Caption Bar`, `Code Diff Reveal`, `Spatial Toast Alert`, `Broadcast HUD Frame`, `Specular Logo Sting`); (2) **Left Catalog Rail + Center Cinema Stage + Right Inspector/Code Panel** — live aspect ratio switcher (`16:9` / `9:16` / `1:1`), `Transparent Alpha Grid` toggle, **Single Preset Mode** vs **3-Clip Sequence Stitcher** (pick any Opener + Transition + Data Card and play them seamlessly back-to-back!), play/pause, frame-by-frame scrub timeline with beat markers, and editable Headline/Accent/Speed controls; (3) **Procedural Motion SFX Web Audio Engine** — synced whooshes, sub-bass impacts, glass shimmers, and digital blips triggered on transition peaks; (4) **60fps WebM Video Exporter + Multi-Target Code/Prompt Copier** — one click exports a real 60fps `.webm` clip from the canvas; tabbed code panel outputs ready-to-copy `HTML + Seekable GSAP`, `Remotion useCurrentFrame() TSX`, and `AI Video Prompt`!

- Audience: Video creators, motion designers, product marketers, and AI developers building launch films with web or programmatic video engines.
- Goal: Let users test 24 crisp motion blocks, stitch a 3-scene launch teaser, export WebM instantly, and copy deterministic code or AI prompts for any engine.
- Tone: Pro broadcast NLE precision: razor-sharp dark chrome, amber playhead, fluid 60fps canvas clarity, and instant tactile utility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/engine/ (deterministicRng.ts seeded PRNG & cubic-bezier/spring easings, transitionsRenderer.ts 8 transitions, titlesRenderer.ts 8 kinetic titles, overlaysRenderer.ts 8 data/HUD overlays, sequenceComposer.ts 3-clip stitcher), src/audio/ (motionSfx.ts Web Audio whoosh/impact/shimmer synthesizer + MediaStreamDestination), src/exporters/ (exportWebm.ts 60fps Canvas+Audio MediaRecorder, codeGenerators.ts emitting HTML+GSAP timeline, Remotion TSX, and AI Motion Prompt per preset), src/data/ (motionCatalog.ts all 24 presets with live mini-preview metadata), and src/components/ (StudioTopBar.tsx, PresetCatalogRail.tsx, CinemaStage.tsx, TimelineScrubber.tsx, InspectorCodePanel.tsx).
  - Open immediately playing 'Liquid Lens Wipe' or 'Slingshot Split-Word' at 60fps on the large center 16:9 stage with the 24-preset browser on the left, timeline scrubber underneath, and live parameter/code inspector on the right — zero empty space.
  - Zero console errors, zero calendar years, zero real brand names, and zero <a href='./'> links.

## Variables
- [KIT_BRAND] — Motion studio title (default: "Kinetica Lab"). Invented motion primitives studio brand
- [HERO_HEADLINE] — Demo headline text (default: "PURE KINETIC CRAFT"). Main display text animated inside kinetic titles & transitions
- [SUB_TAGLINE] — Demo subtitle (default: "24 Seekable 60fps Primitives"). Secondary line for titles & lower-thirds
- [ACCENT_LABEL] — Eyebrow / badge text (default: "MOTION SPEC"). Short uppercase badge inside overlays
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vibe-motion-transitions-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vibe-motion-transitions-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vibe-motion-transitions-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
