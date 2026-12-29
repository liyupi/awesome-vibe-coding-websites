# 3D Year in Review Memory Museum

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene, museum-grade Three.js 3D warm-lit architectural travertine limestone and glass Year-in-Review Memory Museum for couples, families, or teams. Visitors stroll smoothly in first-person or launch a guided architectural walkthrough across 12 curated monthly gallery bays (Month 01 through Month 12) displaying customizable framed procedural vector artworks plus optional private local-browser photo uploads, engraved brushed-brass milestone plaques, and reflection stories illuminated by warm amber track spotlights beneath a moonlit vaulted glass skylight. Clicking any bay edits its title, story, tag, color accent, or photo live; all edits serialize cleanly into shareable #wrapped= tour URLs, paired with gentle procedural Web Audio felt-piano museum chords, offline 60fps walkthrough WebM recording, crisp 2x PNG exhibition souvenir card export, and a clean 390px mobile drawer.

- Audience: Couples celebrating a shared year together, families curating seasonal memories, creative studios publishing a team retrospective, and designers sharing interactive #wrapped= New Year keepsake links.
- Goal: Open immediately on frame one into a breathtaking, warm-lit architectural travertine limestone gallery nave bathed in amber artwork spotlight pools and silver skylight moonlight, letting visitors stroll smoothly across all 12 monthly memory bays, click any framed piece to read or customize its milestone story and artwork or drop in local photos privately, switch between Couples/Family/Team exhibitions, share a #wrapped= tour link, listen to gentle ambient museum piano chords, and export a 60fps walkthrough WebM or 2x PNG exhibition keepsake card completely offline.
- Tone: Architectural museum luxury, warm travertine stone and archival cream paper paired with burnished brass and hushed midnight skylight serenity — refined, tactile, editorial, and deeply personal, never dark-void gamer UI or cluttered.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.rollupOptions.output.manualChunks isolating three into a dedicated vendor chunk so static production bundles stay lean and reliable.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Architect the Three.js architectural museum into modular TypeScript files under src/scene/ (MuseumEngine.ts, TravertineArchitecture.ts, MonthlyGalleryBays.ts, ProceduralArtworkFactory.ts, MuseumCameraRig.ts), gentle felt-piano Web Audio synthesis in src/audio/MuseumAudio.ts, URL hash serialization in src/utils/wrappedUrl.ts, offline 60fps walkthrough WebM and 2x PNG keepsake gallery card export in src/utils/exporter.ts, and all editable UI copy, 3 complete 12-month exhibition packs (Couples, Family, Team), camera views, and pigment swatches in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (guaranteeing non-blank 2x PNG exhibition card captures and steady 60fps MediaRecorder WebM streams), ACESFilmicToneMapping with toneMappingExposure: 1.12, PCFSoftShadowMap for soft museum light falloff, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and restrained warm UnrealBloomPass (strength ~0.38, radius ~0.48, threshold ~0.72) so warm 2700K track-light lenses, brass plaque specular glints, recessed floor guide strips, and moonlit glass skylight beams glow softly like museum photography without washing out crisp travertine limestone texture or framed artwork detail.
  - Keep every gallery plaque, exhibition banner, chapter marker, preset story, and exported keepsake card 100% evergreen — use Month 01 through Month 12, Spring–Winter Chapters, This Year, and Happy New Year with zero hardcoded four-digit calendar years or specific calendar month/day date strings anywhere.

## Variables
- [BRAND] — Memory pavilion or gallery house name (default: "Atelier Solis Pavilion"). Rendered in the top warm-paper architectural header emblem, museum entrance wall title, and exported 2x PNG keepsake card.
- [EDITION_LABEL] — Evergreen exhibition chapter label (default: "This Year · Twelve Chapters"). Timeless retrospective exhibition subtitle containing no calendar year or date.
- [EXHIBITION_TITLE] — Featured year-in-review exhibition headline (default: "A Year in Warm Light"). Primary exhibition headline engraved on the museum rotunda plinth, header drawer, and 2x PNG souvenir gallery card.
- [EXHIBITION_SUBTITLE] — Exhibition curator introduction line (default: "Twelve quiet chapters of shared mornings, sunlit journeys, and the moments that stayed."). Editable curator dedication displayed in the exhibition sheet, rotunda greeting, and exported souvenir card.
- [CURATOR_SIGNATURE] — Curator couple, family, or team signature (default: "Curated by Clara & Julian"). Appears on the museum dedication plaque, colophon, and exported 2x PNG exhibition keepsake card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-year-in-review-memory-museum in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-year-in-review-memory-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-year-in-review-memory-museum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
