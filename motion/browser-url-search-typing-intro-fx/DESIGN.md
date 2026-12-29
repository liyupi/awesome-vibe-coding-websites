---
name: "Browser URL Search Typing Intro FX"
rounded: "full"
colors:
  frosted_daylight_sky: "#F3F6FB"
  pure_optical_glass: "#FFFFFF"
  daylight_cobalt: "#2563EB"
  atmosphere_azure_bloom: "#DBEAFE"
  lavender_mist_tint: "#EDE9FE"
  obsidian_slate_ink: "#0F172A"
  calm_graphite_body: "#475569"
  slate_dusk_stage: "#0B1120"
typography:
  hero_headline_brand_display: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_query_supporting_copy: { family: "Inter", weights: [400, 500, 600] }
  domain_url_timecode_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Full-viewport 100vw x 100dvh locked zero-scroll studio canvas; the search bar and revealed hero composition occupy 85%+ of viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin so zero shadows, cursor paths, or cards clip on 1440x900 or 390x844."
radius: "9999px frosted search/URL pill and Search action button, 24px revealed hero result banner, 14px autocomplete suggestion card, 9999px floating bottom-right control pill, 16px collapsible Studio drawer."
---

# Browser URL Search Typing Intro FX — Design System

## Overview
A pure studio-stage 60fps frosted daylight browser search-bar typing opener motion studio where a minimalist optical-glass search pill zooms center stage, types an editable query character by character with realistic Web Audio keystroke foley, glides a pointer to click Search with a tactile ripple, and bursts smoothly into a docked URL bar above a clean product hero result banner — complete with Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and Web / HyperFrames / Remotion code snippets.

- Audience: SaaS founders, indie product makers, growth marketers, and design engineers crafting crisp startup launch trailers and social demo openers.
- Tone: Airy frosted-daylight calm workspace minimalism: luminous optical glass surfaces, restrained cobalt accents, refined typographic hierarchy, and tactile micro-mechanical polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Sky** `#F3F6FB` — Default luminous calm-workspace studio backdrop with subtle atmospheric blooms
- **Pure Optical Glass** `#FFFFFF` — Translucent glass search pill, autocomplete hint card, and revealed hero result surface
- **Daylight Cobalt** `#2563EB` — Primary Search CTA button fill, blinking typing caret, click ripple, and verified badge accent
- **Atmosphere Azure Bloom** `#DBEAFE` — Soft ambient radial glow beneath the floating search pill and reveal expansion halo
- **Lavender Mist Tint** `#EDE9FE` — Secondary gentle ambient bloom adding refined optical depth on the light canvas
- **Obsidian Slate Ink** `#0F172A` — Crisp typed query text, revealed [HERO_HEADLINE], and primary studio labels
- **Calm Graphite Body** `#475569` — Supporting [HERO_SUBLINE], domain path text, and muted control icons
- **Slate Dusk Stage** `#0B1120` — Alternate dark frosted workspace backdrop preset for dark launch reels

## Typography
- **Hero Headline & Brand Display** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Search Query & Supporting Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Domain URL, Timecode & Code Mono** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100vw x 100dvh locked zero-scroll studio canvas; the search bar and revealed hero composition occupy 85%+ of viewport cleanly across 16:9 (default), 1:1, and 9:16 ratios with >= 24px desktop safe margin and >= 12px mobile safe margin so zero shadows, cursor paths, or cards clip on 1440x900 or 390x844.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn high-DPI HTML5 Canvas frosted glass UI art: soft daylight radial ambient blooms, faint architectural dot matrix, multi-layered glass pill elevation shadows, specular rim highlights, procedural geometric [BRAND] icon mark, and clean custom vector cursor. Zero external images and zero trademarked browser or OS frames.

## Shapes
- Border radius: 9999px frosted search/URL pill and Search action button, 24px revealed hero result banner, 14px autocomplete suggestion card, 9999px floating bottom-right control pill, 16px collapsible Studio drawer. (token: `full`)

## Components
- Full-Viewport Browser Search Typing Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Canvas scales smoothly for 16:9 (default), 1:1, and 9:16 within safe margins so both 1440x900 desktop and 390x844 mobile stay crisp with zero cropped shadows or horizontal overflow.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp translucent hairline border and zero clipping.)

## Do's and Don'ts
- Don't: Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Don't: Do not mention, imitate, or display any real search engine names, commercial web browser brands, or recognizable operating-system window traffic-light buttons.
- Don't: Do not display any calendar dates, years, or dated timestamps anywhere on the canvas or studio UI.
- Don't: Do not use non-deterministic Math.random() inside renderAt(t); compute character cadence offsets and ambient motion deterministically from t so scrubbing and WebM capture stay frame-identical.
- Don't: Do not surround the canvas stage with permanent sidebars, marketing navbars, prose blocks, or page footers.
- Don't: Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Don't: Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, clipped glass shadows, or unscrollable clipped drawers on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before a user gesture; keep sound muted by default with an obvious unmute toggle.

## Motion
- Deterministic 60fps renderAt(t) timeline looping seamlessly over 8.0 seconds; initial load starts mid-typing at t = 2.8s advancing live into the pointer click and hero banner reveal (or static crisp hero reveal at t = 5.5s when prefers-reduced-motion is active).
- Stage entrance (0.0s to 0.9s): frosted optical-glass search pill glides upward from +28px with soft damped spring scale (0.90 -> 1.01 -> 1.0) and a subtle diagonal glass specular sheen.
- Deterministic character typing (0.9s to 3.4s): [SEARCH_QUERY] types letter-by-letter with deterministic micro-cadence offsets, blinking hairline caret, and a translucent single-row matching suggestion preview ([DOMAIN]) sliding smoothly below the bar after 45% completion.
- Pointer glide & tactile click (3.4s to 4.35s): clean geometric arrow cursor curves smoothly onto the Search button along a cubic Bezier trajectory, triggering hover brightening, a 0.94 press detent at t = 3.95s, and an expanding concentric [ACCENT_COLOR] click ripple.
- Smooth reveal burst (4.35s to 7.1s): radial daylight bloom sweeps outward as the search bar glides upward into a sleek docked URL pill ('https://[DOMAIN]') and the frosted hero result banner unfolds smoothly beneath with staggered entrance for the [BRAND] emblem, [HERO_HEADLINE], [HERO_SUBLINE], and crisp minimal feature chips; gentle reset fade runs from 7.1s to 8.0s.

## Imagery
100% code-drawn high-DPI HTML5 Canvas frosted glass UI art: soft daylight radial ambient blooms, faint architectural dot matrix, multi-layered glass pill elevation shadows, specular rim highlights, procedural geometric [BRAND] icon mark, and clean custom vector cursor. Zero external images and zero trademarked browser or OS frames.

## Tone
Airy frosted-daylight calm workspace minimalism: luminous optical glass surfaces, restrained cobalt accents, refined typographic hierarchy, and tactile micro-mechanical polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-url-search-typing-intro-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
