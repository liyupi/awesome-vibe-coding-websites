---
name: "Mobile Biometric PIN Keypad Sheet"
rounded: "full"
colors:
  matte_obsidian_stage: "#0A0B0F"
  smoked_glass_sheet: "#141720"
  glass_keycap_fill: "#1C202E"
  ice_cyan_beam: "#38BDF8"
  electric_indigo_halo: "#6366F1"
  luminous_emerald: "#10B981"
  signal_crimson: "#F43F5E"
  pure_frost_ink: "#F8FAFC"
  muted_steel: "#94A3B8"
typography:
  sheet_heading_keypad_numerals: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  demo_passcode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Viewport fills 100svh with pure #0A0B0F canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[356px] dark-glass sheet fits 390px mobile with 0px overflow. Sheet internal padding 24px horizontal x 20px vertical; top handle pill 36px x 4px; vault orb 54px; 6 PIN dot indicators spaced 14px apart; 3x4 circular keypad grid using 68px circular keys (64px on narrow mobile) with 14px column/row gap."
radius: "Dark-glass keypad sheet 32px (rounded-[32px]), circular glass number keys 9999px (full circle), PIN dot sockets 9999px, vault status orb 9999px, corner Controls & Code bar 9999px, collapsible drawer cards 20px."
---

# Mobile Biometric PIN Keypad Sheet — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Biometric PIN Keypad Sheet centered on a deep matte obsidian studio backdrop (#0A0B0F). Inside a sculpted smoked dark-glass sheet sit a geometric vault status orb, [SHEET_TITLE] heading, subtle monospace demo code cue ([DEMO_PIN]), 6 animated circular PIN dot indicators, and a tactile 3x4 circular glass keypad featuring pointer-localized radial press ripples, wrong-PIN damped horizontal spring shake, a one-tap biometric pulse-ring scan authentication flow (Fingerprint or Optical Face icon), luminous emerald (#10B981) unlock morph, and synthesized Web Audio feedback. All playground triggers, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Fintech design engineers, security product teams, and dark-mode UI developers crafting tactile authentication sheets and passcode micro-interactions.
- Tone: Precision dark security craft, smoked obsidian optical glass, restrained luminous feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Obsidian Stage** `#0A0B0F` — Pure uniform zero-chrome deep obsidian studio backdrop across the full viewport
- **Smoked Glass Sheet** `#141720` — Translucent dark glass keypad sheet housing (rgba(20,23,32,0.86) + 24px blur) with crisp 1px specular rim
- **Glass Keycap Fill** `#1C202E` — Circular tactile glass keypad button surface (rgba(255,255,255,0.055)) lifting softly on hover and radial press
- **Ice Cyan Beam** `#38BDF8` — Primary luminous accent ([ACCENT_HEX]) for active PIN dot focus ring, biometric radar pulse rings, and scan sweep
- **Electric Indigo Halo** `#6366F1` — Subtle secondary ambient glow paired with Ice Cyan on the top vault emblem and biometric pulse aura
- **Luminous Emerald** `#10B981` — Unlock morph state illuminating the status orb, animated SVG checkmark, PIN dots, and top sheet radial sheen
- **Signal Crimson** `#F43F5E` — Wrong-PIN error flash on the 6 dot indicators, status orb border, and concise retry message
- **Pure Frost Ink** `#F8FAFC` — High-contrast keypad numerals, sheet heading, and filled PIN dot cores
- **Muted Steel** `#94A3B8` — Micro keypad sub-letters (ABC..WXYZ), subtle demo PIN cue, and secondary drawer labels

## Typography
- **Sheet Heading & Keypad Numerals** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Demo Passcode & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh with pure #0A0B0F canvas, centered flex layout, 12px horizontal safety padding (px-3) so the max-w-[356px] dark-glass sheet fits 390px mobile with 0px overflow. Sheet internal padding 24px horizontal x 20px vertical; top handle pill 36px x 4px; vault orb 54px; 6 PIN dot indicators spaced 14px apart; 3x4 circular keypad grid using 68px circular keys (64px on narrow mobile) with 14px column/row gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted smoked obsidian optical glass surfaces, hairline specular top highlights, luminous radial ambient glows, geometric Lucide icons, and smooth SVG checkmark/radar geometry. Zero photographs, zero remote assets, zero fake phone bezels.

