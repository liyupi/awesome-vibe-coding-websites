# Parametric 2D Technical CAD Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex, genuine engineering Parametric 2D Technical CAD & Blueprint Drafting Workbench for [BRAND] preloaded with '[DRAWING_NAME]' ('[DRAWING_NO]', '[UNITS_LABEL]'). Framed in classic precision CAD charcoal (`#0F141B`) with crisp crosshair cursor, glowing emerald/amber OSNAP markers, cyan dimension chains, and an instant Swiss Paper Blueprint Light Mode toggle, it implements a real mathematical 2D CAD engine completely in TypeScript: (1) Full Drafting & Modify Toolset (`Select/Edit Grip`, `Line`, `Polyline`, `Circle`, `Arc`, `Rectangle`, `Polygon`, `Linear Dimension`, `Radial/Diameter Dimension`, `Offset`, `Mirror`, `Rotate`, `Array Circular`, `Delete/Trim`) with live draggable vertex grips on selected entities; (2) Real Magnetic OSNAP Engine detecting Endpoint (square), Midpoint (triangle), Center (circle), Quadrant (diamond), and Grid intersections with live coordinate tooltip (`X 124.50, Y 68.00 · Δ 42.00 ∠ 30°`) and Ortho (`F8`) / Polar angle lock; (3) Authentic Multi-Layer ISO 128 Drafting Manager (Structural Solid `0.35mm`, Hidden Dashed `0.18mm`, Centerline Dash-Dot `0.15mm`, Dimensions Cyan, Cross-Hatching, Laser/CNC Cut Red) with visibility, lock, color, and active-layer toggles; (4) Interactive Bottom CAD Command Prompt accepting real commands (`LINE`, `CIRCLE`, `RECT`, `OFFSET`, `ZOOM`, `GRID`, plus exact typed coordinates like `100,50` or `@40,0`!) with command history log; (5) 5 Richly Authored Engineering Blueprints (Planetary Gear Housing, CNC Servo Mounting Bracket, High-Pressure Flange Cross-Section, Architectural Spiral Staircase Plan, Precision Optical Lens Mount) complete with an authentic ISO Engineering Title Block (`DWG-408-REV.C`, Scale `1:1`, Material, Tolerance `±0.05mm`, Third-Angle Projection symbol) and real Geometry Telemetry (Selected Entity Length/Radius/Area, Total Cut Path mm, Bounding Envelope); and (6) Real Offline Exports including a genuinely valid **ASCII DXF R12 (`.dxf`)** exporter preserving layers, lines, circles, arcs, and polylines, plus standalone **Blueprint `.svg`**, **JSON drawing save/load**, and **`@media print` A3/A4 Title-Block Engineering Blueprint PDF**.

- Audience: Mechanical engineers, CNC & laser-cutting makers, industrial designers, architects, and CAD/CAM students.
- Goal: Deliver a shockingly authentic, genuinely usable browser 2D CAD drafting tool that outputs real DXF files and looks like precision drafting software on frame 1.
- Tone: Pure engineering drafting rigor: razor-sharp ISO lineweights, magnetic OSNAP clarity, crisp telemetry, zero decorative fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (cadTypes.ts, geometryMath.ts with distance/intersection/offset/mirror/rotate/circular-array/area calculations, osnap.ts computing magnetic Endpoint/Midpoint/Center/Quadrant/Grid snaps in screen-space tolerance, commandParser.ts parsing CAD commands and absolute/relative coordinates, dxfExporter.ts emitting genuine valid ASCII DXF R12 `ENTITIES`/`TABLES` sections), src/presets/ (blueprints.ts with 5 authentic densely-detailed precision mechanical & architectural drawings with real centerlines, bolt circles, fillets, and dimensions), src/store/ (cadStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, ToolRail.tsx, CadViewport.tsx, LayerInspector.tsx, CommandLine.tsx, TitleBlockOverlay.tsx), and src/exporters/ (exportCad.ts).
  - In CadViewport.tsx, render crisp high-DPI Canvas2D or SVG vector geometry with pan (middle-drag or Space+drag), wheel zoom-to-cursor, dynamic major/minor grid, real crosshair reticle, color-coded OSNAP markers, live rubber-band drafting preview with floating distance/angle pills, draggable vertex edit grips, and an authentic toggleable ISO Engineering Title Block in the bottom-right sheet corner.
  - Ensure ALL 5 preloaded engineering drawings look like genuine machined/architectural blueprints on first load (complete bolt-hole circles, pitch circles, cross-section hatching, crisp cyan dimension arrows with mm tolerances, zero overlapping labels!).
  - Implement full offline exports: genuine valid `.dxf` ASCII R12 file download, standalone dimensioned `.svg`, JSON project save/load, and clean `@media print` Engineering Blueprint PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 drawings, drafting new Line/Circle/Dimension entities, Layer visibility toggles, Light/Dark blueprint theme, Command Line input, and DXF/SVG export with zero console errors.

## Variables
- [BRAND] — CAD platform name (default: "DraftCore CAD"). Invented engineering CAD software name
- [DRAWING_NAME] — Default blueprint title (default: "Planetary Gear Housing"). Initial loaded technical CAD drawing
- [DRAWING_NO] — Engineering drawing code (default: "DWG-408-REV.C"). Title-block drawing identifier
- [UNITS_LABEL] — Standard & units label (default: "mm · ISO 128"). Blueprint unit & drafting standard badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/parametric-2d-technical-cad-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/parametric-2d-technical-cad-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/parametric-2d-technical-cad-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
