---
name: "Floating Testimonial Bubbles Orbit FX"
rounded: "full"
colors:
  frosted_daylight_mist: "#F4F7FC"
  optical_frosted_glass: "#FFFFFF"
  tonal_cobalt_glow: "#3B82F6"
  expressive_coral_bloom: "#FB7185"
  mint_meadow_signal: "#10B981"
  iris_periwinkle_halo: "#8B5CF6"
  sunlit_amber_star: "#F59E0B"
  deep_slate_ink: "#0F172A"
  soft_graphite_meta: "#475569"
  twilight_glass_dark: "#0B1120"
typography:
  central_brand_badge_highlight_quotes: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  bubble_quote_body_author_meta: { family: "Inter", weights: [400, 500, 600] }
  rating_metrics_timecode_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The central brand badge, perspective orbital arcs, and 4 floating speech-bubbles occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow viewports (390x844 mobile or 9:16 vertical mode), the 4 bubbles gracefully adapt into a balanced 2-above / 2-below staggered depth constellation flanking the central badge with zero cropped text, overlapping collisions, or overflow."
radius: "28px central frosted brand emblem squircle, 22px floating speech-bubble cards with integrated curved pointer tail, 9999px rating chip, avatar badges, and bottom-right control pill, 16px collapsible Studio drawer."
---

# Floating Testimonial Bubbles Orbit FX — Design System

## Overview
A pure studio-stage 60fps frosted-daylight 3D floating testimonial speech-bubbles motion studio where four translucent glass customer praise cards pop in along soft orbital depth arcs around a luminous central brand badge, float with gentle parallax bobbing and sequential highlight glows, trigger synthesized glass-chime Web Audio, support Transparent/Solid backdrop switching, export watermark-free 60fps WebM and 2x PNG locally, and provide Web / HyperFrames / Remotion code snippets.

- Audience: SaaS founders, app growth marketers, product designers, and motion makers building crisp social-proof segments for launch videos and promo reels.
- Tone: Frosted daylight optical glass with tonal expressive warmth: luminous translucent bubble surfaces, subtle pastel atmospheric blooms, refined depth arcs, and effortless buoyant motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Mist** `#F4F7FC` — Default airy daylight studio backdrop layered with soft pastel atmospheric light blooms
- **Optical Frosted Glass** `#FFFFFF` — Translucent speech-bubble cards and central brand emblem surface with crisp specular glass rim
- **Tonal Cobalt Glow** `#3B82F6` — Primary central emblem ring, active spotlight bubble border glow, and orbital pulse trail
- **Expressive Coral Bloom** `#FB7185` — Warm tonal stage bloom and geometric avatar accent chip for review bubble 2
- **Mint Meadow Signal** `#10B981` — Fresh tonal highlight and verified badge accent chip for review bubble 3
- **Iris Periwinkle Halo** `#8B5CF6` — Secondary cool atmospheric bloom and geometric emblem accent for review bubble 4
- **Sunlit Amber Star** `#F59E0B` — Crisp five-star micro-rating icons inside each frosted speech-bubble card
- **Deep Slate Ink** `#0F172A` — High-contrast testimonial quote typography and central [BRAND] wordmark
- **Soft Graphite Meta** `#475569` — Reviewer name, role subtitle, rating chip text, and muted control icons
- **Twilight Glass Dark** `#0B1120` — Optional dark frosted glass studio backdrop preset for dark-theme promo videos

## Typography
- **Central Brand Badge & Highlight Quotes** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Bubble Quote Body & Author Meta** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Rating Metrics, Timecode & Code Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas. The central brand badge, perspective orbital arcs, and 4 floating speech-bubbles occupy 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin. On narrow viewports (390x844 mobile or 9:16 vertical mode), the 4 bubbles gracefully adapt into a balanced 2-above / 2-below staggered depth constellation flanking the central badge with zero cropped text, overlapping collisions, or overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass art: multi-layered pastel ambient light blooms (#3B82F6, #FB7185, #8B5CF6, #10B981 at low opacity), tilted perspective elliptical orbital paths with luminous travelling pulse dots, frosted translucent speech-bubble cards with soft elevation shadows and top specular rim gradients, curved bubble tails, crisp 5-star vector marks, and abstract geometric tonal avatar emblems (zero external images, zero real faces, and zero trademarked social logos).

## Shapes
- Border radius: 28px central frosted brand emblem squircle, 22px floating speech-bubble cards with integrated curved pointer tail, 9999px rating chip, avatar badges, and bottom-right control pill, 16px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Floating Review Orbit Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Responsive canvas scales smoothly across 16:9 (default), 1:1, and 9:16 with intelligent per-ratio orbital slot coordinates so all 4 review bubbles and the central badge remain clearly legible, non-overlapping, and unclipped at both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted hairline border and zero horizontal overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not display or imitate any real social network logos, review-site trademarks, verified brand badges, or real customer names.
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere on the canvas or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive orbital particles, float phases, glow sweeps, and pop springs deterministically from t so scrubbing and WebM capture stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow overlapping unreadable bubbles, horizontal overflow, clipped shadows, or clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user gesture; start muted by default with an obvious unmute toggle in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds. Initial live playback begins at t = 2.65s (central frosted badge and all 4 airborne testimonial bubbles already emerged in full orbital formation with active spotlight glow cycling through the foreground bubbles so t = 0.8s–1.5s screenshots immediately capture the complete airy 3D constellation). When prefers-reduced-motion is active, render cleanly at t = 4.2s.
- Central badge emergence (0.0s to 0.75s): luminous frosted central [BRAND] badge scales in with buoyant spring ease (0.86 -> 1.03 -> 1.0) while concentric 3D tilted orbital depth rings and pastel tonal blooms expand softly outward.
- Staggered bubble pop-in along depth arcs (0.75s to 2.55s): the 4 translucent speech-bubble cards emerge sequentially along curved 3D depth trajectories with subtle overshooting spring pop, diagonal glass sheen sweep, and soft converging dot pulses streaming along faint orbital arcs toward the central badge.
- Buoyant 3D float & sequential spotlight cycle (2.55s to 7.15s): all 4 review bubbles drift with calm phase-offset vertical bobbing and gentle elliptical depth parallax while an iridescent highlight aura smoothly travels around the constellation (spotlighting bubble 1 -> 2 -> 3 -> 4 in turn with a subtle 1.04x focus lift and crisp [ACCENT_COLOR] border glow).
- Seamless loop reset (7.15s to 8.0s): orbital highlight softens and bubbles gently contract toward a clean loop seam before restarting smoothly at t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass art: multi-layered pastel ambient light blooms (#3B82F6, #FB7185, #8B5CF6, #10B981 at low opacity), tilted perspective elliptical orbital paths with luminous travelling pulse dots, frosted translucent speech-bubble cards with soft elevation shadows and top specular rim gradients, curved bubble tails, crisp 5-star vector marks, and abstract geometric tonal avatar emblems (zero external images, zero real faces, and zero trademarked social logos).

## Tone
Frosted daylight optical glass with tonal expressive warmth: luminous translucent bubble surfaces, subtle pastel atmospheric blooms, refined depth arcs, and effortless buoyant motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/floating-testimonial-bubbles-orbit-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
