---
name: "Boutique Car Detailing Booking Mini-App"
rounded: "full"
colors:
  obsidian_bay: "#090A0C"
  graphite_slate: "#121418"
  machined_carbon: "#1A1D23"
  brushed_titanium: "#2B303A"
  alabaster_mist: "#F3F2EE"
  pewter_ash: "#9A9FA8"
  champagne_bronze: "#C8A26B"
  liquid_quartz: "#5EC6E8"
  emerald_signal: "#34B882"
typography:
  architectural_display_studio_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_technical_copy: { family: "Inter", weights: [400, 500, 600] }
  bay_telemetry_micron_depths_prices_pass_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 4px architectural grid: 16px mobile outer gutters, 24px tablet gutters, 32px desktop workspace padding; >= 44px minimum touch target height on every mobile bottom tab, vehicle class pill, package toggle, and slot chip; safe-area-inset bottom padding on mobile fixed navigation."
radius: "Precision machined geometry: 18px for primary vehicle studio stage and passport cards, 12px for modular service cards and bay timeline rows, 8px for technical inputs and slot buttons, and 999px for status beacons and filter pills."
---

# Boutique Car Detailing Booking Mini-App — Design System

## Overview
A dark, architectural luxury minimal mobile-first detailing, ceramic coating, and paint-protection booking companion app for [BRAND] in [CITY]. Clients configure their vehicle silhouette (Coupe, Sedan, SUV, Performance) and modular protection packages (highlighted by [SIGNATURE_COAT]) with live bay hours and pricing, book intake windows, monitor active curing progress inside [BAY_LABEL], and carry a digital Vehicle Care Passport with a procedural SVG QR drop-off pass persisted in localStorage.

- Audience: Discerning vehicle owners booking ceramic coating, paint correction, and detailing from mobile devices, plus studio concierges reviewing estimates on tablets and desktops.
- Tone: Architectural, precision-engineered dark minimalism — calm optical clarity, Swiss-watch restraint, and confident technical craftsmanship without loud car-wash hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Bay** `#090A0C` — Primary dark studio canvas background with faint architectural coordinate ticks
- **Graphite Slate** `#121418` — Elevated surface for service cards, desktop navigation rail, mobile bottom tab bar, and telemetry modules
- **Machined Carbon** `#1A1D23` — Interactive control pills, vehicle studio stage floor, input fields, and active row fill
- **Brushed Titanium** `#2B303A` — 1px architectural hairlines, card strokes, and subtle optical calibration scales
- **Alabaster Mist** `#F3F2EE` — Primary high-contrast headings, active values, and vector silhouette linework
- **Pewter Ash** `#9A9FA8` — Secondary technical notes, bay hour labels, and inactive navigation captions (WCAG AA compliant)
- **Champagne Bronze** `#C8A26B` — Primary CTA buttons, active vehicle class badge, ceramic warranty seal, and bundle highlights
- **Liquid Quartz** `#5EC6E8` — Active ceramic protection zones on the SVG silhouette, hydrophobic specular sheen, and IR curing pulse
- **Emerald Signal** `#34B882` — Live workshop bay active beacon, passed QC micron readings, and verified QR drop-off pass status

