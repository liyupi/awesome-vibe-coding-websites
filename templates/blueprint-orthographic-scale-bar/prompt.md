# Blueprint Orthographic Scale Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure cyanotype Prussian blue solid canvas (#0A2540) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE crisp 1px chalk-white architectural drafting scale-bar & live caliper measurement widget framed cleanly inside a technical blueprint plate. Features selectable orthographic scale ratio pills ('1:20', '1:50', '1:100', '1:250'), a Metric/Imperial ('mm / ft') primary unit toggle, an original 1px vector architectural pavilion floorplan over a calibrated grid contained strictly inside the plate, an interactive pointer-draggable white vertical caliper cursor sliding smoothly across the floorplan and graduated scale ruler to update live dual-unit tabular span dimensions (opening directly at '4,200 mm · 13.78 ft' at default 1:50 scale), plus quick landmark snap buttons ('Entry Bay', 'Gallery Span', 'Full Axis') and crisp mechanical drafting click Web Audio. Mute toggle, Controls popover (Grid Snap Increment, Show Structural Dimensions overlay toggle, Blueprint Grid Contrast, Reset Caliper), and copyable shadcn/Tailwind + React TypeScript Code drawer sit inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Architectural studios, CAD/BIM web tool developers, engineering teams, and design engineers building authentic blueprint measurement controls and technical scale rulers in React and Tailwind CSS.
- Goal: Present one unmistakable cyanotype Prussian blue architectural drafting scale-bar & live caliper widget centered on a pure #0A2540 stage where crisp 1px chalk hairlines, smooth pointer caliper dragging, exact mm/ft math across 4 orthographic ratios, and tactile drafting click feedback feel like a master architectural drafting instrument.
- Tone: Cyanotype Prussian blue precision, crisp 1px chalk drafting clarity, orthographic engineering discipline, and tactile mechanical accuracy.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/blueprint.ts, src/lib/scaleMath.ts, src/lib/draftingAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/FloorplanViewportSvg.tsx, src/components/ScaleRulerBar.tsx, src/components/BlueprintScaleWidget.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding Mute toggle, Controls popover trigger, and Code drawer trigger) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so card thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - CRITICAL: Keep the outer 100dvh studio viewport strictly pure uniform solid #0A2540! Do NOT draw full-viewport background grid lines or ambient corner gradients outside the centered blueprint drafting plate — keep all 1px cyanotype coordinate grid lines and drafting marks strictly INSIDE the centered framed widget (`overflow-hidden`) so the outer stage perimeter stays 100% uniform #0A2540.
  - Implement strict architectural scale math in src/lib/scaleMath.ts: define the drafting track physical paper length as 160 mm across the interactive rail (`t` in `[0, 1]`). For each selectable orthographic ratio (`1:20` => max 3,200 mm, `1:50` => max 8,000 mm, `1:100` => max 16,000 mm, `1:250` => max 40,000 mm), compute `realMm = Math.round(t * 160 * ratioDenom / snapStep) * snapStep` and `realFt = realMm / 304.8`. Set the initial resting state to ratio `1:50` and cursor position `t = 0.525` so on initial load the live caliper readout displays EXACTLY `4,200 mm · 13.78 ft` (4200 / 304.8 = 13.7795 -> `13.78 ft`)! Also compute paper scale length (`84.0 mm on sheet`) and imperial feet-and-inches (`13' 9.4"`) cleanly with zero floating-point jitter.
  - Build src/components/FloorplanViewportSvg.tsx as a crisp 1px white drafting architectural studio floorplan (fictional single-level modernist gallery pavilion: double-line load-bearing walls with fine 45-degree hatch fill, 3 structural column bays A/B/C/D with circled grid bubbles, quarter-circle architectural door swing arc, recessed north-arrow & datum origin crosshairs, and a crisp horizontal cyan-white double-headed dimension line spanning from the `0.00` datum axis on the left straight to the live draggable white vertical caliper crosshair!).
  - Build smooth Pointer Events caliper dragging (`pointerdown` + `setPointerCapture` + `pointermove`, plus click-anywhere-on-grid/ruler jump and full `role='slider'` keyboard Left/Right/Shift+Arrow fine stepping) on both the floorplan viewport and the subdivided alternating black/white (cyan/white) orthographic graphical scale bar underneath (`ScaleRulerBar.tsx`). Include a crisp glowing white caliper thumb handle with diamond reticle + live floating tabular span badge (`4,200 mm · 13.78 ft`).
  - Build src/lib/draftingAudio.ts strictly with pure Web Audio API (zero external audio files, gesture-gated on first user gesture): synthesize crisp mechanical vernier caliper & brass drafting-compass ticks (short filtered noise + high-Q 2400Hz metallic click transient, 18ms) as the caliper crosses major ruler graduations (throttled cleanly), a deeper detent snap on orthographic ratio changes (`1:20`..`1:250`), and a sharp double-tick on Metric/Imperial toggle, fully silenced when muted.
  - Keep BlueprintScaleWidget.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a clean, copy-ready standalone shadcn/Tailwind + React TypeScript snippet with 1-click Copy TSX.

