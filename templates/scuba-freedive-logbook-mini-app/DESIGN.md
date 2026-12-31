---
name: "Scuba & Freedive Logbook Mini-App"
rounded: "full"
colors:
  abyssal_trench: "#050C14"
  benthic_slate: "#0A1624"
  pelagic_surface: "#102236"
  surface_mist: "#E8F4FA"
  current_slate: "#8BA9BF"
  bioluminescent_cyan: "#22D3EE"
  thermocline_amber: "#F59E0B"
  kelp_emerald: "#34D399"
  reef_coral: "#FB7185"
typography:
  display_headings_section_titles_dive_site_names_and_brand_wordmark: { family: "Space Grotesk", weights: [500, 600, 700] }
  primary_ui_copy_navigation_labels_field_notes_and_modal_form_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  depth_readings_bar_psi_pressure_sac_l_min_timestamps_coordinates_and_dive_serial_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px base rhythm; mobile viewport uses 16px horizontal padding and 80px bottom safe-area clearance above the fixed 64px tab bar; tablet and desktop use a persistent 232px left navigation rail (76px icon-collapsed at 768px–1023px) and 24px–32px workspace padding with 16px–20px grid gaps and max-w-[1360px] fluid interior alignment."
radius: "Precision instrument geometry: 16px cards and telemetry frames, 12px inner metric tiles and buttons, 9999px segmented pills and status chips, 20px top corners on mobile slide-up bottom sheets."
---

# Scuba & Freedive Logbook Mini-App — Design System

## Overview
[BRAND] is an instrument-grade, dark-cinematic scuba and freediving logbook, depth-profile telemetry studio, and reef species tracker built as a true responsive mobile-first web app. It runs full-bleed across mobile, tablet, and desktop viewports with zero fake phone frames, pairing an interactive multi-axis SVG dive profile scrubber (depth, water temperature, and tank pressure) with SAC/RMV and ballast engineering calculators, an interactive bathymetric reef map, illustrated SVG marine wildlife sighting badges, tactile buddy certification stamps, and local JSON/CSV logbook export backed by localStorage.

- Audience: Recreational scuba divers, apnea freedivers, dive guides, marine naturalists, and product builders looking for a tactile, dark-mode mobile telemetry web application.
- Tone: Instrument-grade nautical precision meets serene abyssal calm — crisp tabular telemetry, evocative marine field notes, understated tactile feedback, zero marketing hype, and zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Abyssal Trench** `#050C14` — Primary full-bleed viewport background and deep telemetry chart backdrop
- **Benthic Slate** `#0A1624` — Adaptive left navigation rail, mobile bottom tab bar, and header surface
- **Pelagic Surface** `#102236` — Elevated cards, calculator panels, chart container, and bottom sheets with subtle 1px rgba(148,210,235,0.14) borders
- **Surface Mist** `#E8F4FA` — Primary high-contrast headings, active values, and body text
- **Current Slate** `#8BA9BF` — Secondary labels, chart axis ticks, unit hints, and inactive tab icons
- **Bioluminescent Cyan** `#22D3EE` — Primary interactive accent, SVG depth profile curve, scrubber crosshair, and active nav indicator
- **Thermocline Amber** `#F59E0B` — Water temperature telemetry trace, safety-stop ceiling halo, and SAC efficiency gauge
- **Kelp Emerald** `#34D399` — Tank pressure curve, verified buddy endorsement stamp ink, and optimal visibility badges
- **Reef Coral** `#FB7185` — Reserve tank threshold (50 bar), fast-ascent warning segment, Nitrox MOD warning zone, and rare pelagic badges

## Typography
- **Display headings, section titles, dive site names, and brand wordmark** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Primary UI copy, navigation labels, field notes, and modal form labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Depth readings, bar/psi pressure, SAC L/min, timestamps, coordinates, and dive serial numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px base rhythm; mobile viewport uses 16px horizontal padding and 80px bottom safe-area clearance above the fixed 64px tab bar; tablet and desktop use a persistent 232px left navigation rail (76px icon-collapsed at 768px–1023px) and 24px–32px workspace padding with 16px–20px grid gaps and max-w-[1360px] fluid interior alignment.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp, high-craft procedural SVG art and data visualizations rendered inline in code — no external photographs, no stock hotlinks, no emoji icons. Includes the multi-axis depth/temperature/pressure telemetry graph with depth-zone bands, interactive bathymetric reef contour map with depth isolines and current vectors, 12 custom multi-layered marine wildlife species emblem illustrations, circular inked buddy certification stamp SVGs, SVG circular gauges in the SAC/ballast workbench, and a custom geometric pelagic wave crest icon.

## Shapes
- Border radius: Precision instrument geometry: 16px cards and telemetry frames, 12px inner metric tiles and buttons, 9999px segmented pills and status chips, 20px top corners on mobile slide-up bottom sheets. (token: `full`)

