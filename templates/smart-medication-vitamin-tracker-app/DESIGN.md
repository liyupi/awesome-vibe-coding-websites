---
name: "Smart Vitamin & Pill Tracker App"
rounded: "full"
colors:
  warm_linen_paper: "#F6F2EA"
  ceramic_ivory: "#FFFDF9"
  stone_sand: "#ECE5D8"
  espresso_ink: "#1F1D1A"
  warm_umber: "#6B6359"
  botanical_sage: "#2D6A4F"
  mist_mint: "#E4F1EA"
  apothecary_terracotta: "#C85A32"
  saffron_amber: "#D9822B"
  dusk_indigo: "#4A5D7E"
typography:
  editorial_section_headings_greeting_title_clinician_report_header_and_brand_wordmark: { family: "Fraunces", weights: [500, 600, 700] }
  supplement_names_routine_instructions_navigation_tabs_guidance_copy_and_form_inputs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dosage_quantities_mg_iu_mcg_remaining_pill_counts_refill_day_countdowns_and_30_day_adherence_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px base rhythm; mobile viewport uses 16px horizontal padding with 84px clearance above the fixed 64px bottom tab bar; tablet (768px–1023px) uses an 80px left navigation rail; desktop (>=1024px) uses a 244px warm-paper left sidebar rail paired with 28px–36px spacious workspace padding, 20px grid gaps, and max-w-[1280px] balanced interior layout."
radius: "Soft tactile ceramic geometry: 20px routine group cards and hero dashboard frame, 14px supplement rows and cabinet bottle cards, 12px buttons and guidance banners, 9999px segmented slot pills and circular checkmark toggles, 24px top corners on mobile bottom sheets."
---

# Smart Vitamin & Pill Tracker App — Design System

## Overview
[BRAND] is a serene, warm-paper, tactile daily supplement, vitamin, and routine medication checklist mobile web app. Built as a true responsive mobile-first PWA with zero fake phone frames, it pairs time-of-day segmented routine cards (Morning, Midday, Evening, Bedtime) and tactile pill-bottle checkmark physics with automatic low-supply refill countdown warnings, calm missed-dose spacing guidance, a dateless rolling 30-day adherence heatmap grid, and a clean printable clinician supplement summary persisted locally in localStorage.

- Audience: Health-conscious individuals, caregivers, athletes, and product builders looking for a warm, human-centered daily supplement and pill tracking mobile web app.
- Tone: Warm apothecary calm, reassuring, tactile, and clear — concise everyday guidance, honest non-diagnostic language, crisp tabular counts, zero visual stress, zero real pharma brands, and zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Paper** `#F6F2EA` — Primary full-bleed viewport background with whisper-soft paper warmth
- **Ceramic Ivory** `#FFFDF9` — Elevated routine cards, apothecary cabinet tiles, heatmap container, and sheets with crisp 1px #E4DAC9 borders
- **Stone Sand** `#ECE5D8` — Recessed segmented switch tracks, pill icon wells, and subtle muted chips
- **Espresso Ink** `#1F1D1A` — Primary display titles, supplement names, and high-contrast body copy
- **Warm Umber** `#6B6359` — Secondary labels, dosages, meal pairing hints, and axis annotations
- **Botanical Sage** `#2D6A4F` — Primary brand accent — completed dose checkmarks, daily progress ring, 100% heatmap cells, and primary CTA buttons
- **Mist Mint** `#E4F1EA` — Completed routine row tint, healthy supply badges, and calm confirmation pills
- **Apothecary Terracotta** `#C85A32` — Signature secondary accent — low-supply refill countdown badges (<=7 days), missed-dose prompt accents, and softgel highlights
- **Saffron Amber** `#D9822B` — Midday sunlight accent, golden oil capsule details, and partial-adherence heatmap tier
- **Dusk Indigo** `#4A5D7E` — Evening and bedtime calm slot accent, crescent badge, and restful mineral capsules

