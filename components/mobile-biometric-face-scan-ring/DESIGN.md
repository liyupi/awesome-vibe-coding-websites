---
name: "Mobile Biometric Face Scan Ring"
rounded: "full"
colors:
  obsidian_stage: "#090B10"
  frosted_enclave_glass: "#111520"
  deep_aperture_well: "#0C101A"
  glass_hairline_border: "#1E2638"
  arctic_optical_cyan: "#38BDF8"
  precision_indigo: "#6366F1"
  verified_emerald: "#10B981"
  retry_crimson_rose: "#F43F5E"
  porcelain_signal_ink: "#F1F5F9"
  telemetry_slate: "#94A3B8"
typography:
  brand_micro_header_authorization_title_state_headlines: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  state_trigger_pills_helper_copy_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  transfer_summary_liveness_telemetry_key_ids_code_snippets: { family: "JetBrains Mono Variable", weights: [400, 500, 600] }
spacing: "Full-viewport centered zero-chrome obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered dark glass card is w-full max-w-[388px] with balanced 24px outer padding, a 216px × 216px central biometric reticle stage with generous breathing room, crisp 16px vertical stack gaps, and >= 40px touch-friendly trigger pills."
radius: "Outer mobile glass card 28px (rounded-[28px]), transaction context strip 16px (rounded-2xl), concentric biometric reticle full circle (9999px), segmented state trigger dock and active indicator full pill (9999px), primary verification action button 16px (rounded-2xl), floating bottom-right Controls/Code pill full pill (9999px)."
---

# Mobile Biometric Face Scan Ring — Design System

