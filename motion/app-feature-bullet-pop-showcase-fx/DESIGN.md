---
name: "App Feature Bullet Pop Showcase FX"
rounded: "full"
colors:
  frosted_daylight_mist: "#F3F6FB"
  optical_frost_surface: "#FFFFFF"
  glass_rim_hairline: "#D9E2F1"
  daylight_cobalt_accent: "#2563EB"
  emerald_spring_check: "#10B981"
  iris_daylight_aura: "#6366F1"
  deep_slate_headline: "#0F172A"
  cool_graphite_meta: "#526077"
  deep_studio_slate: "#0B1120"
typography:
  hero_showcase_headline_brand_pill_inner_viewport_title: { family: "Plus Jakarta Sans Variable", weights: [600, 700, 800] }
  feature_callout_badges_inner_app_cards_studio_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  metric_chips_timeline_scrubber_timecode_code_export_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). In 16:9 mode on desktop (1440x900), the crisp showcase composition spans 86%+ of the stage cleanly centered with generous perimeter padding so the top headline, angled central glass viewport, and 4 flanking callout badges never collide or clip. In 9:16 vertical mode and on 390x844 mobile, the layout cleanly stacks the brand pill + headline above the centered angled glass viewport and neatly places the 4 staggered callout badges with >= 14px horizontal safe margin and >= 72px bottom clearance above the floating control pill."
radius: "32px minimal architectural frosted-glass mobile viewport slab (pure flat geometric glass plate with extruded edge bevel and zero hardware notch or side buttons), 18px floating feature callout badges with circular 9999px emerald checkmark seals, 9999px brand pill and bottom-right corner control bar, 16px Studio popover drawer."
---

# App Feature Bullet Pop Showcase FX — Design System

## Overview
A pure studio-stage 60fps deterministic mobile app feature callout motion graphics studio for [BRAND] ('[HEADLINE]') exposing renderAt(t) and window.__VF_RENDER_AT__(t). On a luminous frosted-daylight glass canvas, an angled minimalist frosted-glass mobile showcase frame is already crisp and centered by t=0.4s-0.5s while four kinetic feature callout badges ([BULLET_1], [BULLET_2], [BULLET_3], [BULLET_4]) with spring-drawn emerald checkmarks pop smoothly around it in a seamless 6.0-second loop. Includes live editable headline and bullets, 16:9 and 9:16 aspect switcher, Frosted Daylight / Deep Slate / Transparent Alpha backdrop toggle, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a compact bottom-right data-vf-stage-chrome control pill.

- Audience: Mobile product founders, indie app makers, product marketers, and motion engineers creating crisp product-launch callout videos, changelog promos, and transparent overlay clips.
- Tone: Frosted daylight architectural glass with minimal Scandinavian clarity: luminous porcelain light, crisp translucent elevation slabs, precision emerald checkmarks, and buoyant spring choreography.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Mist** `#F3F6FB` — Default bright minimal studio stage backdrop with subtle translucent ambient light blooms
- **Optical Frost Surface** `#FFFFFF` — Angled frosted-glass mobile viewport slab, floating feature callout badges, and Studio control surfaces
- **Glass Rim Hairline** `#D9E2F1` — Crisp specular 1px glass edge stroke, dashed connector stems, and subtle inner UI card borders
- **Daylight Cobalt Accent** `#2563EB` — Default primary accent driving brand eyebrow badge, active progress sparkline, connector pins, and active highlight sweeps
- **Emerald Spring Check** `#10B981` — Animated spring-drawn checkmark circles inside every popped feature callout badge and verified status dots
- **Iris Daylight Aura** `#6366F1` — Restrained secondary ambient bloom tint and subtle inner mobile chart gradient stop
- **Deep Slate Headline** `#0F172A` — High-contrast hero headline typography, feature badge copy, and primary inner viewport numerals
- **Cool Graphite Meta** `#526077` — Muted secondary micro-captions, timecode readouts, and drawer labels
- **Deep Studio Slate** `#0B1120` — Optional dark optical glass stage preset for high-contrast dark-mode promo exports

