---
name: "Mobile Tactile Puzzle Verify Card"
rounded: "full"
colors:
  frosted_studio_backdrop: "#F5F7FA"
  porcelain_verify_card: "#FFFFFF"
  recessed_rail_well: "#EDF2F7"
  calm_slate_ink: "#111C2D"
  muted_workspace_slate: "#64748B"
  alignment_cobalt_accent: "#2563EB"
  verified_emerald_accent: "#059669"
  rebound_coral_accent: "#E11D48"
typography:
  card_title_track_prompt_badges_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  elapsed_seconds_pixel_offset_telemetry_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Optically centered zero-chrome studio composition with zero page header or footer. The standalone card measures w-[min(396px,calc(100vw-32px))] with 18px internal card padding, 14px vertical rhythm between compact header, 16:9 procedural artwork stage, and 56px-tall tactile slider rail (4px track gutter around a 48px circular thumb)."
radius: "28px standalone verify card shell, 18px inner procedural landscape artwork frame, 9999px full pill slider rail, circular drag thumb, and status pills, and 18px floating Controls/Code popovers."
---

# Mobile Tactile Puzzle Verify Card — Design System

## Overview
A pure zero-chrome standalone Mobile Tactile Puzzle Verify Card UI component (pure interactive frontend demo widget, zero real security gate) centered cleanly on a bright frosted studio stage (#F5F7FA) for [BRAND]. Users drag a smooth tactile slider thumb to align a glowing frosted geometric jigsaw piece into its recessed cutout on an original procedural vector landscape (defaulting to [SCENE_NAME]), snapping flush with a diagonal light sheen, emerald '[VERIFIED_LABEL]' badge, Web Audio harmonic chime, and one-tap Shuffle control — accompanied by a compact corner Controls and Code pill at fixed bottom-4 right-4.

- Audience: Frontend engineers, design engineers, and mobile product teams building tactile drag-alignment confirmation primitives in React and TypeScript.
- Tone: Calm, crisp, frosted architectural clarity with tactile mechanical precision and zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Studio Backdrop** `#F5F7FA` — Pure uniform zero-chrome full-viewport studio canvas
- **Porcelain Verify Card** `#FFFFFF` — Elevated standalone verify card body with crisp 1px slate hairline and layered studio shadow
- **Recessed Rail Well** `#EDF2F7` — Inset horizontal slider track channel and subtle pill backing
- **Calm Slate Ink** `#111C2D` — Primary card title, thumb icon contrast, and crisp code drawer headers
- **Muted Workspace Slate** `#64748B` — Secondary status hints, idle slider copy, and control labels
- **Alignment Cobalt Accent** `#2563EB` — Active slider drag trail, glowing frosted piece rim during movement, and focus rings
- **Verified Emerald Accent** `#059669` — Snapped alignment confirmation badge, emerald success track fill, and checkmark stroke
- **Rebound Coral Accent** `#E11D48` — Brief miss feedback rim and 'Almost — try again' micro-status pill before spring rebound

## Typography
- **Card title, track prompt, badges, and drawer controls** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Elapsed seconds, pixel offset telemetry, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome studio composition with zero page header or footer. The standalone card measures w-[min(396px,calc(100vw-32px))] with 18px internal card padding, 14px vertical rhythm between compact header, 16:9 procedural artwork stage, and 56px-tall tactile slider rail (4px track gutter around a 48px circular thumb).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn procedural SVG artwork and Lucide iconography with zero external image requests. Ships 4 distinct, luminous multi-layered vector landscapes (Alpine Daylight Ridge, Coastal Lighthouse Cove, Botanical Conservatory, Nordic Dune Horizon) rendered identically in both the main clipped artwork and the floating draggable jigsaw tile via shared SVG coordinate space and deterministic clip-path geometry (Classic Jigsaw, Hex Notch, Arch Tab).

## Shapes
- Border radius: 28px standalone verify card shell, 18px inner procedural landscape artwork frame, 9999px full pill slider rail, circular drag thumb, and status pills, and 18px floating Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 relative, with a whisper-subtle non-interactive cool-daylight radial glow strictly behind the card.)
- Standalone Tactile Puzzle Verify Card (w-[min(396px,calc(100vw-32px))] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_64px_-20px_rgba(15,23,42,0.12),0_4px_12px_-4px_rgba(15,23,42,0.05)] p-[18px] flex flex-col gap-[14px]. Artwork container has aspect-[16/9] rounded-[18px] overflow-hidden relative select-none. Slider rail is h-[56px] rounded-full bg-[#EDF2F7] p-1 border border-[#DCE4EE] relative overflow-hidden touch-none select-none.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popover drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto for 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, description paragraph, marketing cards, or visible page footer outside the standalone verify card; keep the full studio canvas pure #F5F7FA.
- Don't: Do NOT forget the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code floating wrapper (and keep the subtle [CREDIT] link strictly inside the Controls drawer).
- Don't: Do NOT use the word 'CAPTCHA' or any real security/anti-bot vendor brand names anywhere in the visible title, copy, code labels, or badges — always call it a Tactile Puzzle Verify Card.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do NOT display any calendar years, full dates, or copyright years anywhere in the UI (only elapsed alignment seconds like '0.9s').
- Don't: Do NOT make any external network requests, external image URLs, CDN font loads, or real security backend API calls; render all 4 landscapes and jigsaw cutouts purely in deterministic SVG code and synthesize audio via Web Audio API.
- Don't: Do NOT emit source maps in dist/ or cause horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Pointer-captured slider thumb synchronizes 1:1 with the clipped floating jigsaw puzzle tile horizontally across the landscape with touch-action: none and zero lag.
- Idle track copy carries a subtle 2.4s horizontal frosted light shimmer; subtle Web Audio micro-ticks trigger smoothly as the user crosses drag progress milestones.
- Releasing within the alignment tolerance (default 8px) magnetically eases the puzzle piece flush into its recessed cutout in 180ms, sweeps a diagonal white specular sheen across the vector landscape in 520ms, illuminates the emerald verified pill with elapsed drag time (e.g. '0.9s'), and plays a gentle two-note chime.
- Releasing outside the tolerance triggers a crisp 240ms horizontal micro-shake on the card track and smoothly rebounds both thumb and tile back to x=0 via a requestAnimationFrame damped spring simulation.
- Tapping Shuffle spins the circular icon 180deg and cross-fades cleanly into the next original procedural SVG landscape and fresh cutout coordinates. All motion respects prefers-reduced-motion: reduce.

## Imagery
100% pure code-drawn procedural SVG artwork and Lucide iconography with zero external image requests. Ships 4 distinct, luminous multi-layered vector landscapes (Alpine Daylight Ridge, Coastal Lighthouse Cove, Botanical Conservatory, Nordic Dune Horizon) rendered identically in both the main clipped artwork and the floating draggable jigsaw tile via shared SVG coordinate space and deterministic clip-path geometry (Classic Jigsaw, Hex Notch, Arch Tab).

## Tone
Calm, crisp, frosted architectural clarity with tactile mechanical precision and zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-tactile-puzzle-verify-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
