---
name: "Baby Feeding & Growth Tracker App"
rounded: "full"
colors:
  oatmeal_cotton_paper: "#FBF8F3"
  tactile_cream_surface: "#FFFFFF"
  warm_biscuit_well: "#F2ECE1"
  espresso_bark_ink: "#251E1A"
  warm_walnut_muted: "#6B5E55"
  honey_apricot_amber: "#D97736"
  twilight_slate_indigo: "#3D527A"
  meadow_sage_green: "#4A8268"
  soft_parchment_border: "#E6DDD0"
typography:
  warm_journal_display_view_headings: { family: "Lora", weights: [500, 600] }
  app_controls_cards_parent_notes: { family: "DM Sans", weights: [400, 500, 600, 700] }
  live_timers_clock_numerals_volumes_growth_measurements: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "True 3-breakpoint responsive mobile-first workspace with zero fake phone bezel: Mobile (<768px) uses 16px horizontal padding, compact 12px-16px card gaps so both the One-Tap Timer Dock and the 24h Rhythm Clock Ring sit cleanly visible on the first viewport, >=48px touch targets, and 88px safe bottom clearance above the fixed tab bar; Tablet (768px-1199px) switches to an adaptive left rail with 24px gutters; Desktop (>=1200px) uses a fixed 252px left navigation rail paired with a centered max-w-6xl 12-column Bento workspace with 24px gaps and 24px card padding."
radius: "Soft organic stationery curvature: 24px (rounded-3xl) on main hero clock/chart cards and mobile bottom sheets, 18px (rounded-2xl) on one-tap tactile timer buttons and summary tiles, 12px (rounded-xl) on segmented controls and form inputs, and 9999px (rounded-full) on filter pills, clock arc caps, and status badges."
---

# Baby Feeding & Growth Tracker App — Design System

## Overview
Build a gentle, tactile minimalist newborn feeding, nap rhythm, and growth percentile mobile web app for [BRAND] tracking [BABY_NAME] (currently [BABY_AGE_WEEKS] weeks old). The app opens directly into a calm, pre-populated Today dashboard with one-tap live timers (nursing, bottle, nap, diaper), a 24-hour circular SVG daily rhythm clock ring showing sleep and feeding arcs, a smooth SVG weight/length/head growth percentile curve chart, and an exportable printable pediatrician visit summary—all mathematically derived from one localStorage store with zero backend dependencies.

- Audience: New parents, co-parents, and nighttime caregivers logging newborn feeds, naps, diapers, and weekly pediatric check-ins one-handed on a phone or reviewing trends together on a tablet or laptop.
- Tone: Warm, soothing, tactile, gently reassuring, and crystal clear—like a finely printed linen baby journal upgraded with quiet modern telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Oatmeal Cotton Paper** `#FBF8F3` — Primary full-viewport background canvas offering warm low-glare readability reminiscent of fine cotton stationery.
- **Tactile Cream Surface** `#FFFFFF` — Elevated tactile card surface with crisp 1px parchment border and subtle 2px bottom stationery lip shadow.
- **Warm Biscuit Well** `#F2ECE1` — Recessed timer wells, 24h clock dial track backdrop, segmented switcher trays, and subtle table header bands.
- **Espresso Bark Ink** `#251E1A` — Primary editorial serif titles, live timer digits, and main body copy (WCAG AAA contrast on Oatmeal Cotton Paper).
- **Warm Walnut Muted** `#6B5E55` — Secondary labels, clock hour numerals, growth chart axes, and gentle helper descriptions (WCAG AA compliant).
- **Honey Apricot Amber** `#D97736` — Primary warm signature accent representing nursing and bottle feeding arcs on the 24h clock, feeding timer buttons, and primary warm highlights.
- **Twilight Slate Indigo** `#3D527A` — Second strong signature color visible in the hero—represents night sleep and daytime nap arcs on the 24h clock, nap timers, and evening hand-off cues.
- **Meadow Sage Green** `#4A8268` — Vitality accent representing wet/dirty diaper markers, SVG infant growth percentile curves, and healthy weekly weight-gain indicators.
- **Soft Parchment Border** `#E6DDD0` — Hairline card outlines, tactile button borders, and chart reference gridlines.

## Typography
- **Warm Journal Display & View Headings** — Lora (OFL), weights 500/600. Self-host the font files.
- **App Controls, Cards & Parent Notes** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live Timers, Clock Numerals, Volumes & Growth Measurements** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: True 3-breakpoint responsive mobile-first workspace with zero fake phone bezel: Mobile (<768px) uses 16px horizontal padding, compact 12px-16px card gaps so both the One-Tap Timer Dock and the 24h Rhythm Clock Ring sit cleanly visible on the first viewport, >=48px touch targets, and 88px safe bottom clearance above the fixed tab bar; Tablet (768px-1199px) switches to an adaptive left rail with 24px gutters; Desktop (>=1200px) uses a fixed 252px left navigation rail paired with a centered max-w-6xl 12-column Bento workspace with 24px gaps and 24px card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn SVG visualizations and Lucide icons with zero external photos or stock bitmaps. The centerpiece visual is an interactive 24-hour circular SVG daily rhythm clock dial plotting color-coded sleep arcs, feeding arcs/ticks, and diaper markers with legible >=12px hour markers and center detail readout. Secondary hero visuals include a smooth SVG multi-band infant growth percentile curve chart (15th/50th/85th shaded reference curves + interactive baby trajectory nodes) and a minimal SVG crescent-and-leaf brand emblem.