## Typography
- **Hero Showcase Headline, Brand Pill & Inner Viewport Title** — Plus Jakarta Sans Variable (OFL), weights 600/700/800. Self-host the font files.
- **Feature Callout Badges, Inner App Cards & Studio Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Metric Chips, Timeline Scrubber Timecode & Code Export Tabs** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). In 16:9 mode on desktop (1440x900), the crisp showcase composition spans 86%+ of the stage cleanly centered with generous perimeter padding so the top headline, angled central glass viewport, and 4 flanking callout badges never collide or clip. In 9:16 vertical mode and on 390x844 mobile, the layout cleanly stacks the brand pill + headline above the centered angled glass viewport and neatly places the 4 staggered callout badges with >= 14px horizontal safe margin and >= 72px bottom clearance above the floating control pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass motion art: soft minimal porcelain-cobalt ambient light blooms, extruded angled translucent frosted-glass mobile showcase plate (pure architectural geometry — zero smartphone camera cutouts, notches, dynamic islands, or OS status bars), crisp inner vector mobile app dashboard UI (flow card, smooth area sparkline, active toggle row, progress ring), 4 translucent glass callout badges with spring-drawn emerald checkmarks and fine anchor leader lines. Zero external images.

## Shapes
- Border radius: 32px minimal architectural frosted-glass mobile viewport slab (pure flat geometric glass plate with extruded edge bevel and zero hardware notch or side buttons), 18px floating feature callout badges with circular 9999px emerald checkmark seals, 9999px brand pill and bottom-right corner control bar, 16px Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Frosted Glass App Showcase Motion Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Strict 0px horizontal overflow and zero overlapping pills at both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted border, non-wrapping compact controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or faded-out frame at t = 0.0s or t = 0.4s-0.8s; keep the hero headline, brand pill, and angled frosted-glass viewport crisp, luminous, and centered across the entire loop with early callout badge pops visible by t = 0.4s-0.8s.
- Don't: Do NOT draw recognizable commercial smartphone hardware silhouettes, camera notches, dynamic islands, hardware buttons, or real mobile OS status bars/clocks.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow clipped headlines, truncated feature badges, overlapping callout pills, or corner pill overlap on EITHER 1440x900 desktop OR 390x844 mobile.
- Don't: Do NOT add permanent sidebars, outer top navbars, marketing paragraphs, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT mention any real app brands, app stores, phone makers, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, release dates, or wall-clock dates anywhere in the viewport UI or studio controls.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), or make any external CDN/network requests.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 1.60s (all 4 kinetic badges snapped crisply into orbit around the glowing angled glass viewport for immediate full-craft framing). Crucially, t = 0.0s–0.5s ALREADY renders the hero headline, brand pill, and angled frosted-glass mobile viewport crisp, centered, and luminous at full visual clarity (zero blank intro frame or empty loop seam!), while Badge 1 pops cleanly at t = 0.15s–0.45s, Badge 2 at t = 0.40s–0.72s, Badge 3 at t = 0.70s–1.02s, and Badge 4 at t = 1.00s–1.32s so t = 0.4s–0.8s is always bold, lively, and unmistakable. When prefers-reduced-motion is active, hold statically at t = 2.40s.
- Continuous seamless breathing orbit: throughout 0.0s–6.0s, the angled frosted-glass mobile viewport floats smoothly on a gentle sinusoidal wave (`sin(2 * PI * t / 6.0)`) with a subtle -6.5deg architectural perspective tilt, extruded translucent glass side edge, soft grounded contact shadow, and a diagonal white specular glass sheen sweeping periodically across the face.
- Kinetic feature callout pop choreography: each of the 4 frosted callout badges springs outward from its viewport anchor pin with calibrated elastic overshoot (`scale 0.72 -> 1.04 -> 1.0`, crisp radial connector pin dot), immediately followed by a smooth 220ms emerald SVG-style stroke-path draw of its checkmark icon and a delicate emerald halo ring.
- Synchronized highlight wave (t = 1.8s to 5.2s): a luminous cobalt accent border shimmer and micro-elevation float glides sequentially across Badges 1 -> 2 -> 3 -> 4 in sync with the animated progress ring and sparkline pulse inside the glass mobile UI, then eases seamlessly back into t = 6.0s = 0.0s with zero jarring jump or blank frame.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass motion art: soft minimal porcelain-cobalt ambient light blooms, extruded angled translucent frosted-glass mobile showcase plate (pure architectural geometry — zero smartphone camera cutouts, notches, dynamic islands, or OS status bars), crisp inner vector mobile app dashboard UI (flow card, smooth area sparkline, active toggle row, progress ring), 4 translucent glass callout badges with spring-drawn emerald checkmarks and fine anchor leader lines. Zero external images.

## Tone
Frosted daylight architectural glass with minimal Scandinavian clarity: luminous porcelain light, crisp translucent elevation slabs, precision emerald checkmarks, and buoyant spring choreography.

---
— Prompt by VibeFather · https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
