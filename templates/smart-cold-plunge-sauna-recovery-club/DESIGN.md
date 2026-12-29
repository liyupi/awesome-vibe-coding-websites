---
name: "Smart Cold Plunge Sauna Recovery Club"
rounded: "full"
colors:
  birch_mist: "#F5F2EC"
  mineral_linen: "#EAE4D8"
  deep_slate: "#1E292B"
  roasted_cedar: "#9C5B34"
  glacial_teal: "#1C6E73"
  eucalyptus_sage: "#4E6E62"
  stone_hairline: "#D4CCBE"
  weathered_ash: "#525E5D"
typography:
  editorial_display_headlines_and_chamber_titles: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_protocol_instructions_schedules_and_controls: { family: "DM Sans", weights: [400, 500, 600, 700] }
  chamber_temperatures_live_countdowns_and_session_time_slots: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Generous architectural Nordic breathing room: 80px–112px vertical section rhythm on desktop (56px–72px on mobile), `max-w-[1200px] mx-auto px-5 sm:px-8` container, crisp 1px `#D4CCBE` framing lines, and balanced 24px–32px card padding."
radius: "Soft organic architectural corners: `20px` (`rounded-2xl`) hero visual vessel and protocol workbench, `14px` (`rounded-xl`) chamber and membership cards, `9999px` (`rounded-full`) filter chips and primary pill CTAs."
---

# Smart Cold Plunge Sauna Recovery Club — Design System

## Overview
Build a serene Nordic Spa contrast-therapy recovery club and urban bathhouse website for [BRAND] in [CITY]. Anchor the experience with a procedural Canvas + architectural SVG thermal steam and plunge-water hero, an interactive Hot-Sauna / Cold-Plunge Protocol Timer with synchronized physiological guidance and optional Web Audio transition chime, a filterable daily session booking timetable with localStorage reservation persistence, crisp procedural chamber illustrations, and a clear membership tier comparison. Use zero external image URLs.

