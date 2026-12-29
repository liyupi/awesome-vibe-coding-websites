## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) with a subtle specular radial aura behind the glass button.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# Specular Glass Action Button

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A single-page atomic UI component studio dedicated to one flagship interactive CTA button for [BRAND]. The studio centers a generously scaled optical glass action button above the fold on an atmospheric canvas, pairing cursor-tracking Fresnel rim refraction, fluid press depth, and idle/loading/success state morphing with four switchable material finishes, a minimal live prop bar, synthesized Web Audio tactile feedback, and a collapsible bottom React/Tailwind/shadcn TSX copy drawer.

- Audience: Frontend engineers, design engineers, and product designers looking for a tactile flagship CTA button they can tune live and copy cleanly into a React and Tailwind v4 codebase.
- Goal: Let visitors immediately feel the optical refraction, press weight, and async state transitions above the fold, compare four distinct surface finishes across three studio backdrops, fine-tune key props live, and copy clean zero-CDN shadcn-compatible TSX in one click.
- Tone: Precise, tactile, industrial-craft studio clarity — quiet confidence, zero marketing fluff, every micro-label purposeful.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @tailwindcss/vite (MIT), clsx (MIT), tailwind-merge (MIT), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with @vitejs/plugin-react and @tailwindcss/vite, base: './', and build: { sourcemap: false, minify: 'esbuild' } so dist/ is fully self-contained and relative-path safe.
  - Import '@fontsource-variable/space-grotesk', '@fontsource-variable/plus-jakarta-sans', and '@fontsource-variable/jetbrains-mono' inside src/main.tsx, and map --font-display, --font-sans, and --font-mono in src/index.css via Tailwind v4 @theme.
  - Build a clean modular multi-file architecture with at least 15 focused source files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/button.ts, src/lib/cn.ts, src/lib/materials.ts, src/lib/sound.ts, src/lib/code-generator.ts, src/hooks/usePointerOptics.ts, src/hooks/useButtonLifecycle.ts, src/hooks/useReducedMotion.ts, src/components/SpecularActionButton.tsx, src/components/StudioHeader.tsx, src/components/StudioStage.tsx, src/components/ControlDock.tsx, and src/components/CodeDrawer.tsx.
  - Centralize all default brand copy, button labels, material descriptions, and helper hints inside src/content.ts so swapping variables updates the entire studio and generated code strings automatically.
  - Implement optical Fresnel rim CSS custom properties (--pointer-x, --pointer-y, --rim-angle, --fresnel-strength) and keyframe animations (orbital spinner dash, checkmark stroke draw, micro-spark burst, caustic sweep) inside src/index.css with clean @media (prefers-reduced-motion: reduce) fallbacks.
  - Synthesize subtle tactile UI audio purely in src/lib/sound.ts using the browser Web Audio API (oscillator + short filtered noise burst for mechanical detent clicks, soft high-Q tick on hover/pill switch, and a soft dual-sine major-fifth chime on success). Initialize AudioContext lazily only on user gesture and honor the top-bar mute toggle.
  - Generate copyable TSX, Usage, and CSS token snippets dynamically in src/lib/code-generator.ts from the live state (material, size, label, fresnelIntensity, accent) without embedding any external CDN URLs or hardcoded brand text.

## Variables
- [BRAND] — Studio or product name shown in the minimal top bar (default: "Vetra Cloud"). Use an invented software, audio, hardware, or design-tool brand name.
- [CTA_LABEL] — Default idle button label (default: "Publish Release"). 2 to 3 crisp action words shown inside the flagship button.
- [LOADING_LABEL] — Label shown while the button is in its loading morph state (default: "Verifying Build"). Short present-participle progress phrase matching CTA_LABEL.
- [SUCCESS_LABEL] — Label shown when the button morphs into its confirmed state (default: "Release Live"). Short confirmation phrase paired with the animated SVG checkmark.
- [ACCENT_HEX] — Primary prism accent hex color used for Fresnel highlights and active controls (default: "#2563EB"). Saturated jewel or electric hex color that reads vibrantly on both light and dark canvases.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/specular-glass-action-button in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Stage `#080B14` — Primary dark studio canvas backdrop with deep indigo undertone
- Porcelain Studio `#F2F5FA` — Light studio backdrop surface with subtle architectural grid
- Electric Cobalt `#2563EB` — Primary specular Fresnel rim accent and active control highlight ([ACCENT_HEX])
- Prism Cyan `#06B6D4` — Secondary refraction caustic edge tint and liquid glass highlight
- Brushed Brass `#D4A64A` — Warm satin metallic gold fill and edge specular highlight for the Brushed Brass material
- Swiss Vermilion `#E11D48` — Crisp mechanical indicator dot accent on the Swiss Paper material
- Emerald Confirm `#10B981` — Success morph state confirmation halo, checkmark stroke, and copy feedback
- Ink Slate `#0F172A` — High-contrast primary typography on light surfaces and Swiss Paper finish

