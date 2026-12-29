---
name: "Mobile Push Notification Drop Promo FX"
rounded: "full"
colors:
  frosted_daylight_mist: "#EEF3F9"
  optical_glass_surface: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  mist_slate_body: "#475569"
  emerald_milestone: "#10B981"
  prism_azure_beam: "#3B82F6"
  iris_daylight_bloom: "#8B5CF6"
  twilight_glass_stage: "#0B101B"
typography:
  milestone_alert_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  notification_body_sans: { family: "Inter", weights: [400, 500, 600] }
  revenue_ticker_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh studio canvas with zero page scroll; notification cascade composition occupies 85%+ of viewport cleanly (16:9 widescreen default, switchable to 1:1 and 9:16 vertical) with >= 24px desktop safe margin and >= 12px mobile safe margin so zero cards clip on 1440x900 or 390x844."
radius: "22px frosted notification banners, 14px procedural geometric sender icon tiles, 9999px cumulative revenue odometer pill and floating studio control pill, 16px collapsible studio drawer."
---

# Mobile Push Notification Drop Promo FX — Design System

## Overview
A pure studio-stage 60fps frosted daylight push notification cascade motion studio showcasing three spring-dropping milestone banners, a razor-sharp prismatic light-beam divider, a cumulative revenue odometer counter, Web Audio crystalline chimes, Frosted Daylight / Twilight Dark / Transparent Alpha backdrop modes, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, indie commerce owners, growth marketers, and product video creators announcing sales milestones and member growth.
- Tone: Airy, luminous frosted daylight minimalism with optical glass depth, crisp typography, and celebratory milestone momentum.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Mist** `#EEF3F9` — Default luminous daylight studio canvas with soft atmospheric depth
- **Optical Glass Surface** `#FFFFFF` — Translucent frosted notification banner base and razor-sharp specular top highlight
- **Deep Slate Ink** `#0F172A` — High-contrast alert titles and cumulative odometer numerals on light glass
- **Mist Slate Body** `#475569` — Alert body text, relative recency tags (now / 1m ago), and subtle metadata
- **Emerald Milestone** `#10B981` — Positive revenue badge tint, live counter pulse dot, and celebratory beam shimmer
- **Prism Azure Beam** `#3B82F6` — Primary sender emblem hue and core hue of the razor-sharp horizontal light-beam divider
- **Iris Daylight Bloom** `#8B5CF6` — Subtle ambient pastel mesh accent and prismatic specular edge tint
- **Twilight Glass Stage** `#0B101B` — Alternate dark glass studio stage background for dark promo reels

## Typography
- **Milestone & Alert Display** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Notification Body Sans** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Revenue Ticker & Code Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; notification cascade composition occupies 85%+ of viewport cleanly (16:9 widescreen default, switchable to 1:1 and 9:16 vertical) with >= 24px desktop safe margin and >= 12px mobile safe margin so zero cards clip on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-DPI HTML5 Canvas frosted optical glass art: layered translucent notification banners with specular top rims, subtle pastel atmospheric daylight mesh, razor-sharp prismatic light-beam divider, and geometric procedural sender icons. Zero external images and zero fake phone hardware silhouettes.

## Shapes
- Border radius: 22px frosted notification banners, 14px procedural geometric sender icon tiles, 9999px cumulative revenue odometer pill and floating studio control pill, 16px collapsible studio drawer. (token: `full`)

## Components
- Full-Viewport Deterministic Push Cascade Canvas Stage (Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Canvas dynamically scales for 16:9 (default), 1:1, or 9:16 within safe viewport bounds at full devicePixelRatio so both 1440x900 desktop and 390x844 mobile stay crisp with zero cropping or horizontal overflow.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390px mobile with translucent glass border and zero clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not mention or show any real mobile operating system brand names, real payment processor names, or trademarked app icons.
- Don't: Do not draw a fake smartphone hardware frame, commercial phone notch, or recognizable device bezel around the notifications.
- Don't: Do not display any calendar dates, publication years, or dated timestamps anywhere in the UI (use relative labels like 'now' or '1m ago').
- Don't: Do not surround the studio stage with permanent sidebars, marketing headers, prose paragraphs, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Don't: Do not start Web Audio automatically before a user gesture; keep sound muted by default with an obvious mute/unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline over a 9.0s seamless 3-alert cascade loop (paused with all 3 frosted cards illuminated at t = 6.4s when prefers-reduced-motion is active).
- Three alerts drop sequentially at 0.4s, 2.6s, and 4.8s with damped physical spring overshoot (translateY from -42px with crisp overshoot and micro scale settle 0.94 -> 1.015 -> 1.0), smoothly pushing earlier cards downward with gentle depth scale compression (1.0 -> 0.985 -> 0.97).
- Each landing card fires a diagonal translucent white specular sheen sweep across its glass surface over 420ms and sends a luminous pulse travelling outward along the razor-sharp horizontal light-beam divider.
- Cumulative revenue counter at top smoothly interpolates dollar totals parsed from the 3 alert messages with spring-eased tabular numerals and an emerald delta flare on each arrival.
- Compact drawer transitions with 220ms cubic-bezier(0.22, 1, 0.36, 1) anchored from bottom-right.

## Imagery
100% code-drawn high-DPI HTML5 Canvas frosted optical glass art: layered translucent notification banners with specular top rims, subtle pastel atmospheric daylight mesh, razor-sharp prismatic light-beam divider, and geometric procedural sender icons. Zero external images and zero fake phone hardware silhouettes.

## Tone
Airy, luminous frosted daylight minimalism with optical glass depth, crisp typography, and celebratory milestone momentum.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-push-notification-drop-promo-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
