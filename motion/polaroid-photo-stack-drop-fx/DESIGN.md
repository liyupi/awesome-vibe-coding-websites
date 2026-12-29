---
name: "Polaroid Photo Stack Drop FX"
rounded: "full"
colors:
  warm_linen_table: "#EAE2D3"
  oat_weave_shadow: "#D9CEBC"
  archival_cardstock: "#FCFBF7"
  espresso_ink: "#2A231E"
  terracotta_clay: "#C85A34"
  coastal_cerulean: "#3B7A9E"
  cedar_sage: "#4E745E"
  apricot_sunbeam: "#E9A95B"
  walnut_desk: "#2D231C"
typography:
  handwritten_instant_photo_captions: { family: "Caveat", weights: [500, 600] }
  editorial_series_watermark_title: { family: "Fraunces", weights: [500, 600] }
  studio_controls_tabs: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  timeline_timecode_code_export: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The instant-photo stack collage canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with generous safe margins so no rotated cardstock corners or cast shadows clip on 1440x900 desktop or 390x844 mobile. On 390px mobile, scatter coordinates compress proportionally toward canvas center and the bottom control pill docks with zero overlap over the lower photo stack."
radius: "4px authentic crisp cardstock print corners, 2px inner photo-well inset, 9999px floating corner control pill, 18px collapsible Studio drawer."
---

# Polaroid Photo Stack Drop FX — Design System

