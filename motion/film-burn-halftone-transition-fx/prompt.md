# Film Burn Halftone Transition FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome darkroom studio-stage 60fps deterministic analog cinema transition effect for [BRAND] bridging two customizable editorial showcase plates ('[PLATE_A_TITLE]' and '[PLATE_B_TITLE]', film-gate edge stamp '[STOCK_CODE]', primary burn flare accent [BURN_ACCENT]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Combines organic 35mm amber-crimson-tungsten light-leak film burns, a crisp procedural angled halftone dot-matrix dissolve seam, subtle 35mm sprocket perforation rails with deterministic gate micro-jitter, and fine silver-halide film grain—plus a genuine Transparent Alpha-Key Overlay mode for NLE video editors. Includes 16:9 & 9:16 toggle, scrubbable transition curve presets, local watermark-free 60fps WebM & 2x PNG export, and live Web / HyperFrames / Remotion code folded inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: Video editors, creative directors, motion designers, independent filmmakers, and SaaS launch video producers needing authentic 35mm film burn and halftone dissolve transitions or transparent alpha-key overlays.
- Goal: Deliver a deterministic 60fps Canvas 2D analog cinema transition studio that opens immediately on its signature mid-transition hero peak frame (t = 2.40s) with crystal-clear contrasting Plate A & Plate B typography separated by a crisp halftone dot-matrix wave and luminous amber-crimson light leak, preserves vivid film-burn atmosphere and razor-sharp readability at every second of the 6-second loop (zero blank/black/washed-out frames), scales cleanly across 16:9 and 9:16 on both 1440x900 desktop and 390x844 mobile, exports genuine transparent alpha WebM & 2x PNG in Alpha-Key mode, and makes zero external network requests.
- Tone: Tactile 35mm analog editorial cinema: warm tungsten-amber optical halation, deep crimson emulsion bleed, razor-crisp Swiss halftone print geometry, architectural darkroom precision, and gallery-grade typographic contrast.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/cormorant-garamond, @fontsource-variable/space-grotesk, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting so editorial serif headlines and film edge stamps measure accurately.
  - Centralize all default variables ([BRAND], [PLATE_A_TITLE], [PLATE_B_TITLE], [STOCK_CODE], [BURN_ACCENT]), 4 analog emulsion burn palettes (Tungsten Amber #F59E0B, Halation Crimson #E11D48, Solar Copper #F97316, Rose Emulsion #FB7185), transition curve profiles ('ease-in-out', 'whip-snap', 'slow-melt', 'linear'), render modes ('composite', 'alpha-key'), halftone dot density presets ('fine', 'medium', 'bold'), and aspect ratios ('16:9', '9:16') in src/content.ts.
  - Build the deterministic 60fps HTML5 Canvas 2D renderer in src/engine/renderFilmBurnFx.ts exporting renderAt(ctx, width, height, tSeconds, config) and DURATION_SECONDS = 6.0 with ZERO Math.random() calls and ZERO WebGL dependencies (using a pure hash-seeded PRNG for subtle deterministic film grain and optical micro-dust), and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Use clean offscreen Canvas 2D buffers (cached per pixel dimension) to render Plate A (Midnight Noir #0B101B canvas with precision concentric optical lens circles, hairline crosshair grid, crisp editorial ivory serif + sans lockup) and Plate B (Warm Archival Ivory #F3ECE1 canvas with rich deep sepia-ink architectural prism rings and monumental serif + sans lockup), then composite Plate B over Plate A through a deterministic angled halftone dot-matrix reveal mask so Plate A and Plate B NEVER double-print over each other.
  - Render the organic 35mm amber-crimson light leak film burn as layered multi-lobe elliptical/radial optical flares with feathered warm tungsten cores (#FDE68A), saturated amber midtones (#F59E0B), and deep crimson halation (#E11D48) tracking the moving dissolve diagonal and film sprocket borders—strictly capping mid-frame luminance so both Plate A and Plate B typography stay >= 4.5:1 legible on every frame.
  - In Transparent Alpha-Key mode ('alpha-key'), clear the main canvas with transparent pixels (displayed over a subtle CSS dark transparency checkerboard on screen while keeping true alpha=0 pixels inside the canvas buffer!) and render ONLY the glowing amber-crimson film burn flares, procedural halftone dissolve wave matte, sprocket gate flashes, and subtle optical grain so exported 60fps WebM and 2x PNG files drop directly into NLE video editors with genuine alpha transparency.
  - Draw subtle 35mm film sprocket perforation rails along the outer left and right margins (inset cleanly inside the frame with subtle film-edge stamp [STOCK_CODE] and live tabular frame index FRM 144) plus deterministic subtle sprocket gate vertical micro-jitter (±1.8px damped impulse during peak burn sweeps, zero jitter on static holds) while keeping all plate typography safely padded inside the inner gate area on both 16:9 desktop and 9:16 mobile.
  - Build live parameter-synced code generators for Web (standalone HTML5 Canvas script using local/system font fallbacks with ZERO CDN URLs), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition using useCurrentFrame) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional film studio or editorial label (default: "SOLARIS FILM LAB"). Invented production lab or creative studio name shown in the top editorial corner telemetry (never a real film stock or studio brand).
- [PLATE_A_TITLE] — Scene A editorial plate headline (default: "NIGHT EDITION"). Concise 2-3 word headline rendered crisply on the deep midnight-indigo Scene A showcase plate.
- [PLATE_B_TITLE] — Scene B editorial plate headline (default: "GOLDEN HOUR"). Concise 2-3 word headline revealed crisply on the warm archival-ivory Scene B showcase plate.
- [STOCK_CODE] — 35mm film-gate edge stamp (default: "35MM · TUNGSTEN 400"). Short analog film edge notation along the sprocket rail (strictly NO calendar years or real film stock trademarks).
- [BURN_ACCENT] — Primary 35mm light-leak flare hex (default: "#F59E0B"). Warm amber, crimson, or copper core hue driving the organic 35mm light leak bloom and halftone seam glow.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/film-burn-halftone-transition-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/film-burn-halftone-transition-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/film-burn-halftone-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