## Components
- Adaptive Mobile-First Navigation Shell & Command Header (Mobile (<768px): sticky 56px top bar (`bg-[#0A1624]/92 backdrop-blur-md border-b border-cyan-300/15`) showing brand crest, unit switch, audio toggle, and compact `+ Log` pill; fixed 64px bottom tab bar with 5 evenly spaced icons + crisp labels (>=44px tap targets, glowing `#22D3EE` top indicator bar on active tab). Tablet (768px–1023px): 76px left icon rail + top workspace bar. Desktop (>=1024px): fixed 232px left navigation rail (`bg-[#0A1624] border-r border-cyan-300/10`) housing brand crest, diver telemetry badge (`[DIVER_NAME]`, `[CERT_LEVEL]`, cumulative dives and bottom hours), 5 navigation buttons with active cyan left bar, unit switcher, audio toggle, and full-width `+ Log Dive` CTA; main fluid content column occupies 100% of remaining viewport width with zero horizontal overflow.)
- Hero Multi-Axis Dive Profile Telemetry Scrubber (Contained in a `bg-[#102236]/90 border border-cyan-300/15 rounded-2xl p-4 sm:p-6` telemetry frame spanning the full hero width above the fold. Top row: active dive title, serial badge (`#048`), mode chip, visibility/current chips, and `Play Replay` button. Middle: responsive SVG viewport with left Depth axis (`0m` top to max depth bottom), right Gas/Temp axis, interactive pointer hit overlay, and floating cursor readout pill. Bottom: synchronized 4-column (`grid-cols-2 lg:grid-cols-4`) telemetry readout tiles + range scrubber slider + layer toggle pills.)
- Dive Logbook Master-Detail Feed, Buddy Endorsement Stamp & Quick-Log Sheet (Mobile: stacked single-column cards with generous 16px gaps and full-width bottom sheet (`max-h-[88vh] overflow-y-auto rounded-t-2xl`). Desktop (`>=1024px`): balanced 12-column master-detail split (`gap-6`) where the Logbook Feed scrolls cleanly alongside the Dive Detail Inspector and Buddy Stamp module.)
- Interactive Bathymetric Reef Chart & Site Inspector (Mobile: filter chip scroll strip above the full-width `aspect-[4/3]` SVG bathymetric map, followed by the selected Site Detail Card. Desktop (`>=1024px`): 12-column split with 8 columns dedicated to the spacious interactive bathymetric chart canvas and 4 columns to the Site Detail & Cross-Section Inspector panel.)
- Diving Engineering Workbench (SAC / Ballast / Nitrox) (Mobile: clean 3-tab segmented switcher (`SAC / Air`, `Ballast`, `Nitrox MOD`) showing one full-width calculator card at a time to keep thumb ergonomics effortless. Tablet/Desktop (`>=1024px`): spacious 2-column engineering workbench (SAC + Ballast side-by-side in top row, full-width Nitrox MOD & Depth-Envelope bar below) with crisp `JetBrains Mono` readouts and SVG gauges.)
- Illustrated SVG Marine Species Badges & Sighting Tracker (Mobile: 2-column responsive badge grid (`grid-cols-2 gap-3`) under the radial progress summary banner. Tablet/Desktop: 3-to-4-column grid (`sm:grid-cols-3 xl:grid-cols-4 gap-4`) with a sticky or docked detail drawer when inspecting a species.)

## Do's and Don'ts
- Don't: Never wrap the app inside a fake smartphone bezel, notched device mockup, or simulated mobile status bar — render a genuine responsive full-bleed mobile, tablet, and desktop web app.
- Don't: Never display hardcoded calendar years (such as 2024, 2025, 2026, or 2027) or calendar dates anywhere in the UI, seed dives, charts, buddy stamps, or exports; use dive serial numbers (#048), tide/session tags, and durations instead.
- Don't: Never mention or depict real scuba gear brands, dive computer makers, or real diving certification agencies (no PADI, SSI, Garmin, Shearwater, Suunto, Scubapro, Mares, Cressi, or Apple logos).
- Don't: Never use external CDN scripts, Google Fonts links, stock photo hotlinks, backend APIs, or external .mp3/.wav audio files.
- Don't: Never ship source maps in dist/ (`build.sourcemap: false`) or use root-absolute asset paths (always `base: './'` and hash routes `#/...`).
- Don't: Never hide major sections with clip-path or opacity:0 waiting on IntersectionObserver triggers; every view must be immediately visible and rich with pre-seeded data on first paint.
- Don't: Never allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never leave buttons, tabs, or exports unimplemented as dead stubs.

## Motion
- Smooth 60fps pointer/touch scrubbing on the SVG dive profile with instant crosshair snap and subtle spring easing (cubic-bezier(0.22, 1, 0.36, 1)) on active curve glow and tooltip positioning.
- Animated dive replay mode smoothly advancing the telemetry needle across the dive timeline while updating tabular depth, temperature, and tank pressure numbers without layout jitter (tabular-nums).
- Subtle abyssal surface caustic shimmer along the top band of the SVG dive chart and slow dashed current-flow chevrons on the bathymetric reef map, automatically paused under prefers-reduced-motion.
- Tactile press detents (active:scale-[0.97]) on bottom tab icons, filter pills, and species cards, plus a crisp rotational ink-press reveal animation when endorsing a buddy certification stamp.
- Slide-up spring transition for the mobile New Dive quick-log sheet and species detail drawer, converting cleanly into centered dialogs or side drawers on desktop.

## Imagery
100% crisp, high-craft procedural SVG art and data visualizations rendered inline in code — no external photographs, no stock hotlinks, no emoji icons. Includes the multi-axis depth/temperature/pressure telemetry graph with depth-zone bands, interactive bathymetric reef contour map with depth isolines and current vectors, 12 custom multi-layered marine wildlife species emblem illustrations, circular inked buddy certification stamp SVGs, SVG circular gauges in the SAC/ballast workbench, and a custom geometric pelagic wave crest icon.

## Tone
Instrument-grade nautical precision meets serene abyssal calm — crisp tabular telemetry, evocative marine field notes, understated tactile feedback, zero marketing hype, and zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/scuba-freedive-logbook-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
