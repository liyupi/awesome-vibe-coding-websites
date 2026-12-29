---
name: "Tactile Hold-to-Confirm Action Button"
rounded: "full"
colors:
  matte_studio_charcoal: "#0D0F13"
  anodized_chassis_slate: "#151820"
  recessed_track_obsidian: "#0B0D11"
  machined_pill_graphite: "#1C2029"
  titanium_hairline_border: "#2A303C"
  tungsten_snow_ink: "#F4F6FA"
  machined_steel_muted: "#8B93A6"
  signal_vermilion_purge: "#F97316"
  vault_telemetry_cyan: "#38BDF8"
  lock_in_confirm_emerald: "#10B981"
typography:
  primary_hold_button_action_label_confirmation_morph_copy: { family: "Space Grotesk", weights: [500, 600, 700] }
  preset_switcher_tabs_undo_action_controls_popover_labels: { family: "Inter", weights: [400, 500, 600] }
  target_resource_identifiers_live_hold_percentage_keycap_badge_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE compact machined tactile action cluster dead-center on uniform #0D0F13 with generous matte charcoal gallery whitespace all around. At 1440x900 desktop, the centered cluster occupies realistic reusable UI proportions: width 432px (max-w-[432px]), internal padding 20px, containing a 40px-tall 3-way segmented preset bar, a 28px single-line target telemetry row, and a 64px-tall full-width machined hold-to-confirm pill button (total cluster height ~206px), leaving clean framing for thumbnails and interactive inspection. At 390x844 mobile, the cluster scales smoothly within calc(100vw - 24px) with >=44px touch targets on presets, hold pill, and undo action, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px precision chamfered cluster chassis, 9999px full-pill segmented preset track and sliding active indicator, 9999px full-pill machined hold-to-confirm button and inline Undo pill, 6px recessed SPACE keycap badge, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Tactile Hold-to-Confirm Action Button — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure matte charcoal solid canvas (#0D0F13) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Features a compact machined tactile action confirmation cluster containing: (1) a 3-way segmented action preset switcher ('Purge Cache', 'Transfer Vault', 'Publish Release') displaying realistic target telemetry ([PURGE_TARGET], [VAULT_TARGET], [RELEASE_TARGET]); (2) a precision machined hold-to-confirm pill button supporting both pointer/touch press-and-hold and Spacebar hold ([HOLD_SECONDS]s default duration) with synchronized SVG radial progress ring + directional interior sweep progress fill, a subtle micro-vibration tension curve ramping between 65% and 100%, a crisp lock-in confirmation state morph ('Confirmed · Snapshot Purged' for Purge Cache, 'Confirmed · Vault Transferred' for Transfer Vault, 'Confirmed · Release Published' for Publish Release) with an instant 'Undo' reset button, and damped smooth spring-back on early release; and (3) user-gesture Web Audio synthesis producing a subtle rising harmonic hum during hold and a crisp tactile lock click on completion. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer live inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, frontend developers, and product designers building high-stakes confirmation flows in developer tools, cloud consoles, and fintech apps.
- Tone: Precision machined dark industrial craft — tactile, restrained, high-contrast, and mechanically satisfying.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Studio Charcoal** `#0D0F13` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or patterns
- **Anodized Chassis Slate** `#151820` — Compact machined action confirmation cluster housing surface with subtle specular top edge
- **Recessed Track Obsidian** `#0B0D11` — Segmented preset switcher recessed well and recessed keycap badge fill
- **Machined Pill Graphite** `#1C2029` — Resting hold-to-confirm pill surface with precision chamfer border
- **Titanium Hairline Border** `#2A303C` — 1px structural outlines on the cluster chassis, pill rim, and corner chrome capsule
- **Tungsten Snow Ink** `#F4F6FA` — High-contrast button action label, active preset text, and confirmed status text
- **Machined Steel Muted** `#8B93A6` — Target telemetry metadata, inactive preset tabs, and keyboard hint copy
- **Signal Vermilion Purge** `#F97316` — Primary accent for Purge Cache radial ring, directional sweep leading edge, and destructive LED
- **Vault Telemetry Cyan** `#38BDF8` — Primary accent for Transfer Vault radial ring, directional sweep fill, and active status dot
- **Lock-In Confirm Emerald** `#10B981` — Confirmed state morph ring, checkmark emblem, Publish Release accent, and lock verification glow

