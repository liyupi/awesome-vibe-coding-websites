---
name: "Spatial Glass Calendar Booking Widget"
rounded: "full"
colors:
  cool_daylight_studio_backdrop: "#F5F5F7"
  frosted_optical_glass_surface: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  cool_graphite_secondary: "#475569"
  refractive_cobalt_accent: "#2563EB"
  daylight_sky_refraction: "#38BDF8"
  iris_daylight_bloom: "#818CF8"
  confirmed_jade_signal: "#059669"
typography:
  session_title_month_name_confirmation_heading: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  host_metadata_calendar_grid_controls: { family: "Inter", weights: [400, 500, 600] }
  time_slots_utc_offsets_booking_token_tsx_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8). Standalone frosted-glass scheduling card constrained to max-w-[760px] w-full with three crisp glass panes separated by subtle 1px translucent hairline dividers on desktop, stacking cleanly vertically on <768px."
radius: "26px outer spatial glass card with specular inner ring, 14px inner date/slot buttons and confirmation slip tiles, 9999px duration pills and bottom-right corner chrome pill."
---

# Spatial Glass Calendar Booking Widget — Design System

## Overview
Build a museum-grade standalone UI component for [BRAND]: a refractive frosted-daylight spatial glass calendar booking widget featuring a host session sidebar with duration pills and live timezone switcher, tactile month day grid (month name + day numbers only, zero 4-digit years), spring-selectable time slots, and an in-card instant booked confirmation slip. Present ONLY this single centered component on a pure uniform cool-daylight studio backdrop (#F5F5F7) with zero headers, navigation bars, marketing copy, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Founders, independent studios, product teams, and frontend engineers building tactile scheduling flows and frosted-glass booking widgets.
- Tone: Luminous, calm optical clarity, precise tactile daylight glass.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cool Daylight Studio Backdrop** `#F5F5F7` — Flat uniform full-viewport studio stage canvas behind the centered glass card
- **Frosted Optical Glass Surface** `#FFFFFF` — Translucent glass card fill rendered at 76% opacity with backdrop-blur-2xl and crisp 1px white specular inner bevel
- **Deep Slate Ink** `#0F172A` — Primary headings, selected month title, active day numerals, and confirmation summary (high WCAG AA/AAA contrast)
- **Cool Graphite Secondary** `#475569` — Host role, weekday labels, duration captions, and unselected slot labels
- **Refractive Cobalt Accent** `#2563EB` — Active selected calendar date pill, active time slot ring, and primary Confirm CTA button
- **Daylight Sky Refraction** `#38BDF8` — Localized soft optical refraction bloom behind the glass card and hover highlights
- **Iris Daylight Bloom** `#818CF8` — Secondary localized optical bloom behind the glass card creating authentic frosted chromatic depth
- **Confirmed Jade Signal** `#059669` — Available status beacon, booked confirmation checkmark ring, and token copied badge

## Typography
- **Session Title, Month Name & Confirmation Heading** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Host Metadata, Calendar Grid & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Time Slots, UTC Offsets, Booking Token & TSX Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8). Standalone frosted-glass scheduling card constrained to max-w-[760px] w-full with three crisp glass panes separated by subtle 1px translucent hairline dividers on desktop, stacking cleanly vertically on <768px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn optical visuals: layered CSS frosted glass refraction over localized soft radial light orbs, bespoke geometric SVG host emblem, and Lucide icons. Zero external images or device bezels.

## Shapes
- Border radius: 26px outer spatial glass card with specular inner ring, 14px inner date/slot buttons and confirmation slip tiles, 9999px duration pills and bottom-right corner chrome pill. (token: `full`)

## Components
- Pure Studio Stage Canvas (Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#F5F5F7] p-4 sm:p-8 overflow-x-hidden). Inside the centered component root wrapper (data-vf-component-root, relative max-w-[760px] w-full), subtle localized ambient daylight orbs (#38BDF8/22, #818CF8/18, #FB923C/14, blur-3xl) sit strictly behind the card footprint so outer canvas margins remain pure uniform #F5F5F7.)
- Left Column: Host Summary, Duration & Timezone (220px left column on desktop (md:w-[225px] shrink-0 p-5 border-b md:border-b-0 md:border-r border-slate-900/10), full-width compact stacked header block on 390px mobile.)
- Center Column: Tactile Month Day Picker (Flexible center pane (flex-1 p-5 border-b md:border-b-0 md:border-r border-slate-900/10) with an evenly spaced 7-column grid (gap-1.5) where every selectable day cell maintains at least 36px x 36px tap area.)
- Right Column: Spring Time Slots & Instant Confirm (205px right column on desktop (md:w-[215px] shrink-0 p-5 flex flex-col justify-between gap-3), transitioning smoothly on 390px mobile to a neat 2-column grid of slot pills above the full-width Confirm button.)
- In-Card Booked Confirmation Slip State (Centered single-column confirmation ticket inside the same max-w-[760px] glass card shell with balanced vertical breathing room (p-6 sm:p-8) and crisp specular inner tile borders.)
- Corner Stage Chrome & TSX Code Drawer (Fixed bottom-4 right-4 z-50 outer wrapper with data-vf-stage-chrome. Compact frosted white pill with hairline border; Code drawer opens cleanly above the pill (max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh]).)

## Do's and Don'ts
- Don't: Do NOT render any page header, top navigation bar, marketing hero copy, or page footer outside the centered spatial glass booking card.
- Don't: Do NOT omit data-vf-stage-chrome on the outer wrapper of the bottom-right floating controls pill and TSX code drawer.
- Don't: Do NOT display any four-digit calendar year anywhere in the month header, selected date label, confirmation slip, or code comments.
- Don't: Do NOT use any real scheduling, video conferencing, or hardware brand names, logos, or colored traffic-light window controls anywhere in copy or UI.
- Don't: Do NOT let ambient glass blur glows bleed to the edges of the viewport; keep the outer viewport studio backdrop pure uniform #F5F5F7.
- Don't: Do NOT make external network requests, submit forms to real APIs, load CDN fonts/scripts, or emit source maps in dist/.

## Motion
- Tactile spring day selection (220ms cubic-bezier(0.22, 1.2, 0.36, 1)) moving the luminous cobalt pill highlight smoothly as dates are clicked
- Staggered subtle cascade (30ms per slot) when switching dates or timezones so refreshed time slots settle smoothly without layout shift
- Spring pill detent on duration switcher (15m / 30m / 45m) and time slot active confirmation button reveal
- Smooth in-card crossfade & vertical settle (280ms) transitioning from the 3-column booking picker to the frosted Booked Confirmation Slip and back via Reschedule
- Full prefers-reduced-motion compliance keeping every date, timezone, duration, and booking state crisp and instant

## Imagery
100% code-drawn optical visuals: layered CSS frosted glass refraction over localized soft radial light orbs, bespoke geometric SVG host emblem, and Lucide icons. Zero external images or device bezels.

## Tone
Luminous, calm optical clarity, precise tactile daylight glass.

---
— Prompt by VibeFather · https://vibefather.ai/t/spatial-glass-calendar-booking-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
