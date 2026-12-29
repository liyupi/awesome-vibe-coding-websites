# Liquid Glass Morph Logo Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic liquid-glass droplet logo reveal sting for [BRAND] (monogram '[MONOGRAM]', subtitle '[TAGLINE]', primary liquid tint [TINT_PRIMARY], secondary aurora tint [TINT_SECONDARY]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Glossy refractive mercury-glass orbs coalesce smoothly via gooey metaball optical blending into a crisp sculpted geometric emblem fully readable by t=0.85s with sweeping diagonal specular glint, internal Fresnel glass rim caustics, and delicate orbiting dew droplets. Includes live editable brand wordmark/monogram/tagline/tint, emblem shape switcher (Squircle / Prism / Orb), Obsidian Dark / Transparent Alpha / Frosted Ivory stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single compact bottom-right data-vf-stage-chrome pill.

- Audience: Brand identity designers, motion directors, indie product founders, and video editors crafting sleek transparent logo reveal stings, channel bumpers, and dark-glass hero intros.
- Goal: Deliver a deterministic 60fps high-DPI HTML5 Canvas 2D liquid-glass metaball logo reveal studio with genuine refractive mercury-glass optical depth, already vibrant and converging by t=0.4s and 100% crisp and legible by t=0.85s (zero blank frames or dark loop seams), portrait-aware bold framing on both 1440px desktop and 390px mobile with balanced vertical centering, genuine alpha WebM & 2x PNG local export, and zero external requests.
- Tone: Luminous liquid-mercury dark aurora: obsidian velvet depth, silky molten glass surface tension, chromatic cyan-orchid Fresnel dispersion, and serene optical minimalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/syne (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/syne, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize default variables ([BRAND], [MONOGRAM], [TAGLINE], [TINT_PRIMARY], [TINT_SECONDARY]), 4 liquid aurora optical presets (Mercury Aurora #38BDF8/#C084FC, Emerald Lagoon #34D399/#22D3EE, Rose Chrome #FB7185/#A78BFA, Champagne Glass #F6D38B/#67E8F9), emblem silhouettes ('squircle', 'prism', 'orb'), aspect ratios ('16:9', '1:1', '9:16'), and backdrop modes ('obsidian', 'transparent', 'ivory') in src/content.ts.
  - Build the deterministic high-DPI HTML5 Canvas 2D liquid-glass metaball engine in src/engine/renderLiquidLogoFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependency, and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Render genuinely smooth, optically convincing liquid mercury-glass coalescence using a fast deterministic scalar-field metaball surface solver (evaluating the smooth-min / inverse-distance potential field of 6 orbiting droplets + the central sculpted superellipse/prism core on an offscreen typed pixel buffer ~220x220 around the emblem, computing exact 2D field gradients for fake-3D dome surface normals, Fresnel rim brightness, chromatic cyan/orchid edge dispersion, dark internal total-reflection band, upper-left bright specular glass dome crescent, and bottom-right caustic bounce, then compositing onto the high-DPI stage canvas with smooth bilinear interpolation + vector outer 1px glass contour sheen so edges stay razor crisp at 2x DPI with 100% genuine transparent alpha).
  - Layer a razor-sharp sculpted vector geometric emblem ring + engraved `[MONOGRAM]` glyph inside the coalesced glass vessel (clipped strictly inside the emblem interior with subtle inner drop refraction shadow), accompanied by crisp `[BRAND]` wide-tracked display typography and `[TAGLINE]` subtitle smoothly emerging beneath the glass mark, swept cleanly by a diagonal chromatic specular reflection glint and flanked by 4 gentle orbiting refractive micro-droplets. Keep the stage 100% gallery-pure with ZERO extraneous HUD strings or frame-rate stamps baked onto the artwork.
  - Synthesize an ultra-subtle crystalline water-glass harmonic droplet chime as the orbs coalesce at t = 0.72s in src/engine/sound.ts via Web Audio API unlocked strictly after user gesture and muted by default.
  - Build live parameter-synced code generators for Web (HTML5 Canvas), HyperFrames (deterministic 6.0s logo sting), and Remotion (60fps transparent TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional brand wordmark (default: "SOLEN"). Concise 1-2 word uppercase brand name revealed cleanly below the coalesced liquid-glass emblem.
- [MONOGRAM] — Center glass emblem monogram (default: "S"). 1-2 character monogram sculpted luminously inside the refractive mercury-glass vessel.
- [TAGLINE] — Subtitle brand descriptor (default: "OPTICAL SYSTEMS"). Concise 2-3 word tracked uppercase descriptor anchored quietly beneath the brand wordmark.
- [TINT_PRIMARY] — Primary liquid aurora hex (default: "#38BDF8"). Primary cyan-blue optical dispersion highlight along the liquid meniscus and specular sweeps.
- [TINT_SECONDARY] — Secondary orchid caustic hex (default: "#C084FC"). Secondary spectral refraction hue blending across opposite liquid-glass bevel rims and floor caustic.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-glass-morph-logo-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/liquid-glass-morph-logo-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-glass-morph-logo-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
