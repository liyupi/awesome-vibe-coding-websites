---
name: "Concert & Festival Lineup Planner App"
rounded: "full"
colors:
  stage_void_obsidian: "#08090F"
  backstage_slate: "#111421"
  soundboard_surface: "#191D2E"
  amphitheater_magenta: "#FF2E88"
  dome_laser_cyan: "#00E5FF"
  grove_firefly_emerald: "#22D984"
  warehouse_ultraviolet: "#A855F7"
  clash_radar_amber: "#FFB020"
  spotlight_ivory: "#F7F8FC"
  soundcheck_mist: "#9BA3BC"
typography:
  poster_display_festival_headers: { family: "Syne", weights: [600, 700, 800] }
  app_ui_schedule_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  set_times_walk_etas_lineup_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True 3-breakpoint responsive mobile-first PWA spacing: on mobile (<768px) edge-to-edge full viewport with 56px top bar, 16px side gutters, 64px fixed bottom navigation bar (>=44px tap targets), and zero horizontal page overflow; on tablet & desktop (>=768px / 1440x900) 228px left navigation rail, expansive flex-1 central workspace, and 320px right Clash & Squad live inspector sidebar."
radius: "Tactile modern mobile app curves: 16px for major cards, timetable stage containers, and map frame; 12px for individual artist set blocks and clash resolver cards; 999px for day pills, stage filter chips, clash counters, and squad avatar dots."
---

# Concert & Festival Lineup Planner App — Design System

## Overview
Build [BRAND], a dark, playful, cinematic zero-backend music festival lineup planner, automatic stage-clash detector, walking-time grounds map, and squad sync mobile web app for [FESTIVAL_NAME]. Render as a genuine responsive mobile-first PWA filling the full viewport (strictly NO fake phone bezel or device mockup frame): native 4-tab bottom navigation bar on mobile (<768px) and adaptive left navigation rail plus multi-stage timetable and live clash/squad inspector on tablet and desktop. Preload 3 timeless festival days (Day 1 · Fri, Day 2 · Sat, Day 3 · Sun — zero calendar years or dates) across 4 color-coded stages (Main Amphitheater, Electronic Dome, Acoustic Grove, Late Warehouse) with 28 fictional acts, pre-starred favorites with 2 intentional clashes ready to resolve, interactive SVG grounds map with stage-to-stage walking minutes, #lineup= URL hash squad sharing, localStorage persistence, and true offline 1080x1920 9:16 lockscreen schedule wallpaper PNG export.

- Audience: Music festival attendees, concert-going friend groups, indie festival organizers, and developers building mobile-first event schedule PWAs.
- Tone: Electric, playful, cinematic concert-night energy with razor-sharp legibility, tactile micro-feedback, and zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Stage Void Obsidian** `#08090F` — Primary full-viewport concert-night canvas with subtle ambient radial stage spotlights
- **Backstage Slate** `#111421` — Primary cards, timetable columns, navigation rail, and bottom tab bar background
- **Soundboard Surface** `#191D2E` — Elevated panels, filter pills, artist detail bottom sheets, and interactive map controls
- **Amphitheater Magenta** `#FF2E88` — Hero primary accent for Main Amphitheater sets, active navigation indicators, and primary lockscreen export CTA
- **Dome Laser Cyan** `#00E5FF` — Strong secondary hero accent for Electronic Dome sets, active walking path beams on the Grounds Map, and live now-playing marker
- **Grove Firefly Emerald** `#22D984` — Acoustic Grove stage accent, clash-free status badges, and comfortable walking transfer tags
- **Warehouse Ultraviolet** `#A855F7` — Late Warehouse after-hours stage accent and squad overlap highlight pills
- **Clash Radar Amber** `#FFB020` — Glowing warning border, clash counter pill, overlap duration badges, and tight stage-walk alerts
- **Spotlight Ivory** `#F7F8FC` — High-contrast primary typography for artist names, set times, and headers
- **Soundcheck Mist** `#9BA3BC` — Secondary labels, genre tags, walk distances, and subtle time axis markers

## Typography
- **Poster Display & Festival Headers** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **App UI & Schedule Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Set Times, Walk ETAs & #lineup= Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True 3-breakpoint responsive mobile-first PWA spacing: on mobile (<768px) edge-to-edge full viewport with 56px top bar, 16px side gutters, 64px fixed bottom navigation bar (>=44px tap targets), and zero horizontal page overflow; on tablet & desktop (>=768px / 1440x900) 228px left navigation rail, expansive flex-1 central workspace, and 320px right Clash & Squad live inspector sidebar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics: custom SVG stage-beam app emblem, procedural unique geometric/soundwave mini poster thumbnails for each fictional act, an illustrated dark-mode topographic vector SVG festival grounds map with 4 architectural stage silhouettes and park pathways, live Canvas-rendered 9:16 lockscreen wallpaper previews, and Lucide UI icons. Zero external photos or third-party assets.

