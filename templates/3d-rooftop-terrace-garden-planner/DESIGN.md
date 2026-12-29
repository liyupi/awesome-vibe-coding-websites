---
name: "3D Rooftop Terrace Garden Planner"
rounded: "full"
colors:
  sunlit_travertine: "#F6EFE4"
  warm_limestone: "#EAE0CF"
  deep_olive_ink: "#1C261E"
  botanical_sage: "#3F6249"
  terracotta_clay: "#C45735"
  amber_hearth: "#D98E32"
  muted_cedar: "#665B4E"
typography:
  editorial_display_section_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_body_copy_navigation: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  bom_pricing_dimensions_solar_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous architectural rhythm on an 8px baseline grid: max-width 1360px editorial containers with 24px mobile / 48px desktop horizontal padding, 88px vertical spacing between below-the-fold sections, and compact 12px-16px gaps inside floating 3D studio panels so the WebGL scene commands at least 70% of desktop hero pixels."
radius: "Softly chamfered architectural radii: 16px on major floating HUD panels and study cards, 12px on material swatches and module dock tiles, 9999px pill controls for lighting presets, camera angles, and primary CTAs."
---

# 3D Rooftop Terrace Garden Planner — Design System

## Overview
Build a flagship interactive Three.js 3D rooftop terrace and courtyard landscape configurator website for [BRAND], an architectural outdoor-living design studio based in [BRAND_CITY]. The page opens immediately into a full-bleed real-time 3D terrace viewport pre-populated with a curated penthouse garden ([TERRACE_NAME]) where visitors place, rotate, and customize pergolas, cedar decking, a plunge pool with animated water ripples, terracotta olive planters, fire bowls, lounge seating, and catenary string lights, scrub live solar shadows from Morning to Golden Hour to Twilight, and export a live itemized material estimate and structural load sheet.

- Audience: Residential architects, urban penthouse owners, boutique hospitality developers, and design-build landscape clients planning custom rooftop decks and courtyards.
- Tone: Warm humanist architectural studio — tactile, sunlit, grounded in craft and structural clarity, concise and confident without marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Travertine** `#F6EFE4` — Primary warm architectural background canvas and light editorial sections
- **Warm Limestone** `#EAE0CF` — Elevated tactile card surfaces, material library panels, and subtle HUD borders
- **Deep Olive Ink** `#1C261E` — Primary display headlines, high-contrast engineering band background, and architectural drawings
- **Botanical Sage** `#3F6249` — Active selected 3D module pills, live structural safety badge, and botanical highlights
- **Terracotta Clay** `#C45735` — Primary CTA buttons, active placement cursor ring, and warm ceramic focal accents
- **Amber Hearth** `#D98E32` — Golden Hour sun indicator, twilight string-light glow badge, and warm metallic trim
- **Muted Cedar** `#665B4E` — Secondary body prose, metric captions, and architectural dimension labels (WCAG AA compliant)

## Typography
- **Editorial Display & Section Headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls, Body Copy & Navigation** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **BOM Pricing, Dimensions & Solar Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous architectural rhythm on an 8px baseline grid: max-width 1360px editorial containers with 24px mobile / 48px desktop horizontal padding, 88px vertical spacing between below-the-fold sections, and compact 12px-16px gaps inside floating 3D studio panels so the WebGL scene commands at least 70% of desktop hero pixels.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural code-drawn visuals: Three.js WebGL2 rooftop architecture with custom CanvasTexture PBR wood grain (Western Red Cedar, Smoked Walnut, Silvered Teak), honed travertine stone paver bump/roughness maps, glazed pool tile grids, procedural sky dome shader, animated GLSL caustic water surface, and crisp inline architectural SVG cutaway diagrams and studio brand marks. Zero external photographs or CDN URLs.

## Shapes
- Border radius: Softly chamfered architectural radii: 16px on major floating HUD panels and study cards, 12px on material swatches and module dock tiles, 9999px pill controls for lighting presets, camera angles, and primary CTAs. (token: `full`)