## Typography
- **Editorial section headings, greeting title, clinician report header, and brand wordmark** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Supplement names, routine instructions, navigation tabs, guidance copy, and form inputs** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Dosage quantities (mg/IU/mcg), remaining pill counts, refill day countdowns, and 30-day adherence percentages** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px base rhythm; mobile viewport uses 16px horizontal padding with 84px clearance above the fixed 64px bottom tab bar; tablet (768px–1023px) uses an 80px left navigation rail; desktop (>=1024px) uses a 244px warm-paper left sidebar rail paired with 28px–36px spacious workspace padding, 20px grid gaps, and max-w-[1280px] balanced interior layout.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn SVG illustrations in a cohesive warm-paper apothecary style — zero external photographs, zero stock hotlinks, zero emojis. Includes custom vector form-factor pill badges (two-tone capsule, golden translucent softgel, scored round tablet, amber glass dropper pipette, ceramic lozenge), apothecary supply bottle fill-level SVG gauges, four time-of-day celestial emblems (Morning sunrise, Midday sun, Evening twilight, Bedtime crescent), a botanical capsule brand crest, and a serene illustrated SVG avatar portrait for [MEMBER_NAME] (never bare initials).

## Shapes
- Border radius: Soft tactile ceramic geometry: 20px routine group cards and hero dashboard frame, 14px supplement rows and cabinet bottle cards, 12px buttons and guidance banners, 9999px segmented slot pills and circular checkmark toggles, 24px top corners on mobile bottom sheets. (token: `full`)

