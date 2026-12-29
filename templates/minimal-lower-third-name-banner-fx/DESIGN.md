---
name: "Minimal Lower Third Name Banner FX"
rounded: "none"
colors:
  documentary_studio_matte: "#0E1015"
  lower_third_slate_plate: "#171A22"
  swiss_grid_hairline: "#2B313F"
  swiss_signal_vermilion: "#E5482E"
  editorial_cobalt_blue: "#2563EB"
  archival_chalk_white: "#F8FAFC"
  subtitle_graphite_silver: "#A1A9B8"
  warm_archival_paper: "#F4F1EA"
  swiss_ink_charcoal: "#14161B"
typography:
  primary_speaker_name_display_control_pill_ui: { family: "Inter Variable", weights: [400, 500, 600, 700] }
  editorial_italic_role_studio_affiliation_accent: { family: "Newsreader Variable", weights: [400, 500] }
  editorial_chapter_kicker_city_index_safe_frame_telemetry_code_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The 16:9 broadcast overlay stage scales cleanly to fill the available safe viewport (`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`), positioning the generously sized Swiss lower-third banner cleanly within title-safe margins with dynamic responsive typography (`clamp`-equivalent proportional canvas scaling) so speaker name, role, studio, and right index column never clip, wrap awkwardly, or collide with the bottom-right control pill on either 1440x900 desktop or 390x844 mobile."
radius: "2px crisp Swiss architectural plate corners (intentional razor-sharp editorial precision), 0px precision hairline rules and accent square, 9999px bottom-right frosted control pill, 16px upward Studio popover drawer."
---

# Minimal Lower Third Name Banner FX — Design System

## Overview
A pure studio-stage 60fps deterministic broadcast and documentary lower-third name/role overlay studio for [SPEAKER_NAME] ([SPEAKER_ROLE] at [BRAND], kicker '[SHOW_TAG]', location '[LOCATION_TAG]', Swiss accent [ACCENT_HEX]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A precision vertical accent pillar and 1px hairline datum rule draw cleanly with staggered baseline-masked kinetic speaker name and role fully legible by t=0.7s (and already boldly framed from t=0.4s onward). Includes live editable speaker/role/studio/kicker/accent, instant Alpha Checkerboard / Studio Matte / Archival Paper preview toggle, banner layout switcher (Editorial Card / Clean Hairline / Centered Lower), watermark-free 60fps WebM & 2x PNG local export with genuine alpha channel, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: Documentary filmmakers, video essay creators, broadcast motion editors, conference organizers, and design studios needing razor-sharp transparent lower-third graphics.
- Tone: Swiss International editorial documentary: architectural hairline precision, vermilion accent restraint, gallery-grade typographic hierarchy, and silent mechanical composure.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Documentary Studio Matte** `#0E1015` — Default dark broadcast stage backdrop showcasing crisp Swiss typographic contrast and hairline clarity
- **Lower-Third Slate Plate** `#171A22` — Elevated dark graphite architectural backing panel behind the speaker name, role, and right index column
- **Swiss Grid Hairline** `#2B313F` — Razor-sharp 1px structural border, vertical column divider, and subtle broadcast safe-area corner brackets
- **Swiss Signal Vermilion** `#E5482E` — Default [ACCENT_HEX] powering the 4px vertical anchor bar, animated datum hairline sweep, and chapter square
- **Editorial Cobalt Blue** `#2563EB` — Secondary Swiss accent swatch and subtle broadcast monitor telemetry highlight
- **Archival Chalk White** `#F8FAFC` — High-contrast speaker name display lettering and crisp bottom-right floating control icons
- **Subtitle Graphite Silver** `#A1A9B8` — Speaker role subtitle, studio affiliation, monospace city index, and tabular timecode readout
- **Warm Archival Paper** `#F4F1EA` — Optional light documentary print-editorial stage preset alongside Studio Matte and Transparent Alpha Checkerboard
- **Swiss Ink Charcoal** `#14161B` — High-contrast primary speaker typography and border accents when Archival Paper backdrop is active

## Typography
- **Primary Speaker Name Display & Control Pill UI** — Inter Variable (OFL), weights 400/500/600/700. Self-host the font files.
- **Editorial Italic Role & Studio Affiliation Accent** — Newsreader Variable (OFL), weights 400/500. Self-host the font files.
- **Editorial Chapter Kicker, City Index, Safe-Frame Telemetry & Code Tabs** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The 16:9 broadcast overlay stage scales cleanly to fill the available safe viewport (`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`), positioning the generously sized Swiss lower-third banner cleanly within title-safe margins with dynamic responsive typography (`clamp`-equivalent proportional canvas scaling) so speaker name, role, studio, and right index column never clip, wrap awkwardly, or collide with the bottom-right control pill on either 1440x900 desktop or 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D Swiss editorial broadcast motion graphics: architectural slate lower-third card, 4px vermilion anchor pillar, 1px hairline datum sweep with traveling optical sheen, baseline-clipped Neo-Grotesque + Newsreader + JetBrains Mono typography, right-side structured index column, subtle broadcast title-safe corner ticks (visible only in non-transparent preview modes), and crisp CSS alpha checkerboard in Transparent mode. Zero external images.

## Shapes
- Border radius: 2px crisp Swiss architectural plate corners (intentional razor-sharp editorial precision), 0px precision hairline rules and accent square, 9999px bottom-right frosted control pill, 16px upward Studio popover drawer. (token: `none`)

## Components
- Full-Viewport Swiss Broadcast Lower-Third Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Maintains crisp 16:9 broadcast canvas proportions with safe margins, zero horizontal overflow, and >= 72px vertical clearance above the corner control pill on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp hairline border, compact non-wrapping controls, and zero overlap with the broadcast stage.)

