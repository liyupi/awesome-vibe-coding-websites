---
name: "Camping & Glamping Campsite Mini-App"
rounded: "full"
colors:
  sunlit_field_parchment: "#F5EFE4"
  warm_cream_cardstock: "#FCF9F3"
  deep_spruce_ink: "#172B22"
  woodland_moss_slate: "#55685C"
  evergreen_pine: "#1F5A42"
  campfire_terracotta: "#C85A32"
  creek_slate_blue: "#3D6E7B"
  starlight_brass: "#B8862D"
typography:
  editorial_headings_pitch_names_and_pass_title: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_navigation_tabs_and_filter_pills: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  coordinates_nightly_rates_bortle_ratings_and_gate_pin: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px editorial spacing inside the 390px mobile shell: 16px side margins, 12px vertical rhythm between cards, 16px internal card padding, >=44px tap targets on all map pins, filter chips, steppers, and bottom tabs. On desktop (>640px), spacious 48px viewport margin framing a balanced 420px editorial rail and 390px architectural mobile viewport shell separated by 56px."
radius: "16px on warm cardstock cards, 12px on inner editorial illustrations and gear tiles, 9999px on zone filter chips and pass badges, 24px top corners on the slide-up booking summary drawer, and 34px clean architectural outer radius on the desktop mobile showcase container."
---

# Camping & Glamping Campsite Mini-App — Design System

## Overview
Build [BRAND], a mobile-first forest glamping dome, riverside pitch, and campfire gear rental booking mini-app located in [VALLEY_REGION] at [ELEVATION]. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a refined framed interactive mobile showcase paired with a synchronized field-guide overview rail. Core experiences include an interactive vector campsite meadow SVG map separating lakeside pitches, pine groves, and geodesic domes, campfire and stargazing gear bundle add-ons (Grill Kit, Telescope, Firewood), a dark-sky stargazing weather forecast, slide-up trip checkout, and a digital perforated gate check-in pass persisted in localStorage.

- Audience: Weekend campers, stargazers, couples booking boutique glamping domes, and independent campground hosts offering curated gear rentals.
- Tone: Warm, tactile, grounded, editorial field-guide clarity with serene woodland craft and zero loud promotional clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Field Parchment** `#F5EFE4` — Primary warm-paper background inside the mobile shell and editorial stage accents
- **Warm Cream Cardstock** `#FCF9F3` — Elevated pitch cards, gear bundle tiles, and perforated booking pass paper
- **Deep Spruce Ink** `#172B22` — Editorial serif headings, map contours, primary copy, and high-contrast borders
- **Woodland Moss Slate** `#55685C` — Secondary captions, elevation metadata, inactive tabs, and subtle cartographic labels
- **Evergreen Pine** `#1F5A42` — Primary CTA buttons, active tab indicators, pine grove pins, and selected pitch rings
- **Campfire Terracotta** `#C85A32` — Featured glamping dome accents, campfire gear badges, and warm highlight pills
- **Creek Slate Blue** `#3D6E7B` — Winding river channel on the vector meadow map and lakeside pitch badges
- **Starlight Brass** `#B8862D` — Bortle dark-sky clarity badges, twilight elevation curve, and gate pass verification stamp

## Typography
- **Editorial headings, pitch names, and pass title** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, navigation tabs, and filter pills** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Coordinates, nightly rates, Bortle ratings, and gate PIN** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px editorial spacing inside the 390px mobile shell: 16px side margins, 12px vertical rhythm between cards, 16px internal card padding, >=44px tap targets on all map pins, filter chips, steppers, and bottom tabs. On desktop (>640px), spacious 48px viewport margin framing a balanced 420px editorial rail and 390px architectural mobile viewport shell separated by 56px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn editorial field-guide vector art with zero external image requests. The centerpiece interactive SVG meadow map illustrates layered contour lines, a meandering Creek Slate river, stylized pine tree clusters, wooden footbridge, compass rose, and clickable Lakeside/Pine/Dome pitch markers. Every pitch type (geodesic dome, riverside canvas bell tent, forest clearing) and every gear bundle (Cast-Iron Grill Kit, Brass Telescope, Seasoned Oak Firewood, Wool Blanket Pack, Camp Coffee Set, Solar Lantern Trio) has a bespoke two-tone line-art SVG illustration. The Sky Forecast uses a custom SVG twilight horizon dome and starfield chart, and the Booking Pass renders a crisp deterministic vector QR code.

