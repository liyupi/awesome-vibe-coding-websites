---
name: "Mobile Expandable Ticket Stub Pass"
rounded: "full"
colors:
  warm_alabaster_stage: "#F7F4EE"
  archival_cotton_paper: "#FFFDF9"
  radiant_scanner_white: "#FFFFFF"
  linen_grid_divider: "#E5DEC9"
  swiss_vermilion: "#D9381E"
  transit_cobalt: "#1D4ED8"
  wallet_check_emerald: "#15803D"
  press_carbon_ink: "#171512"
  archival_warm_slate: "#6B655C"
  boost_stage_veil: "#141210"
typography:
  editorial_event_program_headline_in_upper_ticket_stub: { family: "Instrument Serif", weights: [400] }
  issuer_masthead_venue_line_holder_name_action_buttons_controls: { family: "Inter Variable", weights: [400, 500, 600, 700] }
  swiss_seat_matrix_values_gate_code_pass_serial_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome warm alabaster studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered perforated ticket card is w-full max-w-[380px] with crisp 20px–22px horizontal padding, balanced 14px–16px vertical Swiss grid bands, 14px semicircular side cutouts cleanly aligned with the dashed perforation line, and >= 42px comfortable mobile action buttons."
radius: "Outer archival ticket stub 24px (rounded-[24px]) with clean circular 14px inward cutouts along left/right edges at the tear-line, QR gate pass inner frame 16px (rounded-2xl), tear-line fold pill and status badges full pill (9999px), Brightness Boost and Save-to-Wallet action buttons 14px (rounded-[14px]), floating bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Expandable Ticket Stub Pass — Design System