## Shapes
- Border radius: Dark-glass keypad sheet 32px (rounded-[32px]), circular glass number keys 9999px (full circle), PIN dot sockets 9999px, vault status orb 9999px, corner Controls & Code bar 9999px, collapsible drawer cards 20px. (token: `full`)

## Components
- Pure Obsidian Studio Stage & Biometric PIN Keypad Sheet (Full-viewport min-h-screen w-full bg-[#0A0B0F] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden. Centered dark frosted sheet w-full max-w-[356px] rounded-[32px] bg-[#141720]/[0.88] backdrop-blur-2xl border border-white/[0.09] shadow-[0_32px_72px_-16px_rgba(0,0,0,0.78),inset_0_1px_0_rgba(255,255,255,0.10)] px-6 py-5 relative overflow-hidden select-none. Keypad uses grid-cols-3 justify-items-center gap-3.5 max-w-[236px] mx-auto with 64px sm:w-[68px] sm:h-[68px] h-[64px] rounded-full circular glass keys, guaranteeing 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed wrapper div at fixed bottom-4 right-4 z-50 with exact attribute data-vf-stage-chrome. Compact 40px rounded-full dark smoked-glass pill (bg-[#141720]/90 border border-white/12 text-slate-200); collapsible dark-glass drawers anchored at absolute bottom-12 right-0 with widths w-[min(328px,calc(100vw-32px))] (Controls) and w-[min(460px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px overflow on 390px mobile. Outside click or Escape dismisses active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero titles, marketing descriptions, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never draw a fake smartphone hardware frame, device bezel, dynamic island, status bar clock, battery icon, or proprietary commercial operating system / biometric trademark names anywhere in copy, aria labels, or code.
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the obsidian studio canvas.
- Don't: No calendar dates or years anywhere in UI labels, unlock status copy, or code snippets.
- Don't: No backend, no real authentication network requests, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all sound locally via the Web Audio API only after first user gesture.
- Don't: No competitor names or third-party commercial brand names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the obsidian PIN keypad sheet renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across radial key ripples, biometric pulse rings, horizontal wrong-PIN shake, and emerald unlock morph transitions.

## Motion
- Radial key ripple press feedback: pointerdown spawns an expanding luminous circular ripple from the exact pointer offset inside the circular glass key (scale 0 -> 2.4, opacity 0.34 -> 0 over 380ms cubic-bezier(0.22, 1, 0.36, 1)) coupled with crisp keycap compression (scale 0.93).
- PIN dot entry pop: each entered digit springs its circular socket from an empty recessed ring into a glowing filled frost-white jewel with 220ms overshoot (scale 0.5 -> 1.24 -> 1.0), while the next empty socket gently pulses with the Ice Cyan focus ring.
- Wrong-PIN damped horizontal spring shake: entering 6 non-matching digits flashes all 6 dots crimson (#F43F5E) and translates the dot row horizontally through a crisp 440ms damped spring keyframe (0 -> -14px -> +12px -> -8px -> +5px -> -2px -> 0) before smoothly clearing the digits for immediate retry.
- One-tap biometric pulse-ring scan: tapping the bottom-left biometric key launches 2 staggered concentric Ice Cyan/Indigo radar rings expanding from the 54px status orb plus a 360deg rotating optical scan arc for 920ms, then morphs smoothly into the Luminous Emerald (#10B981) unlock orb.
- Emerald unlock morph: status orb smoothly transitions background and aura glow to #10B981 while drawing an animated stroke-dashoffset SVG checkmark and shifting all 6 PIN dots into a brief synchronized emerald ripple wave, revealing a clean 'Vault Unlocked' state with a one-tap 'Lock Again' pill.
- Under prefers-reduced-motion: reduce, radar ring expansion, spring shake oscillation, and ripple waves degrade cleanly to crisp instant color/border state changes.

## Imagery
100% code-crafted smoked obsidian optical glass surfaces, hairline specular top highlights, luminous radial ambient glows, geometric Lucide icons, and smooth SVG checkmark/radar geometry. Zero photographs, zero remote assets, zero fake phone bezels.

## Tone
Precision dark security craft, smoked obsidian optical glass, restrained luminous feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-biometric-pin-keypad-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
