---
name: "Mobile Scratch Card Prize Reveal"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F3EC"
  cotton_cardstock: "#FDFBF6"
  parchment_well: "#F6EFE2"
  vellum_hairline: "#E4DAC9"
  espresso_ink: "#1F1A15"
  warm_umber: "#6E6254"
  brushed_foil_gold: "#D4A84B"
  burnished_brass: "#9C6E1E"
  oxblood_stamp: "#9F2D2D"
  atelier_sage: "#2F6F55"
typography:
  editorial_ticket_title_prize_display: { family: "Fraunces", weights: [600, 700] }
  body_copy_buttons_controls: { family: "DM Sans", weights: [400, 500, 600] }
  voucher_codes_serial_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered studio stage with 16px mobile / 24px desktop outer padding; standalone editorial ticket max-width 392px (full width up to 392px with 0px overflow on 390px viewports), internal padding 22px, dedicated 188px tall scratch canvas window with >= 44px touch target buttons in the perforated stub below."
radius: "26px outer ticket card corners, 18px recessed metallic foil scratch cavity, 14px Copy Code and New Card action buttons, 9999px corner chrome pills and serial badges."
---

# Mobile Scratch Card Prize Reveal — Design System

## Overview
Build a standalone, zero-chrome Mobile Real HTML5 Canvas Metallic Foil Scratch-Off Reward Card UI component centered on a warm ivory studio backdrop (#F6F3EC). Pointer and touch strokes smoothly rub away a procedurally textured brushed-gold foil canvas layer with metallic dust shavings and optional synthesized Web Audio scratch texture, revealing an editorial letterpress discount reward underneath, auto-completing with a celebratory confetti burst at 55% scratched, unlocking a one-tap Copy Code action and a New Card deal button, plus a compact floating Controls/Code pill at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile frontend engineers, growth product designers, and e-commerce builders adding high-delight tactile loyalty and reward reveal mechanics to React apps.
- Tone: Warm, tactile, editorial, and celebratory—evoking thick letterpress cotton stationery and real hot-stamped foil.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Ivory Stage** `#F6F3EC` — Uniform full-viewport studio backdrop and matching circular ticket-notch cutouts.
- **Cotton Cardstock** `#FDFBF6` — Primary heavy-paper editorial ticket surface.
- **Parchment Well** `#F6EFE2` — Revealed prize cavity backdrop and recessed voucher pill surface.
- **Vellum Hairline** `#E4DAC9` — Editorial double borders, perforated tear line, and subtle card edging.
- **Espresso Ink** `#1F1A15` — Editorial serif headings, revealed prize typography, and primary Copy Code button.
- **Warm Umber** `#6E6254` — Ticket serial labels, helper caption, and scratch progress readout.
- **Brushed Foil Gold** `#D4A84B` — Primary procedural metallic foil highlight and embossed shimmer tone.
- **Burnished Brass** `#9C6E1E` — Metallic foil lowlights, guilloche pattern lines, and progress bar fill.
- **Oxblood Stamp** `#9F2D2D` — Editorial reward badge stamp, accent corner dots, and confetti highlight.
- **Atelier Sage** `#2F6F55` — Unlocked status indicator, Copied confirmation checkmark, and confetti accent.

## Typography
- **Editorial Ticket Title & Prize Display** — Fraunces (OFL), weights 600/700. Self-host the font files.
- **Body Copy, Buttons & Controls** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Voucher Codes, Serial & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio stage with 16px mobile / 24px desktop outer padding; standalone editorial ticket max-width 392px (full width up to 392px with 0px overflow on 390px viewports), internal padding 22px, dedicated 188px tall scratch canvas window with >= 44px touch target buttons in the perforated stub below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas metallic brushed foil, foil-dust particle layer, confetti burst canvas, delicate inline SVG letterpress corner flourishes, and crisp Lucide icons. Zero raster textures or external requests.

## Shapes
- Border radius: 26px outer ticket card corners, 18px recessed metallic foil scratch cavity, 14px Copy Code and New Card action buttons, 9999px corner chrome pills and serial badges. (token: `full`)

## Components
- Pure Warm Paper Studio Stage (min-h-screen w-full flex items-center justify-center p-4 sm:p-6 bg-[#F6F3EC] overflow-x-hidden.)
- Editorial Letterpress Ticket Header (Centered editorial stack with 10px spacing and subtle SVG corner diamond flourishes.)
- Interactive HTML5 Canvas Metallic Foil & Hidden Prize Cavity (Relative w-full h-[188px] rounded-[18px] overflow-hidden border border-[#E4DAC9] shadow-inner; accompanied by an absolute pointer-events-none particle/confetti canvas over the ticket.)
- Perforated Ticket Stub, Copy Code & Deal New Card Actions (Perforated bottom zone (px-5 pt-4 pb-5) with clean flex row pairing the monospace code well and >= 44px touch action buttons.)
- Corner Studio Chrome Pill & Drawers (data-vf-stage-chrome) (fixed bottom-4 right-4 z-40 flex items-center gap-1.5; popovers stay strictly within 390px viewport bounds with zero overflow.)

## Do's and Don'ts
- Don't: Do not add any top page header, navbar, hero headline, marketing description, sidebar, or canvas footer outside the standalone scratch reward ticket.
- Don't: Do not draw a fake smartphone hardware bezel, notch, status bar, or commercial device silhouette around the ticket.
- Don't: Do not omit data-vf-stage-chrome on the fixed bottom-4 right-4 Controls/Code pill container or its popover/modal overlays.
- Don't: Do not place the VibeFather [CREDIT] link on the open canvas; keep it exclusively inside the collapsible Controls drawer.
- Don't: Do not mention any real lottery, gambling, payment, super-app, or mobile operating-system brand names or trademarks anywhere in UI copy or code.
- Don't: Do not display calendar dates, expiration dates, timestamps, or years anywhere on the voucher or frontend UI.
- Don't: Do not load external textures, images, CDN fonts, or audio files; synthesize both the metallic foil texture on HTML5 Canvas and scratch/chime audio via Web Audio API locally.
- Don't: Do not create horizontal overflow on 390px mobile viewports or leave source maps in dist/.
- Don't: Do not hide initial content with opacity-0 or clip-path scroll triggers; render immediately visible with fresh intact metallic foil ready to scratch.

## Motion
- Procedural HTML5 Canvas foil layer renders multi-stop brushed metallic streaks, diagonal guilloche security lines, embossed prompt mark, and a gentle CSS diagonal sheen glint before scratching.
- Pointer and touch rubbing smoothly erases foil using interpolated destination-out organic coin stamps while a secondary overlay canvas emits gravity-driven shimmering metallic flecks along the rub path.
- Crossing the 55% scratched threshold triggers a smooth 420ms dissolve of the remaining foil, launches a 60fps multi-shape HTML5 Canvas confetti burst (gold, oxblood, sage, cream), and springs open the unlocked voucher stub.
- Clicking 'New Card' deals a fresh metallic foil ticket with a crisp subtle vertical spring entrance and card-flip settle while rotating cleanly to the next reward tier.
- Honors prefers-reduced-motion by disabling ambient glint and falling particles while preserving full interactive canvas scratching and clean instant threshold reveal.

## Imagery
100% procedural HTML5 Canvas metallic brushed foil, foil-dust particle layer, confetti burst canvas, delicate inline SVG letterpress corner flourishes, and crisp Lucide icons. Zero raster textures or external requests.

## Tone
Warm, tactile, editorial, and celebratory—evoking thick letterpress cotton stationery and real hot-stamped foil.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-scratch-card-prize-reveal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
