---
name: "Mobile Interactive Seat Mini Selector"
rounded: "full"
colors:
  obsidian_stage: "#090A0E"
  matte_charcoal_card: "#11131A"
  seat_well_slate: "#1A1E2B"
  hairline_graphite: "#272C3D"
  electric_cobalt: "#3B82F6"
  amber_lounge: "#F59E0B"
  emerald_hold: "#10B981"
  pure_porcelain_ink: "#F8FAFC"
  cool_pewter: "#8892A6"
typography:
  component_headers_labels_cta: { family: "Inter Variable", weights: [500, 600, 700] }
  seat_codes_prices_row_indices_code_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Component card max-w-[408px] w-full, internal padding 20px, compact seat buttons 32px–36px square with crisp row gaps (8px) and clear 18px center aisle separator."
radius: "Selector chassis 28px (rounded-[28px]), custom seat glyphs 8px top / 4px bottom sculpted cinema contour, legend pills full pill (9999px), selected seat code chips 10px, primary total action bar 18px, corner Controls/Code pill full pill (9999px)."
---

# Mobile Interactive Seat Mini Selector — Design System

## Overview
A standalone, zero-chrome dark mobile theater and rail seat matrix selector component for [BRAND] centered on an obsidian studio backdrop (#090A0E). Features a luminous curved SVG screen arc, interactive Standard, VIP Lounge, and Occupied seats with spring micro-pops and Web Audio feedback, animated selected seat code pills with one-tap removal, a live total price action bar with confirmation morph, and a floating bottom-right Controls & Code corner pill.

- Audience: Product designers, ticketing engineers, and mobile web developers looking for a refined, reusable dark-mode seat selection primitive.
- Tone: Architectural, crisp, tactile, minimal, and focused.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090A0E` — Pure zero-chrome dark studio stage backdrop
- **Matte Charcoal Card** `#11131A` — Standalone seat selector card chassis with hairline surface contrast
- **Seat Well Slate** `#1A1E2B` — Available Standard seat fill with subtle top backrest bevel
- **Hairline Graphite** `#272C3D` — Precision 1px card borders, dividers, and occupied seat fills
- **Electric Cobalt** `#3B82F6` — Luminous curved screen arc, selected seat active fill, glow ring, and primary CTA
- **Amber Lounge** `#F59E0B` — VIP Lounge row border accent, legend marker, and VIP badge tint
- **Emerald Hold** `#10B981` — Confirmed seat-hold badge and verified check icon accent
- **Pure Porcelain Ink** `#F8FAFC` — Primary heading, seat codes, and live total price readout
- **Cool Pewter** `#8892A6` — Row letters (A–F), legend captions, and muted session metadata

## Typography
- **Component headers, labels & CTA** — Inter Variable (OFL), weights 500/600/700. Self-host the font files.
- **Seat codes, prices, row indices & code drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-centered single-stage flex canvas (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Component card max-w-[408px] w-full, internal padding 20px, compact seat buttons 32px–36px square with crisp row gaps (8px) and clear 18px center aisle separator.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn SVG curved projection screen arc with feathered cobalt radial glow, sculpted geometric seat silhouettes with miniature armrest/headrest contours, crisp Lucide icons, and zero raster images or external URLs.

## Shapes
- Border radius: Selector chassis 28px (rounded-[28px]), custom seat glyphs 8px top / 4px bottom sculpted cinema contour, legend pills full pill (9999px), selected seat code chips 10px, primary total action bar 18px, corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the standalone seat selector card (max-w-[408px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Curved Screen Arc & Interactive Seat Matrix (Centered architectural grid inside the dark matte card with left/right row letter indices (A–F), generous touch hit areas, crisp center aisle gap, and zero wrapping on 390px mobile screens.)
- Live Selected Seat Pills & Total Price Bar (Compact stacked summary footer inside the card chassis with fixed min-height for the pill tray (42px) and 52px-tall total/CTA action bar.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening dark popover panels (w-[336px] Controls, w-[460px] Code, max-w-[calc(100vw-32px)]) dismissible via Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, marketing copy, hero description, or visible page footer outside the centered seat selector card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the obsidian canvas; place the optional [CREDIT] link exclusively inside the Controls drawer footer.
- Don't: Do NOT draw a fake phone bezel, device frame, notch, or status bar around the component.
- Don't: Do NOT use real cinema chains, transit brands, ticket platforms, or competitor names anywhere in copy or code.
- Don't: Do NOT display any calendar dates or years anywhere on the frontend UI (time-of-day like 19:45 is allowed, calendar dates/years are strictly forbidden).
- Don't: Do NOT load external fonts, remote scripts, remote audio files, or network requests — synthesize sounds locally with the Web Audio API and bundle fonts via Fontsource.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Clicking or tapping an available seat triggers a 200ms tactile spring bounce (scale 0.86 -> 1.1 -> 1.0, stiffness 520, damping 26) and illuminates an Electric Cobalt (#3B82F6) outer halo
- Selected seat code chips enter and exit the live summary pill bar with Motion AnimatePresence spring pop-in (scale 0.78 -> 1.0, opacity 0 -> 1, stiffness 480, damping 30)
- Tapping an occupied seat or exceeding max-seat limit triggers a brief 260ms micro-shake (0, -4, 4, -2, 0 px) and subtle muted status pulse
- Rolling total price digits animate smoothly when seat count changes, and clicking Hold Seats morphs the bottom bar cleanly (240ms spring) into an Emerald Hold (#10B981) reserved pass confirmation
- All motion respects prefers-reduced-motion by snapping cleanly to instant opacity and border state transitions

## Imagery
100% pure code-drawn SVG curved projection screen arc with feathered cobalt radial glow, sculpted geometric seat silhouettes with miniature armrest/headrest contours, crisp Lucide icons, and zero raster images or external URLs.

## Tone
Architectural, crisp, tactile, minimal, and focused.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-interactive-seat-mini-selector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
