# SVG Vector Icon Editor Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision dark-graphite browser SVG Vector & Geometric Icon Editor for [BRAND] (default document '[DOC_NAME]', '[GRID_SIZE]'). Engineered with the calm instrument clarity of a Swiss drafting tool (deep carbon charcoal, crisp hairline dividers, electric cyan vector selection handles, clean coral Bézier tangent handles), it gives users real vector editing directly in the browser: pan/zoom artboard (25%–1600%) with pixel grid, keyline guides (circle/square/vertical/horizontal icon keylines), and pixel rulers; Select/Move/Resize/Rotate bounding box; Node/Pen tool for dragging Bézier path anchor points and cubic control handles; parametric shape creation (Rect, Ellipse, Polygon, Star, Line, Free Path); alignment & boolean visual preview; full Layers tree (reorder, rename, lock, hide, duplicate, delete); rich Properties Inspector (X/Y/W/H/Rotation, solid & linear gradient fills, stroke width/cap/join/dash, corner radius, opacity); 50-step Undo/Redo + keyboard shortcuts (V, P, R, O, L, G, ⌘Z); 6 curated editable vector starter documents; live Multi-Size Optical Preview (16px/24px/48px/128px on Light & Dark chips); and true offline export (clean optimized `.svg` download + live code inspector, React `.tsx` icon component copy, 1x/2x/4x `.png` canvas export, and JSON project persistence).

- Audience: Icon designers, brand designers, frontend engineers, design-system maintainers, and indie SaaS founders.
- Goal: Deliver a genuinely usable, tactile precision vector studio where every single click, handle drag, layer toggle, and export actually works cleanly offline.
- Tone: Razor-sharp geometric instrument, dark-room drafting precision, crisp mono geometry metrics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a pure TypeScript vector scene-graph & command-history engine (src/engine/vectorModel.ts) supporting Rect, Ellipse, Polygon, Star, Line, and Cubic Bézier Path nodes, full SVG serialization/minification, React TSX generator, snap-to-grid math, alignment/distribute ops, and 50-step immutable Undo/Redo with localStorage persistence.
  - Pre-load 6 crisp, multi-layer editable vector documents in src/content.ts: (1) Prism Aperture Mark (default on load, vibrant geometric layered emblem), (2) Isometric Cube Badge, (3) Botanical Compass Emblem, (4) Precision Camera Shutter Icon, (5) Modular Wave Monogram, (6) 24px Navigation Glyph.
  - Render the interactive SVG artboard with pixel rulers, zoom/pan (wheel + Space-drag + toolbar zoom), toggleable Icon Keyline overlay (circle/square/rect safe areas), crisp cyan transform bounding box with 8 resize + rotate handles, and live Bézier anchor/handle editing when switching to Node mode or double-clicking a path.
  - Implement true offline exports: live clean SVG code drawer with Copy/Download `.svg`, Copy React `.tsx` component, and offscreen Canvas rasterizer exporting crisp 1x/2x/4x transparent `.png` files.
  - Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Vector editor brand name (default: "Vectra"). Invented vector studio name
- [DOC_NAME] — Default artwork title (default: "Prism Aperture Mark"). Initial pre-loaded geometric artwork name
- [GRID_SIZE] — Default artboard grid label (default: "64×64 Vector Grid"). Coordinate system caption
- [ACCENT_NAME] — Vector handle color label (default: "Electric Cyan"). Selection chrome accent description
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/svg-vector-icon-editor-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/svg-vector-icon-editor-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/svg-vector-icon-editor-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
