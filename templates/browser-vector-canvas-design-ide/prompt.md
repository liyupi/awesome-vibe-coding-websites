# Browser Vector Canvas Design IDE

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a rock-solid, commercial-grade **Zero-Backend Browser Infinite-Canvas Vector & UI Design IDE** ('[APP_NAME]') pre-loaded with active design file '[PROJECT_FILE]' featuring hero artboard '[ARTBOARD_HERO]' and primary accent token '[PRIMARY_TOKEN]'. Palette nails pro dark vector-editor ergonomics (`#1E1E22` infinite canvas slate, `#26262B` chrome panels, `#34343B` crisp 1px borders, `#F3F4F6` sharp UI ink, `#0D99FF` vector selection bounding-box & active tool blue, `#FF4D6D` smart spacing redline guides). Architect 24+ modular TypeScript files: (1) **Pre-Loaded Rich Multi-Artboard Composition** — opens straight onto a gorgeous, editable 2-artboard design file (`Desktop Hero 720x460` + `Mobile Companion 280x460` + `Component Swatch Strip`) with one hero card pre-selected showing crisp `#0D99FF` corner resize handles and dimension badge (`320 × 180`), so the desktop first screen looks 100% like a real commercial design IDE; (2) **True Infinite Pan/Zoom SVG Canvas & Full Toolset** — `Select/Move (V)`, `Frame (F)`, `Rectangle (R)`, `Ellipse (O)`, `Pen Bezier (P)`, `Text (T)`, `Hand Pan (H)`, wheel zoom / `+` `-` / `Fit` controls, real drag-to-move, 8-handle corner resize, snap-to-grid + smart redline alignment guides, `⌘Z / ⌘⇧Z` Undo/Redo stack, `Delete`, `Duplicate (⌘D)`, and live canvas editing; (3) **Left Layers & Live Design Tokens Rail (248px)** — switch between hierarchical `Layers` tree (select, rename, toggle visibility/lock, reorder) and `Tokens` (edit `Primary Accent`, `Surface`, `Card Radius`, `Spacing` tokens and watch every bound artboard element update live across the canvas!); (4) **Right Properties & Dev-Mode Code Inspector (272px)** — `Design` tab (X, Y, W, H, Rotation, Fill color/token picker, Stroke, Corner Radius, Opacity, Shadow, Typography, Auto-Layout direction/gap/padding) + `Dev Code` tab (live clean `SVG`, `Tailwind React JSX`, and `CSS` output for the selected layer or entire artboard with 1-click Copy & `.svg` file download) + `Prototype Play` modal previewing interactive screen transitions!

- Audience: Product designers, design engineers, frontend developers, and SaaS teams evaluating browser-native creative engineering.
- Goal: Deliver an unmistakably authentic, genuinely editable browser vector IDE that feels like a native desktop design tool on the first click.
- Tone: Pro dark CAD/UI-editor craftsmanship: pixel-crisp 1px hairlines, `#0D99FF` vector handles, zero visual bloat, and silky 60fps canvas manipulation.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/store/ (canvasStore.ts immutable state with 40-step undo/redo history, defaultProject.ts rich pre-loaded 2-artboard + component swatch scene, tokenBindings.ts reactive design token resolver), src/canvas/ (InfiniteCanvas.tsx pan/zoom/marquee/drag/8-handle resize/pen bezier path renderer, AlignmentGuides.tsx redline spacing indicators, ShapeRenderer.tsx SVG frame/rect/ellipse/text/path renderer), src/exporters/ (codeEmitter.ts generating clean SVG, Tailwind JSX & CSS from selected nodes + SVG download), and src/components/ (TopToolbar.tsx, LeftLayersTokensPanel.tsx, RightInspectorPanel.tsx, PrototypeModal.tsx, CommandPaletteModal.tsx).
  - Open immediately at crisp 100% zoom framing the rich multi-artboard workspace with the hero frame card pre-selected (showing `#0D99FF` selection handles) and both left Layers and right Inspector populated.
  - Zero console errors, zero calendar years, zero trademarked design-tool names, and zero <a href='./'> links.

## Variables
- [APP_NAME] — Design IDE name (default: "FormGrid"). Invented browser vector design tool brand
- [PROJECT_FILE] — Active canvas file name (default: "Pulse Spatial OS · Kit"). Document title in the top titlebar
- [ARTBOARD_HERO] — Artboard hero headline (default: "Design Without Friction"). Editable headline inside the main artboard
- [PRIMARY_TOKEN] — Bound primary brand token (default: "#0D99FF"). Initial HEX value for the live bound brand token
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-vector-canvas-design-ide in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-vector-canvas-design-ide?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-vector-canvas-design-ide · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