## Variables
- [BRAND] — Fictional Architectural Practice Name (default: "Vektor Drafting Studio"). Invented architectural firm name shown in the document title, title-block stamp, and exported TSX header.
- [SHEET_TITLE] — Drafting Plate Heading (default: "PAVILION PLAN · ORTHOGRAPHIC"). Compact technical blueprint drawing label displayed at the top-left of the drafting plate.
- [SHEET_CODE] — Drawing Index Stamp (default: "SHEET A-104 · GRID 01"). Architectural sheet index stamp in monospace caps (zero calendar years).
- [DATUM_LABEL] — Live Span Readout Eyebrow (default: "MEASURED SPAN"). Short uppercase drafting label paired with the live caliper dimension readout.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/blueprint-orthographic-scale-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Cyanotype Prussian Blue `#0A2540` — Uniform 100dvh pure solid blueprint studio stage canvas
- Deep Drafting Plate `#0D2E50` — Framed architectural blueprint widget interior plate surface
- Recessed Grid Well `#081E35` — Floorplan drawing viewport and scale bar recessed track
- Chalk Drafting White `#F0F7FF` — 1px architectural walls, draggable white caliper cursor, primary tabular dimensions (>12.5:1 contrast)
- Cyanotype Line Mist `#9CC2E5` — Secondary scale graduations, grid bubble labels, and subtle inactive ratio pills (>6.8:1 contrast)
- Blueprint Hairline Grid `#1E4B78` — 1px interior orthographic coordinate subdivisions strictly inside the drafting plate
- Drafting Mint Cyan `#5EEAD4` — Active caliper span highlight line, active ratio indicator dot, and live snap marker
- Caliper Amber Callout `#FBBF24` — Optional datum origin tick and precision zero-axis crosshairs

### Typography
- Drafting plate title & primary span numbers: Space Grotesk (OFL), weights 500/600/700
- Unit toggle, quick bay labels & controls UI: IBM Plex Sans (OFL), weights 400/500/600
- Orthographic ratios (1:20-1:250), tabular mm/ft dimensions, grid bubbles & TSX code: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100dvh centered flexbox studio stage presenting ONE crisp rectangular architectural blueprint scale-bar & floorplan caliper plate over generous #0A2540 cyanotype Prussian blue breathing room. Desktop widget width clamp(600px, 56vw, 760px) with 22px internal drafting margin, double-hairline architectural outer border with corner crop marks, 220px tall precision floorplan viewport, 68px graduated graphical scale ruler bar directly below, and compact bottom bay-snap/telemetry footer. Mobile 390x844 scales smoothly to calc(100vw - 24px) with crisp responsive header wrapping, touch-friendly 44px caliper grip, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Radius: 2px razor-crisp architectural drafting plate corners with precision corner crop hairlines; 2px orthographic ratio & unit toggle cells; 9999px bottom-right corner chrome capsule.
- Motion: Live caliper slide: zero-latency 60fps pointer tracking across both the floorplan canvas and scale ruler with smooth animated span extension arrow and crisp tabular dimension updates.
- Motion: Scale ratio recalibration: 260ms cubic-bezier(0.22, 1, 0.36, 1) graduation bar tick interpolation and highlight pulse when switching between 1:20, 1:50, 1:100, and 1:250.
- Motion: Quick landmark snap glide: clicking structural bay buttons ('Entry Bay', 'Gallery Span', 'Full Axis') glides the caliper cursor cleanly to exact architectural gridlines over 280ms.
- Motion: Reduced-motion compliance: under prefers-reduced-motion: reduce, caliper snaps and ratio ticks update instantaneously with full crisp legibility.
- Imagery: 100% pure inline SVG 1px orthographic pavilion floorplan, architectural door swings, column grid bubbles, graduated graphical scale bar, drafting dimension arrows, and Lucide vector icons — zero external images or CDN links.