## Typography
- **Architectural Display & Studio Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Controls & Technical Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Bay Telemetry, Micron Depths, Prices & Pass Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp 4px architectural grid: 16px mobile outer gutters, 24px tablet gutters, 32px desktop workspace padding; >= 44px minimum touch target height on every mobile bottom tab, vehicle class pill, package toggle, and slot chip; safe-area-inset bottom padding on mobile fixed navigation.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn architectural vector visuals (zero stock photos, zero real car brands, zero patented silhouettes): four original geometric vehicle profiles (Coupe, Sedan, SUV, Performance) rendered in both Side Studio Profile and Top-Down Protection Zone Map views with glowing Liquid Quartz (#5EC6E8) and Champagne Bronze (#C8A26B) protection overlays, an optical light-bar gloss reflection visualizer, a top-down panel micron depth heatmap, and a deterministic procedural SVG QR matrix pass.

## Shapes
- Border radius: Precision machined geometry: 18px for primary vehicle studio stage and passport cards, 12px for modular service cards and bay timeline rows, 8px for technical inputs and slot buttons, and 999px for status beacons and filter pills. (token: `full`)

## Components
- Adaptive Three-Breakpoint Dark Studio Shell (Mobile (< 768px): full-bleed obsidian viewport with slim 56px sticky top bar, generous scrollable content, floating compact estimate pill when services are configured, and fixed 64px frosted obsidian bottom tab bar (4 equal destinations, >= 48px touch targets, hairline titanium top border, zero horizontal overflow). Tablet (768px–1179px): persistent 84px icon+label obsidian left rail + main workspace + slide-over Build Sheet drawer trigger. Desktop (>= 1180px): 3-zone architectural workspace featuring a 236px left navigation rail (brand monogram, [CITY] atelier tag, 4 destinations, live bay status card, single credit link), wide fluid center studio (max-w-4xl), and persistent 360px right-hand Live Build Sheet & Estimate Dock (auto-adapting on #/book and #/bay so it never duplicates the main column).)
- Interactive Procedural SVG Vehicle Silhouette Stage (Full-width 18px-rounded dark light-tunnel card (#121418 with #2B303A hairline border) featuring the vehicle selector tabs at top, an expansive 16:7 procedural SVG silhouette viewport in the center with floating corner spec telemetry badges (Wheelbase, Surface Area Index, Active Zones), and the compact Gloss Clarity scrubber strip at the bottom. Fully visible immediately on initial load at both 1440x900 and 390x844.)
- Curated Atelier Bundles & Modular Service Configurator (3-column compact bundle selector strip on desktop (horizontal wrap/stack on mobile) above a responsive 2-column grid of machined service cards (1 column on mobile for effortless thumb tapping). Each card displays icon, service name, zone tag, bay hours, adjusted price, optional tier pills, and an unmistakable active champagne-bronze border + checkmark state.)
- Vehicle Profile & Relative Bay Slot Scheduler (Clean stacked obsidian form sections inside 18px-rounded Graphite Slate panels; 2-column grid for form fields on tablet/desktop, 1 column on mobile with >= 44px touch inputs and chips.)
- Itemized Build Sheet & Instant Reservation Confirmation (On mobile and tablet: stacked below the scheduler with a sticky bottom confirmation CTA. On desktop: streamlined primary review card paired with the Pre-Visit Standards right panel.)
- Cleanroom Telemetry Strip & Active Bay Banner (18px-rounded dark telemetry header card with a 2x2 metric grid on mobile and 4-column metric bar on tablet/desktop.)

## Do's and Don'ts
- Don't: Never wrap the app in a fake smartphone bezel, device frame, notch, or mock phone shell — build a true 3-breakpoint responsive mobile bottom-tab, tablet rail, and desktop split workspace.
- Don't: Never include any real automotive manufacturers, car model names, real paint-protection or ceramic coating trademarks, or recognizable patented vehicle silhouettes.
- Don't: Never include hardcoded calendar years (such as 2024, 2025, 2026, 2027) or dated timestamps anywhere in slots, receipts, service logs, or footer text — use relative labels only.
- Don't: Never stack tall multi-row sticky headers or duplicate sidebars on mobile or desktop; keep the mobile sticky top bar slim (<= 56px) and display [CREDIT] only once per viewport.
- Don't: Never load external fonts, stock photos, CDN scripts, or analytics; all icons, SVG silhouettes, QR matrices, and Fontsource fonts must bundle locally.
- Don't: Never auto-play Web Audio before a user gesture, and always expose an accessible icon-only mute/unmute button in the top bar.
- Don't: Never open on an empty state — pre-populate an active Coupe configuration ('Obsidian 9H Signature'), active Bay 02 progress at Stage 4 of 6, panel micron readings, specialist log entries, and an active QR Drop-Off Pass persisted in localStorage.
- Don't: Never ship source maps (build.sourcemap: false), backend API calls, broken relative paths (always set Vite base: './'), or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Never hide sections behind opacity-0 or clip-path IntersectionObserver gates; honor prefers-reduced-motion throughout.

## Motion
- Crisp machined transition (200ms cubic-bezier(0.2, 0.8, 0.2, 1)) when morphing between Coupe, Sedan, SUV, and Performance SVG silhouettes and cross-fading active protection zone fills.
- Subtle diagonal studio light-bar reflection sweep gliding smoothly across the vector chassis silhouette in the hero stage (pauses to a crisp static highlight under prefers-reduced-motion).
- Smooth interactive range scrubbing on the Paint Correction Gloss Simulator (comparing raw swirl-mark reflection against 98 GU mirror ceramic clarity).
- Gentle breathing emerald signal pulse on the live [BAY_LABEL] beacon and smooth linear progress transition on the infrared curing meter.
- Optional subtle Web Audio machined detent clicks on vehicle/package toggles and soft harmonic confirmation chime upon booking, gated by user gesture and an icon-only header mute toggle.

## Imagery
100% crisp code-drawn architectural vector visuals (zero stock photos, zero real car brands, zero patented silhouettes): four original geometric vehicle profiles (Coupe, Sedan, SUV, Performance) rendered in both Side Studio Profile and Top-Down Protection Zone Map views with glowing Liquid Quartz (#5EC6E8) and Champagne Bronze (#C8A26B) protection overlays, an optical light-bar gloss reflection visualizer, a top-down panel micron depth heatmap, and a deterministic procedural SVG QR matrix pass.

## Tone
Architectural, precision-engineered dark minimalism — calm optical clarity, Swiss-watch restraint, and confident technical craftsmanship without loud car-wash hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/boutique-car-detailing-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