## Components
- Top Architectural Navigation Bar (Sticky 68px full-width header over translucent Sunlit Travertine (#F6EFE4/92 with backdrop-blur-md) and crisp 1px Warm Limestone bottom hairline (#EAE0CF). Max-width 1360px inner flex bar with 44px minimum touch targets.)
- Full-Bleed Interactive 3D Rooftop Configurator Hero (Desktop: full-viewport interactive stage (min-height 780px, calc(100vh - 68px)) with the Three.js canvas occupying 100% width/height and compact translucent travertine floating HUD panels pinned cleanly along outer edges with generous breathing room around the centered 3D terrace. Mobile (390x844): cleanly stacked layout with a 420px tall interactive touch-orbit 3D canvas + compact top lighting pill strip directly above a clean tabbed configurator panel ('Add Modules', 'Sun & Camera', 'Live BOM') with zero overlapping overlays and zero horizontal scroll.)
- Interactive Material Palette & Finish Library (Light Sunlit Travertine (#F6EFE4) band, 4-column responsive grid on desktop (2x2 on tablet, single stack on 390px mobile) with Warm Limestone (#EAE0CF) framed cards, 1px subtle stone borders, and generous 24px internal padding.)
- Rooftop Engineering & Five-Layer Waterproofing Cutaway (Full-bleed Deep Olive Ink (#1C261E) band with 12-column desktop split (5 cols telemetry + 7 cols interactive SVG strata cutaway), stacking cleanly on mobile 390px with scrollable horizontal layer selector pills.)
- Curated Rooftop Studies & One-Click 3D Presets (3-column card grid above a 4-column hairline-divided architectural process strip on desktop; crisp vertical stack on 390px mobile.)
- Studio FAQ, Spec Export Modal & Local Consultation Request (12-column desktop split (7 cols accordion, 5 cols consultation card); full-width vertical stack on 390px mobile. Spec Export Modal uses centered max-w-2xl travertine dialog with subtle backdrop blur and accessible Escape/close button.)

## Do's and Don'ts
- Don't: No backend calls, external APIs, analytics scripts, or remote CDN stylesheet/font/script tags — everything must run 100% offline from dist/.
- Don't: No source maps in production output (build.sourcemap: false) and base must be './' in vite.config.ts.
- Don't: Never pass failIfMajorPerformanceCaveat: true to THREE.WebGLRenderer, and never block the initial 3D viewport behind a loading spinner, splash overlay, or click-to-enter curtain.
- Don't: Never start the terrace viewport empty on load — always pre-populate a complete architectural rooftop composition (pergola, cedar deck, plunge pool, olive planters, fire bowl, lounge, and string lights) so the first frame looks gallery-ready.
- Don't: Never use href='./' or bare directory links — use #section anchor links on this single-page studio site so no link fails static validation.
- Don't: Never display calendar years, dates, or 'Copyright 202x' lines anywhere in the UI or footer.
- Don't: Never reference real landscape architecture studios, real decking/furniture/pool brands, or competitor platform names anywhere in code or copy.
- Don't: Never hide below-the-fold sections at opacity: 0 or clip-path: inset(0 0 100% 0) waiting for IntersectionObserver — keep every section visible by default and only enhance transitions gently.
- Don't: Never auto-play Web Audio before a user gesture — initialize AudioContext only inside an explicit user click handler and keep a visible mute/unmute toggle in the top bar.
- Don't: Never allow horizontal overflow or overlapping HUD drawers on 390x844 mobile screens.

## Motion
- Continuous smooth damped OrbitControls camera interpolation (600ms cubic-out eased camera preset glides between Isometric, Pergola Eye-Level, Poolside, and Blueprint Top-Down views).
- Real-time procedural GLSL water ripple & caustic shimmer inside the plunge pool plus subtle 0.4 Hz breeze sway on procedural olive tree foliage clusters.
- Smooth 450ms interpolation when switching Morning Sun, Golden Hour, and Twilight Glow lighting states — updating directional sun azimuth, cast shadow length, procedural sky gradient shader, underwater pool lights, fire-bowl ember glow, and catenary string-light intensity.
- Tactile spring detent feedback (scale 0.97 -> 1.0 over 140ms) on module placement buttons paired with optional Web Audio API synthesized cedar-wood tap ticks (user-gesture initialized, clearly toggleable mute/unmute button in top bar).
- Respect prefers-reduced-motion: disable idle olive-leaf sway, water shimmer drift, and camera glide animations while preserving full interactive placement, lighting switching, and instant camera snapping.

## Imagery
100% procedural code-drawn visuals: Three.js WebGL2 rooftop architecture with custom CanvasTexture PBR wood grain (Western Red Cedar, Smoked Walnut, Silvered Teak), honed travertine stone paver bump/roughness maps, glazed pool tile grids, procedural sky dome shader, animated GLSL caustic water surface, and crisp inline architectural SVG cutaway diagrams and studio brand marks. Zero external photographs or CDN URLs.

## Tone
Warm humanist architectural studio — tactile, sunlit, grounded in craft and structural clarity, concise and confident without marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-rooftop-terrace-garden-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
