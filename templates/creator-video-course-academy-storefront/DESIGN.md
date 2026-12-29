---
name: "Creator Video Course Academy Storefront"
rounded: "full"
colors:
  warm_editorial_parchment: "#F5F0E6"
  warm_linen_surface: "#FDFBF7"
  cinema_charcoal_monitor: "#121316"
  monitor_bezel_slate: "#1E2128"
  deep_espresso_ink: "#1A1816"
  muted_umber_ink: "#5E5850"
  tally_vermilion: "#D94426"
  kodak_amber_gold: "#C88A24"
  editorial_rule_stone: "#DFD8CA"
  studio_emerald: "#2B7A57"
typography:
  editorial_display_accent_italic_serif: { family: "Instrument Serif", weights: [400] }
  primary_headings_humanist_ui_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  smpte_timecodes_telemetry_specs: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Generous editorial rhythm on a max-w-[1280px] centered container with px-5 sm:px-8 lg:px-10 horizontal gutters and py-16 lg:py-24 vertical section bands separated by hairline #DFD8CA borders. Card interiors use p-6 to p-8 with crisp 16px-24px grid gaps."
radius: "Structured editorial geometry: 16px (rounded-2xl) for outer cinema monitors and pricing cards, 12px (rounded-xl) for curriculum rows and showcase cards, 8px (rounded-lg) for buttons and interactive controls, and full pill (rounded-full) for tally badges and filter chips."
---

# Creator Video Course Academy Storefront — Design System

## Overview
Build a flagship commercial course and cohort academy storefront for [BRAND], led by instructor [INSTRUCTOR] teaching [DISCIPLINE]. The site merges warm editorial parchment restraint with high-contrast cinema-charcoal interactive preview monitors powered entirely by bespoke HTML5 Canvas, SVG diagrams, and Web Audio synthesis. Visitors can play and scrub an interactive hero cinema monitor, explore a 4-module split-view curriculum syllabus with live procedural lesson simulators (nonlinear editing timeline, RGB parade color scopes with live sliders, pacing & attention graph, and multi-bus audio stem mixer), inspect filterable student project reels with a shot-breakdown lightbox, review concrete student outcomes and honest FAQs, compare Self-Paced ([SELF_PACED_TUITION]) versus Live Cohort ([COHORT_TUITION]) pricing with an installment toggle, and complete a local instant enrollment checkout flow with promo code validation.

- Audience: Independent filmmakers, commercial video editors, motion designers, documentary storytellers, and creative educators evaluating an intensive craft-driven cohort program or adapting the storefront for their own digital academy.
- Tone: Editorial, studio-grounded, calm, precise, and honest — like a seasoned documentary editor sharing real timeline craft rather than loud internet-marketing hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Editorial Parchment** `#F5F0E6` — Primary page background canvas delivering calm editorial warmth
- **Warm Linen Surface** `#FDFBF7` — Elevated cards, syllabus rows, student breakdown cards, and Self-Paced pricing surface
- **Cinema Charcoal Monitor** `#121316` — High-contrast dark video player bezels, interactive Canvas lesson suite, and Live Cohort featured card
- **Monitor Bezel Slate** `#1E2128` — Nested controls, transport bars, scope containers, and subtle surfaces inside dark monitors
- **Deep Espresso Ink** `#1A1816` — Primary headings and high-contrast body text on light parchment surfaces
- **Muted Umber Ink** `#5E5850` — Secondary editorial captions, syllabus notes, eyebrows, and metadata on parchment
- **Tally Vermilion** `#D94426` — Signature primary accent modeled after cinema camera tally lights — hero italic highlight, REC dot, active playhead, primary CTAs
- **Kodak Amber Gold** `#C88A24` — Secondary strong warm accent in hero film-gauge telemetry, waveform peaks, scope highlights, and Cohort accents
- **Editorial Rule Stone** `#DFD8CA` — Crisp 1px section hairlines, card borders, and architectural grid dividers
- **Studio Emerald** `#2B7A57` — Verified outcome pill accents, completion indicators, and active Web Audio status

## Typography
- **Editorial Display Accent (Italic Serif)** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Primary Headings & Humanist UI Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **SMPTE Timecodes, Telemetry & Specs** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous editorial rhythm on a max-w-[1280px] centered container with px-5 sm:px-8 lg:px-10 horizontal gutters and py-16 lg:py-24 vertical section bands separated by hairline #DFD8CA borders. Card interiors use p-6 to p-8 with crisp 16px-24px grid gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn studio visuals with zero external images or video streams: high-DPI HTML5 Canvas procedural cinema preview frames (dynamic anamorphic light flares, film grain texture, moving geometric architectural compositions, RGB parade waveforms, vectorscopes, nonlinear timeline tracks, pacing graphs, multi-stem spectrum analyzers) and crisp custom SVG technical diagrams (film-gate logo mark, optical lens schematic, storyboard contact strips).

