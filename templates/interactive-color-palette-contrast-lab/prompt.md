# Interactive Color Palette Contrast Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile Swiss-precision design-system color & WCAG accessibility workstation featuring real mathematical OKLCH 11-step ramp generation, a live NxN WCAG 2.1 contrast matrix, real-time Color Vision Deficiency (CVD) simulation, live UI component previews, localStorage palette saves, and one-click CSS / Tailwind / JSON token export.

- Audience: Design engineers, product designers, and frontend teams building accessible design systems and verified UI color tokens.
- Goal: Provide an ultra-responsive, genuinely mathematical color & contrast workbench that opens immediately usable above the fold.
- Tone: Swiss editorial technical precision—clean monochrome chrome letting the user's live color scale command 100% visual focus.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Color lab name (default: "ChromaGrid"). Invented design-system color tool name
- [DEFAULT_PALETTE_NAME] — Starter ramp name (default: "Studio Indigo"). Label of the initial generated 50-950 scale
- [DEFAULT_HUE] — Initial OKLCH hue (0-360) (default: "264"). Default hue angle for the 11-step ramp
- [SPECIMEN_PRODUCT] — Preview component brand (default: "Fieldnote UI"). Fictional product name shown inside live UI preview cards
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-color-palette-contrast-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- swiss-paper `#FAFAFA` — Neutral gallery canvas preventing color cast
- panel-white `#FFFFFF` — Crisp hairline-bordered studio cards
- ink-black `#0A0A0C` — Primary headings, monospace ratios, and borders
- neutral-hairline `#E4E4E7` — 1px grid lines and matrix separators
- pass-emerald `#059669` — WCAG AAA / AA passing status pills
- fail-rose `#E11D48` — Sub-threshold WCAG Fail warning badge

### Typography
- Studio title & section headers: Space Grotesk (OFL), weights 500/600/700
- Controls & UI specimen body copy: Inter (OFL), weights 400/500/600
- Hex codes, OKLCH coordinates, WCAG ratios & code export: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Crisp Swiss 8px grid, compact top toolbar so the 11-step swatch bar, OKLCH sliders, and WCAG matrix sit immediately visible above the fold on 1440x900 desktop and stack cleanly on 390x844 mobile.
- Radius: 4px on matrix cells and code blocks, 8px on controls and studio cards.
- Motion: Real-time 60fps swatch & contrast matrix updates as Hue, Chroma, and Curve sliders drag
- Motion: Crisp copy-to-clipboard confirmation checkmark on every swatch and export snippet
- Imagery: Pure code-driven color science visuals: interactive 11-step OKLCH lightness/chroma SVG curve graph, NxN WCAG ratio matrix, CVD matrix-simulated UI component showcase. Zero external images.

## Pages & Sections
### ChromaGrid — Interactive OKLCH Color Palette & WCAG Contrast Lab (`index.html`)
1. **Compact Swiss Studio Header & CVD Mode Bar** — [BRAND] wordmark, 5 curated instant starter presets ([DEFAULT_PALETTE_NAME], Forest Sage, Vermilion Ink, Amber Terracotta, Slate Cobalt), real-time Color Vision Deficiency segmented toggle (Normal / Protanopia / Deuteranopia / Tritanopia / Mono), Save Palette button (localStorage), and primary 'Export Tokens' jump/modal trigger.
   Layout: Crisp 60px top bar with 1px bottom hairline and responsive wrap on mobile.
2. **Live 11-Step OKLCH Ramp Strip & Curve Sliders** — Full-width interactive 11-swatch strip (steps 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950) showing live HEX, OKLCH `L C H` readout, white/black WCAG ratio pill, and click-to-copy HEX. Directly beneath: tactile range sliders for Base Hue (0-360°, starting at [DEFAULT_HUE]), Peak Chroma (0.00-0.30), Lightness Contrast Spread, and Warm/Cool Hue Shift, paired with a live SVG Lightness-Chroma distribution curve.
   Layout: Full-width swatch bar above a 7/5 split of tactile sliders and live SVG perceptual curve graph.
3. **Interactive NxN WCAG 2.1 Contrast Matrix & Pair Inspector** — Complete interactive contrast grid testing all key steps (White, 50, 100, 200, 400, 500, 600, 700, 800, 900, 950, Black) as foreground against background using true W3C relative luminance math `(L1 + 0.05) / (L2 + 0.05)`. Filter toggle ('Show All' vs 'Passing AA >= 4.5' vs 'Passing AAA >= 7.0'). Clicking any cell pins it to the side Pair Inspector showing Normal 16px, Bold 18px, and UI Border 3:1 pass/fail indicators and live text preview.
   Layout: 8/4 split on desktop (Matrix left with horizontal scroll safety + Live Pair Inspector right).
4. **Live UI Component Specimen & Token Code Exporter** — Two-column practical wrap-up: Left shows live [SPECIMEN_PRODUCT] UI components (Primary/Secondary/Ghost Buttons, Status Alert Banner, Mini Pricing/Stat Card, Input Field) styled dynamically with the active 50-950 scale and affected live by the active CVD simulator. Right provides syntax-clean code tabs (`CSS Variables`, `Tailwind Config`, `Design Tokens JSON`) with one-click Copy and `.css`/`.json` file download + Saved Palettes list in localStorage.
   Layout: Balanced 2-column grid separated cleanly above a minimal single-line footer (zero calendar years).

## Assets
- font: Self-host @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Eye, Copy, Check, Download, Sliders, ShieldCheck, Bookmark, and RotateCcw

## Don'ts
- Do not reference real color or design-tool brands (no Coolors, Radix Colors, Tailwind UI, Figma, Adobe Color, Pantone).
- Do not fake WCAG contrast numbers or CVD simulation—implement accurate pure TypeScript OKLCH->sRGB conversion (gamut-clamped cleanly), W3C relative luminance formula, and Brettel/Viénot RGB matrix transforms for CVD.
- Do not show specific calendar years anywhere in the UI or footer.
- Do not load external fonts or CDN dependencies.
- Do not let the NxN matrix cause page-level horizontal overflow on 390x844 mobile—contain matrix scrolling inside its own card container.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-color-palette-contrast-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
