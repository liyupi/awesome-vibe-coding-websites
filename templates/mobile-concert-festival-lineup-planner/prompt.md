# Concert & Festival Lineup Planner App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a dark, playful, cinematic zero-backend music festival lineup planner, automatic stage-clash detector, walking-time grounds map, and squad sync mobile web app for [FESTIVAL_NAME]. Render as a genuine responsive mobile-first PWA filling the full viewport (strictly NO fake phone bezel or device mockup frame): native 4-tab bottom navigation bar on mobile (<768px) and adaptive left navigation rail plus multi-stage timetable and live clash/squad inspector on tablet and desktop. Preload 3 timeless festival days (Day 1 · Fri, Day 2 · Sat, Day 3 · Sun — zero calendar years or dates) across 4 color-coded stages (Main Amphitheater, Electronic Dome, Acoustic Grove, Late Warehouse) with 28 fictional acts, pre-starred favorites with 2 intentional clashes ready to resolve, interactive SVG grounds map with stage-to-stage walking minutes, #lineup= URL hash squad sharing, localStorage persistence, and true offline 1080x1920 9:16 lockscreen schedule wallpaper PNG export.

- Audience: Music festival attendees, concert-going friend groups, indie festival organizers, and developers building mobile-first event schedule PWAs.
- Goal: Let festival-goers build their personal multi-stage setlist, spot and resolve overlapping headliner clashes instantly, calculate stage-to-stage walking times, coordinate squad meetups via shareable #lineup= links, and export a crisp 9:16 phone lockscreen timetable wallpaper with zero sign-up or backend.
- Tone: Electric, playful, cinematic concert-night energy with razor-sharp legibility, tactile micro-feedback, and zero clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false for clean relative static deployment without source maps.
  - Import @fontsource/syne (weights 600, 700, 800), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx so all fonts are 100% self-hosted with zero external CDN requests.
  - Centralize all brand variables, 4 stage definitions, 28 fictional acts across 3 festival days, pre-starred default picks, fictional squad rosters, stage-to-stage walking time graph, park amenity markers, and UI labels inside one clean src/content.ts file.
  - Implement deterministic clash detection, split-set resolution, consecutive stage-transfer walking minutes, and compact #lineup= URL hash encoding/decoding in src/lib/schedule.ts.
  - Implement an offline 1080x1920 (9:16) HTML5 Canvas lockscreen schedule wallpaper renderer and instant PNG downloader in src/lib/lockscreenExport.ts using only self-hosted fonts and code-drawn graphics so canvas export never taints.
  - Implement subtle procedural Web Audio UI clicks and optional 3-second genre synth previews per artist card in src/lib/audio.ts (zero external audio files, only initialized on user gesture, controlled by a visible mute toggle).
  - Persist starred sets, clash split choices, active squad toggles, meetup note, and lockscreen theme to localStorage with safe parsing and one-click Reset Demo Schedule.
  - Honor prefers-reduced-motion everywhere so spotlight glows, audio bars, and clash pulse rings calm cleanly.

