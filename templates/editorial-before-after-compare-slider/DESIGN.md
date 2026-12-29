---
name: "Editorial Before-After Compare Slider"
rounded: "full"
colors:
  warm_gallery_alabaster: "#F4F2EC"
  archival_rag_mat_ivory: "#FAF9F5"
  travertine_hairline_border: "#E1DCD0"
  espresso_ink_primary: "#1C1917"
  warm_limestone_muted: "#78716C"
  blueprint_drafting_slate: "#16202E"
  sunlit_travertine_ochre: "#C89B63"
  cypress_terrace_terracotta: "#B86B4B"
  twilight_indigo_horizon: "#1E2B48"
  specular_glass_frost: "#FFFFFF"
typography:
  archival_plate_title_editorial_caption_header: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  artwork_pair_switcher_tabs_readout_labels_controls_popover: { family: "Inter", weights: [400, 500, 600] }
  live_split_percentages_plate_index_codes_keyboard_hints_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE museum-framed 16:10 editorial before/after comparison component dead-center on uniform #F4F2EC with generous warm gallery alabaster whitespace on all sides. At 1440x900 desktop, the centered archival frame occupies realistic reusable gallery-UI proportions: width 740px (max-w-[740px]), 14px gallery mat padding framing a crisp 712x445px 16:10 split viewport, plus a refined 54px archival plate switcher strip beneath (total component height ~536px), ensuring effortless full-frame visibility with abundant gallery breathing room. At 390x844 mobile, the framed component scales cleanly within calc(100vw - 24px), preserving the exact 16:10 frame aspect ratio, >=44px touch-friendly frosted grip knob, cleanly wrapped 3-plate switcher pills, and strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "22px museum archival outer mat frame, 14px recessed 16:10 artwork viewport, 9999px frosted optical-glass grip knob, live percentage readout pills, and artwork pair switcher pills, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# Editorial Before-After Compare Slider — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure warm gallery alabaster solid canvas (#F4F2EC) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Presents a museum-grade framed 16:10 interactive before/after split comparison component housing 3 richly crafted, pixel-aligned bespoke SVG/HTML5 Canvas artwork pairs selectable via a restrained archival plate bar: (1) '[PAIR_ONE_TITLE]' (default active on load — crisp orthographic architectural drafting wireframe on slate blueprint vs sun-washed travertine courtyard pavilion with reflection pool); (2) '[PAIR_TWO_TITLE]' (flat desaturated cinema log-curve coastal beacon seascape vs warm golden-hour amber-ochre & deep cerulean film grade with fine procedural grain); and (3) '[PAIR_THREE_TITLE]' (bright midday alpine cedar-and-glass ridge house vs serene blue-hour indigo twilight elevation with glowing tungsten interiors). Features a silky 60fps spring-damped draggable hairline divider with frosted glass grip knob (starting at [INITIAL_SPLIT]%), live complementary percentage readout pills, pointer drag + click-to-jump + keyboard Left/Right arrow fine scrubbing, subtle gesture-gated Web Audio vernier tick sound, and a bottom-right floating Controls/Code/Mute pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, creative directors, architects, photographers, and product teams showcasing visual transformations, color grading, rendering pipelines, or redesigns.
- Tone: Warm gallery editorial luxury — serene, architectural, tactile, and meticulously balanced.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Gallery Alabaster** `#F4F2EC` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or textures
- **Archival Rag Mat Ivory** `#FAF9F5` — Museum-grade comparison frame card mount, archival switcher bar, and corner chrome surface
- **Travertine Hairline Border** `#E1DCD0` — Crisp 1px editorial gallery frame border, plate tab dividers, and chrome hairline
- **Espresso Ink Primary** `#1C1917` — Editorial serif plate title, active switcher tab ink, and primary readout numerals
- **Warm Limestone Muted** `#78716C` — Secondary plate numbering, keyboard scrub hint, and inactive switcher tab copy
- **Blueprint Drafting Slate** `#16202E` — Before-layer orthographic CAD drafting background for the Wireframe Grid plate
- **Sunlit Travertine Ochre** `#C89B63` — Warm Mediterranean stone, golden-hour film highlight, and luxury brass editorial accent
- **Cypress Terrace Terracotta** `#B86B4B` — Warm terracotta architectural warmth and cinematic shadow-to-highlight bridge
- **Twilight Indigo Horizon** `#1E2B48` — Blue-hour twilight elevation sky and deep cerulean film-grade ocean shadow
- **Specular Glass Frost** `#FFFFFF` — 1.5px pure white hairline divider, frosted glass circular grip knob rim, and translucent corner pills

