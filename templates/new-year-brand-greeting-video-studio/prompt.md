# New Year Brand Greeting Video Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a production-grade New Year brand and personal greeting video studio for [BRAND] using a deterministic 60fps renderAt(t) Canvas 2D engine. Visitors immediately see a breathtaking, fully composed celebratory hero video playing live on load, customize their brand name, monogram SVG/Canvas emblem, greeting headline, tagline, and edition caption, switch across five cinema-grade New Year visual themes (Champagne Gold Fireworks, Obsidian Silk Ribbon, Vermilion Foil, Editorial Swiss, Starlight Burst), toggle between 16:9 widescreen and 9:16 vertical social formats with safe-zone overlays, hear a procedural Web Audio orchestral chime score with an instant mute toggle, share state via #wish= URL hashes, and export watermark-free 60fps WebM videos and crisp 2x PNG posters entirely offline in the browser. All copy must remain evergreen with zero calendar years or specific dates.

- Audience: Design studios, luxury houses, agencies, founders, independent creators, and marketing teams producing polished New Year video greetings for social feeds, newsletters, and client sends.
- Goal: Deliver an immediate $49+ broadcast-grade motion studio experience that works offline in static hosting, looks museum-worthy on frame zero at both 1440px desktop and 390px mobile, and produces real downloadable WebM video and 2x PNG artifacts.
- Tone: Haute editorial, serene, architectural, celebratory, and precision-engineered like a Swiss color-grading suite.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works from any subpath without shipping source maps.
  - Import self-hosted @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before re-rendering the canvas so Canvas 2D draws crisp custom typography immediately.
  - Centralize all default variable strings, 5 visual theme specifications, 5 monogram emblem metadata definitions, 5 brand starter presets, 5 timeline chapters, and studio UI labels inside a single file src/content.ts.
  - Implement the deterministic motion engine in src/engine/renderer.ts exporting renderAt(ctx, width, height, tSeconds, state) backed by a seeded mulberry32 PRNG so scrubbing, playback, PNG snapshots, and WebM exports match frame-for-frame.
  - Implement pure Web Audio API procedural synthesis in src/engine/audio.ts (velvet orchestral harmonic pad, celesta/tubular-bell pentatonic chimes tied to chapter cues, and soft firework low-pass blooms) with zero external audio files and a MediaStreamAudioDestinationNode for optional WebM audio muxing.
  - Implement client-side MediaRecorder 60fps WebM export and 2x high-DPI PNG poster export in src/engine/exporter.ts, plus compact UTF-8 base64url #wish= state serialization and hydration in src/utils/share.ts.
  - Configure tailwind.config.js with custom font families ('display': Cormorant Garamond, 'sans': Plus Jakarta Sans, 'mono': JetBrains Mono) and custom color tokens matching the Obsidian, Champagne Gold, and Vermilion studio palette.

## Variables
- [BRAND] — Brand or Studio Name (default: "Atelier Solenne"). Displayed as the top studio signature inside the video frame and used in export filenames.
- [MONOGRAM] — Monogram Letters (default: "AS"). 1 to 3 uppercase characters forged inside the selectable geometric SVG/Canvas emblem seal.
- [GREETING] — Main New Year Greeting (default: "Happy New Year"). Primary evergreen display headline on the video stage (never include calendar years).
- [TAGLINE] — Closing Wishes Tagline (default: "Wishing our clients, partners, and craftspeople a luminous year ahead."). Secondary editorial sentence centered below the display greeting.
- [EDITION_LABEL] — Edition Caption (default: "Midnight Greetings · Studio Edition"). Evergreen eyebrow or footer stamp on the video card (no calendar years or specific dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-brand-greeting-video-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-brand-greeting-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-brand-greeting-video-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