## Shapes
- Border radius: Tactile modern mobile app curves: 16px for major cards, timetable stage containers, and map frame; 12px for individual artist set blocks and clash resolver cards; 999px for day pills, stage filter chips, clash counters, and squad avatar dots. (token: `full`)

## Components
- Adaptive App Shell (Left Rail on Desktop / 4-Tab Bottom Bar on Mobile) (Full-viewport responsive flex/grid shell (`min-h-[100dvh]`) with zero outer phone frame and zero horizontal document overflow at both 390x844 mobile and 1440x900 desktop.)
- Interactive 4-Stage Horizontal Timetable (Default First Screen) (Primary workspace inside the main column; sticky stage column headers with stage color bars and stage-to-stage quick map links; crisp horizontal scroll container strictly scoped inside the timetable card on mobile so the page itself has zero horizontal overflow.)
- Live Clash Radar, My Plan Timeline & Walking Transfers (Right 320px scrollable glass-slate panel on desktop; clean stacked vertical cards with generous touch targets when opened via the 'My Plan' tab on mobile.)
- Interactive Festival Grounds SVG Map & Walking-Time Calculator (Responsive split layout on desktop (large interactive SVG park map left ~65%, Route Calculator & Stage Directory right ~35%); stacked full-width SVG map above compact route card and amenity filter pills on mobile.)
- Squad Sync (#lineup= Share URL) & 9:16 Lockscreen Wallpaper Exporter (Two balanced side-by-side cards on desktop (Squad Sync & Overlap left, Live 9:16 Wallpaper Studio & Theme Switcher right); clean stacked flow with full-width tap-friendly download button on mobile.)

## Do's and Don'ts
- Don't: NEVER draw a fake phone bezel, iPhone notch, or mobile device mockup frame around the app; the browser viewport itself IS the responsive app across mobile, tablet, and desktop.
- Don't: Do not include any real music festival names (no Coachella, Glastonbury, Tomorrowland, Fuji Rock, SXSW) or real musicians, bands, DJs, or record labels.
- Don't: Do not include any calendar years (no 2024, 2025, 2026, 2027), real calendar dates, or day-of-month numbers anywhere in the UI, map, or exported lockscreen PNG (use timeless Day 1 · Fri, Day 2 · Sat, Day 3 · Sun labels).
- Don't: Do not start with an empty schedule; always preload 28 fictional acts across 3 days and 4 stages with a starter set of starred picks including 2 intentional clashes so Clash Radar, Walking Transfers, and Squad Sync work immediately.
- Don't: Do not call any backend APIs, authentication services, external map SDKs, or external image/audio URLs; everything must operate 100% offline in the browser with localStorage and #lineup= URL hash state.
- Don't: Do not load fonts or scripts from Google Fonts or external CDNs; self-host every font via @fontsource packages.
- Don't: Do not emit source maps in dist/ (set build.sourcemap: false in vite.config.ts) and always set base: './' for relative asset paths.
- Don't: Do not taint the 9:16 Lockscreen Export Canvas with cross-origin assets; render the 1080x1920 wallpaper cleanly using Canvas 2D and bundled fonts so PNG download works reliably offline.
- Don't: Do not cause horizontal document overflow on 390x844 mobile; keep horizontal timetable lane scrolling strictly contained within its scroll container and ensure all mobile bottom tabs have >=44px touch targets.
- Don't: Do not hide sections behind clip-path or opacity:0 scroll triggers; every screen and timetable column must be crisp and immediately visible.
- Don't: Do not mention VibeFather or any competitor product anywhere inside the app copy (except the optional [CREDIT] footer slot).
- Don't: Do not scatter festival schedule data across components; centralize all stages, acts, squad members, walking distances, and copy inside src/content.ts.

## Motion
- Tactile star toggle pop: starring an artist set pulses the card border with its stage color glow and bounces the star icon cleanly in 180ms cubic-bezier(0.22, 1, 0.36, 1).
- Glowing amber clash beacon: overlapping starred sets display a crisp #FFB020 illuminated border and gentle ambient pulse ring (static border under prefers-reduced-motion).
- Animated SVG walking trail: selecting two stages or clicking a schedule transfer draws a flowing dashed Laser Cyan (#00E5FF) route beam across the festival grounds map with animated directional pulse.
- Smooth bottom-sheet slide-up on mobile and right slide-over drawer on desktop (220ms ease-out) when tapping any artist card for full details and synth vibe preview.
- Live Now-Playing horizontal time beam sweeping softly across the timetable grid with interactive time-jump pills.

## Imagery
100% crisp code-drawn graphics: custom SVG stage-beam app emblem, procedural unique geometric/soundwave mini poster thumbnails for each fictional act, an illustrated dark-mode topographic vector SVG festival grounds map with 4 architectural stage silhouettes and park pathways, live Canvas-rendered 9:16 lockscreen wallpaper previews, and Lucide UI icons. Zero external photos or third-party assets.

## Tone
Electric, playful, cinematic concert-night energy with razor-sharp legibility, tactile micro-feedback, and zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/concert-festival-lineup-planner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
