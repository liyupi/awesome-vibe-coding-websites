# Baby Growth Parenting Log App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a warm, tactile, responsive mobile-first infant care and growth tracking web app for logging live feeding and sleep timers, diaper changes, WHO-style illustrative weight/length percentile curves, milestone journal entries, and caregiver handoff summaries—all persisted locally in localStorage with subtle gesture-gated Web Audio feedback and zero backend.

- Audience: New parents, co-parents, and family caregivers tracking daily infant feeding, naps, growth trends, and early milestones across phone and desktop.
- Goal: Enable effortless one-tap live routine logging, instant caregiver shift handoffs, and serene visual growth tracking with immediate pre-populated sample data and full client-side persistence.
- Tone: Warm, reassuring, tactile, and unhurried—like a sunlit linen nursery notebook engineered with crisp modern clarity; strictly an illustrative personal wellness log, never medical advice.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false } so static bundles work at any subpath without source maps.
  - Import self-hosted @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx and define Tailwind CSS 4 @theme tokens in src/index.css.
  - Organize the codebase cleanly into 18+ focused modular TypeScript and TSX files: src/content.ts (all editable copy, defaults, and pre-populated fictional data), src/types.ts, src/lib/storage.ts (localStorage adapter with schema versioning and reset-to-sample), src/lib/audio.ts (gesture-gated Web Audio API chime and tactile tick synthesizer), src/lib/percentiles.ts (illustrative WHO-style 5th/15th/50th/85th/95th reference curve points and interpolation), src/lib/format.ts (relative duration and metric/imperial conversion helpers), src/hooks/useCareStore.ts, src/hooks/useLiveTimer.ts, src/components/AppShell.tsx (desktop left rail + mobile bottom tab bar + top bar), src/components/HandoffCard.tsx, src/components/TimerStudio.tsx, src/components/QuickDiaperChips.tsx, src/components/DailySummaryChart.tsx, src/components/TimelineView.tsx, src/components/GrowthCurveChart.tsx, src/components/GrowthView.tsx, src/components/MilestonesView.tsx, src/components/EntrySheet.tsx (accessible bottom sheet on mobile / right slide-over drawer on desktop), and src/components/HandoffModal.tsx.
  - Support hash-based view synchronization (#/, #/timeline, #/growth, #/milestones) wired to accessible button controls so direct hash entry and in-app tab switching stay in sync.
  - Include a clean @media print stylesheet for the Caregiver Handoff Summary sheet so parents can print or save a crisp one-page sitter briefing.
  - Keep every interactive transition wrapped in prefers-reduced-motion media queries so motion degrades cleanly to instant state changes.

## Variables
- [BRAND] — App brand name (default: "Nestly Care"). Invented baby care studio name shown in the navigation rail, top bar, and page title.
- [BABY_NAME] — Child display name (default: "Milo Lin"). Fictional infant name displayed in the profile badge, growth header, and handoff card.
- [BABY_AGE_STAGE] — Age and developmental stage (default: "5 months · 2 weeks"). Relative age label without calendar birth dates or years.
- [CAREGIVERS] — Caregiver names (default: "Hannah & Devon"). Fictional parent or caregiver names used for shift handoff badges and entry attribution.
- [UNITS] — Default measurement unit system (default: "Metric (ml, kg, cm)"). Initial unit preference; users can still toggle between Metric and Imperial inside the app.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/baby-growth-parenting-log-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunlit Linen `#FAF6F0` — Primary warm daylight application canvas across all views
- Warm Parchment `#F1E9DD` — Recessed well surface for segmented toggles, chart framing, and desktop rail backdrop
- Pure Cotton `#FFFFFF` — Elevated tactile workspace cards, bottom sheets, and mobile tab bar surface
- Linen Hairline `#E4D9C9` — Crisp 1px structural card borders, divider rules, and chart grid lines
- Deep Espresso `#241D18` — High-contrast primary headings, timer digits, and primary body ink
- Warm Taupe `#685B52` — Secondary labels, elapsed captions, chart axes, and wellness disclaimer copy
- Botanical Sage `#2A6B58` — Primary strong accent for sleep timer ring, active navigation pill, growth median curve, and confirm CTAs
- Sage Mist `#E3F1EC` — Soft botanical tint behind sleep chips, active rail indicator, and percentile inner band
- Terracotta Peach `#D9663D` — Secondary strong accent appearing directly in the top hero summary, live feeding timer ring, and quick-log feed action
- Soft Apricot `#FDECE4` — Warm peach chip fill for feeding badges, milestone moments, and handoff alerts
- Honey Ochre `#C48423` — Diaper summary accent, milestone completion stars, and sound chime active indicator

### Typography
- Display & Section Headings: Fraunces (OFL), weights 500/600/700
- UI Body & Navigation: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Timers, Metrics & Percentiles: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: 8px tactile base grid; 16px outer padding on 390px mobile with 84px bottom clearance above the fixed tab bar; 24px–32px generous breathing room inside desktop split panels with 20px card padding and max content container 1240px.
- Radius: Soft tactile pebble corners: 22px on primary workspace cards and bottom sheets, 14px on timer buttons and quick-log tiles, 999px full pills on status chips, caregiver avatars, and segmented switches.
- Motion: Physical press detent on every one-tap logger and chip: active scale(0.97) with 120ms cubic-bezier(0.22, 1, 0.36, 1) spring rebound and tactile border shift
- Motion: Active timer progress ring animates smoothly around the circular SVG track with a gentle 2.4s breathing halo while running
- Motion: Bottom sheet / slide-over drawer glides into place over 260ms cubic-bezier(0.16, 1, 0.3, 1) with soft translucent linen backdrop blur
- Motion: View transitions between Log, Timeline, Growth, and Milestones use subtle 180ms opacity and 6px vertical settle with content always visible by default
- Motion: Web Audio API synthesizes a soft wooden marimba click (520Hz→380Hz, 45ms) on quick logs and a gentle two-note sage chime (523Hz + 659Hz, 180ms) on timer completion, strictly unlocked on first user gesture and controlled by a visible top-bar Sound On/Off pill
- Imagery: 100% crisp code-drawn visuals: custom warm botanical SVG logo emblem (nested leaf cradle), bespoke SVG infant profile botanical illustration badge, circular radial SVG timer gauges, interactive SVG daily stacked rhythm bar chart, interactive multi-band SVG WHO-style growth percentile chart, and delicate line-art SVG milestone emblems. Zero photographs, zero stock images, zero external URLs.

## Pages & Sections
### Log (`index.html`)
1. **Responsive PWA Shell & Top Studio Bar** — Viewport-filling app shell (zero fake phone frame). Top bar displays the [BRAND] nested-leaf SVG mark, active child pill showing [BABY_NAME] and [BABY_AGE_STAGE], caregiver shift switcher ([CAREGIVERS]), visible Web Audio Chime toggle button (Sound On / Muted with live icon state), unit toggle (Metric / Imperial), and a high-contrast '+ Log Entry' action button. Desktop (>= 768px) displays a persistent 240px warm parchment left navigation rail with four views (Log, Timeline, Growth, Milestones), a compact quick-glance next-feed countdown tile, and a subtle sample-wellness-log disclaimer badge. Mobile (< 768px) hides the left rail and pins a native-feeling four-tab bottom bar (Log, Timeline, Growth, Milestones) with >= 48px touch targets and active sage pill indicators. No external footer attribution badges anywhere.
   Layout: Full-viewport CSS grid on desktop (240px fixed left rail + fluid scrollable main canvas up to 1240px) collapsing to a single-column vertical flow with sticky 60px top header and fixed 68px bottom tab bar on mobile.
   Motion: Active navigation indicator slides softly with 200ms spring easing; audio toggle icon pulses gently when unmuted.
2. **Caregiver Handoff Summary Hero** — Signature sunlit duotone hero band anchoring the first screen with both Botanical Sage (#2A6B58) and Terracotta Peach (#D9663D) visual weight. Left side greets the active caregiver from [CAREGIVERS] ('Good morning, Hannah — [BABY_NAME] is awake & content') with live wake-window elapsed badge ('Awake 1h 24m · Next nap window in ~35m'), last feed readout ('145 ml bottle · 48m ago'), and last diaper readout ('Wet · 1h 10m ago'). Right side presents a crisp Caregiver Shift Note pill ('Finished full morning bottle happily; loved 10 min of tummy time on the linen mat') plus a 'Share Handoff Card' button that opens a clean printable caregiver briefing modal and a 'Copy Summary' button that copies a neat plain-text shift note with visual confirmation.
   Layout: Two-column split bento banner inside a rounded 22px card featuring a subtle warm sage-to-apricot duotone radial wash on Pure Cotton with a crisp 1px Linen Hairline border and three tabular-numeral stat tiles underneath.
   Motion: Subtle hover lift on stat tiles; copy confirmation morphs button label to 'Copied to clipboard' for 2 seconds.
3. **One-Tap Live Feeding & Sleep Timer Studio** — Primary interactive workspace featuring two tactile side-by-side live timer cards with custom SVG circular progress rings. Card 1 (Terracotta Peach #D9663D accent): Feeding Timer with mode switcher (Left Breast, Right Breast, Bottle, Solids), live JetBrains Mono stopwatch (MM:SS), Start / Pause / Save Log controls, and for Bottle/Solids quick volume stepper chips (90 ml, 120 ml, 150 ml, 180 ml or oz equivalents). Card 2 (Botanical Sage #2A6B58 accent): Sleep & Nap Timer with mode chips (Crib Nap, Contact Nap, Night Sleep), live stopwatch, sleep environment tags (Dark Room, White Noise, Swaddled), and one-tap Start / Pause / End & Save action. Running either timer updates every second, persists start timestamp in localStorage across reloads, and appends a real entry to the Timeline and Today's Summary upon saving with an optional soft Web Audio chime.
   Layout: Equal 2-column grid on desktop (gap 20px) stacking cleanly into full-width tactile cards on 390px mobile with >= 48px primary pill buttons.
   Motion: Press detent on Start/Save controls; SVG ring stroke animates continuously while timer is active with a gentle pulsing dot indicator.
4. **Quick Diaper Chips & Daily Rhythm Chart** — Two-column lower workspace split. Left card: One-Tap Diaper & Care Quick Logger with four chunky tactile chips ('Wet', 'Dirty', 'Both', 'Tummy Time 10m') using Honey Ochre (#C48423) and Sage Mist (#E3F1EC) accents—each single tap immediately logs an entry with an inline Undo toast and increments today's counters. Right card: Interactive code-drawn SVG Daily Summary Bar Chart comparing Today vs. 7-Day Average across Total Sleep (hours), Total Milk Volume (ml/oz), Feed Count, and Diaper Count, with hover/tap tooltips showing exact figures and a compact 24-hour circadian ribbon showing sleep (sage blocks) and feed (peach dots) rhythms across Morning, Midday, Evening, and Night.
   Layout: 5-column / 7-column asymmetric desktop split (gap 20px), stacking vertically on mobile with full-width responsive SVG viewBox scaling.
   Motion: Quick-log chips show a brief checkmark pop and increment counter smoothly; chart bars animate height on load and highlight on hover/focus.

### Timeline (`#/timeline`)
1. **Timeline Filter Strip & Shift Totals** — Compact top summary showing Today's live aggregates (e.g., '6 Feeds · 840 ml', '3 Naps · 4h 35m', '5 Diapers') alongside tactile filter pills (All, Feeding, Sleep, Diaper, Milestones) and a caregiver filter pill (All Caregivers, plus each caregiver from [CAREGIVERS]), plus a '+ Custom Entry' trigger that opens the accessible EntrySheet drawer.
   Layout: Horizontal wrap toolbar with 3 KPI summary cards above and scrollable pill filters with >= 44px height on mobile.
   Motion: Filter pills transition smoothly with active Deep Espresso fill and Pure Cotton text.
2. **Chronological Care Activity Stream** — Pre-populated with 12+ realistic fictional entries spanning 'Today' and 'Yesterday' using relative timestamps and cycle labels ('48m ago', '1h 10m ago', '2h 40m ago', 'Earlier today · Morning', 'Yesterday · Evening' — zero calendar dates or years). Each row features a color-coded category icon badge (Peach for Feeding, Sage for Sleep, Honey Ochre for Diaper, Soft Apricot for Tummy Time/Note), structured metric pill (e.g., '145 ml · Bottle', '1h 18m · Crib Nap'), caregiver attribution pill, optional note text, and inline Edit / Delete actions persisted to localStorage, plus a 'Reset Sample Data' utility link at the bottom of the stream.
   Layout: Clean vertical timeline rail on Pure Cotton cards connected by a subtle 1.5px Linen Hairline vertical thread; single-column readable list up to 920px centered inside the workspace.
   Motion: New or edited entries settle into the top of the list with a soft 200ms sage/peach highlight fade.

### Growth (`#/growth`)
1. **Growth Metric Selector & Current Percentile Cards** — Top control bar switching between Weight (kg / lb), Length (cm / in), and Head Circumference (cm / in) alongside an instant Metric/Imperial toggle and a '+ Record Measurement' button opening EntrySheet. Three tactile KPI cards display [BABY_NAME]'s latest readings ('7.4 kg · 62nd illustrative band', '66.2 cm · 58th illustrative band', '42.4 cm · 55th illustrative band') and delta since the previous check-in ('+0.45 kg over 4 weeks'), accompanied by a prominent, calm banner stating: 'Illustrative wellness reference bands inspired by standard infant growth distributions. For personal journaling only — not medical advice.'
   Layout: Segmented metric switcher above a 3-column stat grid on desktop (horizontal wrap / 1-column stack on mobile).
   Motion: Numeric readouts update smoothly when switching metrics or unit systems.
2. **Interactive SVG Percentile Curve Chart & Log Table** — Large, razor-sharp interactive SVG growth chart plotting Month 0 through Month 12 along the X-axis (never calendar dates) against weight/length/head values on the Y-axis. Renders smooth cubic Bezier reference envelopes for the 5th–95th outer band (light warm parchment fill), 15th–85th middle band (Sage Mist #E3F1EC fill), and 50th median line (dashed Botanical Sage #2A6B58), overlaid with [BABY_NAME]'s solid Terracotta Peach (#D9663D) measurement curve and interactive circular data nodes (6 pre-populated fictional monthly measurements from Month 0 to Month 5, plus any newly logged points). Hovering or tapping any node locks an inspection popover showing age stage, exact value, change from prior point, and approximate illustrative band. Below the chart sits a clean responsive measurement history table with delete support.
   Layout: Full-width Pure Cotton studio card (aspect-friendly responsive SVG, min-height 320px on mobile, 400px on desktop) above a clean bordered log table.
   Motion: Chart curve transitions cleanly when switching Weight/Length/Head; hovered or focused nodes enlarge with a crisp double-halo focus ring.

### Milestones (`#/milestones`)
1. **Developmental Progress Ring & Domain Filters** — Warm editorial header summarizing logged moments ('9 of 16 early moments captured') inside a code-drawn Botanical Sage & Terracotta Peach circular progress ring, paired with interactive domain filter chips (All Moments, Motor & Movement, Social & Smiles, Sounds & Language, Sensory & Play) and a '+ Add Keepsake Note' button.
   Layout: Split header card on desktop (progress ring + stats left, domain filter pills and CTA right) stacking neatly on mobile.
   Motion: SVG progress ring stroke-dashoffset updates smoothly as milestones are toggled.
2. **Interactive Milestone Journal Cards** — Grid of 16 thoughtful, age-staged fictional infant milestone cards spanning 'Months 1–2', 'Months 3–4', 'Months 5–6', and 'Months 7–9' (e.g., 'First social smile at caregiver voice', 'Holds head steady during tummy time', 'Rolls smoothly from tummy to back', 'Reaches for high-contrast linen rattle', 'Babbles vowel strings in morning play', 'Sits supported with pillows'). Each card includes a custom minimalist botanical SVG badge, domain pill, tactile checkbox toggle that plays a gentle chime and updates localStorage, age-logged badge (e.g., 'Captured at Month 4 · Week 3' — zero calendar dates), and an editable parent memory quote that users can click to customize inline or via drawer.
   Layout: Responsive 3-column bento grid on desktop, 2-column on tablet, 1-column on mobile with 16px gaps and zero horizontal overflow.
   Motion: Checking off a milestone triggers a crisp checkmark spring pop, shifts the card border to Botanical Sage with a subtle Sage Mist wash, and fires the optional Web Audio chime.

## Assets
- icon: Install lucide-react (ISC) for UI icons (baby, moon, sun, droplets, milk/bottle, clock, volume-2, volume-x, plus, check, printer, copy, trending-up, sparkles, sliders) with consistent 1.75px stroke weight.
- image: All visual anchors, illustrations, badges, radial timer gauges, 24-hour circadian ribbon, daily summary bar chart, and multi-band WHO-style percentile growth chart are hand-crafted inline SVG and CSS components drawn purely in code. No photographs, no stock media, no external URLs. Document all bundled packages and fonts in ASSETS.md.
- font: Self-host Fraunces (OFL-1.1), Plus Jakarta Sans (OFL-1.1), and JetBrains Mono (OFL-1.1) via @fontsource packages bundled directly into dist/. Never link to Google Fonts or any CDN.

## Don'ts
- Never draw a fake phone bezel, iPhone notch, status bar mockup, or device frame around the interface—the browser viewport itself IS the responsive PWA.
- Never include any external CDN script, stylesheet, font link, audio file, or remote image URL.
- Never include any backend, API fetch, login screen, or empty initial state—the first screen must immediately show pre-populated fictional data persisted in localStorage.
- Never display four-digit calendar years or specific calendar dates anywhere in logs, charts, milestones, or metadata; use relative durations ('48m ago', 'Today', 'Yesterday', 'Month 5') exclusively.
- Never make medical claims, diagnose conditions, or use real hospital, clinic, pediatrician, or baby-app brand names.
- Never render any third-party template credit badge, generator watermark, or external attribution link anywhere inside the application UI chrome, cards, or footer—keep the interface 100% branded to [BRAND].
- Use href='#' only on any decorative anchor tags and <button type='button'> with hash synchronization for view switching—never use external links or bare directory paths.
- Never autoplay Web Audio before an explicit user interaction, and always expose a clearly labeled mute/unmute toggle in the top bar.
- Never emit source maps in production builds or hide primary sections with clip-path/zero-opacity IntersectionObserver traps.

---
— Prompt by VibeFather · https://vibefather.ai/t/baby-growth-parenting-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
