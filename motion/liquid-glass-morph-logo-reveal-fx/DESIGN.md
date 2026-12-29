---
name: "Liquid Glass Morph Logo Reveal FX"
rounded: "full"
colors:
  obsidian_mirror_stage: "#05070D"
  smoked_mercury_core: "#0E1422"
  liquid_aurora_cyan: "#38BDF8"
  prismatic_orchid_violet: "#C084FC"
  iridescent_mint_sheen: "#6EE7B7"
  pure_specular_mercury: "#FFFFFF"
  porcelain_brand_ink: "#F8FAFC"
  liquid_silver_subtitle: "#94A3B8"
  warm_frosted_ivory: "#F4F5F8"
typography:
  sculpted_brand_wordmark_engraved_glass_monogram: { family: "Syne Variable", weights: [600, 700] }
  brand_subtitle_tagline_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  timecode_scrubber_web_hyperframes_remotion_code_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). The liquid-glass emblem and wordmark lockup are optically centered vertically and horizontally inside the safe area above the bottom-right pill with balanced equal top and bottom clearance (>= 40px top margin, >= 72px clearance above the corner pill). Uses portrait-aware scaling on narrow viewports (< 600px) so the liquid glass emblem stays bold (~170px diameter) and `[BRAND]` remains >= 32px with generous horizontal side margins and zero cramped text on 390x844 mobile."
radius: "Organic smooth metaball liquid glass contour coalescing into a continuous superellipse / faceted prism vessel, 9999px glossy micro-droplets and compact bottom-right frosted pill, 16px upward Studio popover drawer."
---

# Liquid Glass Morph Logo Reveal FX — Design System

## Overview
A pure studio-stage 60fps deterministic liquid-glass droplet logo reveal sting for [BRAND] (monogram '[MONOGRAM]', subtitle '[TAGLINE]', primary liquid tint [TINT_PRIMARY], secondary aurora tint [TINT_SECONDARY]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Glossy refractive mercury-glass orbs coalesce smoothly via gooey metaball optical blending into a crisp sculpted geometric emblem fully readable by t=0.85s with sweeping diagonal specular glint, internal Fresnel glass rim caustics, and delicate orbiting dew droplets. Includes live editable brand wordmark/monogram/tagline/tint, emblem shape switcher (Squircle / Prism / Orb), Obsidian Dark / Transparent Alpha / Frosted Ivory stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single compact bottom-right data-vf-stage-chrome pill.

- Audience: Brand identity designers, motion directors, indie product founders, and video editors crafting sleek transparent logo reveal stings, channel bumpers, and dark-glass hero intros.
- Tone: Luminous liquid-mercury dark aurora: obsidian velvet depth, silky molten glass surface tension, chromatic cyan-orchid Fresnel dispersion, and serene optical minimalism.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Mirror Stage** `#05070D` — Default deep dark-aurora stage backdrop maximizing glossy mercury-glass contrast and floor caustic glow
- **Smoked Mercury Core** `#0E1422` — Translucent dark refractive glass core creating authentic internal total-reflection depth inside the liquid orb
- **Liquid Aurora Cyan** `#38BDF8` — Default [TINT_PRIMARY] driving primary Fresnel rim dispersion, caustic bounce, and glint leading edge
- **Prismatic Orchid Violet** `#C084FC` — Default [TINT_SECONDARY] driving secondary chromatic edge dispersion and soft ambient aurora glow
- **Iridescent Mint Sheen** `#6EE7B7` — Subtle tertiary spectral stop inside the sweeping diagonal glass caustic reflection
- **Pure Specular Mercury** `#FFFFFF` — Razor-bright convex glass dome crescent, sharp sweeping glint core, and luminous engraved monogram highlight
- **Porcelain Brand Ink** `#F8FAFC` — High-contrast `[BRAND]` display wordmark and crisp bottom-right floating control icons
- **Liquid Silver Subtitle** `#94A3B8` — Tracked `[TAGLINE]` descriptor, tabular timecode, and Studio drawer secondary labels
- **Warm Frosted Ivory** `#F4F5F8` — Optional luminous bright gallery backdrop preset alongside Obsidian Dark and Transparent Alpha

## Typography
- **Sculpted Brand Wordmark & Engraved Glass Monogram** — Syne Variable (OFL), weights 600/700. Self-host the font files.
- **Brand Subtitle Tagline & Studio Drawer Controls** — Inter Variable (OFL), weights 400/500/600. Self-host the font files.
- **Timecode Scrubber & Web / HyperFrames / Remotion Code Tabs** — JetBrains Mono Variable (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). The liquid-glass emblem and wordmark lockup are optically centered vertically and horizontally inside the safe area above the bottom-right pill with balanced equal top and bottom clearance (>= 40px top margin, >= 72px clearance above the corner pill). Uses portrait-aware scaling on narrow viewports (< 600px) so the liquid glass emblem stays bold (~170px diameter) and `[BRAND]` remains >= 32px with generous horizontal side margins and zero cramped text on 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D liquid-glass metaball optics: analytical scalar-field smooth-min metaball solver with per-pixel fake-3D dome surface normals, Fresnel chromatic cyan-orchid dispersion rim, dark refractive total-internal-reflection ring, specular dome crescent, engraved vector geometric crest + monogram, sweeping chromatic glint band, orbiting refractive dew droplets, and soft refracted floor caustic glow (hidden cleanly in Transparent Alpha mode). Zero external images.

## Shapes
- Border radius: Organic smooth metaball liquid glass contour coalescing into a continuous superellipse / faceted prism vessel, 9999px glossy micro-droplets and compact bottom-right frosted pill, 16px upward Studio popover drawer. (token: `full`)

## Components
- Full-Viewport Liquid Glass Metaball Logo Canvas Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`). Strict 0px horizontal overflow, balanced equal top and bottom padding (>= 40px), and >= 72px clearance above the corner control pill on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Control Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 z-30` (compact auto-width pill, never forced full-width) on 390x844 mobile with crisp frosted border and zero overlap with the canvas stage.)

