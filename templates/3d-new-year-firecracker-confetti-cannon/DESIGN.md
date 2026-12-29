---
name: "3D New Year Firecracker Confetti Cannon"
rounded: "full"
colors:
  warm_obsidian_stage: "#0D090B"
  velvet_garnet_shadow: "#240D13"
  vermilion_firecracker: "#D72638"
  brushed_brass_gold: "#F2C96B"
  luminous_ember_amber: "#FF9E3D"
  champagne_ivory_ink: "#FFF6E5"
  muted_bronze_slate: "#B8A69A"
  midnight_champagne_mood: "#090B14"
  jade_vermilion_mood: "#081210"
typography:
  floating_blessing_marquee_headline_brand_wordmark_and_finale_titles: { family: "Fraunces", weights: [600, 700, 800] }
  wish_sublines_dock_controls_and_customization_drawer_labels: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_pop_salute_telemetry_recording_countdown_timer_and_keyboard_hints: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh viewport with zero scrollbars and zero overflow. Top floating translucent bar sits 14px inset (52px tall); floating Blessing Marquee centers gracefully in the upper 14%–26% of the stage leaving clear breathing room for the suspended 3D firecracker string and twin foreground brass cannons; tactile bottom Celebration Dock floats 20px above the lower edge; collapsible Customize & Export glass drawer slides in from the right (360px wide on desktop, crisp bottom sheet max-h-[78dvh] on 390x844 mobile)."
radius: "9999px tactile floating pill buttons, top telemetry capsule, and bottom dock; 18px frosted obsidian-gold blessing marquee plaque and slide-out studio drawer; 12px mood swatch cards and preset wish chips."
---

# 3D New Year Firecracker Confetti Cannon — Design System

## Overview
Build [BRAND], a joyful full-viewport Three.js 3D eco-friendly digital firecracker string, dual brushed-brass confetti cannons, and personalized New Year blessing stage. On a warm obsidian celebration theatre with procedural metallic PBR reflections, visitors drag or click the dangling braided silk ignition cord to trigger a bottom-to-top cascade of firecracker pops, warm light flashes, and glowing ember showers, or click/hold/press Space to rapid-fire twin articulated brass party cannons launching instanced 3D gold-foil ribbons and crimson streamers with aerodynamic flutter physics. Include an editable floating New Year blessing marquee ([BLESSING_TEXT], [WISH_SUBLINE], [SENDER_NAME]), 4 festive color moods, procedural Web Audio API sound synthesis (crisp firecracker crackle, festive drumroll, pneumatic cannon thump, and celebratory brass-bell fanfare with an instant top-bar mute toggle), self-contained #wish= shareable greeting URLs, and 1-click offline capture for both a 15-second 60fps choreographed WebM greeting video and a crisp 2x PNG snapshot with the custom blessing composited cleanly. Keep every label and blessing evergreen with zero hardcoded calendar years or dates.

- Audience: Creators, friends, families, indie makers, and festive communities sending interactive 3D New Year greetings and sharing celebration clips on social feeds.
- Tone: Cinematic, celebratory, warm and playful — dark obsidian theatrical polish illuminated by gleaming brushed brass, vermilion silk, and luminous gold sparks.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Obsidian Stage** `#0D090B` — Primary velvet obsidian 3D theatre backdrop and reflective polished stage floor
- **Velvet Garnet Shadow** `#240D13` — Warm radial theatrical horizon glow and translucent floating HUD glass backdrop
- **Vermilion Firecracker** `#D72638` — Hero 3D lacquered firecracker bodies, braided silk tassel, crimson streamers, and primary Pull Cord CTA
- **Brushed Brass Gold** `#F2C96B` — Hero twin brushed-brass confetti cannons, firecracker gold foil endcaps, marquee typography, and ribbon highlights
- **Luminous Ember Amber** `#FF9E3D` — Dynamic point-light ignition flashes, sizzling fuse sparks, and glowing ember particle cascades
- **Champagne Ivory Ink** `#FFF6E5` — High-contrast readable marquee sublines, top bar labels, and drawer typography exceeding WCAG AA on dark obsidian
- **Muted Bronze Slate** `#B8A69A` — Secondary telemetry counters, keyboard shortcut badges, and quiet studio labels
- **Midnight Champagne Mood** `#090B14` — Alternate Midnight Champagne stage mood paired with #F4D58D champagne foil and #F26B8A rose streamers
- **Jade Vermilion Mood** `#081210` — Alternate Jade & Vermilion stage mood paired with #E63946 crackers, #E8BC5E antique brass, and #6EE7B7 celadon sparks