- Audience: Urban athletes, endurance runners, stressed founders, and wellness seekers looking for structured hot-sauna and cold-plunge contrast therapy with transparent session scheduling and calm architectural craft.
- Tone: Calm, grounded, sensory, and restorative — written with architectural restraint and physiological clarity rather than wellness clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Birch Mist** `#F5F2EC` — Primary warm limestone editorial background canvas
- **Mineral Linen** `#EAE4D8` — Recessed schedule containers, chamber feature cards, and physiological guide surfaces
- **Deep Slate** `#1E292B` — Primary architectural ink, high-contrast headings, and dark sauna-atmosphere feature band
- **Roasted Cedar** `#9C5B34` — Warm aromatic timber accent representing dry sauna heat, active heat phase timer ring, and warm primary highlights
- **Glacial Teal** `#1C6E73` — Cool mineral plunge accent representing cold immersion, plunge phase timer ring, interactive booking states, and ripple artwork
- **Eucalyptus Sage** `#4E6E62` — Rest and breathwork phase accent, live seat availability indicators, and botanical linework
- **Stone Hairline** `#D4CCBE` — Refined 1px architectural borders and timetable dividers
- **Weathered Ash** `#525E5D` — Secondary body copy, session notes, and schedule captions (WCAG AA contrast on #F5F2EC)

## Typography
- **Editorial display headlines and chamber titles** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Body copy, protocol instructions, schedules, and controls** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Chamber temperatures, live countdowns, and session time slots** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous architectural Nordic breathing room: 80px–112px vertical section rhythm on desktop (56px–72px on mobile), `max-w-[1200px] mx-auto px-5 sm:px-8` container, crisp 1px `#D4CCBE` framing lines, and balanced 24px–32px card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external image URLs. Every visual anchor is crafted procedurally in code: a luminous hero HTML Canvas + layered architectural SVG bathhouse cross-section showing vertical cedar slats, warm basalt stone steam, and concentric glacial plunge ripples; bespoke procedural architectural and botanical SVG compositions for all four thermal chambers; and minimal geometric emblem marks.

## Shapes
- Border radius: Soft organic architectural corners: `20px` (`rounded-2xl`) hero visual vessel and protocol workbench, `14px` (`rounded-xl`) chamber and membership cards, `9999px` (`rounded-full`) filter chips and primary pill CTAs. (token: `full`)

## Components
- Sticky Minimal Navigation & Atmospheric Thermal Hero (12-column desktop split (`lg:grid-cols-12 gap-10 items-center`) transitioning cleanly to stacked editorial header above full-width `aspect-[4/3]` procedural visual frame on 390px mobile.)
- Interactive Contrast-Therapy Protocol Timer & Physiological Guide (Dark architectural card (`bg-[#1E292B] text-[#F5F2EC] rounded-2xl p-6 sm:p-10`) split into 6/6 columns on desktop and cleanly stacked on mobile with zero cramped text.)
- Thermal Chambers & Architectural Materials Showcase (2-column grid on tablet/desktop (`md:grid-cols-2 gap-6`), 1-column stack on mobile 390px.)
- Live Weekly Session Booking Timetable & Reservation Drawer (Clean editorial schedule table (`divide-y divide-[#D4CCBE]`) transitioning into tidy stacked session cards on mobile 390px with large tappable Reserve pills.)
- Membership Tier Comparison & Club Etiquette FAQ (3-column pricing grid (`lg:grid-cols-3 gap-6`) with middle recommended tier elevated slightly; 12-column editorial FAQ split (`lg:col-span-4` intro + `lg:col-span-8` accordion).)
- Architectural Club Footer (4-column responsive desktop footer collapsing gracefully into a clean stacked layout on mobile 390px.)

## Do's and Don'ts
- Don't: Never reference external image URLs, stock photography sites, hotlinked media, or third-party booking widgets.
- Don't: Never include real bathhouse, hotel, wellness, or wearable hardware brand names or trademarks anywhere in copy or code.
- Don't: Never include calendar years or specific calendar dates anywhere in schedules, headers, or footers; use recurring weekdays (Mon–Sun).
- Don't: Never autoplay Web Audio chimes before an explicit user gesture; keep sound optional with an immediately visible mute/unmute control.
- Don't: Never use bare relative links like href='./' or href='/'; use hash section anchors (#protocol, #schedule) or ./index.html.
- Don't: Never load external fonts or CDN scripts; self-host all Fontsource fonts and build with build.sourcemap: false.
- Don't: Never hide sections with opacity:0 or clip-path IntersectionObserver traps; ensure every section is visible by default at 1440x900 and 390x844 with zero horizontal overflow.
- Don't: Never mention VibeFather inside site copy except the optional subtle [CREDIT] footer link, and never mention any competing platform.

## Motion
- Gentle continuous 60fps HTML Canvas steam wisps and concentric glacial water ripples inside the hero architectural frame (pauses cleanly into a serene static frame under prefers-reduced-motion).
- Smooth SVG radial progress stroke interpolation and color shift (`#9C5B34` Cedar -> `#1C6E73` Glacial Teal -> `#4E6E62` Eucalyptus Sage) across contrast protocol phases.
- Calm rhythmic breathing pacer orb expanding on 4s inhale, holding 4s, and contracting on 6s exhale during active timer sessions.
- 220ms cubic-bezier(0.22, 1, 0.36, 1) slide-over booking drawer and smooth accordion disclosure transitions.

## Imagery
Zero external image URLs. Every visual anchor is crafted procedurally in code: a luminous hero HTML Canvas + layered architectural SVG bathhouse cross-section showing vertical cedar slats, warm basalt stone steam, and concentric glacial plunge ripples; bespoke procedural architectural and botanical SVG compositions for all four thermal chambers; and minimal geometric emblem marks.

## Tone
Calm, grounded, sensory, and restorative — written with architectural restraint and physiological clarity rather than wellness clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/smart-cold-plunge-sauna-recovery-club · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