## Do's and Don'ts
- Don't: Do NOT render a blank, empty, or overly dark canvas at t = 0.0s-0.85s or across the loop seam; show luminous converging mercury-glass droplets from t = 0.0s, unmistakable coalescing form at t = 0.40s, 100% crisp legible emblem & wordmark by t = 0.85s, and initialize live playback cleanly at t = 1.05s.
- Don't: Do NOT fake the liquid morph with plain unblended flat circles simply sliding together; compute a genuine smooth metaball scalar field / gooey optical merge with authentic dark internal glass refraction, Fresnel chromatic rim tint, and bright specular dome highlight.
- Don't: Do NOT shrink a desktop 16:9 frame down into a tiny micro-logo on 390x844 mobile, and do NOT force a heavy full-width pill bar on mobile; use portrait-aware scaling and a compact mobile pill (`Play/Pause + Timecode + Studio`).
- Don't: Do NOT bake developer HUD labels (`60FPS`, `CH-A`, frame counters, or watermarks) onto the logo reveal artwork stage.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT rely on WebGL contexts that can fail or drop alpha transparency in headless Chromium; build purely on high-DPI HTML5 Canvas 2D.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), founding years, or copyright years anywhere on the emblem or controls.
- Don't: Do NOT mention any real tech companies, consumer electronics brands, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT autoplay Web Audio before a user gesture; default to muted with a clear mute/unmute toggle.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or allow cropped text or overlapping pills on 1440x900 desktop or 390x844 mobile.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second liquid-glass logo sting loop mirrored on window.__VF_RENDER_AT__(t). Initial live page load opens cleanly at t = 1.05s (fully coalesced refractive mercury-glass emblem and crisp `[BRAND]` + `[TAGLINE]` lockup catching its sweeping chromatic specular glint) so first paint is iconic and sharp. Across t = 0.0s..0.85s, six glossy refractive mercury-glass orbs—already visibly glowing and bridged by soft liquid surface-tension necks at t = 0.0s and converging strongly at t = 0.40s (ZERO blank intro!)—coalesce smoothly into the sculpted central emblem vessel while `[MONOGRAM]`, `[BRAND]`, and `[TAGLINE]` clarify cleanly to 100% razor-sharp legibility by t = 0.85s. When prefers-reduced-motion is active, hold statically at t = 1.05s.
- Sweeping diagonal chromatic specular glint (`t = 0.82s..1.85s` and subtle encore pass at `t = 3.25s..4.15s`): a sharp layered optical sheen (`#38BDF8` -> `#FFFFFF` -> `#C084FC`) glides diagonally across the coalesced glass vessel and catches a crisp rim star-sparkle at the top-right chamfer, while subtle low-amplitude harmonic surface-tension shimmer keeps the liquid meniscus alive across the hold phase (`t = 0.85s..4.85s`).
- Elastic seamless droplet bloom (`t = 4.85s..6.0s`): surface tension softly blooms 6 glossy mercury droplets slightly outward (`~18-24%` emblem radius, always centered and luminous inside the safe frame) while the wordmark softly softens and smoothly reverses velocity across `t = 5.75s..6.0s = 0.0s` so the loop seam is optically continuous with zero black or empty frames.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D liquid-glass metaball optics: analytical scalar-field smooth-min metaball solver with per-pixel fake-3D dome surface normals, Fresnel chromatic cyan-orchid dispersion rim, dark refractive total-internal-reflection ring, specular dome crescent, engraved vector geometric crest + monogram, sweeping chromatic glint band, orbiting refractive dew droplets, and soft refracted floor caustic glow (hidden cleanly in Transparent Alpha mode). Zero external images.

## Tone
Luminous liquid-mercury dark aurora: obsidian velvet depth, silky molten glass surface tension, chromatic cyan-orchid Fresnel dispersion, and serene optical minimalism.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-glass-morph-logo-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