## Variables
- [BRAND] — App brand name (default: "StageSync Live"). Fictional festival planner web app name displayed in the navigation rail and mobile header.
- [FESTIVAL_NAME] — Festival title (default: "Solstice Sound Fields"). Fictional multi-stage festival name printed across the header, grounds map, and 9:16 lockscreen wallpaper.
- [FESTIVAL_LOCATION] — Festival venue subtitle (default: "Harbor Meadow Park · 4 Stages"). Short venue and stage summary line (never include calendar years or real-world dates).
- [SQUAD_NAME] — Default friend group name (default: "Neon Drift Crew"). Fictional friend squad label used in the Squad Sync panel and meetup card.
- [PASS_EDITION] — Weekend pass caption (default: "3-DAY WEEKEND PASS · ALL STAGES"). Short uppercase badge displayed on the header and lockscreen wallpaper footer (no years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/concert-festival-lineup-planner-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Stage Void Obsidian `#08090F` — Primary full-viewport concert-night canvas with subtle ambient radial stage spotlights
- Backstage Slate `#111421` — Primary cards, timetable columns, navigation rail, and bottom tab bar background
- Soundboard Surface `#191D2E` — Elevated panels, filter pills, artist detail bottom sheets, and interactive map controls
- Amphitheater Magenta `#FF2E88` — Hero primary accent for Main Amphitheater sets, active navigation indicators, and primary lockscreen export CTA
- Dome Laser Cyan `#00E5FF` — Strong secondary hero accent for Electronic Dome sets, active walking path beams on the Grounds Map, and live now-playing marker
- Grove Firefly Emerald `#22D984` — Acoustic Grove stage accent, clash-free status badges, and comfortable walking transfer tags
- Warehouse Ultraviolet `#A855F7` — Late Warehouse after-hours stage accent and squad overlap highlight pills
- Clash Radar Amber `#FFB020` — Glowing warning border, clash counter pill, overlap duration badges, and tight stage-walk alerts
- Spotlight Ivory `#F7F8FC` — High-contrast primary typography for artist names, set times, and headers
- Soundcheck Mist `#9BA3BC` — Secondary labels, genre tags, walk distances, and subtle time axis markers

### Typography
- Poster Display & Festival Headers: Syne (OFL), weights 600/700/800
- App UI & Schedule Body: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Set Times, Walk ETAs & #lineup= Mono: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: True 3-breakpoint responsive mobile-first PWA spacing: on mobile (<768px) edge-to-edge full viewport with 56px top bar, 16px side gutters, 64px fixed bottom navigation bar (>=44px tap targets), and zero horizontal page overflow; on tablet & desktop (>=768px / 1440x900) 228px left navigation rail, expansive flex-1 central workspace, and 320px right Clash & Squad live inspector sidebar.
- Radius: Tactile modern mobile app curves: 16px for major cards, timetable stage containers, and map frame; 12px for individual artist set blocks and clash resolver cards; 999px for day pills, stage filter chips, clash counters, and squad avatar dots.
- Motion: Tactile star toggle pop: starring an artist set pulses the card border with its stage color glow and bounces the star icon cleanly in 180ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: Glowing amber clash beacon: overlapping starred sets display a crisp #FFB020 illuminated border and gentle ambient pulse ring (static border under prefers-reduced-motion).
- Motion: Animated SVG walking trail: selecting two stages or clicking a schedule transfer draws a flowing dashed Laser Cyan (#00E5FF) route beam across the festival grounds map with animated directional pulse.
- Motion: Smooth bottom-sheet slide-up on mobile and right slide-over drawer on desktop (220ms ease-out) when tapping any artist card for full details and synth vibe preview.
- Motion: Live Now-Playing horizontal time beam sweeping softly across the timetable grid with interactive time-jump pills.
- Imagery: 100% crisp code-drawn graphics: custom SVG stage-beam app emblem, procedural unique geometric/soundwave mini poster thumbnails for each fictional act, an illustrated dark-mode topographic vector SVG festival grounds map with 4 architectural stage silhouettes and park pathways, live Canvas-rendered 9:16 lockscreen wallpaper previews, and Lucide UI icons. Zero external photos or third-party assets.

## Pages & Sections
### [BRAND] — [FESTIVAL_NAME] (`index.html`)
1. **Adaptive App Shell (Left Rail on Desktop / 4-Tab Bottom Bar on Mobile)** — NEVER wrap the app in a fake phone bezel—render directly edge-to-edge in the browser viewport. Desktop (>=768px) displays a sleek 228px left navigation rail on Backstage Slate (#111421) containing: top custom SVG stage-beam emblem beside the Syne wordmark [BRAND], [FESTIVAL_NAME] pill, and [FESTIVAL_LOCATION] subtitle; 4 primary navigation destinations with live counter badges ('Timetable', 'My Plan' showing starred count, 'Grounds Map', 'Squad & Wallpaper'); quick Festival Day selector ('Day 1 · Fri', 'Day 2 · Sat', 'Day 3 · Sun'); color-coded Stage quick filters ('Main Amphitheater', 'Electronic Dome', 'Acoustic Grove', 'Late Warehouse'); and a bottom utility strip with Web Audio sound mute/unmute toggle, '9:16 Lockscreen' shortcut button, and quiet [CREDIT] link. Mobile (<768px) displays a compact 56px sticky top bar ([BRAND] + [FESTIVAL_NAME], live glowing Amber clash pill, and quick Lockscreen PNG button) paired with a native-feeling fixed bottom tab bar holding the 4 primary tabs with >=44px touch targets and active magenta/cyan glow indicators.
   Layout: Full-viewport responsive flex/grid shell (`min-h-[100dvh]`) with zero outer phone frame and zero horizontal document overflow at both 390x844 mobile and 1440x900 desktop.
   Motion: Active navigation pill slides smoothly with a subtle stage-magenta aura; clash counter pill pulses gently in amber whenever unresolved overlaps exist.
2. **Interactive 4-Stage Horizontal Timetable (Default First Screen)** — Immediately populated on load with [FESTIVAL_NAME] Day 1 (Fri) schedule—never empty! Top control strip holds Day tabs ('Day 1 · Fri', 'Day 2 · Sat', 'Day 3 · Sun'), search input ('Find artist or genre...'), filter chips ('All Acts', 'My Lineup', 'Squad Picks', 'Clashes Only'), and a live 'Simulated Clock' pill (e.g. 'LIVE 20:45 · Sunset Peak') that highlights the current time beam across all 4 stages. Below sits the proportional multi-stage schedule grid: a sticky left JetBrains Mono time ruler from 15:00 to 01:00 (30-min ticks) beside 4 color-coded stage columns—Main Amphitheater (#FF2E88), Electronic Dome (#00E5FF), Acoustic Grove (#22D984), and Late Warehouse (#A855F7). On 1440px desktop all 4 stages sit side-by-side simultaneously; on 390px mobile the grid smoothly scrolls horizontally across stage lanes with a sticky time axis and quick stage jump pills so cards stay crisp and tappable without squishing text. Each of the 28 fictional acts renders as a rich vertical time-proportional block showing: procedural mini soundwave accent bar, artist name in Syne 700, exact JetBrains Mono time range (e.g. '21:00–22:15'), genre pill, star toggle button, mini squad friend dots (M / D / K) for friends who starred it, and—whenever two starred sets overlap—a glowing Clash Radar Amber (#FFB020) frame + 'CLASH · 45m' warning badge! Default pre-starred Day 1 schedule includes 6 acts with 2 deliberate clashes (Chrome Mirage vs. Pulse Architect at 21:00–22:45, and Velvet Static vs. Sublunar at 18:15–20:00) so visitors immediately experience clash detection. Clicking any set block opens the Artist Detail Sheet with procedural poster artwork, clash comparison, walking time from previous set, squad overlap list, 'Preview Synth Vibe' Web Audio button, and Star/Unstar CTA.
   Layout: Primary workspace inside the main column; sticky stage column headers with stage color bars and stage-to-stage quick map links; crisp horizontal scroll container strictly scoped inside the timetable card on mobile so the page itself has zero horizontal overflow.
   Motion: Starring a set triggers a 180ms glow pop and immediately updates clash rings and sidebar counters in real time; filtering smoothly emphasizes matching sets.
3. **Live Clash Radar, My Plan Timeline & Walking Transfers** — Rendered persistently as the 320px right live inspector on wide desktop (>=1200px) alongside the Timetable, and as the dedicated full-bleed 'My Plan' tab across all viewports. Contains: (1) Clash Detector Alert Deck — lists every overlapping pair in glowing amber (#FFB020) showing both stage badges, overlap duration (e.g. '45 min overlap'), walking time between those two stages (e.g. '6 min walk'), and 3 crisp one-tap resolution buttons: 'Keep Left Act', 'Keep Right Act', or 'Split Set (50/50)' (which marks a custom handoff time such as 'Leave at 21:45 → 6m walk' and resolves the amber warning into an emerald Split badge!); (2) Chronological Personal Timeline — ordered list of all starred sets for the active day with inline Walking Transfer connectors between consecutive acts (e.g. 'Main Amphitheater → Acoustic Grove · 5 min walk · Plenty of time' in emerald, or 'Tight 8 min walk · Leave 5m early' in amber); tapping any transfer pill opens the Grounds Map pre-routed between those two stages; (3) Quick Day Summary stats (Starred sets, Hours of live music, Active clashes, Total walking minutes).
   Layout: Right 320px scrollable glass-slate panel on desktop; clean stacked vertical cards with generous touch targets when opened via the 'My Plan' tab on mobile.
   Motion: Resolving a clash transitions the card border smoothly from amber (#FFB020) to emerald (#22D984) and decrements the header clash badge immediately.
4. **Interactive Festival Grounds SVG Map & Walking-Time Calculator** — Accessible via the 'Grounds Map' tab (or by tapping any stage transfer pill). Features a rich, custom dark-mode illustrated vector SVG map of [FESTIVAL_LOCATION] showing subtle topographic meadow contours, waterfront edge, illuminated pedestrian paths, lantern grove trees, and 4 architectural glowing stage landmarks (Main Amphitheater shell, Electronic Dome geodesic lattice, Acoustic Grove lantern stage, Late Warehouse industrial pier). Interactive controls let visitors: (1) Click any two stages on the map—or choose 'From Stage' and 'To Stage' pills—to illuminate the shortest walking path in animated dashed Laser Cyan (#00E5FF) and display exact walking minutes (4–11 min), distance in meters, crowd pace indicator, and landmarks passed along the route; (2) Toggle 'My Day Route' mode, which plots numbered glowing route legs (1 → 2 → 3 → 4) connecting all starred acts in chronological order; (3) Toggle festival amenity pins (Hydration Stations, Squad Meetup Totem, Night Food Market, Shuttle Gate, First Aid) with clickable info cards.
   Layout: Responsive split layout on desktop (large interactive SVG park map left ~65%, Route Calculator & Stage Directory right ~35%); stacked full-width SVG map above compact route card and amenity filter pills on mobile.
   Motion: Selected walking route strokes animate with a flowing cyan dash-offset beam and pulsing destination beacon ring around the target stage.
5. **Squad Sync (#lineup= Share URL) & 9:16 Lockscreen Wallpaper Exporter** — Accessible via the 'Squad & Wallpaper' tab (and quick-launched from the header Lockscreen CTA and right-rail share widget). Divided into two high-conversion viral panels: (1) Zero-Backend Squad Sync ([SQUAD_NAME]) — shows 3 fictional squad friends (Maya · Indie Synth, Devon · Bass & Late Night, Kira · Acoustic & Headliners) with individual color-coded toggle chips that overlay their initials directly on Timetable blocks; displays live 'Squad Overlap Matches' (sets where 3+ friends overlap + recommended meetup time & totem); includes a working '#lineup=' Share Link generator that updates/copies the real `#lineup=<encoded-ids>` URL hash, plus a 'Compare Friend Link' input where pasting any `#lineup=` code immediately adds a custom friend overlay! (2) 9:16 Lockscreen Schedule Wallpaper Studio — renders a live, accurate 9:16 vertical mobile wallpaper preview drawn via HTML5 Canvas (`1080 × 1920` export resolution) with clean top safe space for the phone lockscreen clock, [FESTIVAL_NAME] display header, color-coded stage timeline blocks for the chosen day, optional clash/split badges, walking time hints, custom bottom meetup note input (default 'Meetup: Lantern Totem · 20:45'), and 4 instant poster themes ('Midnight Neon', 'Sunset Headliner', 'Laser Cyan Grid', 'Minimal Noir'). Clicking 'Download 9:16 Wallpaper PNG' renders and downloads a razor-sharp 1080x1920 `.png` completely offline with a success toast confirming file dimensions.
   Layout: Two balanced side-by-side cards on desktop (Squad Sync & Overlap left, Live 9:16 Wallpaper Studio & Theme Switcher right); clean stacked flow with full-width tap-friendly download button on mobile.
   Motion: Switching wallpaper themes or toggling clash/squad badges updates the live 9:16 Canvas preview instantaneously; copying `#lineup=` URL or downloading PNG triggers a tactile neon checkmark toast.

## Assets
- icon: lucide-react (ISC license) installed via npm for navigation tabs, star toggles, clash radar alerts, walking route icons, sound mute button, share copy button, and PNG download controls.
- font: Self-hosted OFL fonts bundled via @fontsource/syne, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono imported directly in src/main.tsx (zero external font CDN requests).
- image: All stage emblems, procedural artist waveform badges, illustrated dark-mode festival grounds SVG map, walking path overlays, and 9:16 HTML5 Canvas lockscreen wallpapers are drawn purely in deterministic SVG and Canvas 2D code — zero external stock photos or bitmap downloads.

## Don'ts
- NEVER draw a fake phone bezel, iPhone notch, or mobile device mockup frame around the app; the browser viewport itself IS the responsive app across mobile, tablet, and desktop.
- Do not include any real music festival names (no Coachella, Glastonbury, Tomorrowland, Fuji Rock, SXSW) or real musicians, bands, DJs, or record labels.
- Do not include any calendar years (no 2024, 2025, 2026, 2027), real calendar dates, or day-of-month numbers anywhere in the UI, map, or exported lockscreen PNG (use timeless Day 1 · Fri, Day 2 · Sat, Day 3 · Sun labels).
- Do not start with an empty schedule; always preload 28 fictional acts across 3 days and 4 stages with a starter set of starred picks including 2 intentional clashes so Clash Radar, Walking Transfers, and Squad Sync work immediately.
- Do not call any backend APIs, authentication services, external map SDKs, or external image/audio URLs; everything must operate 100% offline in the browser with localStorage and #lineup= URL hash state.
- Do not load fonts or scripts from Google Fonts or external CDNs; self-host every font via @fontsource packages.
- Do not emit source maps in dist/ (set build.sourcemap: false in vite.config.ts) and always set base: './' for relative asset paths.
- Do not taint the 9:16 Lockscreen Export Canvas with cross-origin assets; render the 1080x1920 wallpaper cleanly using Canvas 2D and bundled fonts so PNG download works reliably offline.
- Do not cause horizontal document overflow on 390x844 mobile; keep horizontal timetable lane scrolling strictly contained within its scroll container and ensure all mobile bottom tabs have >=44px touch targets.
- Do not hide sections behind clip-path or opacity:0 scroll triggers; every screen and timetable column must be crisp and immediately visible.
- Do not mention VibeFather or any competitor product anywhere inside the app copy (except the optional [CREDIT] footer slot).
- Do not scatter festival schedule data across components; centralize all stages, acts, squad members, walking distances, and copy inside src/content.ts.

---
— Prompt by VibeFather · https://vibefather.ai/t/concert-festival-lineup-planner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
