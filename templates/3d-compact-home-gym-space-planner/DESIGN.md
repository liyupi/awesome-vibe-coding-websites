---
name: "3D Compact Home Gym Space Planner"
rounded: "none"
colors:
  tactical_carbon: "#0A0C10"
  armored_slate: "#131720"
  console_steel: "#1C2230"
  hyper_volt_lime: "#C6FF00"
  signal_crimson: "#FF3B5C"
  telemetry_cyan: "#2CE5FF"
  bone_white: "#F2F5FA"
  gunmetal_border: "#2A3244"
typography:
  tactical_display_headings_and_hud_section_headers: { family: "Chakra Petch", weights: [500, 600, 700] }
  body_copy_and_control_descriptions: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  dimensions_clearance_telemetry_and_bom_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport command workbench (desktop height calc(100vh - 60px), min-height 640px) with tight 12px–16px HUD padding, 8px–10px grid card gaps, and 64px vertical rhythm for the structural specs band below."
radius: "Angular tactical geometry: 4px–6px sharp chamfered panels and control buttons, 2px telemetry progress bars, 4px badge chips."
---

# 3D Compact Home Gym Space Planner — Design System

## Overview
An interactive Three.js 3D home strength studio and power-rack space planner for [BRAND] in a Tactical Esports dark HUD aesthetic. Visitors dial in room dimensions, snap and rotate strength gear onto vulcanized rubber flooring, test foldable rack deployment, verify barbell and ceiling clearance alerts in real time, and export an itemized equipment bill of materials.

- Audience: Home lifters converting garages or spare rooms, boutique fitness outfitters, personal training studios, and custom strength equipment makers.
- Tone: Tactical, razor-sharp, engineered, athletic, and data-dense without visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Tactical Carbon** `#0A0C10` — Primary viewport surround and deep dark background
- **Armored Slate** `#131720` — Primary HUD command rail, top bar, and equipment module cards
- **Console Steel** `#1C2230` — Elevated interactive cards, active inputs, and segmented trays
- **Hyper-Volt Lime** `#C6FF00` — Primary tactical highlight for active selections, safe clearance zones, primary CTA button, and LED trim
- **Signal Crimson** `#FF3B5C` — Second strong hero accent for collision warnings, tight barbell clearance envelopes, and peak load alerts
- **Telemetry Cyan** `#2CE5FF` — Secondary data accent for dimension callouts, lighting controls, and camera view presets
- **Bone White** `#F2F5FA` — High-contrast primary UI typography and numeric readouts
- **Gunmetal Border** `#2A3244` — Crisp 1px angular dividers and chamfered HUD panel frames

## Typography
- **Tactical display headings and HUD section headers** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Body copy and control descriptions** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Dimensions, clearance telemetry, and BOM pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport command workbench (desktop height calc(100vh - 60px), min-height 640px) with tight 12px–16px HUD padding, 8px–10px grid card gaps, and 64px vertical rhythm for the structural specs band below.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js architectural strength gear, vulcanized rubber tile textures, matte concrete cutaway walls, and overhead LED light fixtures paired with crisp Lucide icons — zero external image URLs.

## Shapes
- Border radius: Angular tactical geometry: 4px–6px sharp chamfered panels and control buttons, 2px telemetry progress bars, 4px badge chips. (token: `none`)

## Components
- Tactical Top Command Bar (Sticky 60px top bar in #131720 with 1px #2A3244 bottom border and thin 2px volt/crimson status accent edge. On 390px mobile, compresses room tag cleanly and preserves brand mark, status beacon dot, audio toggle, and BOM button without horizontal clipping.)
- 3D Strength Studio Viewport & Tactical HUD Workbench (Desktop (>= 1024px): CSS Grid 1fr 380px filling calc(100vh - 60px) with min-height 640px. Mobile (390px): 3D viewport on top (48vh, min 340px) with compact camera & clearance pills; below sits the tabbed command rail with 44px+ touch targets, tactile sliders, and sticky BOM action bar with zero horizontal overflow.)
- Engineering & Floor-Load Specification Deck (Centered max-w-6xl container on #0A0C10 with 64px vertical padding; 3-column bento row collapsing cleanly to 1 column on mobile 390px.)
- Itemized Equipment BOM & Floor-Load Modal (Centered dark armored modal (max-w-2xl, max-h-88vh) in #131720 with #2A3244 borders, tabular monospace columns, and full-width mobile drawer adaptation at 390px.)
- Tactical Studio Footer (3-column responsive grid collapsing cleanly to single column on mobile 390px.)

## Do's and Don'ts
- Don't: Never set failIfMajorPerformanceCaveat: true on WebGLRenderer; ensure the Three.js 3D gym renders immediately on frame 1 in both hardware and software WebGL.
- Don't: Never reference real fitness equipment brands, strength hardware companies, or connected cardio bike brands, and avoid recognizable commercial cardio-bike silhouettes.
- Don't: Never load external images, HDRIs, 3D models, fonts, icons, or scripts from remote CDNs.
- Don't: Never display calendar years or dates anywhere in the UI, footer, or BOM export.
- Don't: Never use bare href='./' links; use valid fragment anchors (#specs) or button actions.
- Don't: Never include backend API calls, server form submissions, analytics, or production source maps.
- Don't: Never hide content with clip-path or opacity: 0 waiting for IntersectionObserver triggers.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] footer link.

## Motion
- Smooth damped Three.js OrbitControls with 480ms ease-out camera sweeps between Tactical 3/4, Top Blueprint, Rack Close-Up, and Corner Wide presets
- Live animated folding-rack kinematics smoothly pivoting side arms inward against the rear concrete wall when toggled to Parked Mode
- Crisp 120ms snap translations as equipment moves on the 0.5 ft tactical floor grid with instant clearance zone re-evaluation
- Subtle pulsing crimson #FF3B5C perimeter highlight on any colliding module or obstructed barbell sleeve zone
- Respect prefers-reduced-motion by disabling ambient glow pulses and snapping camera presets cleanly

## Imagery
100% procedural Three.js architectural strength gear, vulcanized rubber tile textures, matte concrete cutaway walls, and overhead LED light fixtures paired with crisp Lucide icons — zero external image URLs.

## Tone
Tactical, razor-sharp, engineered, athletic, and data-dense without visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-compact-home-gym-space-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