### Typography
- Display & Button Label: Space Grotesk Variable (OFL), weights 500/600/700
- Studio UI & Inspector Controls: Plus Jakarta Sans Variable (OFL), weights 400/500/600
- Code Drawer & Telemetry Readouts: JetBrains Mono Variable (OFL), weights 400/500

### Layout & motion
- Spacing: Generous single-viewport studio composition: 56px slim top header bar, centered flex-1 stage (min-height 460px on desktop, 320px on mobile) giving at least 110px breathing room on all sides of the flagship button, 16px gaps between floating control pills, and a compact collapsible bottom code drawer.
- Radius: Flagship button uses full optical capsule geometry (9999px) on Liquid Glass, Obsidian Glow, and Brushed Brass, shifting deliberately to crisp architectural 10px corners on Swiss Paper; studio control docks use 16px outer radius with 9999px inner pills.
- Motion: Pointer-tracked Fresnel rim light and subtle magnetic pull (max ±6px translation) smoothed via requestAnimationFrame spring interpolation (stiffness 0.18, damping 0.78) so motion glides like physical inertia.
- Motion: Weighted press detent compresses the button to scale(0.965) and translateY(2px) over 90ms cubic-bezier(0.2, 0, 0, 1), rebounding with a gentle spring overshoot on release.
- Motion: Smooth width-preserving state morph between idle, loading (orbital SVG arc + traveling perimeter shimmer), and success (drawn SVG checkmark path + 6 subtle radial burst ticks) over 340ms cubic-bezier(0.22, 1, 0.36, 1).
- Motion: Spring-gliding segmented active indicator pill across the 4 material buttons and 3 backdrop modes.
- Motion: Every animation honors prefers-reduced-motion: reduce by disabling magnetic drift, specular sweep, and spring bounce while retaining crisp focus rings and instant state transitions.
- Imagery: 100% precision code-drawn visuals: layered CSS specular masks, radial/conic Fresnel lighting gradients, procedural inline SVG brushed-metal grain filter, vector orbital progress ring, path-drawn checkmark, and Lucide UI icons. Zero external bitmap images.

## Pages & Sections
### [BRAND] — Specular Glass Action Button Studio (`index.html`)
1. **Minimal Studio Top Bar** — Left cluster: custom geometric SVG prism brand mark (18x18) linked to href="#", [BRAND] wordmark, subtle separator slash, and "Specular Action Button" label. Right cluster: 3-segment Studio Backdrop Switcher (`Light`, `Dark`, `Gradient` — defaults to `Gradient` so the Liquid Glass refraction pops dramatically on first paint), a Web Audio tactile sound toggle button (`Sound On` / `Muted` with Volume2/VolumeX Lucide icons, active after first gesture), and a compact `</> TSX` button that toggles the bottom code drawer.
   Layout: Sticky/top full-width transparent bar (max-width 1180px centered, height 56px, horizontal padding 20px on mobile and 32px on desktop). Uses flex justify-between items-center with compact pill clusters so it stays single-row on desktop and wraps gracefully without horizontal overflow at 390px.
   Motion: Backdrop switcher features a smooth gliding indicator capsule; sound button gives a crisp 0.94 press scale and subtle Web Audio tick when enabled.
2. **Hero Atomic Component Stage** — The singular centerpiece filling the primary above-the-fold canvas: one generously scaled `SpecularActionButton` rendered live at `LG` default scale (min-height 60px, horizontal padding 36px, crisp 17px Space Grotesk 600 typography). Includes a discreet live optical coordinate badge in the upper-right corner of the stage frame (`Fresnel 142° · 82%`) that updates softly as the pointer glides over the button, and a single muted 12px interaction cue beneath the button: "Glide across surface for Fresnel rim · Click to run idle → loading → success morph". Supports all four material finishes faithfully: (1) `Liquid Glass` — translucent multi-layered frosted glass with backdrop-blur, prismatic cyan/cobalt Fresnel rim, internal caustic diagonal sheen, and deep soft drop shadow; (2) `Obsidian Glow` — satin dark carbon capsule with anodized electric cobalt-to-cyan glowing edge halo and crisp light inner bevel; (3) `Swiss Paper` — tactile heavyweight cotton-white architectural button (`#FBFBF9`), sharp `#0F172A` 1.5px stroke, Swiss Vermilion `#E11D48` status dot, and hard mechanical 4px bottom offset shadow that physically depresses to 1px on press; (4) `Brushed Brass` — directional satin champagne-gold metallic gradient with subtle inline SVG hairline brushed texture, crisp bronze-ink typography, and sunlit specular sweep. Clicking runs a realistic async cycle: `[CTA_LABEL]` (idle) → `[LOADING_LABEL]` with spinning SVG progress arc (1.4s) → `[SUCCESS_LABEL]` with drawn SVG checkmark & radial vector sparkle burst (1.8s) → smooth return to idle.
   Layout: Centered stage container (max-width 960px, rounded-3xl framed studio arena with subtle dot-matrix texture and atmospheric ambient lighting tailored to the active backdrop: luminous cobalt/cyan/indigo prism aurora on Gradient, crisp architectural porcelain grid on Light, deep subtle radial spotlight on Dark). Generous vertical centering ensures the button and variant pills sit comfortably inside the initial 1440×900 desktop and 390×844 mobile viewports.
   Motion: Continuous RAF-smoothed pointer tracking updates CSS variables for Fresnel specular angle, internal caustic offset, and subtle ±6px magnetic attraction. Press depth scales to 0.965 with instant contact shadow tightening; state transitions smoothly cross-fade icons and adjust capsule width without layout jump.
