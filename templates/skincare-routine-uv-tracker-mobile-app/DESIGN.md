---
name: "Skincare Routine UV Tracker Mobile App"
rounded: "full"
colors:
  alabaster_ground: "#F7F3EE"
  frosted_daylight_glass: "rgba(255, 255, 255, 0.76)"
  rose_clay: "#C46358"
  eucalyptus_sage: "#2A6B5B"
  solar_amber: "#C97F24"
  espresso_ink: "#241D1F"
  stone_muted: "#665A5E"
  porcelain_hairline: "#E5DDD5"
typography:
  display_headings_and_editorial_greeting: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  primary_ui_labels_routine_cards_and_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  uv_index_numbers_countdown_timers_pao_counters_and_percentages: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Compact mobile ergonomics inside the app shell: 16px horizontal viewport gutter, 12px vertical card gap, 16px internal glass card padding, minimum 44px tap targets on every button and bottom tab, and 88px bottom scroll clearance above the floating frosted navigation bar. On desktop (>= 641px), centered 2-column architectural stage (max-width 1120px, 48px gap) fitting cleanly within 1440x900."
radius: "24px on frosted glass hero and feature cards, 16px on routine step rows and shelf cards, 9999px pill radius on AM/PM switchers, ingredient tags, and scenario chips, and 36px on the neutral desktop architectural mobile stage frame."
---

# Skincare Routine UV Tracker Mobile App — Design System

## Overview
A luminous, mobile-first skincare routine planner, active-ingredient conflict checker, PAO product shelf tracker, and live UV reapplication companion for the invented botanical skincare brand [BRAND]. On mobile viewports (<= 640px) the app fills the viewport edge to edge with a 4-tab frosted bottom bar and slide-up sheets; on desktop viewports (>= 641px) it presents a refined architectural frosted-glass mobile stage paired with a side scenario control deck.

- Audience: Daily skincare enthusiasts, dermatology-aware shoppers, and wellness app builders looking for an interactive mobile routine and UV companion.
- Tone: Calm, apothecary-modern, reassuring, precise, and softly tactile — crisp clinical clarity wrapped in sunlit botanical warmth.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Ground** `#F7F3EE` — Primary warm porcelain background canvas for mobile and desktop studio ambient stage
- **Frosted Daylight Glass** `rgba(255, 255, 255, 0.76)` — Translucent elevated glass cards, bottom bar, and modal sheets with 18px backdrop blur and crisp #FFFFFF border rim
- **Rose Clay** `#C46358` — Primary warm botanical accent for AM warmth, active CTAs, ingredient conflict warnings, and high-UV highlights
- **Eucalyptus Sage** `#2A6B5B` — Secondary cool botanical accent for PM calm, verified active harmony, hydration sparkline, and barrier strength badges
- **Solar Amber** `#C97F24` — Moderate-to-high UV ring sweep, caution badges, and PAO expiring-soon indicators
- **Espresso Ink** `#241D1F` — Primary high-contrast display and body text on alabaster and frosted white surfaces (WCAG AAA)
- **Stone Muted** `#665A5E` — Secondary labels, inactive tab icons, subtitles, and metadata captions (WCAG AA)
- **Porcelain Hairline** `#E5DDD5` — Subtle dividers, table rules, and unfilled progress tracks

## Typography
- **Display headings and editorial greeting** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Primary UI labels, routine cards, and controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **UV index numbers, countdown timers, PAO counters, and percentages** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Compact mobile ergonomics inside the app shell: 16px horizontal viewport gutter, 12px vertical card gap, 16px internal glass card padding, minimum 44px tap targets on every button and bottom tab, and 88px bottom scroll clearance above the floating frosted navigation bar. On desktop (>= 641px), centered 2-column architectural stage (max-width 1120px, 48px gap) fitting cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn botanical SVG and CSS craft: luminous ambient daylight gradient mesh (soft rose-clay and eucalyptus watercolor-like radial blurs), bespoke minimalist SVG apothecary bottle silhouettes (amber dropper, porcelain pump, SPF tube, botanical mist, glass balm jar), precision SVG UV countdown dial, and dual-curve SVG hydration/barrier sparkline. Zero external image requests.

