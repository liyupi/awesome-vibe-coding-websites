---
name: "Vertical 9x16 App Onboarding Reel FX"
rounded: "full"
colors:
  frosted_daylight_sky: "#F2F6FC"
  optical_frost_glass: "#FFFFFF"
  daylight_cobalt: "#2563EB"
  playful_coral_pop: "#F43F5E"
  fresh_mint_check: "#10B981"
  iris_bloom_glow: "#8B5CF6"
  sunlit_butter_spark: "#F59E0B"
  deep_ink_slate: "#0F172A"
  soft_graphite_meta: "#475569"
  twilight_glass_dark: "#0B1120"
typography:
  bold_kinetic_hook_headlines_brand_badge_scene_headers: { family: "Plus Jakarta Sans Variable", weights: [600, 700, 800] }
  mobile_ui_feature_cards_labels_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  progress_counters_metrics_timecode_code_snippets: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center`). Default 9:16 vertical reel stage occupies 85%+ of viewport height cleanly centered on 1440x900 desktop (surrounded by seamless matching frosted atmospheric blooms) and fits crisply inside 390x844 mobile with >= 14px side/top clearance and >= 68px bottom clearance above the floating control pill so zero UI elements, headlines, or pills ever overlap or overflow horizontally. Also supports clean 1:1 square and 16:9 widescreen compositions."
radius: "32px minimal geometric frosted-glass mobile viewport container (pure flat architectural bezel with zero hardware camera notch or buttons), 18px inner vector mobile UI cards, 9999px story progress segments, tap ripple rings, CTA pill, and bottom-right floating control pill, 16px Studio popover drawer."
---

# Vertical 9x16 App Onboarding Reel FX — Design System

## Overview
A pure studio-stage 60fps deterministic vertical 9:16 social-ready app launch & onboarding promo reel studio for [BRAND] exposing renderAt(t) and window.__VF_RENDER_AT__(t). Set on a luminous frosted-daylight glass stage with playful pastel blooms, a sleek minimal geometric mobile screen and bold kinetic headline are already crisp and vibrant by t=0.4s as the reel cycles seamlessly through 3 crisp vector mobile UI feature scenes with animated pointer tap ripples, elastic spring transitions, and gesture-unlocked Web Audio tap pops. Includes editable app name/hooks/CTA/palette, 9:16 / 1:1 / 16:9 framing, Transparent/Solid backdrop toggle, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: Indie mobile app developers, product marketers, startup founders, and UI motion designers producing crisp vertical short-form app promos and social launch clips.
- Tone: Frosted daylight optical glass with joyful playful clarity: airy porcelain light, translucent floating cards, tactile pastel accents, buoyant elastic motion.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Sky** `#F2F6FC` — Default airy daylight stage canvas layered with soft pastel atmospheric light blooms
- **Optical Frost Glass** `#FFFFFF` — Translucent architectural mobile viewport frame, crisp inner feature cards, and frosted control surfaces
- **Daylight Cobalt** `#2563EB` — Default [ACCENT_COLOR] powering active tap ripples, progress indicators, primary CTA pill, and focus accents
- **Playful Coral Pop** `#F43F5E` — Warm expressive accent swatch, streak flame chip tint, and pastel celebration spark hue
- **Fresh Mint Check** `#10B981` — Verified completion checkmarks, active focus ring pulse, and calm growth badge color
- **Iris Bloom Glow** `#8B5CF6` — Soft secondary pastel radial stage aura and rising chart bar highlight gradient
- **Sunlit Butter Spark** `#F59E0B` — Playful geometric celebration dots and micro star/spark accents
- **Deep Ink Slate** `#0F172A` — High-contrast bold kinetic hook headlines, app wordmark, and primary card typography
- **Soft Graphite Meta** `#475569` — Secondary card subtitles, scene progress captions, and muted control labels
- **Twilight Glass Dark** `#0B1120` — Optional dark frosted-glass studio backdrop preset for high-contrast night reels