## Do's and Don'ts
- Don't: Do NOT delay legibility past t = 0.7s or show an empty black canvas on initial load or loop boundaries; start initial live playback at t = 0.78s, ensure the vertical bar, datum rule, and speaker name are already strongly visible by t = 0.40s and 100% legible by t = 0.70s, and keep the luminous accent anchor visible across the loop seam.
- Don't: Do NOT render a tiny, barely legible micro-caption tucked into a dark void; give the Swiss lower-third banner commanding editorial proportion within the 16:9 title-safe broadcast zone.
- Don't: Do NOT bake checkerboard squares onto the exported canvas pixels in Alpha Checker mode; render the checkerboard via CSS behind the canvas while clearing the canvas to true transparent alpha so exported 60fps WebM and 2x PNG files have genuine transparent backgrounds.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT rely on WebGL contexts that can fail or drop alpha transparency in headless Chromium; build purely on high-DPI HTML5 Canvas 2D.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), broadcast dates, or copyright years anywhere on the lower-third or controls; use chapter stamps like `MONOGRAPH · CH 01`.
- Don't: Do NOT mention any real broadcast networks, TV channels, streaming services, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before a user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or allow cropped text or overlapping pills on 1440x900 desktop or 390x844 mobile.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second broadcast lower-third cycle mirrored on window.__VF_RENDER_AT__(t). Live page opens immediately at t = 0.78s (peak crisp locked presentation state) so initial first paint is razor sharp, balanced, and unmistakably legible. Across t = 0.0s..0.70s the Swiss entry choreography unfolds swiftly: the vermilion 4px vertical anchor bar snaps full-height (`t = 0.0s..0.24s`), the backing plate and 1px horizontal datum rule sweep cleanly left-to-right (`t = 0.08s..0.44s`), the bold speaker name `[SPEAKER_NAME]` rises cleanly through its baseline clip mask (`t = 0.14s..0.54s`, already >82% legible by `t = 0.40s`), and the staggered role/affiliation (`[SPEAKER_ROLE] · [BRAND]`), chapter kicker (`[SHOW_TAG]`), and right city index (`[LOCATION_TAG]`) settle cleanly into 100% locked sharpness by `t = 0.70s`. When prefers-reduced-motion is active, hold statically at t = 0.78s.
- Serene editorial hold (`t = 0.70s..4.85s`): a razor-subtle specular light glissando glides smoothly once along the 1px horizontal datum rule (`t = 1.6s..2.6s`) while a delicate 1.5px vermilion micro-progress line traces the plate's lower baseline edge from 0% to 100%.
- Precision reverse retract & anchor seam (`t = 4.85s..6.0s`): speaker typography slides smoothly down into baseline masks (`t = 4.85s..5.35s`) and the hairline folds back into the glowing vermilion anchor bar (`t = 5.35s..5.72s`), which remains gently luminous across the loop boundary (`t = 5.72s..6.0s` seamlessly leading into `t = 0.0s`) so there is NEVER a dead blank frame at the loop seam.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D Swiss editorial broadcast motion graphics: architectural slate lower-third card, 4px vermilion anchor pillar, 1px hairline datum sweep with traveling optical sheen, baseline-clipped Neo-Grotesque + Newsreader + JetBrains Mono typography, right-side structured index column, subtle broadcast title-safe corner ticks (visible only in non-transparent preview modes), and crisp CSS alpha checkerboard in Transparent mode. Zero external images.

## Tone
Swiss International editorial documentary: architectural hairline precision, vermilion accent restraint, gallery-grade typographic hierarchy, and silent mechanical composure.

---
— Prompt by VibeFather · https://vibefather.ai/t/minimal-lower-third-name-banner-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
