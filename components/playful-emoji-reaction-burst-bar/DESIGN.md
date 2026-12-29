---
name: "Playful Emoji Reaction Burst Bar"
rounded: "full"
colors:
  pure_studio_white: "#FFFFFF"
  porcelain_capsule_surface: "#FFFFFF"
  cloud_pill_hover: "#F4F6FA"
  crisp_hairline_border: "#E4E7EE"
  obsidian_ink_primary: "#111827"
  cool_slate_secondary: "#64748B"
  joyful_coral_rose: "#FF4D6D"
  sunburst_tangerine: "#FF7A2F"
  electric_iris_violet: "#7C3AED"
  cobalt_sky_accent: "#2563EB"
typography:
  reaction_labels_popover_header_combo_burst_badge: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  controls_popover_options_status_copy: { family: "Inter", weights: [400, 500, 600] }
  tabular_reaction_counts_combo_multipliers_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE crisp floating reaction capsule dock dead-center on uniform #FFFFFF with generous pure white gallery whitespace on all sides. At 1440x900 desktop, the floating capsule dock occupies a realistic reusable UI width of ~580px-640px and height of 62px (padded 8px around 46px tall reaction pills with 6px horizontal gap, plus a 1px vertical divider and 42px circular '+ More' trigger), allowing ample vertical clearance above for the floating tooltip, combo multiplier badge, physics burst canvas, and 276px-wide '+ More' popover. At 390x844 mobile, the dock wraps cleanly into a balanced compact 2-row rounded-[26px] pill container within calc(100vw - 24px) with >=44px touch targets and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "9999px full capsule floating reaction dock (26px rounded container on narrow mobile wrap), 9999px individual reaction counter pills and circular '+ More' trigger, 9999px combo multiplier pill and hover tooltips, 20px expandable quick-reaction popover with 12px inner icon cells, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Playful Emoji Reaction Burst Bar — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp pure white canvas (#FFFFFF) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Features a floating tactile reaction capsule dock containing 6 completely original hand-crafted multi-color SVG reaction badges with live tabular-nums counter pills (pre-populated with lively starter counts [COUNT_LOVE], [COUNT_FIRE], [COUNT_CLAP], [COUNT_SPARK], 11, and 7, with two subtly active on load), smooth pointer-proximity spring magnification lifting hovered and neighboring badges, a multi-tap combo counter (x2, x3, x5+) launching 60fps unclipped physics particle burst sprites, an expandable '+ More' quick-reaction popover ([POPOVER_TITLE]) with 8 extra custom SVG reactions that add live to the dock, and cheerful user-gesture Web Audio pentatonic pop ticks. Mute toggle, Controls popover, and clean copyable shadcn/Tailwind React TypeScript Code drawer live inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Frontend developers, design engineers, product designers, and indie makers seeking a joyful, drop-in interactive reaction bar component.