## Overview
A standalone, zero-chrome Mobile Perforated Event & Transit Ticket Pass component for [BRAND] centered on a warm alabaster studio canvas (#F7F4EE). Designed with Swiss grid typography and warm cotton-paper surfaces with zero fake phone bezel and zero outer page chrome, the scalloped tear-line ticket card smoothly expands and collapses between a compact seat summary stub and a full scannable vector QR gate pass featuring a Scanner Brightness Boost spotlight toggle, an elastic Save-to-Wallet spring checkmark, and optional gesture-unlocked Web Audio fold/chime ticks—with zero calendar years or dates anywhere.

- Audience: Mobile product designers, ticketing and transit frontend engineers, and design-system teams crafting digital passes, boarding stubs, and tactile mobile wallet cards.
- Tone: Warm archival paper, crisp Swiss typographic grid, editorial museum pass craft, tactile and understated.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Stage** `#F7F4EE` — Pure warm alabaster zero-chrome studio canvas framing the perforated ticket stub and matching its semicircular cutouts
- **Archival Cotton Paper** `#FFFDF9` — Tactile warm-white paper ticket body with crisp Swiss grid hairlines
- **Radiant Scanner White** `#FFFFFF` — High-contrast pure white QR gate-pass surface elevated during Brightness Boost mode
- **Linen Grid Divider** `#E5DEC9` — Crisp 1px Swiss typographic rules, card border, and dashed perforation tear-line stroke
- **Swiss Vermilion** `#D9381E` — Default [ACCENT_HEX] Swiss registration strip, priority gate marker, and active focus highlight
- **Transit Cobalt** `#1D4ED8` — Optional Swiss transit ink swatch available inside Controls for rail/express pass styling
- **Wallet Check Emerald** `#15803D` — Saved-to-wallet spring confirmation tint and live gate-ready indicator dot
- **Press Carbon Ink** `#171512` — High-contrast Swiss event headline, seat numbers, QR modules, and primary ink button fill
- **Archival Warm Slate** `#6B655C` — Uppercase Swiss field labels (GATE, SECTION, ROW, SEAT), venue subtitle, and serial captions
- **Boost Stage Veil** `#141210` — Subtle dimmed ambient backdrop veil (opacity 0.42) activated behind the ticket only when Brightness Boost is toggled on

## Typography
- **Editorial event/program headline in upper ticket stub** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Issuer masthead, venue line, holder name, action buttons & controls** — Inter Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Swiss seat matrix values, gate code, pass serial & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome warm alabaster studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered perforated ticket card is w-full max-w-[380px] with crisp 20px–22px horizontal padding, balanced 14px–16px vertical Swiss grid bands, 14px semicircular side cutouts cleanly aligned with the dashed perforation line, and >= 42px comfortable mobile action buttons.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn Swiss archival ticket craftsmanship featuring an authentic deterministic 25x25 vector SVG QR gate code with clean quiet zone and three precision finder squares (src/components/QrMatrixSvg.tsx), crisp SVG linear verification barcode strip, custom geometric issuer emblem, true semicircular scalloped tear-line cutouts, and Lucide React icons. Zero raster images, zero external URLs.

## Shapes
- Border radius: Outer archival ticket stub 24px (rounded-[24px]) with clean circular 14px inward cutouts along left/right edges at the tear-line, QR gate pass inner frame 16px (rounded-2xl), tear-line fold pill and status badges full pill (9999px), Brightness Boost and Save-to-Wallet action buttons 14px (rounded-[14px]), floating bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Warm Alabaster Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full bg-[#F7F4EE] flex items-center justify-center overflow-x-hidden px-3.5 py-5 sm:p-8 relative) framing ONLY the standalone perforated ticket card (w-full max-w-[380px] z-10).)
- Upper Swiss Archival Ticket Header & Seat Summary Grid (Structured Swiss grid stack inside the upper stub (`px-5 pt-5 pb-4`) with crisp 1px `#E5DEC9` internal column dividers and clean 10px uppercase micro-labels.)
- Scalloped Perforated Tear-Line & Fold Trigger (Full-width relative perforation seam (`relative h-8 flex items-center justify-center`) with accessible button (`aria-expanded`) spanning a comfortable >= 36px height.)
- Expandable Scannable QR Gate Pass, Brightness Boost & Add-to-Wallet (Motion AnimatePresence collapsible container (`overflow-hidden`) housing the QR frame (`flex flex-col items-center`) and a 2-column action row (`grid grid-cols-2 gap-2.5 mt-4`), each button >= 44px tall for effortless mobile tapping.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening warm archival frosted popovers (`w-[324px]` Controls, `w-[460px]` Code, `max-w-[calc(100vw-32px)]`) with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero headline, marketing description, or page footer outside the centered standalone Swiss perforated ticket pass card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F7F4EE studio canvas; tuck the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component card.
- Don't: Do NOT display ANY calendar years (e.g. 2024/2025/2026/2027), month names, weekdays, calendar dates, or wall-clock times anywhere on the ticket stub or frontend UI.
- Don't: Do NOT mention any real wallet, transit, or ticketing trademarks (such as Apple Wallet, Google Wallet, Passbook, Ticketmaster, Eventbrite, or real airlines/railways) or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; keep sound muted by default until toggled on.
- Don't: Do NOT load external fonts, CDN scripts, remote images, QR APIs, or backend calls; set base: './' and build.sourcemap: false, and enforce strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Perforated lower QR stub smoothly unfolds and folds via Motion AnimatePresence height + opacity + subtle vertical lift spring (stiffness 340, damping 32), rotating the tear-line chevron 180 degrees with crisp paper-fold precision
- Brightness Boost toggle softly fades a refined dark ambient spotlight veil behind the ticket (280ms ease-out) while lifting the QR well to pure #FFFFFF with crisp high-contrast shadow elevation so the QR code pops like a real scanner boost
- Save-to-Wallet button executes a tactile press detent (scale 0.96) and morphs cleanly via Motion spring into a confirmed 'Saved in Wallet' pill with an elastic SVG checkmark stroke draw (pathLength 0 -> 1 over 320ms) and gentle micro-pulse
- A whisper-subtle translucent optical verification shimmer glides slowly across the QR frame edge when expanded (disabled cleanly under prefers-reduced-motion)
- All fold springs, spotlight fades, and checkmark bounces strictly honor prefers-reduced-motion by transitioning cleanly without bounce

## Imagery
100% pure code-drawn Swiss archival ticket craftsmanship featuring an authentic deterministic 25x25 vector SVG QR gate code with clean quiet zone and three precision finder squares (src/components/QrMatrixSvg.tsx), crisp SVG linear verification barcode strip, custom geometric issuer emblem, true semicircular scalloped tear-line cutouts, and Lucide React icons. Zero raster images, zero external URLs.

## Tone
Warm archival paper, crisp Swiss typographic grid, editorial museum pass craft, tactile and understated.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-ticket-stub-pass · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
