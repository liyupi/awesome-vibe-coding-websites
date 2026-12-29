---
name: "Mobile Expandable Order Timeline Card"
rounded: "full"
colors:
  daylight_studio: "#F5F6F8"
  porcelain_card: "#FFFFFF"
  calm_mist_well: "#F1F4F8"
  precision_hairline: "#E2E7EF"
  transit_teal: "#0D9488"
  verified_emerald: "#10B981"
  horizon_indigo: "#4F46E5"
  deep_slate_ink: "#0F172A"
  calm_pewter: "#64748B"
typography:
  transit_status_checkpoint_titles_action_controls: { family: "Plus Jakarta Sans Variable", weights: [400, 500, 600, 700] }
  tracking_id_pill_relative_etas_code_snippet_drawer: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone tracking card max-w-[404px] w-full, internal card padding 20px, milestone row spacing 14px with >= 44px touch targets on the collapse header button, tracking copy chip, and Simulate Advance CTA."
radius: "Tracking card chassis 28px (rounded-[28px]), internal route/progress panel 18px, tracking ID copy pill full pill (9999px), status badge pills full pill (9999px), action buttons 14px, corner Controls/Code pill full pill (9999px)."
---

# Mobile Expandable Order Timeline Card — Design System

## Overview
A standalone, zero-chrome compact-to-expanded mobile parcel tracking timeline card for [BRAND] centered on a crisp frosted daylight studio canvas (#F5F6F8). Pairs a collapsible transit summary header and glowing animated horizontal progress rail with a smoothly unfolding 5-milestone vertical courier timeline, one-tap tracking ID copy chip, live simulate-advance checkpoint button, and subtle optional Web Audio feedback.

- Audience: E-commerce product designers, mobile web engineers, and design-system teams crafting trustworthy post-purchase order tracking primitives.
- Tone: Calm, structured, reassuring, crisp, and effortlessly scannable.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Studio** `#F5F6F8` — Pure zero-chrome crisp light studio stage backdrop
- **Porcelain Card** `#FFFFFF` — Standalone expandable tracking card surface with subtle layered elevation
- **Calm Mist Well** `#F1F4F8` — Tracking ID copy chip, route strip backing, and inactive rail recess
- **Precision Hairline** `#E2E7EF` — 1px architectural borders separating card header, timeline rows, and action footer
- **Transit Teal** `#0D9488` — Glowing active horizontal & vertical progress rail, live checkpoint beacon, and completed nodes
- **Verified Emerald** `#10B981` — Delivered confirmation badge, final checkmark glow, and copied toast highlight
- **Horizon Indigo** `#4F46E5` — Secondary calm workspace accent for route origin indicator and primary simulate-advance CTA
- **Deep Slate Ink** `#0F172A` — Primary status headline, item title, and completed milestone titles
- **Calm Pewter** `#64748B` — Relative elapsed intervals, pending milestone subtitles, and secondary captions

## Typography
- **Transit status, checkpoint titles & action controls** — Plus Jakarta Sans Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Tracking ID pill, relative ETAs & code snippet drawer** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered flex studio stage (min-h-[100dvh], px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with 0px horizontal overflow. Standalone tracking card max-w-[404px] w-full, internal card padding 20px, milestone row spacing 14px with >= 44px touch targets on the collapse header button, tracking copy chip, and Simulate Advance CTA.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn calm workspace card architecture featuring glowing CSS/SVG progress rails, precision dashed pending timeline paths, animated vector checkmarks, and crisp Lucide icons. Zero raster images or external files.

## Shapes
- Border radius: Tracking card chassis 28px (rounded-[28px]), internal route/progress panel 18px, tracking ID copy pill full pill (9999px), status badge pills full pill (9999px), action buttons 14px, corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Daylight Studio Canvas (Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered tracking card (max-w-[404px] w-full, 0px horizontal overflow at 390x844 and 1440x900).)
- Compact Summary Header & Glowing Progress Rail (Interactive header button region with clear visual affordance (hover sheen, accessible aria-expanded), 12px vertical rhythm, and zero text wrap clipping on 390px viewports.)
- Unfolding 5-Checkpoint Timeline & Live Advance Footer (Collapsible Motion container (overflow-hidden) with 5 vertically aligned rows (24px node column + 2px vertical connector rail + title/detail/relative-time flex content) and a crisp bottom footer action bar.)
- Floating Corner Controls & Code Chrome (Wrapper strictly fixed bottom-4 right-4 z-50 with data-vf-stage-chrome; upward-opening crisp daylight popover drawers (w-[336px] for Controls, w-[460px] for Code, max-w-[calc(100vw-32px)]) with Escape and outside-click close.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing copy, or page footer outside the centered order tracking card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the daylight studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, or status bar around the tracking card.
- Don't: Do NOT mention any real parcel carrier, courier, e-commerce, mobile OS, or competitor brand names anywhere in copy, comments, or code.
- Don't: Do NOT show any calendar dates, months, weekdays, or years anywhere on the frontend UI — use strictly relative elapsed times such as '4h ago', '18m ago', 'Est. ~22m', and 'Just now'.
- Don't: Do NOT load external fonts, external map embeds, CDN scripts, remote audio files, or network APIs — synthesize optional ticks locally via Web Audio API.
- Don't: Do NOT emit source maps in production build and ensure 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Tapping the summary header smoothly collapses or unfolds the 5-checkpoint vertical timeline via Motion spring height and opacity animation (stiffness 340, damping 32, mass 0.85) paired with a 180deg chevron rotation
- Horizontal summary progress rail smoothly interpolates width across 5 milestones (15% -> 35% -> 55% -> 78% -> 100%) with a soft traveling luminous teal highlight pulse along the filled segment
- Vertical timeline connector line grows smoothly down to the active milestone node while newly completed checkpoints draw an SVG checkmark stroke (260ms ease-out) and the active node emits a calm 2.2s breathing ring pulse
- Tapping the tracking ID pill morphs its copy icon into a crisp emerald check icon with 'Copied' confirmation label for 1.8 seconds before cleanly returning
- All motion respects prefers-reduced-motion by disabling continuous pulses and spring height travel in favor of crisp instant states

## Imagery
100% pure code-drawn calm workspace card architecture featuring glowing CSS/SVG progress rails, precision dashed pending timeline paths, animated vector checkmarks, and crisp Lucide icons. Zero raster images or external files.

## Tone
Calm, structured, reassuring, crisp, and effortlessly scannable.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-order-timeline-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