## Shapes
- Border radius: 16px on warm cardstock cards, 12px on inner editorial illustrations and gear tiles, 9999px on zone filter chips and pass badges, 24px top corners on the slide-up booking summary drawer, and 34px clean architectural outer radius on the desktop mobile showcase container. (token: `full`)

## Components
- Responsive Shell & Desktop Field-Guide Showcase (Mobile <=640px: full-viewport flex column with sticky 58px editorial header, scrollable content body, floating stay total bar, and fixed 68px bottom tab bar. Desktop >640px: centered max-w-[1040px] min-h-screen two-column stage fitting 1440x900 with zero overflow.)
- Mini-App Editorial Top Bar & Stay Parameters Strip (Sticky warm-cream header (bg-[#FCF9F3]/92 backdrop-blur-md border-b border-[#DFD5C3]) at 58px height; stay bar sits cleanly in a 16px-inset pill strip.)
- Interactive Vector Campsite Meadow Map & Pitch Selector (#/map) (Full-width rounded-2xl framed vector map with floating map legend pill ('Lakeside · Pine · Dome') and pan-free 100% responsive viewBox; Featured Pitch card sits immediately below with zero vertical waste.)
- Campfire & Stargazing Gear Bundle Add-Ons (#/gear) (Single-column rich horizontal cards (icon art left, copy middle, vertical stepper right) with crisp 1px parchment rules and sticky floating Trip Total bar when any pitch + gear is active.)
- Stargazing Weather & Dark-Sky Forecast View (#/sky) (Hero dark-spruce celestial card (#172B22 surface with warm cream + brass stars for striking editorial contrast) followed by warm-cream metric tiles and host advisory card.)
- Slide-Up Reservation Drawer & Digital Gate Booking Pass (#/pass) (Centered tactile field-ticket card with dashed perforation divider separating stay summary top from QR code and gate PIN bottom.)

## Do's and Don'ts
- Don't: Do not include any backend, external APIs, analytics, CDN scripts, Google Fonts links, or remote image URLs — every font, icon, and illustration must be bundled locally.
- Don't: Do not mention any real camping marketplaces, national park trademarks, outdoor gear brands, or third-party super-app chrome; keep every brand, creek, pitch, and host 100% fictional.
- Don't: Do not render a commercial smartphone hardware bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase frame; keep the desktop container a minimalist architectural viewport shell, and render completely edge-to-edge with zero outer frame at viewports <=640px.
- Don't: Do not display any calendar years, calendar dates, or copyright years anywhere in the UI (use relative labels like 2 Nights, Tonight, Dusk 19:45, Bortle Class 2).
- Don't: Do not allow horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do not output source maps or unbundled external files in dist/.
- Don't: Do not mention VibeFather inside the app content other than the optional [CREDIT] variable.

## Motion
- Selecting a meadow map pin smoothly expands a subtle concentric ring ripple around the pin in 240ms and cross-fades the pitch detail card below.
- Bottom navigation active indicator glides smoothly across the 4 tabs in 220ms cubic-bezier(0.22, 1, 0.36, 1).
- Stargazing twilight scrub tabs smoothly animate the SVG celestial arc sun/moon marker and cloud-cover telemetry curve in 300ms.
- Slide-up Trip Summary & Confirm Booking drawer rises in 260ms ease-out with subtle warm scrim backdrop.
- Confirming a booking plays a crisp stamped verification seal animation on the Digital Gate Pass (gracefully instant under prefers-reduced-motion).

## Imagery
100% code-drawn editorial field-guide vector art with zero external image requests. The centerpiece interactive SVG meadow map illustrates layered contour lines, a meandering Creek Slate river, stylized pine tree clusters, wooden footbridge, compass rose, and clickable Lakeside/Pine/Dome pitch markers. Every pitch type (geodesic dome, riverside canvas bell tent, forest clearing) and every gear bundle (Cast-Iron Grill Kit, Brass Telescope, Seasoned Oak Firewood, Wool Blanket Pack, Camp Coffee Set, Solar Lantern Trio) has a bespoke two-tone line-art SVG illustration. The Sky Forecast uses a custom SVG twilight horizon dome and starfield chart, and the Booking Pass renders a crisp deterministic vector QR code.

## Tone
Warm, tactile, grounded, editorial field-guide clarity with serene woodland craft and zero loud promotional clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/camping-glamping-campsite-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
