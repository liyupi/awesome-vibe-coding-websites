# Interactive Personal Year Wrapped Story

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive luxury editorial personal Year-in-Review H5 story studio featuring a 7-chapter full-screen cinematic story engine, a live slide-over customization studio drawer with localStorage persistence, #wrapped= URL hash sharing so friends replay the exact custom story, a procedural Web Audio ambient chord progression with mute toggle, and offline 2x PNG vertical poster plus 60fps WebM highlight reel exports.

- Audience: Creators, designers, founders, writers, and independent makers who want to personalize, replay, and share an elevated visual Year Wrapped story with friends or audiences without relying on a backend or third-party platform.
- Goal: Deliver a museum-grade interactive H5 story studio that opens directly into Chapter I with strong visual presence, invites instant personalization and chapter exploration across desktop and mobile, and produces genuinely crisp offline PNG posters, 60fps WebM reels, and replayable shareable links.
- Tone: Warm, literary, unhurried, editorial luxury — tactile print monograph meets intimate cinema screening room, never loud arcade neon or generic corporate dashboard copy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works under any subpath with no source maps.
  - Import self-hosted @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 600-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx — never reference remote font CDNs.
  - Centralize all default story data, brand variables, chapter metadata, world city coordinate presets, projects, books, and 3 one-click persona presets in src/content.ts so users can rebrand or adapt the studio from a single file.
  - Organize modular architecture across src/types.ts, src/content.ts, src/utils/shareHash.ts, src/utils/storage.ts, src/audio/soundscape.ts, src/export/posterPng.ts, src/export/reelWebm.ts, src/components/AmbientBackdrop.tsx, src/components/Odometer.tsx, src/components/RadarChart.tsx, src/components/WorldRouteMap.tsx, src/components/CadenceChart.tsx, src/components/CustomizeDrawer.tsx, src/components/ExportModal.tsx, and src/components/chapters/Chapter1Cover.tsx through Chapter7Finale.tsx.
  - Ensure TypeScript strict mode compiles cleanly (npx tsc --noEmit && npm run build) with zero console errors at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Studio / edition name (default: "Chronicle Wrapped"). Fictional editorial story studio name shown in the top mark, collector poster, and page title.
- [PERSONA_NAME] — Default storyteller name (default: "Soren Halvorsen"). Fictional person featured in the default pre-populated story.
- [ANNUAL_KEYWORD] — Default annual headline keyword (default: "UNHURRIED"). Single evocative uppercase word anchoring Chapter I and the exported collector poster.
- [HOME_CITY] — Storyteller home base city (default: "Lisbon"). Origin city for the Chapter III travel atlas route arcs.
- [EDITION_LABEL] — Edition subtitle (default: "An Editorial Monograph of This Year"). Evergreen subtitle with no hardcoded calendar year.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-personal-year-wrapped-story in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-personal-year-wrapped-story?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-personal-year-wrapped-story · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