## Typography
- **Primary hold button action label & confirmation morph copy** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Preset switcher tabs, undo action & Controls popover labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Target resource identifiers, live hold percentage, keycap badge & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE compact machined tactile action cluster dead-center on uniform #0D0F13 with generous matte charcoal gallery whitespace all around. At 1440x900 desktop, the centered cluster occupies realistic reusable UI proportions: width 432px (max-w-[432px]), internal padding 20px, containing a 40px-tall 3-way segmented preset bar, a 28px single-line target telemetry row, and a 64px-tall full-width machined hold-to-confirm pill button (total cluster height ~206px), leaving clean framing for thumbnails and interactive inspection. At 390x844 mobile, the cluster scales smoothly within calc(100vw - 24px) with >=44px touch targets on presets, hold pill, and undo action, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered machined UI geometry, crisp custom inline SVG radial progress ring and animated lock-in checkmark, tactile inner top-highlight shadows, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 24px precision chamfered cluster chassis, 9999px full-pill segmented preset track and sliding active indicator, 9999px full-pill machined hold-to-confirm button and inline Undo pill, 6px recessed SPACE keycap badge, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Matte Charcoal Studio Stage (min-h-[100dvh] w-full bg-[#0D0F13] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Segmented Action Preset Switcher & Target Strip (Cluster wrapper: w-full max-w-[432px] rounded-[24px] border border-[#2A303C] bg-[#151820] p-5 shadow-[0_24px_60px_-20px_rgba(0,0,0,0.75),inset_0_1px_0_rgba(255,255,255,0.06)]. Preset bar: relative grid grid-cols-3 rounded-full bg-[#0B0D11] p-1 border border-[#222733]. Telemetry strip: mt-4 mb-3 flex items-center justify-between gap-2 px-1 text-[11px] font-mono.)
- Precision Machined Hold-to-Confirm Pill Button (Relative w-full h-[64px] rounded-full border border-[#2F3644] bg-[#1C2029] px-3.5 flex items-center justify-between gap-3 select-none touch-none overflow-hidden shadow-[0_10px_28px_-10px_rgba(0,0,0,0.65),inset_0_1px_0_rgba(255,255,255,0.08)].)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#2A303C] bg-[#151820] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.8)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#252A36] bg-[#0B0D12] text-[#F4F6FA]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, grids, or ambient radial glows across the default #0D0F13 matte charcoal studio canvas; keep the outer canvas strictly uniform solid #0D0F13.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use real brand trademarks, logos, or commercial hardware silhouettes anywhere in copy, icons, or presets.
- Don't: Do NOT display any calendar years or dates anywhere in visible UI copy.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT trigger Spacebar hold while an input or drawer control has focus, and always release hold cleanly on window blur or pointer cancel.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Sliding segmented preset pill: switching between Purge Cache, Transfer Vault, and Publish Release glides a machined active indicator pill smoothly over 220ms cubic-bezier(0.22, 1, 0.36, 1) while crossfading target metadata and accent spectrum.
- Dual-channel 60fps hold progress ramp: holding the machined pill via pointer or Spacebar sweeps an interior translucent fill from 0% to 100% with a luminous 1.5px leading hairline in lockstep with a 36px SVG radial progress ring around the left emblem.
- Micro-vibration tension curve: between 65% and 100% hold progress, a restrained high-frequency micro-tremor builds tactile tension (ramping up to +/-1.6px horizontally) before locking cleanly at 100% with a subtle 0.985 -> 1.015 -> 1.0 mechanical detent.
- Damped spring-back release: releasing before 100% smoothly retracts both radial ring and interior sweep back to 0% over ~260ms ease-out so canceled holds feel fluid and controlled.
- Confirmation state morph & Undo reset: reaching 100% morphs the emblem smoothly into an animated SVG checkmark, flashes a crisp radial pulse ring, shifts the pill into its locked confirmation state ('Confirmed · Snapshot Purged') and reveals a crisp inline 'Undo' reset button.
- User-gesture Web Audio tension & lock: subtle rising harmonic hum tracks live hold percentage and resolves into a crisp dual-stage mechanical lock click and soft chime at 100%, honoring mute and prefers-reduced-motion.

## Imagery
100% precision code-rendered machined UI geometry, crisp custom inline SVG radial progress ring and animated lock-in checkmark, tactile inner top-highlight shadows, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Tone
Precision machined dark industrial craft — tactile, restrained, high-contrast, and mechanically satisfying.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-hold-to-confirm-action-button · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