## Shapes
- Border radius: Soft organic stationery curvature: 24px (rounded-3xl) on main hero clock/chart cards and mobile bottom sheets, 18px (rounded-2xl) on one-tap tactile timer buttons and summary tiles, 12px (rounded-xl) on segmented controls and form inputs, and 9999px (rounded-full) on filter pills, clock arc caps, and status badges. (token: `full`)

## Components
- Adaptive Responsive App Shell (Left Rail on >=768px / Bottom Tab Bar on <768px) (Full-viewport shell (`min-h-screen bg-[#FBF8F3] text-[#251E1A]`). Desktop uses `md:pl-[252px]` with fixed left rail (`border-r border-[#E6DDD0] bg-[#FBF8F3]/95`); mobile fixes the tactile bottom tab bar (`fixed inset-x-0 bottom-0 z-40 h-[72px] border-t border-[#E6DDD0] bg-white/92 backdrop-blur-lg`). All navigation chrome carries `print:hidden` so printed doctor summaries stay spotless.)
- One-Tap Tactile Live Timer & Quick-Log Dock (Horizontal 4-column tactile button grid on desktop/tablet (`grid-cols-2 sm:grid-cols-4 gap-3`), with active live stopwatch controls expanding seamlessly inside a crisp warm-tinted live banner directly beneath the tiles when a timer is running.)
- Hero Visual Anchor: Interactive 24-Hour Circular Daily Rhythm Clock Ring (Full-width Tactile Cream hero card (`rounded-3xl bg-white border border-[#E6DDD0] shadow-[0_2px_0_#E6DDD0] p-5 md:p-7`) using a 12-column desktop split: 7 columns for the centered 24-hour SVG Rhythm Clock Ring + legend toggles, 5 columns for the live Computed Rhythm Summary Cards and selected event detail card.)
- Recent Rhythm Highlights Card (Full-width tactile card (`rounded-2xl bg-white border border-[#E6DDD0] p-5`) with clean divider rows (`min-h-[52px]`) and zero horizontal overflow.)
- Category Filter Bar & Unit Toggle (Responsive flex bar inside a tactile card (`rounded-2xl p-3.5`); segmented tabs fit cleanly within 390px without clipping or horizontal overflow.)
- Time-of-Day Grouped Activity Timeline (12-column desktop split (`lg:grid-cols-12 gap-6`): 7 columns for the grouped timeline feed, 5 columns for the sticky Manual Entry Composer card.)

## Do's and Don'ts
- Don't: Never draw a fake smartphone bezel, device frame, notch, Dynamic Island, or simulated phone status bar around the app—the viewport itself is the responsive app.
- Don't: Never hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or real calendar dates (such as May 12 or 04/18) anywhere in logs, charts, or printed visit briefs—use only relative time-of-day blocks (Today, Overnight, Morning, Afternoon, Evening) and infant age in weeks (Birth, Week 2, Week 14).
- Don't: Never hardcode summary totals that contradict the seeded logs—every KPI, clock arc, timeline count, and pediatrician summary number must be computed directly from live state.
- Don't: Never clip horizontal filter pills or labels against card edges on 390x844 mobile—use balanced segmented grids or clean wrapping with generous padding.
- Don't: Never mention any real parenting or baby-tracking app names, medical brands, or competitor products.
- Don't: Never auto-play Web Audio without a user gesture or omit a clearly visible Sound On/Off toggle in the header.
- Don't: Never include a backend, external API calls, login wall, analytics scripts, or CDN <link>/<script> tags (including Google Fonts CDN).
- Don't: Never ship source maps in production (build.sourcemap must be false) or copy src/ into dist/.
- Don't: Never hide sections with clip-path or opacity:0 waiting for an IntersectionObserver—everything must be visible immediately on load.
- Don't: Never reference VibeFather inside baby-care copy or variable defaults (only the optional subtle [CREDIT] link in the navigation rail footer).

## Motion
- Tactile physical press detents: one-tap action tiles (Nurse, Bottle, Nap, Diaper) and segmented buttons translate downward 1.5px while collapsing their subtle 2px bottom shadow lip on pointer press over 110ms ease-out, paired with an optional soft Web Audio tactile click.
- 24-hour rhythm clock ring: selecting a filter legend or logging a new feed/nap smoothly animates arc stroke opacity and highlight ring radius over 280ms cubic-bezier(0.22, 1, 0.36, 1).
- Live timer breathing halo: active Nursing (Honey Apricot #D97736) or Nap (Twilight Slate #3D527A) timers pulse a gentle concentric ring opacity over 2.2s ease-in-out while incrementing tabular MM:SS digits every second.
- SVG growth curve transitions: toggling between Weight, Length, and Head Circumference smoothly transitions plotted node positions and tooltip focus markers over 260ms ease-out.
- Reduced motion compliance: wrap all breathing halos, sheet slide-ups, and transitions in @media (prefers-reduced-motion: reduce) so states switch instantaneously with zero vestibular drift.

## Imagery
100% crisp code-drawn SVG visualizations and Lucide icons with zero external photos or stock bitmaps. The centerpiece visual is an interactive 24-hour circular SVG daily rhythm clock dial plotting color-coded sleep arcs, feeding arcs/ticks, and diaper markers with legible >=12px hour markers and center detail readout. Secondary hero visuals include a smooth SVG multi-band infant growth percentile curve chart (15th/50th/85th shaded reference curves + interactive baby trajectory nodes) and a minimal SVG crescent-and-leaf brand emblem.

## Tone
Warm, soothing, tactile, gently reassuring, and crystal clear—like a finely printed linen baby journal upgraded with quiet modern telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/baby-feeding-growth-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