- Tone: Playful, crisp, minimal pure-white studio craft with elastic spring joy and razor-sharp vector detail.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Studio White** `#FFFFFF` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero background gradients or patterns
- **Porcelain Capsule Surface** `#FFFFFF` — Floating reaction capsule dock and expandable quick-picker popover body
- **Cloud Pill Hover** `#F4F6FA` — Subtle resting hover wash behind unactivated reaction pills and popover cells
- **Crisp Hairline Border** `#E4E7EE` — 1px precision border around the floating reaction capsule, popover, and bottom-right corner chrome pill
- **Obsidian Ink Primary** `#111827` — High-contrast reaction counters, floating hover tooltip pills, and crisp button labels
- **Cool Slate Secondary** `#64748B` — Muted unactivated pill counters, divider accents, and popover micro-headings
- **Joyful Coral Rose** `#FF4D6D` — Love Heart badge primary fill, active rose pill highlight ring (#FFF1F4 tint), and combo burst particles
- **Sunburst Tangerine** `#FF7A2F` — Fire Flame & Bravo Clap warm glow, mid-streak combo badge gradient, and confetti sparks
- **Electric Iris Violet** `#7C3AED` — Mind-Blown Spark badge accent, active violet pill ring (#F5F3FF tint), and high-combo milestone shimmer
- **Cobalt Sky Accent** `#2563EB` — Ship-It Rocket accent, focus-visible ring, and active popover selection check highlight

## Typography
- **Reaction labels, popover header & combo burst badge** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Controls popover options & status copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular reaction counts, combo multipliers & TSX code snippet** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE crisp floating reaction capsule dock dead-center on uniform #FFFFFF with generous pure white gallery whitespace on all sides. At 1440x900 desktop, the floating capsule dock occupies a realistic reusable UI width of ~580px-640px and height of 62px (padded 8px around 46px tall reaction pills with 6px horizontal gap, plus a 1px vertical divider and 42px circular '+ More' trigger), allowing ample vertical clearance above for the floating tooltip, combo multiplier badge, physics burst canvas, and 276px-wide '+ More' popover. At 390x844 mobile, the dock wraps cleanly into a balanced compact 2-row rounded-[26px] pill container within calc(100vw - 24px) with >=44px touch targets and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom hand-crafted multi-color inline SVG reaction badges (14 distinct original vector icons with layered highlights, crisp 1.5px detail strokes, and joyful geometric charm) paired with live HTML5 Canvas geometric burst particles and Lucide UI chrome icons (zero OS Unicode emojis, zero photographs, zero external network assets).

## Shapes
- Border radius: 9999px full capsule floating reaction dock (26px rounded container on narrow mobile wrap), 9999px individual reaction counter pills and circular '+ More' trigger, 9999px combo multiplier pill and hover tooltips, 20px expandable quick-reaction popover with 12px inner icon cells, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure White Studio Stage (min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Floating Reaction Capsule Dock (Relative inline-flex flex-wrap sm:flex-nowrap items-center justify-center gap-1.5 rounded-[26px] sm:rounded-full border border-[#E4E7EE] bg-white px-2.5 py-2 shadow-[0_14px_38px_-12px_rgba(15,23,42,0.12),0_2px_6px_rgba(15,23,42,0.04)] max-w-[calc(100vw-24px)].)
- Expandable '+ More' Quick Reaction Popover (Absolute bottom-[calc(100%+12px)] right-0 z-30 w-[280px] max-w-[calc(100vw-32px)] rounded-[20px] border border-[#E4E7EE] bg-white p-3 shadow-[0_22px_52px_-14px_rgba(15,23,42,0.18),0_4px_12px_rgba(15,23,42,0.05)].)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E4E7EE] bg-white p-4 shadow-[0_20px_50px_-14px_rgba(15,23,42,0.16)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#1E293B] bg-[#0F172A] text-[#F8FAFC]; both dismiss on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, fake social post card wrapper, sidebar, open control bar, or page footer anywhere on the studio stage.
- Don't: Do NOT put background gradients, radial blobs, or patterned grids across the default #FFFFFF studio canvas; keep the outer studio backdrop strictly uniform pure solid #FFFFFF.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use OS native Unicode emoji characters for the reaction badges or pull any external emoji PNG/SVG CDN; draw all 14 reaction badges as crisp, colorful, 100% original inline SVG components.
- Don't: Do NOT clip physics particle bursts, hovering badges, combo counters, or the '+ More' popover with overflow-hidden on the reaction dock.
- Don't: Do NOT display any calendar years or dates anywhere in visible UI copy.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the component behind scroll or IntersectionObserver opacity-0 gating.

## Motion
- Pointer-proximity spring magnification: sweeping the pointer across the desktop reaction dock smoothly lifts (-7px) and magnifies hovered badges up to 1.38x with Gaussian falloff across adjacent pills at 60fps, settling smoothly back to 1.0x on pointer leave.
- Elastic tap squash-and-stretch + rolling count bump: clicking a reaction compresses the SVG badge briefly (scale 0.86) before springing outward (1.24 -> 1.0) while the tabular-nums counter slides smoothly upward to the new value.
- Escalating multi-tap combo counter: consecutive taps within 1.4 seconds pop a vibrant floating combo pill (x2, x3, x5, x10+) directly above the clicked reaction, escalating color energy and playful micro-tilt with each tap before gently fading away once the streak rests.
- Unclipped 60fps Canvas physics particle bursts: each click emits 14-24 colorful custom-drawn sprites (4-point stars, mini hearts, rounded confetti pills, expanding ripple ring, and floating '+1' echoes) with buoyant upward impulse, gravity arc, angular velocity, and smooth alpha decay.
- Spring-animated '+ More' quick reaction popover: clicking '+' pops the 4x2 extra SVG reaction grid cleanly above the right edge of the dock over 200ms cubic-bezier(0.22, 1, 0.36, 1); picking an icon inserts it smoothly into the dock with an immediate burst.
- User-gesture Web Audio pentatonic pops: ascending pitch bubble/marimba pop ticks scale with the active combo streak, plus a soft chime on x5/x10 milestones and subtle popover click, respecting mute and prefers-reduced-motion.

## Imagery
100% custom hand-crafted multi-color inline SVG reaction badges (14 distinct original vector icons with layered highlights, crisp 1.5px detail strokes, and joyful geometric charm) paired with live HTML5 Canvas geometric burst particles and Lucide UI chrome icons (zero OS Unicode emojis, zero photographs, zero external network assets).

## Tone
Playful, crisp, minimal pure-white studio craft with elastic spring joy and razor-sharp vector detail.

---
— Prompt by VibeFather · https://vibefather.ai/t/playful-emoji-reaction-burst-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