3. **Material Variant Bar & Live Prop Inspector Strip** — Two sleek stacked floating rows directly beneath the stage centerpiece. Row 1 — Material Finish Pills: 4 tactile selector pills (`Liquid Glass`, `Obsidian Glow`, `Swiss Paper`, `Brushed Brass`), each paired with a tiny physical 12px circular swatch reflecting its finish. Row 2 — Compact Live Prop Controls (4 controls only): (1) `Size` segmented control (`SM` / `MD` / `LG` / `XL`), (2) `Label` inline text input prefilled with `[CTA_LABEL]` for live button copy editing, (3) `Fresnel` range slider (`0%`–`100%`, default `82%`) scaling rim luminance and magnetic strength live, and (4) `State` selector (`Auto` / `Idle` / `Loading` / `Success`) letting users either trigger the full interactive cycle on click or freeze any state for close visual inspection.
   Layout: Centered floating control dock (max-width 880px, frosted panel matching active studio backdrop). Material pills sit in a clean horizontal bar (2×2 grid on 390px mobile); the 4 prop controls arrange as a single balanced 4-column strip on desktop and a clean 2-column / stacked layout on 390px mobile with >= 44px touch targets.
   Motion: Switching materials updates the centerpiece button with a subtle optical flash pulse and Web Audio switch click; adjusting the Fresnel slider dynamically brightens or softens the live conic border light in real time.
4. **Collapsible Bottom Code & shadcn TSX Drawer** — A clean bottom-anchored drawer that starts collapsed as a sleek 52px trigger bar (`</> React · Tailwind v4 · shadcn TSX`, compact badges showing the active material & size, a primary one-click `Copy TSX` button with instant `Copied!` checkmark state, and an `Expand Code` toggle) so the component stage dominates above the fold. Expanding reveals a crisp syntax-highlighted code viewer with 3 tabs: (1) `SpecularActionButton.tsx` (complete drop-in TypeScript + Tailwind v4 + shadcn-style component using `cn()` and forwardRef), (2) `Usage.tsx` (minimal JSX snippet dynamically reflecting the user's currently chosen material, size, label, and fresnelIntensity), and (3) `tokens.css` (exact CSS keyframes and optical variables with zero external imports). Includes a quiet single-line studio colophon below (`[BRAND] · Built for tactile web craft`, using href="#" if linked, with zero calendar years).
   Layout: Centered container (max-width 960px, bottom margin 28px) using smooth CSS grid-rows (`0fr` to `1fr`) accordion expansion. Code pane has max-height 380px with clean custom scrollbars, line numbers, monospace typography (`JetBrains Mono Variable`), and mobile horizontal scroll confined strictly inside the code container so the page never overflows at 390px.
   Motion: Smooth 300ms cubic-bezier drawer height transition, chevron rotation, and tactile emerald copy-success morph on the Copy button.

## Assets
- font: Self-hosted via npm packages @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/plus-jakarta-sans (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1), imported in src/main.tsx. Never load remote font stylesheets.
- icon: Lucide icons via lucide-react (ISC) for UI chrome (Sun, Moon, Sparkles, Volume2, VolumeX, Code2, Copy, Check, ChevronDown, ArrowRight, RotateCcw, SlidersHorizontal). Custom inline SVG for the brand prism mark, orbital loading arc, animated checkmark stroke, and radial success ticks.
- image: No external raster images required. All optical glass caustics, studio dot-matrix grids, ambient aurora lighting, and brushed-brass micro-grain textures are generated purely in CSS and inline SVG filters. Record packages and self-hosted fonts in ASSETS.md.

## Don'ts
- Never include any external CDN URLs (such as cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, or fonts.gstatic.com) anywhere in HTML, CSS, TypeScript, comments, or even inside the copyable code snippet strings displayed in the code drawer.
- Never use href="./" on anchor tags; use href="#" for in-page brand or footer anchors and buttons for interactive actions.
- Never turn this studio into a multi-section marketing landing page, dashboard, or multi-component kitchen sink — keep exactly ONE flagship interactive component centered above the fold.
- Never ship external .mp3/.wav audio files; synthesize all tactile UI sound effects strictly via the Web Audio API after the first user gesture, with an immediately visible mute toggle.
- Never mention VibeFather anywhere inside the demo UI, studio chrome, or copyable code strings (outside the optional [CREDIT] footer line if retained).
- Never include calendar years, dates, real brand names, trademarks, proprietary UI kit source code, or recognizable commercial hardware silhouettes.
- Never ship source maps, backend code, external API calls, or unminified code in dist/; ensure zero console errors and zero horizontal overflow at both 1440×900 desktop and 390×844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/specular-glass-action-button · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
