---
name: "Editorial Documentary Podcast Network"
rounded: "none"
colors:
  warm_archival_cream: "#F4EFE6"
  pressed_ivory_folio: "#FBF8F2"
  sumi_charcoal_ink: "#181715"
  warm_slate_graphite: "#4A4640"
  terracotta_cinnabar: "#B8442A"
  mineral_pine_teal: "#1F5B53"
  burnished_ochre_brass: "#B6862C"
  archival_rule_linen: "#DDD4C5"
  deep_phonograph_slate: "#24221F"
  parchment_wash: "#EAE2D3"
typography:
  broadsheet_masthead_feature_headlines_editorial_pull_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  navigation_small_caps_category_stamps_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  reel_catalog_numbers_timestamps_audio_telemetry: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Literary broadsheet structure inside a max-w-[1280px] container with px-5 sm:px-8 lg:px-10 horizontal margins and crisp double-rule section dividers (#DDD4C5). Generous vertical breathing room (py-14 lg:py-20) and pb-28 bottom clearance for the persistent audio console."
radius: "Restrained print-editorial geometry: sharp-to-soft 12px (rounded-xl) for feature panels and edition frames, 8px (rounded-lg) for artwork sleeves and ledger rows, 4px (rounded) for square terracotta editorial chop stamps, and rounded-full for discipline filter pills."
---

# Editorial Documentary Podcast Network — Design System

## Overview
Build a museum-grade editorial documentary audio and investigative podcast network flagship for [BRAND] ('[NETWORK_TAGLINE]'), operating out of [BUREAU_CITY]. Rendered on warm archival cream paper with deep sumi charcoal ink, terracotta editorial seal accents, and mineral pine-teal geometric artwork, the site centers around a persistent bottom Web Audio synthesized mini player with an interactive scrubbed HTML5 Canvas waveform, playback speed cycling, and chapter skips. Pair the player with a live synced highlighted transcript panel in the hero (anchored by flagship show [FEATURED_SHOW]), a filterable 4-show catalog across Architecture, Design, Science, and History with bespoke printmaking-style SVG cover art, an interactive season episode ledger that loads any episode directly into the player and transcript, a 3-tier ad-free Supporter Membership section (featuring the Archivist tier at [ARCHIVIST_PRICE]/mo) with a patronage modal, and a minimalist physical Vinyl & Print Editions showcase with interactive sleeve inspection.

- Audience: Independent audio documentary makers, podcast networks, editorial magazines, cultural journals, sound designers, and discerning listeners seeking ad-free investigative storytelling.
- Tone: Literary, warm, unhurried, tactile, and deeply journalistic — like a collectible print magazine crossed with an analog tape field recorder.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Archival Cream** `#F4EFE6` — Primary tactile paper page canvas with subtle procedural grain
- **Pressed Ivory Folio** `#FBF8F2` — Elevated broadsheet cards, live transcript reader, episode ledger, and edition showcases
- **Sumi Charcoal Ink** `#181715` — Masthead display serif, body headings, and deep persistent bottom mini player chassis
- **Warm Slate Graphite** `#4A4640` — Secondary editorial prose, episode summaries, and transcript captions
- **Terracotta Cinnabar** `#B8442A` — Signature editorial seal accent — hero stamp emblem, active playhead, active transcript rule, and primary buttons
- **Mineral Pine Teal** `#1F5B53` — Second strong heritage pigment used in hero cover artwork, Architecture/Science seals, and vinyl sleeve accents
- **Burnished Ochre Brass** `#B6862C` — Analog tape-meter warmth for History tags, audio level indicators, and Patron Circle accents
- **Archival Rule Linen** `#DDD4C5` — Crisp 1px print broadsheet hairlines, double rules, and ledger dividers
- **Deep Phonograph Slate** `#24221F` — Nested transport pills, speed selectors, and dark vinyl showcase inner frames
- **Parchment Wash** `#EAE2D3` — Active transcript line highlight, episode row hover wash, and filter chip fills

## Typography
- **Broadsheet Masthead, Feature Headlines & Editorial Pull Quotes** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **Navigation, Small-Caps Category Stamps & UI Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Reel Catalog Numbers, Timestamps & Audio Telemetry** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Literary broadsheet structure inside a max-w-[1280px] container with px-5 sm:px-8 lg:px-10 horizontal margins and crisp double-rule section dividers (#DDD4C5). Generous vertical breathing room (py-14 lg:py-20) and pb-28 bottom clearance for the persistent audio console.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn editorial printmaking visuals with zero external images or audio files: four distinct multi-layered SVG show album covers combining architectural geometry, ink-wash gradients, terracotta square index seals, and mineral pine/ochre palettes; high-DPI HTML5 Canvas scrubbable audio waveform; custom SVG physical vinyl record, sewn print journal spread, and heavyweight listening tote illustrations.

## Shapes
- Border radius: Restrained print-editorial geometry: sharp-to-soft 12px (rounded-xl) for feature panels and edition frames, 8px (rounded-lg) for artwork sleeves and ledger rows, 4px (rounded) for square terracotta editorial chop stamps, and rounded-full for discipline filter pills. (token: `none`)

## Components
- Broadsheet Masthead & Sticky Editorial Navigation (Archival ledger top stripe over sticky top-0 z-40 h-16 bg-[#F4EFE6]/94 backdrop-blur-md border-y border-[#DDD4C5]. Max-w-[1280px] mx-auto px-5 sm:px-8.)
- Feature Dispatch Hero & Synced Live Transcript Reader (12-column broadsheet split (lg:col-span-7 left feature story & bespoke editorial SVG artwork, lg:col-span-5 right interactive synced transcript reader) separated by #DDD4C5 hairline rules. Stacks smoothly on 390px mobile with zero overflow.)
- Filterable Original Show Catalog (Filter bar above a 4-column desktop / 2-column tablet / 1-column mobile grid (grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6).)
- Interactive Season Episode Browser (Show & season control bar above a full-width Pressed Ivory Folio (#FBF8F2) ledger card with responsive rows that stack cleanly on 390px mobile without horizontal scrolling.)
- Ad-Free Supporter Membership Tiers (3-column balanced editorial grid (grid-cols-1 lg:grid-cols-3 gap-6) with crisp hairline rules and warm paper-vs-ink elevation.)
- Minimalist Physical Vinyl & Print Editions Showcase (3-column gallery grid (grid-cols-1 md:grid-cols-3 gap-6) framed in Pressed Ivory Folio (#FBF8F2) with hairline #DDD4C5 borders.)

## Do's and Don'ts
- Don't: No backend, server routes, external RSS servers, external audio streams, or real payment processing; Web Audio synthesis, transcript syncing, supporter RSS token preview, and physical edition reservations run 100% client-side.
- Don't: No external network requests of any kind — no CDN scripts, no Google Fonts links, no external stock photos, and no external MP3/WAV audio files.
- Don't: No real podcast networks, audio streaming apps, public broadcasters, magazines, or real hosts anywhere in titles, copy, show catalogs, transcripts, or code comments.
- Don't: No visible calendar dates, months, broadcast years, or copyright years anywhere on the frontend UI (use evergreen print indicators like 'VOL. IV', 'ISSUE IV', and 'SEASON 03').
- Don't: No source maps in production build (build.sourcemap: false) and always configure base: './' in vite.config.ts.
- Don't: Never hide sections with clip-path or zero opacity waiting for IntersectionObserver triggers; all content must render visible by default.
- Don't: Never auto-play Web Audio on page load; initialize AudioContext strictly after an explicit Play click and keep synthesized volume warm, gentle, and easy to mute.
- Don't: Ensure the persistent bottom mini player never covers footer links (add pb-28 sm:pb-24 bottom clearance) and verify zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.
- Don't: Respect prefers-reduced-motion across waveform animations, vinyl sleeve slides, and UI transitions.
- Don't: Do not mention VibeFather anywhere in site content outside the optional [CREDIT] footer slot.

## Motion
- Persistent mini player Canvas waveform animates smoothly at 60fps during Web Audio playback with live terracotta progress fill, subtle active-bar breathing, and click/drag scrubbing.
- Live synced transcript highlights the active timestamped paragraph smoothly with a crisp 200ms parchment background wash and left Terracotta Cinnabar bar, jumping cleanly whenever the user clicks a line or scrubs the waveform.
- Vinyl edition cards slide the illustrated 180g SVG vinyl disc 24px smoothly out of its geometric letterpress sleeve on hover or toggle in 280ms cubic-bezier(0.22, 1, 0.36, 1).
- All editorial sections render visible by default with zero scroll-hiding clip-paths, and all animations degrade cleanly under prefers-reduced-motion.

## Imagery
100% bespoke code-drawn editorial printmaking visuals with zero external images or audio files: four distinct multi-layered SVG show album covers combining architectural geometry, ink-wash gradients, terracotta square index seals, and mineral pine/ochre palettes; high-DPI HTML5 Canvas scrubbable audio waveform; custom SVG physical vinyl record, sewn print journal spread, and heavyweight listening tote illustrations.

## Tone
Literary, warm, unhurried, tactile, and deeply journalistic — like a collectible print magazine crossed with an analog tape field recorder.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-documentary-podcast-network · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