## Components
- Adaptive Warm-Paper Navigation Shell & Header (Mobile (<768px): sticky 56px top bar (`bg-[#F6F2EA]/92 backdrop-blur-md border-b border-[#E4DAC9]`) with brand crest, audio toggle, and `+ Add` sage pill; fixed 64px bottom tab bar (`bg-[#FFFDF9]/95 backdrop-blur-md border-t border-[#E4DAC9]`) with 4 evenly spaced tabs (`>=44px` tap targets, `#2D6A4F` active pill backdrop and terracotta count dot on Cabinet when any bottle is low). Tablet (768px–1023px): 80px compact left icon rail. Desktop (>=1024px): fixed 244px left navigation rail (`bg-[#EFE9DC]/75 border-r border-[#E4DAC9]`) with brand crest, member card, 4 nav links, low-supply status summary, audio toggle, and full-width `+ Add Supplement` CTA; fluid main canvas occupies remaining viewport width cleanly with zero horizontal overflow.)
- Hero Daily Progress Ring & Refill Alert Banner (Full-width elevated ceramic card (`bg-[#FFFDF9] border border-[#E4DAC9] rounded-[20px] p-5 sm:p-6 shadow-[0_2px_12px_rgba(31,29,26,0.04)]`). On mobile: radial progress ring beside compact daily readout above the low-supply refill strip. On desktop (`>=1024px`): balanced 12-column hero band pairing the progress ring + daily ritual overview (`lg:col-span-7`) with the interactive Low-Supply Refill Watch card (`lg:col-span-5`).)
- Time-of-Day Segmented Routine Cards, Missed-Dose Guidance & Add Dose Sheet (Mobile: single-column stack of 4 time-of-day cards with 16px gaps and full-width bottom sheets (`rounded-t-[24px] max-h-[88vh] overflow-y-auto`). Desktop (`>=1024px`): crisp 2-column responsive bento (`grid-cols-1 lg:grid-cols-2 gap-5`) placing Morning & Midday on the top row and Evening & Bedtime directly underneath so the entire day's ritual scans effortlessly without vertical cramping.)
- Bottle Inventory Shelf, SVG Fill Gauges & One-Tap Restock (Mobile: 4-tile 2×2 KPI strip above a single-column shelf of tactile bottle cards. Tablet/Desktop (`>=768px`): 4-column KPI header above a spacious 2-to-3 column responsive card grid (`grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5`).)
- Dateless Rolling 30-Day Heatmap Grid & Rhythm Breakdown (Mobile: 2×2 KPI strip, interactive 6-column × 5-row (`grid-cols-6 gap-2`) heatmap grid with `>=44px` square tiles, selected Day Detail card directly below, followed by Window Consistency and Formula Breakdown cards. Desktop (`>=1024px`): 12-column split placing the spacious 10-column × 3-row (`lg:grid-cols-10 gap-2.5`) heatmap + Window Consistency chart on the left (`lg:col-span-8`) and the docked Rolling Day Inspector + Formula Leaderboard on the right (`lg:col-span-4`).)
- Clinician Regimen Sheet, Print-to-PDF Stylesheet & Offline Backup (Screen view: centered editorial paper sheet (`max-w-[920px] mx-auto bg-[#FFFDF9] border border-[#E4DAC9] rounded-[20px] p-6 sm:p-10 shadow-sm`) with responsive horizontally safe table stacking neatly on mobile. Print view (`@media print`): hides sidebar, mobile bottom bar, buttons, and decorative chrome; expands paper sheet to 100% width with pure `#FFFFFF` background, crisp `#111111` ink, clean borders, and `break-inside: avoid` on table rows so 1-page A4 / US Letter PDFs print flawlessly.)

## Do's and Don'ts
- Don't: Never wrap the app in a fake smartphone frame, notch, mock status bar, or device bezel — the full viewport is the native responsive mobile, tablet, and desktop app.
- Don't: Never include real pharmaceutical brands, prescription brand trademarks, or commercial vitamin companies (no Tylenol, Advil, Centrum, Nature Made, Ritual, AG1, Seed, Pfizer, Bayer, or branded bottle art) — use generic nutrient and compound names only.
- Don't: Never display hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or calendar dates anywhere in the UI, 30-day heatmap, streaks, clinician summary, or exported files; use rolling day numbers (Day 1–Day 30) and routine serials (#VD-030) instead.
- Don't: Never show bare initials circles for the member avatar — render a warm illustrated SVG portrait emblem matching the apothecary palette.
- Don't: Never let adherence percentages, remaining supply counts, or daily totals disagree across Today, Cabinet, 30-Day Heatmap, and Clinician Summary — compute all figures from one shared pure selector helper.
- Don't: Never load external CDN scripts, Google Fonts links, stock photo hotlinks, backend APIs, or external .mp3/.wav audio files.
- Don't: Never ship source maps in dist/ (`build.sourcemap: false`), never hide content with clip-path or opacity:0 waiting on IntersectionObserver, and never allow horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Tactile pill-bottle checkmark physics: spring compression (scale 0.88 -> 1.08 -> 1.0 over 280ms cubic-bezier(0.34, 1.56, 0.64, 1)) paired with an SVG checkmark stroke-dashoffset draw and gentle row tint bloom into Mist Mint (#E4F1EA).
- Smooth SVG radial progress ring sweep in the Today Hero header updating live whenever a single pill or full time-of-day group is checked off or undone.
- Apothecary bottle liquid/pill fill-level transition in the Cabinet view when restocking (+30/+60/+90) or adjusting inventory counts.
- Crisp active press detents (active:scale-[0.98]) on bottom tabs, time-of-day pills, and heatmap day tiles, plus smooth slide-up entrance for Add Dose and Missed-Dose Guidance sheets.
- All spring bounces and progress sweeps respect prefers-reduced-motion: reduce, collapsing to instant clean opacity/color states.

## Imagery
100% original code-drawn SVG illustrations in a cohesive warm-paper apothecary style — zero external photographs, zero stock hotlinks, zero emojis. Includes custom vector form-factor pill badges (two-tone capsule, golden translucent softgel, scored round tablet, amber glass dropper pipette, ceramic lozenge), apothecary supply bottle fill-level SVG gauges, four time-of-day celestial emblems (Morning sunrise, Midday sun, Evening twilight, Bedtime crescent), a botanical capsule brand crest, and a serene illustrated SVG avatar portrait for [MEMBER_NAME] (never bare initials).

## Tone
Warm apothecary calm, reassuring, tactile, and clear — concise everyday guidance, honest non-diagnostic language, crisp tabular counts, zero visual stress, zero real pharma brands, and zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-vitamin-pill-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
