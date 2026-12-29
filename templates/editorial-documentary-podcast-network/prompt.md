# Editorial Documentary Podcast Network

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade editorial documentary audio and investigative podcast network flagship for [BRAND] ('[NETWORK_TAGLINE]'), operating out of [BUREAU_CITY]. Rendered on warm archival cream paper with deep sumi charcoal ink, terracotta editorial seal accents, and mineral pine-teal geometric artwork, the site centers around a persistent bottom Web Audio synthesized mini player with an interactive scrubbed HTML5 Canvas waveform, playback speed cycling, and chapter skips. Pair the player with a live synced highlighted transcript panel in the hero (anchored by flagship show [FEATURED_SHOW]), a filterable 4-show catalog across Architecture, Design, Science, and History with bespoke printmaking-style SVG cover art, an interactive season episode ledger that loads any episode directly into the player and transcript, a 3-tier ad-free Supporter Membership section (featuring the Archivist tier at [ARCHIVIST_PRICE]/mo) with a patronage modal, and a minimalist physical Vinyl & Print Editions showcase with interactive sleeve inspection.

- Audience: Independent audio documentary makers, podcast networks, editorial magazines, cultural journals, sound designers, and discerning listeners seeking ad-free investigative storytelling.
- Goal: Immerse visitors in an unmistakable independent print-and-audio journal atmosphere, let them listen and read along effortlessly via the persistent Web Audio player and synced transcript, and convert engaged readers into recurring ad-free supporters or physical edition collectors.
- Tone: Literary, warm, unhurried, tactile, and deeply journalistic — like a collectible print magazine crossed with an analog tape field recorder.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so bundled assets load cleanly from any relative static path with zero source maps.
  - Import self-hosted Fontsource faces in src/main.tsx: @fontsource/newsreader/400.css, 400-italic.css, 500.css, 600.css, 700.css, @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css, and @fontsource/ibm-plex-mono/400.css, 500.css, 600.css.
  - Configure tailwind.config.js custom theme tokens for serif ('Newsreader'), sans ('Plus Jakarta Sans'), mono ('IBM Plex Mono'), warm archival cream (#F4EFE6), pressed ivory (#FBF8F2), sumi charcoal (#181715), terracotta cinnabar (#B8442A), mineral pine teal (#1F5B53), and burnished ochre (#B6862C).
  - Centralize all brand variables, 4 original shows (with multi-season episode lists, unique waveform bar arrays, 6-paragraph timestamped synced transcripts, and audio synthesis presets), supporter tiers, and 3 physical vinyl/print editions in src/content.ts.
  - Build src/lib/audioEngine.ts using pure Web Audio API to synthesize warm, pleasant, low-volume documentary soundscapes unique to each discipline (warm wooden marimba/pad resonance for Architecture, subtle soft-filtered Rhodes chord & mechanical cadence for Design, gentle ocean low-pass wind & harmonic chime for Science, warm analog cello-fifth drone & soft vinyl warmth for History) plus a quiet spoken-cadence envelope synced to the current transcript beat. Never auto-play; initialize AudioContext strictly on Play click and support smooth pause, seek, speed adjustment, and volume/mute controls.
  - Reserve bottom clearance (pb-28 sm:pb-24) on the main page wrapper so the fixed persistent mini player never obscures the editorial footer, and enforce overflow-x-clip for zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Podcast network name (default: "Fieldnote Audio"). Fictional independent documentary podcast and audio magazine brand.
- [NETWORK_TAGLINE] — Editorial masthead descriptor (default: "Independent Documentary Audio & Field Journalism"). Concise broadsheet subline printed beneath the network masthead.
- [FEATURED_SHOW] — Flagship documentary show title (default: "Timber & Resonance"). Name of the lead audio series featured above the fold.
- [ARCHIVIST_PRICE] — Featured supporter tier monthly rate (default: "$14"). Monthly patronage rate for the featured Archivist membership.
- [BUREAU_CITY] — Editorial studio cities (default: "Montreal & Kyoto"). Fictional editorial production bureau locations printed in the colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/editorial-documentary-podcast-network in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/editorial-documentary-podcast-network?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/editorial-documentary-podcast-network · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