## Pages & Sections
### [BRAND] — Blueprint Orthographic Scale Bar (`index.html`)
1. **Cyanotype Prussian Blue Studio Stage** — Full-viewport uniform solid cyanotype Prussian blue canvas (#0A2540) with zero permanent navbar, zero marketing hero copy, zero sidebar, zero footer, and zero VibeFather credit text. Centers the singular Blueprint Orthographic Scale Bar plate with generous solid Prussian blue margins.
   Layout: min-h-[100dvh] w-full bg-[#0A2540] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.
   Motion: Static uniform solid #0A2540 cyanotype perimeter with zero full-screen background grids or edge gradients.
2. **Drafting Header, Orthographic Ratios & Unit Toggle** — Crisp 1px bottom-ruled drafting title strip inside the framed blueprint plate pairing '[SHEET_TITLE]' and '[BRAND] · [SHEET_CODE]' on the left with the 4 segmented orthographic ratio buttons ('1:20', '1:50' default active, '1:100', '1:250') and the Metric/Imperial ('mm / ft') toggle on the right. Directly adjacent sits the high-contrast live primary span readout displaying '[DATUM_LABEL]' and tabular '4,200 mm · 13.78 ft' (swapping primary emphasis between mm and ft when toggled).
   Layout: flex flex-col gap-3 pb-4 border-b border-[#F0F7FF]/20.
   Motion: 180ms crisp high-contrast chalk inversion on active ratio and unit switch.
3. **Interactive Architectural Floorplan & White Caliper Viewport** — Framed 1px technical blueprint drawing well (`bg-[#081E35]`, strictly `overflow-hidden`) containing a calibrated orthographic grid and crisp 1px white architectural pavilion plan (load-bearing hatched walls, structural grid columns A–D with circled datum markers, quarter-circle entry door swing, curtain-wall glazing mullions, and scale datum origin line at X=0). A bright white vertical caliper measurement cursor spans the full viewport height with a draggable diamond-reticle grip and a live horizontal mint-cyan dimension arrow measuring from the origin datum to the cursor, updating real-time span dimensions seamlessly as dragged.
   Layout: relative my-4 h-[210px] sm:h-[228px] w-full border border-[#F0F7FF]/28 bg-[#081E35] overflow-hidden select-none touch-none cursor-ew-resize.
   Motion: 60fps direct 1:1 pointer drag tracking, subtle snap-tick visual pulse on gridline crossings, and smooth dimension arrow elongation.
4. **Graduated Orthographic Scale Bar & Quick Bay Snaps** — Classic alternating architectural graphical scale bar directly synchronized beneath the floorplan rail showing fine sub-divisions on the left leading unit and major metric or imperial divisions across the bar (`0`, `1m`, `2m`, `4m`, `6m`, `8m` at 1:50, updating dynamically per ratio and unit), with a synchronized white caliper notch indicator sliding along the scale bar top edge. Beneath the scale bar sits a compact drafting footer displaying paper length (`84.0 mm on sheet`) and 3 clickable quick-snap bay presets ('Entry Bay', 'Gallery Span', 'Full Axis').
   Layout: flex flex-col gap-3 pt-1.
   Motion: 260ms smooth graduation transition on scale ratio switch and 280ms glide on quick-bay preset click.
5. **Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome)** — Pinned strictly to fixed bottom-4 right-4 (16px inset) inside an outer fixed wrapper carrying the exact HTML attribute data-vf-stage-chrome. Collapsed by default as ONE sleek Prussian-slate capsule pill (height 38px, border-[#F0F7FF]/25, bg-[#0D2E50]/95 backdrop-blur-md) containing three triggers: Audio Mute/Unmute (Volume2/VolumeX), 'Controls' (SlidersHorizontal), and 'Code' (Code2). Clicking 'Controls' opens a crisp blueprint popover allowing toggling Fine Snap Increment (50mm / 100mm / Free), toggling Structural Grid Bubbles visibility, toggling Imperial Feet-Inches breakdown, and Resetting to 4,200 mm. Clicking 'Code' slides open a right-edge drawer displaying a clean, copyable shadcn/Tailwind + React TypeScript snippet (BlueprintScaleWidget.tsx) with 1-click Copy TSX.
   Layout: Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.
   Motion: 180ms popover reveal and 240ms Code drawer slide-over; Escape and outside-click dismiss.

## Assets
- icon: lucide-react (ISC license) installed via npm for scale controls, mute, and code drawer (Ruler, MoveHorizontal, Volume2, VolumeX, SlidersHorizontal, RotateCcw, Code2, Copy, Check, X).
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), and @fontsource/ibm-plex-mono (OFL-1.1) imported in src/main.tsx; zero external font requests.

## Don'ts
- Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Do NOT render any permanent top navbar, CAD application shell, marketing hero copy, sidebar, or page footer outside the centered Blueprint Orthographic Scale Bar plate.
- Do NOT draw full-viewport grid lines or ambient corner vignettes on the outer 100dvh canvas; keep the outer viewport strictly uniform solid #0A2540 and confine all grid lines inside the framed drafting plate.
- Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the drafting plate or sheet stamp.
- Do NOT use real CAD software trademarks (no AutoCAD, Revit, Rhino, SketchUp, ArchiCAD) or copyrighted architectural plans.
- Do NOT load external images, audio files, or CDN fonts; build all floorplan vectors in inline SVG and mechanical clicks via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Do NOT ship broken unit math: verify 4,200 mm equals 13.78 ft (mm / 304.8) across all ratios and zero horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Do NOT import demo chrome inside BlueprintScaleWidget.tsx or the exported Copy TSX snippet.

---
— Prompt by VibeFather · https://vibefather.ai/t/blueprint-orthographic-scale-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
