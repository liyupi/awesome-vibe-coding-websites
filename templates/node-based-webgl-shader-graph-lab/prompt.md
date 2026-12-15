# Node-Based WebGL Shader Graph Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex visual Node-Based WebGL Procedural Shader & Material Authoring IDE for [BRAND] preloaded with '[SHADER_NAME]' ([TARGET_API], [EXPORT_RES]). Framed in deep optical studio graphite (`#0C0E13`), slate node cards (`#151922`), typed port colors (Float cyan, Vec2 emerald, Vec3 amber, Color magenta), and subtle grid dots, it pairs an interactive infinite pan/zoom Bezier node-graph canvas with a live Three.js WebGL 3D material preview stage and real-time GLSL compiler. Every node edit, slider scrub, color-ramp stop tweak, or wire connection triggers an authentic topological DAG traversal that compiles real, valid GLSL fragment code and hot-updates the Three.js `ShaderMaterial` at 60fps without flickering. Includes 20+ functional node types across Input (`UV`, `Time`, `WorldNormal`, `ViewDir`, `Fresnel`), Procedural (`SimplexNoise2D`, `VoronoiCells`, `FBM`, `DomainWarp`, `Checker`, `Stripes`, `RadialGradient`), Color (`ColorRamp` with multi-stop interactive gradient editor, `MixRGB`, `HSVShift`, `PaletteCosine`), Math (`Add/Mul/Sin/Pow/Smoothstep/Clamp`, `VecCompose`), and Output (`MaterialOutput` with BaseColor, Emission, Roughness, BumpHeight, Displacement). Preloaded with 6 museum-grade procedural material graphs (Iridescent Domain Warp, Bioluminescent Voronoi Reef, Anodized Brushed Titanium, Topographic Magma Vein, Dichroic Frosted Glass, Sculpted Carrara Marble), 5 switchable 3D preview meshes (Torus Knot, Sphere, Animated Cloth Wave, Rounded Cube, Flat 2D Seamless Tile) with orbit/wireframe/auto-rotate/time-pause, live syntax-highlighted Generated GLSL drawer, and true offline exports (`.glsl` fragment shader, ready-to-drop Three.js `ShaderMaterial` `.ts`, offscreen-rendered **2K seamless `.png` texture bake**, and `.json` graph save/load).

- Audience: Creative coders, WebGL/Three.js developers, technical artists, game studios, and interactive design agencies.
- Goal: Deliver a genuine, visually mesmerizing browser shader graph compiler where wiring nodes actually compiles and renders live 3D procedural shaders at 60fps.
- Tone: Optical dark-room precision, technical craft, radiant procedural 3D showcase, zero fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (nodeRegistry.ts defining 20+ typed shader nodes with port types & GLSL templates, glslLibrary.ts containing clean reusable GLSL Simplex/Voronoi/FBM/HSV/Fresnel functions, glslCompiler.ts topological DAG compiler with type auto-casting float<->vec3, cycle rejection & uniform extraction, preview3d.ts Three.js WebGL renderer with studio rim lighting & offscreen 2048x2048 texture baker), src/presets/ (shaderGraphs.ts with 6 rich interconnected multi-node graphs), src/store/ (graphStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, NodePalette.tsx, GraphCanvas.tsx, PreviewViewport.tsx, NodeInspector.tsx, GlslCodeDrawer.tsx), and src/exporters/ (exportShader.ts).
  - In src/components/GraphCanvas.tsx, support smooth node dragging, port-to-port Bezier wire dragging with type compatibility color glow, clicking a wire to delete/disconnect, canvas pan/zoom + Fit-to-View button, and inline live mini-sliders on key nodes.
  - Guarantee 100% valid GLSL compilation across all 6 presets and all node combinations: validate shader compilation via WebGL error check and gracefully surface any warning in the compiler status pill while keeping the last valid shader rendering.
  - In src/engine/preview3d.ts, render the 3D preview mesh at high visual fidelity (smooth lighting with Blinn-Phong + Fresnel rim + procedural bump perturbation from BumpHeight + vertex displacement from Displacement!) so frame 1 looks breathtaking.
  - Implement true offline exports: raw `.glsl`, copyable/downloadable Three.js `ShaderMaterial` `.ts`, real 2048×2048 seamless `.png` baked via WebGL offscreen render target, and `.json` graph save/load.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 6 presets, mesh switching, node parameter tweaking, live GLSL drawer, and exports with zero WebGL/console errors.

## Variables
- [BRAND] — Shader studio name (default: "PrismGraph"). Invented shader graph IDE name
- [SHADER_NAME] — Default shader graph title (default: "Iridescent Domain Warp"). Initial loaded procedural shader preset
- [TARGET_API] — Shader target label (default: "GLSL ES 3.0 / Three.js"). Target graphics API badge
- [EXPORT_RES] — Texture bake resolution label (default: "2048×2048 Seamless"). Baked texture export resolution badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/node-based-webgl-shader-graph-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/node-based-webgl-shader-graph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/node-based-webgl-shader-graph-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
