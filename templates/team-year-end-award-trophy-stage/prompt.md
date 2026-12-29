# Team Year-End Award Trophy Stage

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A prestigious Three.js 3D sculpted optical crystal and brushed-brass annual team award trophy engraving and gala ceremony stage for [BRAND], presented by [HOST_ORG] for [EVENT_TITLE]. Typing a recipient name (default [DEFAULT_RECIPIENT]), award category (default [DEFAULT_AWARD]), team, and tribute citation updates illuminated 3D crystal face engraving and brushed-brass pedestal inscriptions live under sweeping volumetric stage spotlights. Includes three switchable sculpted 3D silhouettes (Faceted Obelisk, Celestial Star, Laurel Crest), one-click Ceremony Reveal with synthesized Web Audio orchestral chord + banquet applause + 3D golden confetti rain, preloaded 8-honoree ceremony lineup with CSV import and localStorage persistence, shareable #gift= recipient ceremony links, 60fps WebM reveal clip capture, crisp offline 2x PNG certificate poster exports, fullscreen Stage Mode, and single-file src/content.ts branding.

- Audience: Corporate event teams, founders, engineering and design managers, and people-operations leaders hosting year-end award ceremonies on big screens or sending personalized digital award moments to remote teams.
- Goal: Deliver an heirloom-quality 3D digital award trophy studio and live ceremony projection stage that works 100% locally in the browser, feels genuinely worthy of a formal banquet hall, and exports shareable #gift links, 2x PNG certificates, and 60fps WebM clips.
- Tone: Prestigious, sculptural, warm, and deeply celebratory—fine watchmaking and architectural glass craft framed in black-tie gala theater.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' for self-contained static hosting under any relative path.
  - Configure Tailwind CSS theme tokens for obsidian (#070609), bronze (#120E12), basalt (#1B1519), champagne (#E8C478), glint (#FFF0CE), crimson (#B92038), alabaster (#F6F0E6), limestone (#A79A8D), and emerald (#34C785), plus font families display ('Cinzel', Georgia, serif), sans ('Plus Jakarta Sans', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Import self-hosted Fontsource font weights in src/main.tsx: @fontsource/cinzel (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600).
  - Centralize all default brand metadata, 8 realistic fictional honorees, award category presets, trophy silhouettes, and lighting finish presets in a single documented src/content.ts module for five-minute corporate rebranding.
  - Isolate Three.js PBR crystal & brass sculpture rendering + live CanvasTexture engraving + procedural PMREM environment + 3D confetti in src/stage/TrophyStageEngine.ts, Web Audio applause & orchestral chord synthesis in src/audio/ceremonyAudio.ts, #gift= base64url encoder/decoder & localStorage lineup state in src/state/ceremonyStore.ts, and 60fps WebM reveal recording + 2x PNG certificate compositor in src/export/ceremonyExport.ts.
  - Enable preserveDrawingBuffer: true on WebGLRenderer and toneMapping: THREE.ACESFilmicToneMapping so crystal specular reflections look photographic and offline 2x PNG / 60fps WebM exports capture clean bright frames.

## Variables
- [BRAND] — Award stage platform name (default: "LaureateStage"). Fictional ceremony stage brand displayed in the header mark and browser title
- [HOST_ORG] — Presenting company or organization (default: "Meridian Atelier"). Fictional presenting company engraved on the brass pedestal and 2x PNG certificate
- [EVENT_TITLE] — Ceremony headline (default: "Annual Honors Ceremony"). Evergreen annual awards title with zero calendar years or dates
- [DEFAULT_RECIPIENT] — Initial featured honoree name (default: "Elena Vance"). Fictional first honoree engraved on the 3D crystal trophy on initial page load
- [DEFAULT_AWARD] — Initial featured award category (default: "Craft Excellence Laureate"). Prestigious annual award title shown live on the crystal face and stage plaque
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/team-year-end-award-trophy-stage in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/team-year-end-award-trophy-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/team-year-end-award-trophy-stage · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
