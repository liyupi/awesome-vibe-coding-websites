---
name: "Dark-Sky Observatory Lodge Website"
rounded: "none"
colors:
  patagonian_obsidian: "#090C11"
  charred_larch_slate: "#121721"
  volcanic_basalt_line: "#242D3D"
  hearth_ember_amber: "#D89B48"
  andean_twilight_cobalt: "#2D5E9E"
  lime_plaster_parchment: "#EFE9DE"
  glacial_mist_silver: "#9AA6B8"
  dark_adapted_crimson: "#B84A39"
typography:
  display_editorial_headings: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  body_copy_interface_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  astronomical_telemetry_coordinates_rates: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Generous architectural rhythm on a 12-column max-w-[1320px] grid with 24px mobile / 48px desktop horizontal gutters, 96px to 136px vertical breathing room between major narrative bands, and tight 16px–24px internal card padding anchored by 1px Volcanic Basalt Line (#242D3D) dividers."
radius: "Architectural restraint: 2px sharp corners on editorial photographs and blueprint frames, 6px subtle radius on interactive panels and suite cards, and full pill (9999px) only on compact live telemetry badges and sound/night-vision toggles."
---

# Dark-Sky Observatory Lodge Website — Design System

## Overview
A museum-grade editorial hospitality website for [BRAND], a private eight-pavilion Patagonian Bortle-1 dark-sky observatory lodge and wilderness architectural sanctuary perched at [LOCATION]. Combining four cohesive full-bleed architectural photographs with genuinely functional astronomy tools — a live Canvas/SVG Bortle-1 sky clarity and star-magnitude simulator, a four-season Southern Hemisphere celestial expedition calendar, interactive pavilion floorplan blueprints, a zero-backend stay and private dome reservation configurator with printable dossier export, an astronomer red-shift night-vision toggle, and optional synthesized Web Audio nocturnal chimes — the site turns a boutique hospitality showcase into an atmospheric interactive observatory experience.

- Audience: Discerning astrotourism travelers, amateur astronomers, architecture and wilderness hospitality collectors, private expedition planners, and boutique resort developers seeking a bespoke digital flagship.
- Tone: Architectural monograph meets field observatory logbook: restrained, sensory, scientifically literate, warm around the hearth, never breathless or filled with generic resort clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Patagonian Obsidian** `#090C11` — Primary nocturnal page background and deep-sky canvas base
- **Charred Larch Slate** `#121721` — Elevated architectural cards, observatory console panels, modal sheets, and sticky navigation surface
- **Volcanic Basalt Line** `#242D3D` — 1px architectural grid hairlines, divider rules, subtle card borders, and inactive telemetry tracks
- **Hearth Ember Amber** `#D89B48` — 2200K dark-adapted interior warmth, primary CTA fills, active Bortle dial arc, and brass optical highlights
- **Andean Twilight Cobalt** `#2D5E9E` — High-altitude Patagonian blue-hour accent, galactic altitude curve fills, zenith atmosphere wash, and secondary status indicators
- **Lime Plaster Parchment** `#EFE9DE` — Primary display headlines, high-contrast body text on obsidian (>14:1 contrast), and luminous dawn suite accent framing
- **Glacial Mist Silver** `#9AA6B8` — Secondary editorial copy, tabular astronomical captions, and metadata labels (>6.8:1 contrast on obsidian)
- **Dark-Adapted Crimson** `#B84A39` — Optional 650nm astronomer night-vision mode accent, live dome shutter indicators, and dimmed telemetry badges

## Typography
- **Display & Editorial Headings** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Body Copy & Interface Controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Astronomical Telemetry, Coordinates & Rates** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous architectural rhythm on a 12-column max-w-[1320px] grid with 24px mobile / 48px desktop horizontal gutters, 96px to 136px vertical breathing room between major narrative bands, and tight 16px–24px internal card padding anchored by 1px Volcanic Basalt Line (#242D3D) dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Four cohesive, medium-format architectural photographs sharing charred Patagonian larch, dark volcanic basalt, warm 2200K hearth amber, and high-altitude Andean dusk-to-dawn light. Photographs are displayed cleanly at full 16:9 or 16:10 proportions with minimal gradient scrims where text sits over dark regions, paired with crisp hairline architectural SVG floorplans and a generative nocturnal starfield Canvas.

## Shapes
- Border radius: Architectural restraint: 2px sharp corners on editorial photographs and blueprint frames, 6px subtle radius on interactive panels and suite cards, and full pill (9999px) only on compact live telemetry badges and sound/night-vision toggles. (token: `none`)

## Components
- Sticky Architectural Navbar & Nocturnal Controls (Fixed top 72px header transitioning from transparent obsidian scrim at scroll y=0 to frosted Charred Larch Slate (#121721/90 backdrop-blur-md) with a 1px bottom Volcanic Basalt Line (#242D3D) border on scroll. Mobile (< 1024px) displays brand mark, sound toggle, and a clean menu button opening a full-width slide-down architectural drawer with >= 44px touch targets.)
- Full-Bleed Nocturnal Pavilion Hero (Full-bleed min-h-[760px] h-[100svh] max-h-[1040px] relative container with object-cover photograph, delicate procedural StarfieldCanvas shimmer along the upper sky quadrant, asymmetric dark obsidian-to-transparent gradient scrim on the left/bottom plus faint Andean Twilight Cobalt (#2D5E9E/20) upper horizon wash so typography maintains >12:1 legibility while keeping the observatory dome and Milky Way core completely unobstructed.)
- Architectural Manifesto & Twilight Great Salon (12-column editorial band: upper row pairs a 5-column display headline ('Engineered for Darkness, Tuned for Silence') and manifesto prose with a 7-column architectural specification badge cluster; below, a wide 7:5 asymmetric split places the 16:9 Great Salon plate with hairline corner crosshairs and caption ('Great Salon · Astronomical Twilight, −6° Solar Depression') beside the interactive 4-tab Material & Shielding Spec card on Charred Larch Slate (#121721).)
- Private Observatory Dome & Live Bortle-1 Sky Simulator (Full-width dark telemetry chamber framed by 1px Volcanic Basalt Line (#242D3D). Upper showcase uses a balanced 6/6 desktop split (dome plate left, optical spec sheet right). Lower simulator uses a 12-column workbench grid: 7-column circular/panoramic zenith Canvas & SVG compass reticle on the left, 5-column control deck + telemetry metrics on the right, spanning above the 3×2 desktop / 2×3 mobile Southern Deep-Sky Visibility Matrix.)
- Stargazer Pavilions & Architectural Floorplans (Editorial split featuring a warm Lime Plaster Parchment (#EFE9DE) trimmed gallery panel housing the 16:9 dawn suite photograph alongside dark obsidian architectural detail cards, creating unmistakable visual cadence. Beneath or beside the photo sits the 3-tab pavilion bar and a 7:5 blueprint-to-spec grid with crisp 1px architectural lines.)
- Four-Season Celestial Calendar & 4-Night Rhythm (12-column structured calendar band: 4 equal segmented season tabs across the top, followed by an asymmetric 7:5 row pairing the SVG Horizon Altitude Curve (with Andean Twilight Cobalt #2D5E9E dusk band and Hearth Ember Amber #D89B48 galactic arc) alongside 3 concise seasonal telemetry KPIs, above a 4-column horizontal card row for Night 01–04 (stacking cleanly to 1 column on 390px mobile).)

## Do's and Don'ts
- Don't: No backend, API endpoints, database calls, external reservation widgets, third-party map iframes, or analytics scripts — every simulator, calculator, and dossier generator runs 100% locally in the browser.
- Don't: No external CDN stylesheets, font links (no Google Fonts CDN), or hotlinked remote images — download all four verified WebP plates into public/images/ and document every file in ASSETS.md.
- Don't: No source maps in production output (build.sourcemap: false), no src/ copied into dist/, always set Vite base: './', and keep total dist/ under 20 MB.
- Don't: No calendar years, specific dated dates, or copyright years anywhere in visible copy, itineraries, dossiers, or footers — express all scheduling strictly as recurring seasonal celestial windows (Austral Autumn/Winter/Spring/Summer, New Moon Window, Night 01–04).
- Don't: No real Patagonian or global luxury hospitality brands (never mention Explora, Awasi, Tierra Patagonia, The Singular, Aman, Six Senses, or Belmond), no real telescope manufacturer logos, and no recognizable human faces.
- Don't: No mention of VibeFather inside visible site copy, sample brands, or reservation dossiers except the optional [CREDIT] footer link.
- Don't: No 16:9 slide-deck frame or presentation toolbar chrome — this is a vertical editorial architectural hospitality website.
- Don't: Never autoplay Web Audio on page load — synthesize all chimes and tactile ticks purely via the Web Audio API only after explicit user interaction, keeping them gentle and muteable from the sticky top bar.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(...) waiting for IntersectionObserver reveals; keep all content immediately visible by default and honor prefers-reduced-motion across canvas animations and transitions.
- Don't: Never leave dead routes, broken anchor links, console errors, or horizontal overflow at 1440×900 desktop or 390×844 mobile viewports.

## Motion
- Subtle procedural starfield micro-drift on the hero Canvas (12–18 px/sec parallax twinkle) that immediately freezes into a crisp static star map when prefers-reduced-motion is active.
- Smooth 280ms cubic-bezier(0.22, 1, 0.36, 1) crossfade and hairline indicator glide when switching architecture materials, pavilion tiers, and seasonal celestial tabs.
- Real-time damped interpolation (180ms) on the Bortle-1 Sky Clarity Simulator canvas brightness, star limiting magnitude readout, and SVG horizon altitude curve.
- Optional Web Audio API synthesis (src/lib/audio.ts): quiet 432Hz/648Hz damped sine harmonic shimmer on ambient chime toggle and subtle 25ms wooden mechanical detent ticks on dial and tab interactions — strictly initiated after the first user click, muted by default, with a persistent top-bar toggle.
- Content is visible immediately on load with no opacity-0 or clip-path reveal traps; micro-elevations and border-luminance shifts enhance hover and focus states cleanly.

## Imagery
Four cohesive, medium-format architectural photographs sharing charred Patagonian larch, dark volcanic basalt, warm 2200K hearth amber, and high-altitude Andean dusk-to-dawn light. Photographs are displayed cleanly at full 16:9 or 16:10 proportions with minimal gradient scrims where text sits over dark regions, paired with crisp hairline architectural SVG floorplans and a generative nocturnal starfield Canvas.

## Tone
Architectural monograph meets field observatory logbook: restrained, sensory, scientifically literate, warm around the hearth, never breathless or filled with generic resort clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/dark-sky-observatory-lodge-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