## Typography
- **Archival plate title & editorial caption header** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Artwork pair switcher tabs, readout labels & Controls popover** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live split percentages, plate index codes, keyboard hints & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE museum-framed 16:10 editorial before/after comparison component dead-center on uniform #F4F2EC with generous warm gallery alabaster whitespace on all sides. At 1440x900 desktop, the centered archival frame occupies realistic reusable gallery-UI proportions: width 740px (max-w-[740px]), 14px gallery mat padding framing a crisp 712x445px 16:10 split viewport, plus a refined 54px archival plate switcher strip beneath (total component height ~536px), ensuring effortless full-frame visibility with abundant gallery breathing room. At 390x844 mobile, the framed component scales cleanly within calc(100vw - 24px), preserving the exact 16:10 frame aspect ratio, >=44px touch-friendly frosted grip knob, cleanly wrapped 3-plate switcher pills, and strictly 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 3 completely original, museum-grade, pixel-aligned bespoke inline SVG / HiDPI Canvas artwork pairs in src/components/CompareArtworks.tsx (Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, Daylight vs Twilight Elevation) plus Lucide minimal UI icons (zero external stock photos, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 22px museum archival outer mat frame, 14px recessed 16:10 artwork viewport, 9999px frosted optical-glass grip knob, live percentage readout pills, and artwork pair switcher pills, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Warm Alabaster Studio Stage (min-h-[100dvh] w-full bg-[#F4F2EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- 16:10 Museum Split Viewport & Frosted Hairline Divider (Outer mount: w-full max-w-[740px] rounded-[22px] border border-[#E1DCD0] bg-[#FAF9F5] p-2.5 sm:p-3.5 shadow-[0_24px_60px_-20px_rgba(28,25,23,0.12),0_4px_14px_rgba(28,25,23,0.04)]. Inner viewport: relative aspect-[16/10] w-full rounded-[14px] overflow-hidden select-none touch-none bg-[#16202E].)
- Archival Artwork Pair Switcher Bar (Mt-3 px-1 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5.)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#E1DCD0] bg-[#FAF9F5]/96 backdrop-blur-xl p-4 shadow-[0_22px_54px_-14px_rgba(28,25,23,0.16)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#292524] bg-[#141210] text-[#F5F2EB]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, paper noise overlays, or grids across the default #F4F2EC warm alabaster studio canvas; keep the outer studio backdrop strictly uniform pure solid #F4F2EC.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use external photographs, stock image URLs, or third-party film/camera/architecture brand names anywhere — render all 3 artwork pairs 100% locally via rich bespoke inline SVG / HiDPI Canvas code.
- Don't: Do NOT misalign Before and After plates: both halves of every artwork pair must share identical viewBox coordinates, horizon lines, and architectural silhouettes so sliding the hairline reveals a true seamless transformation.
- Don't: Do NOT display any calendar years or dates anywhere in visible UI copy or architectural plate captions.
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- Spring-damped 60fps hairline divider glide: dragging the frosted glass grip knob, clicking anywhere on the frame, or stepping with Left/Right arrow keys glides the hairline and Before/After clip mask with silky critically-damped inertia.
- Tactile frosted glass grip detent: hovering or grabbing the circular optical-glass knob expands it gently (1.0 -> 1.08x) with heightened rim glow and subtle chevron parting.
- Collision-aware corner readout pills: upper-left and upper-right translucent percentage pills update live in lockstep (always summing to 100%) and softly fade if the divider sweeps close to either edge.
- Graceful plate crossfade: switching between Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, and Daylight vs Twilight Elevation crossfades the bespoke artwork plates smoothly over 260ms while preserving the active divider angle.
- User-gesture Web Audio vernier ticks: subtle mechanical detent micro-ticks sound across 5% scrub intervals with a delicate precision accent at exact 50% center, honoring mute and prefers-reduced-motion.

## Imagery
3 completely original, museum-grade, pixel-aligned bespoke inline SVG / HiDPI Canvas artwork pairs in src/components/CompareArtworks.tsx (Wireframe Grid vs Rendered Pavilion, Log Flat vs Warm Film Grade, Daylight vs Twilight Elevation) plus Lucide minimal UI icons (zero external stock photos, zero third-party logos, zero external network assets).

## Tone
Warm gallery editorial luxury — serene, architectural, tactile, and meticulously balanced.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-before-after-compare-slider · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
