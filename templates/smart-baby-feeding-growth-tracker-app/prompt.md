# Baby Feeding & Growth Tracker App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a gentle, tactile minimalist newborn feeding, nap rhythm, and growth percentile mobile web app for [BRAND] tracking [BABY_NAME] (currently [BABY_AGE_WEEKS] weeks old). The app opens directly into a calm, pre-populated Today dashboard with one-tap live timers (nursing, bottle, nap, diaper), a 24-hour circular SVG daily rhythm clock ring showing sleep and feeding arcs, a smooth SVG weight/length/head growth percentile curve chart, and an exportable printable pediatrician visit summary—all mathematically derived from one localStorage store with zero backend dependencies.

- Audience: New parents, co-parents, and nighttime caregivers logging newborn feeds, naps, diapers, and weekly pediatric check-ins one-handed on a phone or reviewing trends together on a tablet or laptop.
- Goal: Make round-the-clock infant care logging effortless and calming with physical tactile button feedback, instant visual clarity on 24-hour sleep/feed rhythm, confidence-building growth curves, and a ready-to-print doctor summary.
- Tone: Warm, soothing, tactile, gently reassuring, and crystal clear—like a finely printed linen baby journal upgraded with quiet modern telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/lora (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static build runs cleanly from any subpath without source maps.
  - Configure Tailwind CSS 3.4 with custom font families (serif: Lora, sans: DM Sans, mono: JetBrains Mono) and custom color tokens matching the Design section, including an optional low-glare Nursery Night mode toggled via a root data-theme='night' attribute.
  - Import @fontsource/lora (500, 600), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so all fonts are 100% self-hosted with zero CDN calls.
  - Store all variable-driven names, seeded today logs, weekly growth measurements, reference percentile curves, and default pediatrician visit questions inside a single src/content.ts file.
  - Derive every daily total (total sleep hours/minutes, feed count, nursing minutes, bottle ml/oz, wet/dirty diaper counts, last event elapsed times, and pediatrician summary metrics) dynamically from the single live logs and measurements state so zero contradictions can occur across views.
  - Synthesize optional soft tactile button click and timer-save chime sounds purely via the Web Audio API in src/lib/sound.ts (zero external audio files), initializing AudioContext only after user gesture and exposing a visible mute/unmute toggle in the top header.
  - Use hash-based client routing (#/, #/log, #/growth, #/visit) synced with window.location.hash and include a clean @media print stylesheet tailored specifically for the Pediatrician Visit Summary view.

## Variables
- [BRAND] — App Name (default: "CradleNote"). Fictional baby feeding and growth tracker name shown in navigation and printed summaries.
- [BABY_NAME] — Baby Name (default: "Milo Chen"). Fictional infant name displayed across the care header, growth charts, and doctor brief.
- [BABY_AGE_WEEKS] — Current Age in Weeks (default: "14"). Numeric age in weeks used for the active profile badge and latest growth plot point.
- [PEDIATRICIAN_NAME] — Pediatrician Name (default: "Dr. Claire Morales, MD"). Fictional pediatrician listed on the printable visit summary sheet.
- [CLINIC_NAME] — Pediatric Practice Name (default: "Meadowbrook Pediatrics"). Fictional clinic name shown on the visit summary header.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/baby-feeding-growth-tracker-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Oatmeal Cotton Paper `#FBF8F3` — Primary full-viewport background canvas offering warm low-glare readability reminiscent of fine cotton stationery.
- Tactile Cream Surface `#FFFFFF` — Elevated tactile card surface with crisp 1px parchment border and subtle 2px bottom stationery lip shadow.
- Warm Biscuit Well `#F2ECE1` — Recessed timer wells, 24h clock dial track backdrop, segmented switcher trays, and subtle table header bands.
- Espresso Bark Ink `#251E1A` — Primary editorial serif titles, live timer digits, and main body copy (WCAG AAA contrast on Oatmeal Cotton Paper).
- Warm Walnut Muted `#6B5E55` — Secondary labels, clock hour numerals, growth chart axes, and gentle helper descriptions (WCAG AA compliant).
- Honey Apricot Amber `#D97736` — Primary warm signature accent representing nursing and bottle feeding arcs on the 24h clock, feeding timer buttons, and primary warm highlights.
- Twilight Slate Indigo `#3D527A` — Second strong signature color visible in the hero—represents night sleep and daytime nap arcs on the 24h clock, nap timers, and evening hand-off cues.
- Meadow Sage Green `#4A8268` — Vitality accent representing wet/dirty diaper markers, SVG infant growth percentile curves, and healthy weekly weight-gain indicators.
- Soft Parchment Border `#E6DDD0` — Hairline card outlines, tactile button borders, and chart reference gridlines.

### Typography
- Warm Journal Display & View Headings: Lora (OFL), weights 500/600
- App Controls, Cards & Parent Notes: DM Sans (OFL), weights 400/500/600/700
- Live Timers, Clock Numerals, Volumes & Growth Measurements: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: True 3-breakpoint responsive mobile-first workspace with zero fake phone bezel: Mobile (<768px) uses 16px horizontal padding, compact 12px-16px card gaps so both the One-Tap Timer Dock and the 24h Rhythm Clock Ring sit cleanly visible on the first viewport, >=48px touch targets, and 88px safe bottom clearance above the fixed tab bar; Tablet (768px-1199px) switches to an adaptive left rail with 24px gutters; Desktop (>=1200px) uses a fixed 252px left navigation rail paired with a centered max-w-6xl 12-column Bento workspace with 24px gaps and 24px card padding.
- Radius: Soft organic stationery curvature: 24px (rounded-3xl) on main hero clock/chart cards and mobile bottom sheets, 18px (rounded-2xl) on one-tap tactile timer buttons and summary tiles, 12px (rounded-xl) on segmented controls and form inputs, and 9999px (rounded-full) on filter pills, clock arc caps, and status badges.
- Motion: Tactile physical press detents: one-tap action tiles (Nurse, Bottle, Nap, Diaper) and segmented buttons translate downward 1.5px while collapsing their subtle 2px bottom shadow lip on pointer press over 110ms ease-out, paired with an optional soft Web Audio tactile click.
- Motion: 24-hour rhythm clock ring: selecting a filter legend or logging a new feed/nap smoothly animates arc stroke opacity and highlight ring radius over 280ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: Live timer breathing halo: active Nursing (Honey Apricot #D97736) or Nap (Twilight Slate #3D527A) timers pulse a gentle concentric ring opacity over 2.2s ease-in-out while incrementing tabular MM:SS digits every second.
- Motion: SVG growth curve transitions: toggling between Weight, Length, and Head Circumference smoothly transitions plotted node positions and tooltip focus markers over 260ms ease-out.
- Motion: Reduced motion compliance: wrap all breathing halos, sheet slide-ups, and transitions in @media (prefers-reduced-motion: reduce) so states switch instantaneously with zero vestibular drift.
- Imagery: 100% crisp code-drawn SVG visualizations and Lucide icons with zero external photos or stock bitmaps. The centerpiece visual is an interactive 24-hour circular SVG daily rhythm clock dial plotting color-coded sleep arcs, feeding arcs/ticks, and diaper markers with legible >=12px hour markers and center detail readout. Secondary hero visuals include a smooth SVG multi-band infant growth percentile curve chart (15th/50th/85th shaded reference curves + interactive baby trajectory nodes) and a minimal SVG crescent-and-leaf brand emblem.

## Pages & Sections
### Today Rhythm & One-Tap Live Timers (`index.html`)
1. **Adaptive Responsive App Shell (Left Rail on >=768px / Bottom Tab Bar on <768px)** — Full-viewport responsive app layout rendered directly inside the browser window—never inside a fake smartphone bezel. Displays the [BRAND] custom SVG crescent-and-leaf mark, baby profile pill ('[BABY_NAME] · [BABY_AGE_WEEKS] wks'), and 4 primary navigation items: Today (#/), Timeline (#/log), Growth (#/growth), and Visit Brief (#/visit). Top utility controls include a tactile Sound On/Off pill (for subtle synthesized Web Audio clicks, defaulting to muted until tapped), a low-glare Nursery Night mode toggle (switches warm paper to soft amber-charcoal #1A1614 for gentle 3 AM checks), and a kg/lb + ml/oz unit preference toggle persisted to localStorage. On tablet and desktop (>=768px), the 252px left rail also displays a persistent Live Active Timer mini-banner whenever a nursing or nap stopwatch is running, plus a discreet footer with [CREDIT] and a 'Reset Demo' button. On mobile (<768px), a sleek sticky top bar holds brand, baby age chip, sound, and night-mode toggles, while a fixed frosted bottom tab bar holds the 4 primary tabs with >=48px touch targets.
   Layout: Full-viewport shell (`min-h-screen bg-[#FBF8F3] text-[#251E1A]`). Desktop uses `md:pl-[252px]` with fixed left rail (`border-r border-[#E6DDD0] bg-[#FBF8F3]/95`); mobile fixes the tactile bottom tab bar (`fixed inset-x-0 bottom-0 z-40 h-[72px] border-t border-[#E6DDD0] bg-white/92 backdrop-blur-lg`). All navigation chrome carries `print:hidden` so printed doctor summaries stay spotless.
   Motion: Smooth 180ms color and background tint transition across tabs and night-mode switching.
2. **One-Tap Tactile Live Timer & Quick-Log Dock** — A compact, thumb-friendly 4-tile tactile control dock built for one-handed logging at 3 AM. (1) 'Nurse' tile (Honey Apricot accent): tapping immediately starts a live ticking stopwatch with a prominent L / R side switcher ('Left' / 'Right'), elapsed `MM:SS` readout in `JetBrains Mono`, pause/resume, and 'Save Feed' button that commits the session directly onto the 24h clock ring and timeline. (2) 'Bottle' tile (Warm Apricot accent): opens an inline tactile quick-entry bar or mobile bottom sheet with preset volume pills (`90 ml`, `120 ml`, `150 ml`, `180 ml` — or `oz` equivalents when Imperial is selected), `-10 / +10` fine stepper, milk type ('Expressed' / 'Formula'), and 1-tap 'Log Bottle'. (3) 'Nap' tile (Twilight Slate Indigo accent): starts/stops a live ticking nap stopwatch (`HH:MM:SS`) and saves the completed sleep arc onto the 24h ring. (4) 'Diaper' tile (Meadow Sage accent): opens instant 3-chip quick tap ('Wet', 'Dirty', 'Both') that logs in one tap with an immediate subtle 'Logged · Undo' confirmation pill. Keeping this dock compact (`grid-cols-2 sm:grid-cols-4 gap-2.5`) ensures both the quick actions AND the 24h rhythm clock ring sit comfortably above the fold on 390x844 mobile.
   Layout: Horizontal 4-column tactile button grid on desktop/tablet (`grid-cols-2 sm:grid-cols-4 gap-3`), with active live stopwatch controls expanding seamlessly inside a crisp warm-tinted live banner directly beneath the tiles when a timer is running.
   Motion: Tactile 1.5px press depression with bottom lip compression on tap and gentle pulsing live halo when a stopwatch is active.
3. **Hero Visual Anchor: Interactive 24-Hour Circular Daily Rhythm Clock Ring** — The signature visual centerpiece on the Today view. Renders a crisp, large SVG 24-hour circular rhythm clock (`300px` mobile / `336px` desktop) oriented naturally with `12 AM` at top, `6 AM` right, `12 PM` bottom, and `6 PM` left, with clear `>=12px` hour labels in Warm Walnut (#6B5E55), subtle daylight (`6 AM–6 PM`) vs twilight (`6 PM–6 AM`) dial arc shading, and three concentric data tracks plotted dynamically from the live seeded today logs (pre-populated with 5 sleep/nap stretches totaling 10h 15m, 5 feeds—3 nursing sessions totaling 48m + 2 bottles totaling 280 ml—and 5 diapers: 5 wet, 2 dirty): outer track shows rounded Twilight Slate Indigo (#3D527A) sleep/nap arcs; middle track shows luminous Honey Apricot (#D97736) nursing arcs and bottle markers; inner track shows Meadow Sage (#4A8268) diaper dots, plus a delicate live current-time needle. Tapping or hovering ANY arc or dot selects that event, highlighting it with a crisp focus ring and updating the center dial readout (showing either Today's Total Sleep & Feeds by default, or the selected event's exact time range, duration/volume, and note). Interactive filter pills right beneath the dial ('Sleep', 'Feeds', 'Diapers') toggle track visibility. Beside the clock (right column on desktop, neatly stacked below on mobile) sit 3 mathematically computed Today Metric Cards (Total Sleep & Longest Stretch, Total Feeds & Last Feed elapsed cue, Diaper Count with Wet/Dirty split) plus a gentle predictive rhythm pill ('Next suggested feed window: ~45 min' computed from average spacing).
   Layout: Full-width Tactile Cream hero card (`rounded-3xl bg-white border border-[#E6DDD0] shadow-[0_2px_0_#E6DDD0] p-5 md:p-7`) using a 12-column desktop split: 7 columns for the centered 24-hour SVG Rhythm Clock Ring + legend toggles, 5 columns for the live Computed Rhythm Summary Cards and selected event detail card.
   Motion: Smooth 280ms stroke-opacity and focus-halo animation when hovering/tapping clock segments or toggling Sleep/Feeds/Diapers tracks.
4. **Recent Rhythm Highlights Card** — Clean summary strip beneath the hero showing the 5 most recent logged entries from today's array (newest first, strictly time-of-day labels like `5:15 PM`, `4:50 PM`, `3:35 PM`—never calendar dates or years) with category icon medallion, concise metric (`14 min · L 8m / R 6m`, `145 ml · Expressed`, `1h 00m · Afternoon Nap`, `Wet + Dirty`), one-tap delete with undo, and a clear 'View Full Timeline' link to #/log.
   Layout: Full-width tactile card (`rounded-2xl bg-white border border-[#E6DDD0] p-5`) with clean divider rows (`min-h-[52px]`) and zero horizontal overflow.
   Motion: Subtle slide-in highlight when a freshly logged entry from the One-Tap Dock lands at the top of the list.

### Full Daily Timeline & Manual Entry Composer (`#/log`)
1. **Category Filter Bar & Unit Toggle** — Clean non-clipping filter bar using a 4-item equal-width segmented control (`All`, `Feeds`, `Sleep`, `Diapers`) with live dynamic item counts derived from state, paired with a compact `ml / oz` unit switcher and `+ Add Past Entry` primary button (opens bottom sheet on mobile, focuses right composer on desktop).
   Layout: Responsive flex bar inside a tactile card (`rounded-2xl p-3.5`); segmented tabs fit cleanly within 390px without clipping or horizontal overflow.
   Motion: Crisp sliding pill backdrop highlight across active filter tabs.
2. **Time-of-Day Grouped Activity Timeline** — Displays every logged care event grouped strictly by relative time-of-day blocks (`Evening · 5 PM – 11:59 PM`, `Afternoon · 12 PM – 4:59 PM`, `Morning · 6 AM – 11:59 AM`, `Overnight · 12 AM – 5:59 AM` — ZERO hardcoded calendar dates or years). Each row features a color-coded tactile vertical accent bar (Honey Apricot for Feeds, Twilight Indigo for Sleep, Meadow Sage for Diapers), exact clock time in `JetBrains Mono`, primary measurement badge, optional caregiver hand-off note (e.g., 'Calm latch, fell asleep on right side'), and inline Delete button synced to localStorage and the 24h clock ring.
   Layout: 12-column desktop split (`lg:grid-cols-12 gap-6`): 7 columns for the grouped timeline feed, 5 columns for the sticky Manual Entry Composer card.
   Motion: Smooth opacity/height transition when filtering categories or removing an entry.
3. **Manual Past-Entry Composer (Split Panel on Desktop / Bottom Sheet on Mobile)** — Lets parents backfill any missed feeding, nap, or diaper change in seconds. Includes category selector (`Nursing`, `Bottle`, `Sleep / Nap`, `Diaper`), time-of-day selector (`HH:MM`), contextual inputs (Left/Right minutes for Nursing; volume slider/input in ml or oz + Expressed/Formula for Bottle; duration minutes for Nap; Wet/Dirty/Both selector for Diaper), optional caregiver note field, and 'Save to Today's Rhythm' CTA. Saving immediately updates the Timeline, 24h Clock Ring, Today KPI cards, and Pediatrician Summary in localStorage.
   Layout: Sticky tactile card (`rounded-3xl p-6 border border-[#E6DDD0]`) on desktop; accessible bottom drawer (`rounded-t-3xl max-h-[85dvh] overflow-y-auto`) on mobile triggered by `+ Add Past Entry`.
   Motion: Contextual form fields transition smoothly when switching entry type; mobile drawer slides up over 260ms ease-out.

### SVG Growth Weight & Length Percentile Curve (`#/growth`)
1. **Growth Metric Selector & Current Percentile Snapshot Row** — Top control bar with a clean 3-tab switcher (`Weight`, `Length`, `Head`) plus `Metric (kg / cm)` vs `Imperial (lb / in)` toggle. Directly below sit 3 computed KPI tiles derived from the latest recorded check-in (`Week 14` by default): Current Measurement (`6.5 kg` / `14.3 lb` for Weight; `63.0 cm` / `24.8 in` for Length; `41.2 cm` / `16.2 in` for Head), Estimated Percentile Band (`~62nd percentile · Steady curve`), and Recent Gain Velocity (`+400 g over last 2 wks`).
   Layout: Stacked compact switcher bar above a balanced 3-column metric grid (`grid-cols-1 sm:grid-cols-3 gap-3.5`).
   Motion: Crisp numeric update and active tab highlight when toggling Weight, Length, or Head Circumference.
2. **Hero SVG Growth Percentile Curve Chart** — A spacious, publication-grade responsive SVG chart plotting infant age on the X-axis (`Birth / Wk 0` through `Wk 24`) and measurement values on the Y-axis with clean `>=11px` tabular axis labels and faint parchment horizontal gridlines. Renders three smooth cubic Bezier infant growth reference curves (`85th`, `50th Median`, and `15th` percentiles) with a soft shaded Meadow Sage translucent band filling the `15th–85th` healthy range, clearly annotated with subtle right-edge curve labels (`85th`, `50th`, `15th`) and a calm footnote ('Reference percentile bands are for gentle home tracking, not medical diagnosis'). Overlaid cleanly in crisp saturated stroke (Meadow Sage `#4A8268` for Weight, Honey Apricot `#D97736` for Length, Twilight Indigo `#3D527A` for Head) is [BABY_NAME]'s smooth recorded growth curve across 6 pre-populated milestones (`Wk 0`, `Wk 2`, `Wk 4`, `Wk 8`, `Wk 12`, `Wk 14`) with tactile circular nodes. Clicking or hovering ANY node highlights it with a soft halo and updates an inline readout banner above the chart showing exact Week, Value, Estimated Percentile, and Delta from previous check-in.
   Layout: Full-width Tactile Cream card (`rounded-3xl bg-white border border-[#E6DDD0] shadow-[0_2px_0_#E6DDD0] p-5 md:p-7`) with responsive SVG `viewBox` maintaining crisp proportions on both 390px mobile and 1440px desktop.
   Motion: Smooth 260ms node highlight and path interpolation feel when switching metrics or adding a new weekly measurement.
3. **Log New Check-In Form & Measurement History Ledger** — Two-column desktop panel below the chart: left card is a clean 'Add Growth Check-In' form accepting Age in Weeks (`0–24`), Weight, Length, Head Circumference, and an optional milestone note (e.g., '3-month well-baby visit'), saving straight to localStorage and extending the SVG curve immediately; right card lists all recorded check-ins in a clean tabular `JetBrains Mono` table (Week, Weight, Length, Head, Delete button) ordered newest first with zero calendar dates.
   Layout: 12-column desktop split (`lg:grid-cols-12 gap-6`: 5 cols form + 7 cols check-in ledger), stacked cleanly on mobile.
   Motion: Newly added measurement row highlights softly for 1.2s and plots immediately onto the SVG curve above.

### Pediatrician Visit Summary & Export (`#/visit`)
1. **Export & Print Action Header** — Clean top bar for the caregiver hand-off view featuring two tactile primary actions: 'Copy Plain-Text Brief' (copies a neatly formatted caregiver summary of baby age, daily sleep/feed/diaper totals, latest growth percentiles, and open doctor questions to the clipboard and switches to a 'Copied to Clipboard' checkmark state for 2.5s) and 'Print / Save PDF' (calls `window.print()` with a dedicated `@media print` stylesheet that hides navigation chrome, switches to crisp high-contrast ink on pure white paper, and formats cleanly onto a single US Letter / A4 sheet).
   Layout: Responsive header flex bar (`flex flex-wrap items-center justify-between gap-3`) hidden automatically when printing (`print:hidden`).
   Motion: Tactile button detent and crisp icon swap from Copy to Checkmark on copy success.
2. **Auto-Synced Pediatrician Hand-Off Summary Sheet** — A refined, stationery-inspired clinical summary card displaying [BRAND] header, [BABY_NAME] (`[BABY_AGE_WEEKS] Weeks Old`), [PEDIATRICIAN_NAME], and [CLINIC_NAME]. Organized into 3 clear scannable bands all dynamically computed from live app state: (1) Daily Feeding & Hydration Summary (total feeds today, nursing minutes with L/R balance, total bottle volume in active unit, average interval between feeds), (2) Sleep & Diaper Output Summary (total 24h sleep, longest uninterrupted stretch, daytime nap count, wet vs dirty diaper totals), and (3) Growth Trajectory Snapshot (latest Week measurement for Weight, Length, Head Circumference, estimated percentile band, and gain since prior check-in).
   Layout: Centered high-craft stationery card (`rounded-3xl bg-white border border-[#E6DDD0] p-6 md:p-8`) with a clean 3-column summary grid on desktop (`md:grid-cols-3 gap-4`) and strict `@media print` border/contrast optimization.
   Motion: No distracting animation; crisp, calm clinical legibility.
3. **Questions for Our Pediatrician Checklist** — Interactive parent prep list attached directly below the visit metrics so tired parents never forget what to ask in the exam room. Pre-populated with 3 realistic gentle questions ('Confirm daily vitamin D drop dose for current weight', 'Discuss signs for transitioning out of swaddle', 'Check pacing of late-afternoon catnap before bedtime'). Parents can add a new question via an inline input, check off discussed topics, attach a brief doctor note/answer to any item, or remove items—all persisted to localStorage and included automatically in both the copied text brief and the printed PDF sheet.
   Layout: Tactile card (`rounded-3xl bg-white border border-[#E6DDD0] p-5 md:p-7`) with generous `min-h-[48px]` checklist rows and clean inline add-question bar (input bar hidden in `@media print`, while questions and answers print cleanly).
   Motion: Smooth checkbox tick transition and gentle new-item fade-in.

## Assets
- image: Code-drawn 24-hour circular SVG daily rhythm clock dial plotting dynamic sleep arcs, nursing/bottle feed segments, and diaper markers with interactive selection state (src/components/RhythmClockSvg.tsx) — zero external bitmap assets.
- image: Code-drawn responsive SVG infant growth percentile curve chart with smooth 15th/50th/85th reference bands, interactive milestone nodes, and dynamic unit conversion (src/components/GrowthChartSvg.tsx), plus a minimal SVG crescent-and-leaf brand mark.
- icon: Install lucide-react (ISC license) for clean, gentle 1.75px-stroke UI icons across the bottom tab bar, left rail, one-tap timer tiles, sound/night toggles, and visit export controls.
- font: Install and self-host @fontsource/lora, @fontsource/dm-sans, and @fontsource/jetbrains-mono (all OFL-1.1) imported in src/main.tsx. Document all libraries and fonts in ASSETS.md.

## Don'ts
- Never draw a fake smartphone bezel, device frame, notch, Dynamic Island, or simulated phone status bar around the app—the viewport itself is the responsive app.
- Never hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or real calendar dates (such as May 12 or 04/18) anywhere in logs, charts, or printed visit briefs—use only relative time-of-day blocks (Today, Overnight, Morning, Afternoon, Evening) and infant age in weeks (Birth, Week 2, Week 14).
- Never hardcode summary totals that contradict the seeded logs—every KPI, clock arc, timeline count, and pediatrician summary number must be computed directly from live state.
- Never clip horizontal filter pills or labels against card edges on 390x844 mobile—use balanced segmented grids or clean wrapping with generous padding.
- Never mention any real parenting or baby-tracking app names, medical brands, or competitor products.
- Never auto-play Web Audio without a user gesture or omit a clearly visible Sound On/Off toggle in the header.
- Never include a backend, external API calls, login wall, analytics scripts, or CDN <link>/<script> tags (including Google Fonts CDN).
- Never ship source maps in production (build.sourcemap must be false) or copy src/ into dist/.
- Never hide sections with clip-path or opacity:0 waiting for an IntersectionObserver—everything must be visible immediately on load.
- Never reference VibeFather inside baby-care copy or variable defaults (only the optional subtle [CREDIT] link in the navigation rail footer).

---
— Prompt by VibeFather · https://vibefather.ai/t/baby-feeding-growth-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
