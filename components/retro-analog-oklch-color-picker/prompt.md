# Retro Analog OKLCH Color Picker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform warm archival linen solid canvas (#F4EFE6) with zero permanent headers, navbars, marketing copy, sidebars, or footers. Presents one tactile retro print-studio OKLCH color studio card opening alive on [DEFAULT_SWATCH_NAME] (L=[DEFAULT_L], C=[DEFAULT_C], H=[DEFAULT_H]deg). Combines a live 2D OKLCH Lightness x Chroma chromatic picker canvas (with subtle etched sRGB gamut contour and precision crosshair), three analog graduated Lightness/Chroma/Hue sliders with calibrated mechanical notch ticks and live computed rails, a specimen header with real-time WCAG 2.1 AA/AAA contrast ratio pills, a perceptual OKLCH harmony swatch strip switching cleanly between Analogous, Triad, and Complementary modes, and a 1-click HEX / OKLCH / Tailwind token copy bar with subtle user-gesture Web Audio mechanical notch clicks. Mute toggle, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer sit inside a bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Design engineers, UI/UX designers, frontend developers, and design-system maintainers seeking a tactile, perceptually accurate OKLCH color picker component.
- Goal: Spotlight one museum-grade retro analog OKLCH color picker studio card on a warm archival linen stage at realistic reusable UI proportions, blending print-shop craft with mathematically accurate OKLCH gamut mapping, live WCAG contrast telemetry, harmony palettes, and instant token copying.
- Tone: Retro print-studio warmth, archival linen tactility, mechanical precision, and crisp typographic clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import self-hosted @fontsource/fraunces (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external CDN links.
  - Organize cleanly into modular files: src/content.ts, src/lib/oklchMath.ts, src/lib/wcag.ts, src/lib/tactileAudio.ts, src/lib/codeExport.ts, src/hooks/useReducedMotion.ts, src/components/ChromaticCanvas2D.tsx, src/components/AnalogGraduatedSlider.tsx, src/components/HarmonyStrip.tsx, src/components/TokenCopyBar.tsx, src/components/RetroOklchPicker.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Pin the outer bottom-right floating corner chrome container (holding Sound mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Implement exact Björn Ottosson OKLCH -> Oklab -> linear sRGB -> gamma sRGB math in src/lib/oklchMath.ts with zero external color libraries: include gamut-checking (isInSrgb), smooth binary-search chroma clamping for out-of-gamut sRGB display/HEX conversion (while preserving exact user OKLCH coordinates), HEX formatting, CSS oklch(L C H) formatting, Tailwind arbitrary class formatting (bg-[oklch(0.62_0.19_32)]), and perceptual harmony generators (Analogous: -30/-15/0/+15/+30 deg, Triad: 0/+120/+240 deg + tonal neutral, Complementary: 0/+180 deg + tint/shade pair).
  - Implement exact WCAG 2.1 relative luminance and contrast ratio calculations in src/lib/wcag.ts comparing the active clamped sRGB color against Archival Paper (#FAF6EE) and Espresso Ink (#1F1A17), computing live ratio strings (e.g. '4.62:1') and pass tiers (AAA >= 7.0, AA >= 4.5, AA Lg >= 3.0, Fail < 3.0).
  - Render ChromaticCanvas2D.tsx on a HiDPI HTML5 Canvas plotting Chroma (0..0.37 left-to-right) against Lightness (1.0..0.0 top-to-bottom) for the active Hue, overlaying a delicate etched dashed sRGB gamut boundary curve (toggleable in Controls) and a precision crosshair reticle supporting pointer capture drag, click-to-jump, and arrow-key fine stepping.
  - Implement user-gesture-gated Web Audio synthesis in src/lib/tactileAudio.ts (zero external audio files): synthesize a soft crisp 10ms vintage mechanical ruler notch tick (1.4 kHz damped woody transient) when dragging sliders across calibrated ticks, a warm 16ms detent click when picking harmony swatches or switching harmony modes, and a crisp double-tap shutter click when copying HEX/OKLCH/Tailwind tokens, all honoring the mute toggle inside data-vf-stage-chrome.
  - Keep src/components/RetroOklchPicker.tsx, ChromaticCanvas2D.tsx, AnalogGraduatedSlider.tsx, HarmonyStrip.tsx, TokenCopyBar.tsx, oklchMath.ts, wcag.ts, and tactileAudio.ts cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, self-contained, zero-CDN shadcn/Tailwind + React TypeScript snippet (RetroOklchColorPicker.tsx) with 1-click copy.

## Variables
- [BRAND] — Fictional archival print studio engraved on the instrument header (default: "Alder Press"). Short invented print-shop or foundry name shown subtly in the upper-left corner of the studio card.
- [DEFAULT_SWATCH_NAME] — Poetic ink specimen label for the initial OKLCH color (default: "Vermilion Press"). Short 2-word archival ink name matching the starter L/C/H coordinates.
- [DEFAULT_L] — Initial OKLCH Lightness (0.00 to 1.00) (default: "0.62"). Mid-tone lightness so the swatch opens vibrant with crisp WCAG contrast telemetry.
- [DEFAULT_C] — Initial OKLCH Chroma (0.000 to 0.370) (default: "0.190"). Rich print-ink chroma within or near the sRGB boundary.
- [DEFAULT_H] — Initial OKLCH Hue angle (0 to 360 degrees) (default: "32"). Hue degree (e.g. 32 for warm terracotta-vermilion, 248 for Prussian blue).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/retro-analog-oklch-color-picker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/retro-analog-oklch-color-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/retro-analog-oklch-color-picker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