## Overview
A standalone, zero-chrome Mobile Biometric Face-Scan Verification Ring UI component for [BRAND] centered on an obsidian studio canvas (#090B10). Inside a crisp frosted dark glass card with zero fake phone bezel and zero outer page chrome, it features fluid SVG concentric scan brackets, a 60-tick calibrated optical ring, an abstract geometric face-contour landmark mesh, and a smooth rotating conic light beam transitioning cleanly across Ready, Scanning, Verified (elastic emerald spring checkmark burst), and Retry (damped horizontal shake) states via interactive state pills and direct reticle tap, with optional gesture-unlocked Web Audio chimes.

- Audience: Mobile product designers, fintech frontend engineers, and design-system architects crafting biometric authentication sheets, transfer approvals, and security verification rings.
- Tone: Precision dark SaaS craft, optical obsidian glass, calm cryptographic assurance, tactile and restrained.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#090B10` — Pure dark zero-chrome studio stage canvas framing the centered biometric verification card
- **Frosted Enclave Glass** `#111520` — Translucent dark glass mobile card surface with subtle inner top specular hairline
- **Deep Aperture Well** `#0C101A` — Recessed circular inner optical well behind the geometric facial contour mesh
- **Glass Hairline Border** `#1E2638` — Crisp 1px precision border outlining the outer card, transaction pill, and segmented state dock
- **Arctic Optical Cyan** `#38BDF8` — Default [ACCENT_HEX] luminous rotating conic scan beam, active corner brackets, and focus glow
- **Precision Indigo** `#6366F1` — Secondary harmonic tail gradient in the conic light sweep and subtle optical depth aura
- **Verified Emerald** `#10B981` — Sealed lock ring, elastic spring checkmark stroke, and radial burst aura in Verified state
- **Retry Crimson Rose** `#F43F5E` — Damped shake perimeter ring, warning reticle tint, and retry accent indicator in Retry state
- **Porcelain Signal Ink** `#F1F5F9` — High-contrast headings, authorization title, and active state pill text
- **Telemetry Slate** `#94A3B8` — Secondary context copy, inactive trigger pill labels, and subtle monospace liveness telemetry

## Typography
- **Brand micro-header, authorization title & state headlines** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **State trigger pills, helper copy & drawer controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Transfer summary, liveness telemetry, key IDs & code snippets** — JetBrains Mono Variable (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center px-3.5 py-5 sm:p-8) with strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop. The centered dark glass card is w-full max-w-[388px] with balanced 24px outer padding, a 216px × 216px central biometric reticle stage with generous breathing room, crisp 16px vertical stack gaps, and >= 40px touch-friendly trigger pills.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn dark optical SVG biometric reticle featuring a calibrated 60-tick precision gauge, four curved corner brackets, conic-gradient light beam ring, original abstract geometric facial landmark contour mesh (never a real OS trademark face icon), and Lucide React icons. Zero raster images, zero external URLs.

## Shapes
- Border radius: Outer mobile glass card 28px (rounded-[28px]), transaction context strip 16px (rounded-2xl), concentric biometric reticle full circle (9999px), segmented state trigger dock and active indicator full pill (9999px), primary verification action button 16px (rounded-2xl), floating bottom-right Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (Full-viewport centered flex stage (min-h-[100dvh] w-full bg-[#090B10] flex items-center justify-center overflow-x-hidden px-3.5 py-5 sm:p-8) framing ONLY the standalone dark glass verification card (w-full max-w-[388px]).)
- Vault Authorization Micro-Header & Context Strip (Horizontal micro-header row (`flex items-center justify-between`) above a compact rounded-2xl recessed context tile (`bg-white/[0.03] border border-white/[0.06] px-4 py-3`).)
- Concentric SVG Face-Scan Reticle & Conic Beam Stage (Centered 216px × 216px interactive button stage (`my-6 mx-auto relative flex items-center justify-center cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#38BDF8] rounded-full`) ensuring effortless mobile touch targeting.)
- Live Biometric Status Readout & Interactive State Trigger Pills (Centered status block (`min-h-[52px]`) above a 4-column segmented pill dock (`grid grid-cols-4 gap-1 p-1 rounded-full bg-white/[0.04] border border-white/[0.07]`) and a crisp 46px primary action button (`rounded-2xl`).)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening dark frosted glass popovers (`w-[324px]` Controls, `w-[460px]` Code, `max-w-[calc(100vw-32px)]`, `bg-[#121726]/95 backdrop-blur-xl border border-white/10`) with Escape key and outside-click dismissal.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero headline, marketing description, or page footer outside the centered standalone obsidian biometric verification card.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #090B10 studio canvas; tuck the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware bezel, notch, dynamic island, or mobile OS status bar around the component card.
- Don't: Do NOT mention any real biometric trademark names (such as Face ID, Touch ID, Apple, Google, or iPhone), real banks, or competitor names anywhere in UI copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or wall-clock timestamps anywhere on the frontend UI.
- Don't: Do NOT use test-harness phrasing like 'Demo Controls', 'Trigger State', or 'Component Preview' inside the main biometric card — keep main card copy 100% authentic real-world vault authorization language.
- Don't: Do NOT request browser webcam permissions or autoplay Web Audio before an explicit user gesture; keep sound muted by default until toggled on.
- Don't: Do NOT load external fonts, CDN scripts, remote images, or backend APIs; set base: './' and build.sourcemap: false, and enforce strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Continuous GPU-composited rotating conic light beam (2.2s linear infinite in Standard speed; 3.4s Calm; 1.3s Rapid) masked cleanly to the 3px–6px outer optical ring plus a subtle translucent inner radar sweep during Scanning
- Four fluid SVG concentric scan brackets morph smoothly between states via Motion springs (stiffness 360, damping 28): breathing gently at 1.03x scale in Ready, locking inward tightly around the contour aperture in Scanning, coalescing into a continuous emerald halo in Verified, and expanding slightly with crimson glow in Retry
- Verified transition triggers an elastic spring-drawn SVG checkmark (pathLength 0 -> 1 over 380ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by a single expanding translucent emerald pulse ring and crisp scale bounce (0.86 -> 1.04 -> 1.0)
- Retry state executes a damped physical horizontal spring shake (keyframes x: [0, -10, 10, -7, 7, -3, 0] over 440ms) on the reticle container with an animated rose warning pulse
- Segmented trigger pills glide a shared-element Motion layoutId active capsule (stiffness 480, damping 34) with tactile 0.96 whileTap press feedback; all continuous rotations and shakes degrade cleanly under prefers-reduced-motion to serene static glowing states

## Imagery
100% pure code-drawn dark optical SVG biometric reticle featuring a calibrated 60-tick precision gauge, four curved corner brackets, conic-gradient light beam ring, original abstract geometric facial landmark contour mesh (never a real OS trademark face icon), and Lucide React icons. Zero raster images, zero external URLs.

## Tone
Precision dark SaaS craft, optical obsidian glass, calm cryptographic assurance, tactile and restrained.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-biometric-face-scan-ring · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