## Shapes
- Border radius: Structured editorial geometry: 16px (rounded-2xl) for outer cinema monitors and pricing cards, 12px (rounded-xl) for curriculum rows and showcase cards, 8px (rounded-lg) for buttons and interactive controls, and full pill (rounded-full) for tally badges and filter chips. (token: `full`)

## Components
- Sticky Editorial Navigation & Sound Toggle (Sticky top-0 z-40 h-16 bg-[#F5F0E6]/92 backdrop-blur-md border-b border-[#DFD8CA]. Flex row max-w-[1280px] mx-auto px-5 sm:px-8 items-center justify-between.)
- Split Cinema Hero & Live Monitor (Asymmetric 12-column grid (lg:col-span-5 left editorial copy, lg:col-span-7 right dark cinema monitor) on warm parchment #F5F0E6 with subtle architectural corner registration marks. Stacks cleanly into a single column on 390px mobile with zero horizontal clipping.)
- Student Outcome Metrics Strip (4-column horizontal band (grid-cols-2 lg:grid-cols-4) inside a bordered Warm Linen (#FDFBF7) frame with internal hairline dividers.)
- Interactive Split-View Curriculum Syllabus (12-column split view (lg:col-span-5 scrollable module accordion list, lg:col-span-7 lg:sticky lg:top-24 dark cinema simulator console). On 390px mobile, stacks cleanly with compact module selector tabs above the Canvas monitor so controls remain effortless to tap.)
- Student Project Showcase Gallery & Shot Breakdown Lightbox (Header row with filter pill bar, followed by a 3-column responsive grid (grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6). Lightbox overlays centered with Esc key and backdrop dismiss.)
- Instructor Craft Philosophy & Alumni Outcomes (2-column split (5:7) for instructor craft showcase over a 3-column grid of Warm Linen (#FDFBF7) alumni outcome cards.)

## Do's and Don'ts
- Don't: No backend, API calls, database, authentication, or real payment processing; enrollment checkout runs purely client-side with local state validation and receipt confirmation.
- Don't: No external network requests of any kind — no CDN scripts, no Google Fonts links, no external stock photos, no external video embeds, and no external audio files.
- Don't: No real platform, creator, course marketplace, or commercial editing software brand names anywhere in titles, copy, FAQ answers, code comments, or alt text.
- Don't: No visible calendar dates, months, cohort launch years, or copyright years anywhere on the frontend UI (use evergreen labels like 'Next Live Cohort' and '8-Week Cycle').
- Don't: No source maps in production build (build.sourcemap: false) and always set base: './' in vite.config.ts.
- Don't: Never hide sections with clip-path or zero opacity waiting for IntersectionObserver triggers; all page content must be visible by default.
- Don't: Never auto-play Web Audio on page load; initialize AudioContext strictly after an explicit user gesture and keep a clear Audio Off/On toggle visible in the header.
- Don't: Ensure zero horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, with readable contrast and >= 44px touch targets on mobile controls.
- Don't: Respect prefers-reduced-motion across all Canvas loops and UI transitions.
- Don't: Do not mention VibeFather anywhere in site content outside the optional [CREDIT] footer slot.

## Motion
- Hero cinema Canvas and curriculum lesson Canvas simulators render smoothly at 60fps via requestAnimationFrame with crisp play/pause controls and immediate fallback static frame rendering under prefers-reduced-motion.
- Curriculum module selection smoothly transitions the monitor telemetry header and swaps Canvas simulator state in 220ms cubic-bezier(0.22, 1, 0.36, 1) with an optional soft Web Audio detent tick.
- Interactive hover detents lift showcase cards by -2px and illuminate a 1px Tally Vermilion frame corner reticle in 180ms.
- FAQ accordion panels and pricing installment numerals transition cleanly without layout jitter; all content renders visible by default without scroll-blocking clip-path hides.

## Imagery
100% bespoke code-drawn studio visuals with zero external images or video streams: high-DPI HTML5 Canvas procedural cinema preview frames (dynamic anamorphic light flares, film grain texture, moving geometric architectural compositions, RGB parade waveforms, vectorscopes, nonlinear timeline tracks, pacing graphs, multi-stem spectrum analyzers) and crisp custom SVG technical diagrams (film-gate logo mark, optical lens schematic, storyboard contact strips).

## Tone
Editorial, studio-grounded, calm, precise, and honest — like a seasoned documentary editor sharing real timeline craft rather than loud internet-marketing hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/creator-video-course-academy-storefront · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