## Typography
- **Floating blessing marquee headline, brand wordmark, and finale titles** — Fraunces (OFL), weights 600/700/800. Self-host the font files.
- **Wish sublines, dock controls, and customization drawer labels** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live pop/salute telemetry, recording countdown timer, and keyboard hints** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh viewport with zero scrollbars and zero overflow. Top floating translucent bar sits 14px inset (52px tall); floating Blessing Marquee centers gracefully in the upper 14%–26% of the stage leaving clear breathing room for the suspended 3D firecracker string and twin foreground brass cannons; tactile bottom Celebration Dock floats 20px above the lower edge; collapsible Customize & Export glass drawer slides in from the right (360px wide on desktop, crisp bottom sheet max-h-[78dvh] on 390x844 mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Three.js 3D WebGL craft: a suspended gold-ringed lantern header beam holding 32 glossy crimson paper firecrackers with metallic gold endcaps and a dangling braided silk tassel; twin left-and-right articulated brushed-brass & garnet swivel cannons with flared bells, engraved collar rings, and dark walnut carriages; reflective obsidian stage floor with soft golden spotlight pools; instanced 3D metallic gold-foil ribbons, crimson silk streamers, and additive golden spark cascades; plus procedural PMREM RoomEnvironment reflections. Zero external 3D models, HDRIs, or photographs.

## Shapes
- Border radius: 9999px tactile floating pill buttons, top telemetry capsule, and bottom dock; 18px frosted obsidian-gold blessing marquee plaque and slide-out studio drawer; 12px mood swatch cards and preset wish chips. (token: `full`)

## Components
- Full-Viewport Three.js Celebration Stage (Fixed full-bleed canvas container (inset-0, w-screen, h-[100dvh], touch-none during active cord drag) dynamically adjusting camera FOV and framing between 1440x900 widescreen desktop (generous dual-cannon wingspan + tall central string) and 390x844 vertical mobile (tightened camera distance so the floating marquee, full firecracker string, dangling silk cord, and both brass cannon muzzles stay completely visible inside the frame without cropping).)
- Floating Translucent Top Header & Telemetry Bar (Floating translucent obsidian-glass top bar positioned 12px from top (max-w-7xl mx-auto, px-3 sm:px-5, h-13) with subtle gold hairline border and pointer-events-auto controls while leaving the surrounding stage clickable. At 390px mobile, compactly show emblem + icon-labelled SFX toggle, Share button, and Customize trigger with >=44px tap targets and zero horizontal overflow.)
- Editable Floating New Year Blessing Marquee (Centered floating overlay positioned in the upper safe zone (top-[72px] sm:top-[78px], max-w-[92vw] sm:max-w-[540px], px-5 py-3) with clean contrast against the obsidian theatre and zero obstruction of the firecracker string or silk tassel below.)
- Tactile Bottom Celebration Control Dock (Fixed bottom floating pill dock (bottom-4 sm:bottom-5 left-1/2 -translate-x-1/2, max-w-[95vw]) using crisp flex row with >=44px touch heights and clean iconography so it feels effortless on 390px mobile thumbs and 1440px desktop cursors alike.)
- Collapsible Wish, Mood & Export Studio Drawer (Collapsible right-side frosted obsidian glass drawer on desktop (w-[360px], top-16 bottom-4 right-4, rounded-2xl, internal scroll) and slide-up rounded bottom sheet on 390px mobile (inset-x-2 bottom-2 max-h-[78dvh]) with clear close X button and Escape key dismiss.)

## Do's and Don'ts
- Don't: Never include any hardcoded calendar year (2025, 2026, 2027, 2028, or any four-digit year) or specific calendar date (Jan 1, Dec 31) anywhere in titles, floating marquee blessings, preset wishes, HTML titles, share payloads, WebM recordings, or exported PNGs.
- Don't: Never mention real commercial brands, trademarks, or recognizable commercial packaging anywhere in code, copy, or presets.
- Don't: Never load Three.js, HDRIs, fonts, icons, or MP3/WAV audio from external CDNs; self-host everything locally and synthesize all celebration sounds via Web Audio API.
- Don't: Never auto-play Web Audio before the first user gesture, and never omit the immediately visible mute/unmute toggle in the top bar.
- Don't: Never open the customization drawer expanded by default on initial load; let the full-viewport 3D obsidian stage, firecracker string, dual brass cannons, and floating blessing marquee breathe immediately on first paint.
- Don't: Never leave WebGL preserveDrawingBuffer disabled or allow 2x PNG / 15s WebM exports to produce blank black frames; render the WebGL frame and personalized blessing marquee deterministically onto the composite capture canvas.
- Don't: Never use a backend, database, server API, or analytics script, and never emit source maps in production (vite.config.ts build.sourcemap: false) or copy src/ into dist/.
- Don't: Never allow horizontal overflow, clipped dock buttons, or cropped brass cannons/firecracker string on 390x844 mobile or 1440x900 desktop.
- Don't: Never scatter copy across components; keep all UI copy, variable defaults, 6 evergreen blessing presets, and 4 festive color moods in src/content.ts.
- Don't: Never mention VibeFather anywhere in the UI except the optional [CREDIT] footer link.

## Motion
- Silk ignition cord spring drag & recoil: pulling the dangling 3D silk tassel stretches the braided cord vertically with elastic resistance, igniting an ascending white-gold sizzling fuse spark once released past threshold (or clicked).
- Sequential firecracker cascade: 32 helically braided crimson-gold crackers pop rapidly from bottom to top over ~4.2 seconds with randomized rhythmic micro-timing, synchronized warm amber PointLight flash pulses, subtle camera micro-impulse (disabled under prefers-reduced-motion), and damped pendulum sway across the remaining string.
- Twin brushed-brass cannon recoil & flutter physics: barrels track pointer tilt gently, snap backward along their firing axis on launch with 240ms damped spring recovery, and propel instanced 3D gold-foil ribbons and crimson streamers with sinusoidal aerodynamic flutter, swirling curl turbulence, gravity, and reflective obsidian floor settling.
- Choreographed 15-second WebM salute show: clicking '15s WebM' triggers an automated celebratory camera push-in, full firecracker string ignition, alternating and synchronized dual-cannon confetti volleys, and a drifting golden ribbon finale while streaming 60fps frames into MediaRecorder.
- Respect prefers-reduced-motion everywhere by disabling camera recoil shake, moderating flash intensity, and rendering calm glowing ember drift.

## Imagery
100% original procedural Three.js 3D WebGL craft: a suspended gold-ringed lantern header beam holding 32 glossy crimson paper firecrackers with metallic gold endcaps and a dangling braided silk tassel; twin left-and-right articulated brushed-brass & garnet swivel cannons with flared bells, engraved collar rings, and dark walnut carriages; reflective obsidian stage floor with soft golden spotlight pools; instanced 3D metallic gold-foil ribbons, crimson silk streamers, and additive golden spark cascades; plus procedural PMREM RoomEnvironment reflections. Zero external 3D models, HDRIs, or photographs.

## Tone
Cinematic, celebratory, warm and playful — dark obsidian theatrical polish illuminated by gleaming brushed brass, vermilion silk, and luminous gold sparks.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-new-year-firecracker-confetti-cannon · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