## Overview
A pure studio-stage 60fps deterministic (`renderAt(t)`) tactile instant-photo stack drop and scatter motion studio for [BRAND], crafted for vlogs, recaps, and lookbooks. Five crisp warm-white-bordered procedural vector photo frames drop onto a woven warm linen table (#EAE2D3) with elevation-coupled cast shadows, angular inertia overshoot, cursive handwritten caption ink reveals, and soft Web Audio cardstock slap foley—with 3–4 prints already cleanly landed and composed by t = 0.5s–0.9s (zero blank initial frames), live editable captions and table tint, clean 1440px desktop and 390px mobile responsiveness, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: Video creators, vloggers, lookbook art directors, motion designers, and creative developers producing warm tactile photo-drop intros and editorial recap overlays.
- Tone: Warm archival linen, tactile cardstock weight, nostalgic editorial collage craft, sunlit calmness, and crisp analog film charm.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Table** `#EAE2D3` — Default woven warm-linen surface backdrop with subtle diagonal window sunlight gobo
- **Oat Weave Shadow** `#D9CEBC` — Woven linen cross-hatch texture fibers and soft sunlit window-blind shadow strips
- **Archival Cardstock** `#FCFBF7` — Thick warm-white instant-photo border frame with subtle warm paper bevel
- **Espresso Ink** `#2A231E` — Handwritten Caveat photo captions, editorial series typography, and studio control labels
- **Terracotta Clay** `#C85A34` — Warm gouache accent across coastal cliffs, Mediterranean rooftops, and studio active slider fill
- **Coastal Cerulean** `#3B7A9E` — Crisp sea and skylight color anchor inside the procedural instant-photo artwork
- **Cedar Sage** `#4E745E` — Pine ridge and olive foliage mid-century editorial pigment inside the photo collage
- **Apricot Sunbeam** `#E9A95B` — Golden-hour horizon glow, brass corner pin accents, and subtle sunlit warmth
- **Walnut Desk** `#2D231C` — Dark tabletop backdrop preset and rich multi-layered ambient cast-shadow hue

## Typography
- **Handwritten Instant-Photo Captions** — Caveat (OFL), weights 500/600. Self-host the font files.
- **Editorial Series Watermark Title** — Fraunces (OFL), weights 500/600. Self-host the font files.
- **Studio Controls & Tabs** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Timeline Timecode & Code Export** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio stage. The instant-photo stack collage canvas occupies 85%+ of the viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with generous safe margins so no rotated cardstock corners or cast shadows clip on 1440x900 desktop or 390x844 mobile. On 390px mobile, scatter coordinates compress proportionally toward canvas center and the bottom control pill docks with zero overlap over the lower photo stack.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D craft: woven warm-linen fabric micro-texture rendered on a cached offscreen pattern canvas, diagonal window-blinds sunlit gobo overlay, thick warm-white cardstock instant-photo frames with realistic recessed square photo wells and delicate emulsion sheen, five rich multi-layered mid-century gouache/editorial vector illustrations (coastal lighthouse ferry, overhead bistro espresso, cedar mountain trail, Mediterranean terracotta arches, and golden-hour sailboat cove), optional translucent masking-tape corner accent on the hero print, and zero external images or trademarked camera marks.

## Shapes
- Border radius: 4px authentic crisp cardstock print corners, 2px inner photo-well inset, 9999px floating corner control pill, 18px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Linen Table Photo Stack Drop Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Responsive canvas scales smoothly for 16:9 (default), 1:1, and 9:16; on 390x844 mobile, print scale and scatter spread adapt cleanly inside the safe viewport with zero horizontal overflow or control overlap.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with warm hairline borders (`#D6CBB8`), frosted warm-paper surface, and zero overflow.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external image/audio fetches.
- Don't: Do not render any trademarked instant-camera brand names, logos, rainbow stripes, or real film brand marks anywhere on the photo frames, canvas, or UI copy.
- Don't: Do not open on a blank or empty table; ensure at least 3–4 crisp instant-photo prints with cast shadows and captions are already landed and composed by t = 0.5s–0.9s (initial playback starts at t = 0.72s).
- Don't: Do not display any calendar dates, years, or dated photo stamps anywhere on the prints or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); drive linen weave, grain, scatter angles, angular inertia, shadows, and caption ink reveals deterministically from t so scrubbing and WebM export stay frame-identical.
- Don't: Do not surround the studio stage with permanent sidebars, marketing navbars, documentation prose, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper and expanded Studio drawer.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] strictly inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped rotated prints, or overlapping mobile drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio foley before a user gesture; start muted by default with a clear unmute button in the floating pill.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds. Initial live playback begins at t = 0.72s so immediately on load (and throughout t = 0.5s–0.9s), Prints 1, 2, and 3 are ALREADY cleanly landed and composed on the warm linen table with crisp warm cast shadows and captions while Print 4 lands smoothly at t = 0.92s and the Hero Print 5 swoops dramatically into center at t = 1.35s–1.90s — guaranteeing zero blank initial frames! When prefers-reduced-motion is active, render cleanly at t = 4.6s showing all 5 prints composed.
- Rapid opening choreography (0.0s to 1.95s): Print 1 drops 0.00s–0.28s, Print 2 drops 0.10s–0.42s, Print 3 drops 0.24s–0.58s, Print 4 drops 0.48s–0.92s, and Hero Print 5 drops 1.35s–1.90s. Each print enters from camera-elevated space (scale 1.44 -> 1.0, rotated +14deg/-14deg offset toward its final organic scatter angle) with an ease-out cubic descent and realistic angular inertia overshoot (+/-2.2deg damped settle over 240ms) plus subtle 1.0 -> 0.985 -> 1.0 cardstock landing squash.
- Elevation-coupled cast shadows: while airborne, each print casts a wide, soft, diagonally offset warm walnut shadow (blur 32px, offset +24px/+30px, opacity 0.16); as elevation reaches zero, the shadow smoothly contracts and sharpens into a crisp tight contact shadow (blur 8px, offset +3px/+6px, opacity 0.26) giving undeniable physical weight on the linen table.
- Handwritten caption ink reveal & sunlit drift (0.30s to 6.85s): immediately after each print lands, its Caveat handwritten caption strokes smoothly left-to-right across the wide bottom paper margin over 380ms; once all 5 prints have settled, gentle diagonal sunlight bands drift across the linen table and each glossy photo emulsion catches a whisper-soft diagonal highlight sweep.
- Clean stack gather reset (6.85s to 8.0s): prints slide and lift gracefully off the linen table in staggered reverse cadence with soft shadow expansion so the 8.0s timeline loops seamlessly back to t = 0.0s.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D craft: woven warm-linen fabric micro-texture rendered on a cached offscreen pattern canvas, diagonal window-blinds sunlit gobo overlay, thick warm-white cardstock instant-photo frames with realistic recessed square photo wells and delicate emulsion sheen, five rich multi-layered mid-century gouache/editorial vector illustrations (coastal lighthouse ferry, overhead bistro espresso, cedar mountain trail, Mediterranean terracotta arches, and golden-hour sailboat cove), optional translucent masking-tape corner accent on the hero print, and zero external images or trademarked camera marks.

## Tone
Warm archival linen, tactile cardstock weight, nostalgic editorial collage craft, sunlit calmness, and crisp analog film charm.

---
— Prompt by VibeFather · https://vibefather.ai/t/polaroid-photo-stack-drop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