## Typography
- **Bold Kinetic Hook Headlines, Brand Badge & Scene Headers** — Plus Jakarta Sans Variable (OFL), weights 600/700/800. Self-host the font files.
- **Mobile UI Feature Cards, Labels & Studio Drawer Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Progress Counters, Metrics, Timecode & Code Snippets** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center`). Default 9:16 vertical reel stage occupies 85%+ of viewport height cleanly centered on 1440x900 desktop (surrounded by seamless matching frosted atmospheric blooms) and fits crisply inside 390x844 mobile with >= 14px side/top clearance and >= 68px bottom clearance above the floating control pill so zero UI elements, headlines, or pills ever overlap or overflow horizontally. Also supports clean 1:1 square and 16:9 widescreen compositions.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass motion art: soft pastel radial ambient blooms (#2563EB, #F43F5E, #8B5CF6, #10B981 at low opacity), sleek pure-geometric frosted-glass mobile viewport container (no real hardware notch, no dynamic island, no commercial logos), 3 crisp vector mobile UI screens, animated translucent pointer orb with concentric tap ripple rings, rising bar chart + spline curve, and deterministic geometric confetti sparks. Zero external images.

## Shapes
- Border radius: 32px minimal geometric frosted-glass mobile viewport container (pure flat architectural bezel with zero hardware camera notch or buttons), 18px inner vector mobile UI cards, 9999px story progress segments, tap ripple rings, CTA pill, and bottom-right floating control pill, 16px Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Vertical 9:16 App Promo Reel Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Guarantees strict 0px horizontal overflow, zero overlapping pills, and clean legibility at both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted border, compact non-wrapping pill spacing, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or dim intro frame at t = 0.4s-0.8s; ensure the sleek framed mobile screen, Scene 1 vector UI, and bold kinetic headline are already centered, crisp, and vibrant.
- Don't: Do NOT draw recognizable commercial smartphone hardware silhouettes, speaker notches, dynamic islands, camera bumps, or real mobile OS status bars/clocks.
- Don't: Do NOT omit window.__VF_RENDER_AT__(t) or renderAt(ctx, width, height, tSeconds, config), and never use non-deterministic Math.random() inside renderAt(t).
- Don't: Do NOT add permanent sidebars, marketing navbars, prose blocks, or page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-right control pill wrapper and its open Studio drawer.
- Don't: Do NOT place any VibeFather credit on the open canvas stage; tuck the optional [CREDIT] link strictly inside the expanded Studio drawer footer.
- Don't: Do NOT mention any real app brands, app stores, phone makers, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT display any calendar years, dates, or wall-clock timestamps anywhere on the mobile UI screens or studio chrome.
- Don't: Do NOT autoplay Web Audio before an explicit user gesture; start muted by default with an obvious mute/unmute toggle.
- Don't: Do NOT ship source maps (build.sourcemap: false), break relative paths (base: './'), load external URLs/CDNs, or allow overflow, clipped headlines, or overlapping pills on 390x844 mobile or 1440x900 desktop.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) timeline looping seamlessly over 9.0 seconds (3.0s per feature scene) and mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 1.10s (mid-Scene 1 right as the animated pointer ring taps the central ritual card with a vibrant concentric ripple and locked mint checkmark, guaranteeing immediate high-impact framing). Meanwhile t = 0.0s–0.45s ALREADY presents the framed frosted mobile screen, brand badge, bold kinetic headline, and Scene 1 vector UI cards crisply centered so any capture at t = 0.4s–0.8s is always luminous and complete (zero blank intro frames). When prefers-reduced-motion is active, render statically at t = 1.35s.
- Scene 1 — Tap & Lock Rituals (0.0s to 3.0s): bold kinetic headline [HOOK_1] ('One tap locks your focus') settles cleanly above the sleek frosted mobile screen; three playful habit cards render cleanly inside, an animated translucent pointer ring glides smoothly onto card 2 ('25m Deep Sprint') at t=0.80s and triggers an expanding double concentric tap ripple (t=0.95s–1.65s), snapping the checkmark to Fresh Mint (#10B981) and pulsing the streak pill from '14-Day Flow' to '15-Day Flow'.
- Scene 2 — Live Rhythm Insights (3.0s to 6.0s): elastic spring cross-slide (2.75s–3.25s) swaps the kinetic headline to [HOOK_2] ('Watch small wins compound') and slides the analytics view into the mobile frame; 7 pastel-gradient daily rhythm bars (M–S, zero dates) rise with staggered spring overshoot beneath a smooth trend curve while the animated pointer glides to the peak column at t=3.85s, emits a crisp tap ripple, and pops a floating glass callout chip ('Peak Flow · 94 pts' + '+38% Calm Focus').
- Scene 3 — Share & Launch Ready (6.0s to 9.0s): elastic spring cross-slide (5.75s–6.25s) reveals [HOOK_3] ('Ready in seconds, every day') and the celebratory frosted ready screen with shimmering geometric emblem, 3 check badges ('Instant Sync', 'Zero Clutter', 'Offline Ready'), and glowing [CTA_LABEL] pill ('Start Free Flow'); at t=6.90s the pointer taps the CTA pill with a radiant ripple and deterministic burst of 18 pastel geometric sparks before easing cleanly (8.55s–9.0s) into the seamless loop seam.
- All transitions use calibrated spring overshoot curves and subtle specular glass rim reflections sweeping diagonally across the frosted mobile viewport container.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass motion art: soft pastel radial ambient blooms (#2563EB, #F43F5E, #8B5CF6, #10B981 at low opacity), sleek pure-geometric frosted-glass mobile viewport container (no real hardware notch, no dynamic island, no commercial logos), 3 crisp vector mobile UI screens, animated translucent pointer orb with concentric tap ripple rings, rising bar chart + spline curve, and deterministic geometric confetti sparks. Zero external images.

## Tone
Frosted daylight optical glass with joyful playful clarity: airy porcelain light, translucent floating cards, tactile pastel accents, buoyant elastic motion.

---
— Prompt by VibeFather · https://vibefather.ai/t/vertical-9x16-app-onboarding-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