## Shapes
- Border radius: 24px on frosted glass hero and feature cards, 16px on routine step rows and shelf cards, 9999px pill radius on AM/PM switchers, ingredient tags, and scenario chips, and 36px on the neutral desktop architectural mobile stage frame. (token: `full`)

## Components
- Responsive Shell & Desktop Architectural Showcase Stage (CSS media query breakpoint at 641px: full-bleed single-column flex app on mobile; centered max-w-[1120px] grid/flex studio stage on desktop that fits cleanly inside 1440x900 without awkward page scroll.)
- Mobile Sticky Top Bar & AM/PM Ritual Hero Card (Sticky frosted top header (56px height) followed by a full-width rounded-[24px] frosted glass hero card with rose-clay sunrise tint in AM and eucalyptus twilight tint in PM.)
- Live Active-Ingredient Compatibility Banner (Full-width interactive frosted callout card positioned between the hero card and the step checklist.)
- Interactive AM/PM Routine Checklist & Add-Step Sheet (Vertical stack of 16px-rounded frosted cards with >= 44px touch targets and generous breathing room; bottom sheet anchors to the bottom of the mobile shell with translucent backdrop.)
- Fixed 4-Tab Frosted Bottom Navigation Bar (Floating/pinned translucent frosted glass bar with 4 equal columns, >= 44px height tap zones, active rose-clay/eucalyptus pill highlight, and concise 1-word labels.)
- Active Pair Compatibility Evaluator (Top verdict glass card with two side-by-side active selector pills connected by a status emblem, followed by a wrapped 2-row grid of selectable active chips.)

## Do's and Don'ts
- Don't: Do not include any backend code, API calls, external network requests, or CDN links for fonts, scripts, or images.
- Don't: Do not display any calendar dates, months, days of the week, or years anywhere in the UI, sample data, charts, or shelf items (use strictly relative labels such as '3 weeks left', '6M PAO', 'Session 1–7', 'Morning', 'Evening').
- Don't: Do not use any real skincare, cosmetics, retail, or consumer tech brand names or logos — keep all brands and formulas 100% fictional.
- Don't: Do not draw recognizable commercial smartphone hardware silhouettes such as screen notches, camera cutouts, carrier status bars, or physical side buttons around the desktop showcase stage — use a neutral architectural frosted glass frame on desktop and full edge-to-edge layout on mobile (<= 640px).
- Don't: Do not allow any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not hide elements with clip-path or opacity 0 waiting on IntersectionObserver triggers; keep all initial content visible immediately on load.
- Don't: Do not emit source maps in production (build.sourcemap must be false) and keep Vite base set to './'.
- Don't: Do not mention VibeFather (except an optional subtle [CREDIT] link) or any third-party template platform anywhere in the site.

## Motion
- Spring-eased sliding indicator inside the AM/PM routine segmented control and active bottom-bar pill (240ms cubic-bezier(0.22, 1, 0.36, 1)).
- Checklist completion animates an SVG checkmark stroke draw with subtle scale-down tactile press detent (scale 0.985) and optional soft Web Audio droplet chime.
- Smooth SVG stroke-dashoffset sweep on the UV reapplication countdown dial and routine completion ring.
- Slide-up frosted bottom sheets with soft alabaster backdrop fade for adding steps, adding shelf bottles, and logging barrier check-ins.
- Respect prefers-reduced-motion by replacing spring and stroke transitions with immediate crisp opacity/state swaps.

## Imagery
100% code-drawn botanical SVG and CSS craft: luminous ambient daylight gradient mesh (soft rose-clay and eucalyptus watercolor-like radial blurs), bespoke minimalist SVG apothecary bottle silhouettes (amber dropper, porcelain pump, SPF tube, botanical mist, glass balm jar), precision SVG UV countdown dial, and dual-curve SVG hydration/barrier sparkline. Zero external image requests.

## Tone
Calm, apothecary-modern, reassuring, precise, and softly tactile — crisp clinical clarity wrapped in sunlit botanical warmth.

---
— Prompt by VibeFather · https://vibefather.ai/t/skincare-routine-uv-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
