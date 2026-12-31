# 3D Rooftop Koi Water Garden Designer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, interactive Three.js 3D architectural rooftop koi water garden configurator and specification studio for [BRAND] ([CITY]). The centerpiece is a full-viewport real-time WebGL rooftop courtyard featuring a procedural stepped basalt pond basin, an animated cascading slate waterfall weir with mist spray, an arched mortise-and-tenon timber bridge, undulating V-notched lily pads with lotus blossoms, a sculpted overhanging Japanese maple canopy, carved stone lanterns, and twelve fluidly swimming procedural multi-segment 3D koi fish (Kohaku, Taisho Sanke, and Golden Yamabuki Ogon) that gracefully school toward user clicks on the water surface. Translucent warm washi-paper HUD panels let visitors adjust basin stone, bridge timber, lighting hour (Morning Mist, Golden Noon, Lantern Dusk), weir flow rate, koi count, and pond depth while computing live bio-filter water clarity, dissolved oxygen, turnover time, and rooftop structural load. Include a procedural Web Audio API waterfall and water-drop ambient soundscape with a clear mute toggle, 2x PNG snapshot export, print-ready specification sheet, and a calm Japanese editorial dossier below the stage. Centralize all editable copy, material specs, engineering constants, and koi lineage data in a single src/content.ts file so swapping [BRAND], [CITY], [TAGLINE], [PRIMARY_CTA], and [STUDIO_EMAIL] seamlessly re-themes every section.

- Audience: Architectural landscape clients, penthouse and boutique-hotel developers, residential sanctuary architects, and design-minded homeowners commissioning custom rooftop water ecosystems.
- Goal: Let prospective clients explore materials, lighting atmosphere, living koi motion, and rooftop hydraulic engineering interactively in 3D, then export a high-DPI visual snapshot or print-ready architectural estimate.
- Tone: Serene, architectural, tactile, and deeply technical—resembling a Kyoto landscape architecture monograph paired with a precision hydraulic instrument.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so static assets load cleanly from any subpath on static CDN hosting.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/cormorant-garamond/500.css, 600.css, 700.css; @fontsource/plus-jakarta-sans/400.css, 500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and wire fontFamily tokens display, sans, and mono in tailwind.config.js.
  - Keep all editable studio copy, variables, material swatches, koi lineage profiles, engineering calculation parameters, and commission pricing schedules inside a single src/content.ts module.
  - Structure the procedural Three.js engine cleanly under src/three/ (textures.ts for procedural CanvasTexture PBR color/bump/roughness maps and koi scale skins, koiSystem.ts for 12 articulated multi-segment swimming koi with boid-like schooling and click-target attraction, waterSystem.ts for custom GLSL translucent rippled water surface with up to 8 expanding click ripples plus cascading waterfall weir shader and mist particles, gardenGeometry.ts for the rooftop terrace, stepped stone basin, arched timber bridge, Japanese maple tree, bamboo screen, lily pads, lotus blooms, and Yukimi-doro stone lanterns, and PondScene.ts for lifecycle, OrbitControls, smooth camera viewpoint lerps, lighting hour transitions, and clean resize/dispose).
  - Initialize WebGLRenderer with { antialias: true, alpha: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping, and PCFSoftShadowMap (1024x1024 tight orthographic shadow frustum). Do NOT use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, or EffectComposer post-processing so headless Chromium SwiftShader renders crisply with zero black-screen failures.
  - Build src/audio/waterAudio.ts using pure Web Audio API synthesis (filtered pink/brown noise cascade modulated by weir flow rate plus gentle resonant sine-harmonic water-drop plinks on pond clicks), strictly initialized after a user gesture with an always-visible mute/unmute toggle.
  - Implement offline 2x PNG snapshot export in src/utils/exportSnapshot.ts by compositing the live WebGL canvas onto an offscreen high-DPI 2D canvas bordered by a clean washi-paper architectural title block displaying [BRAND], selected stone/timber/lighting configuration, and live bio-filter metrics, plus include a clean @media print stylesheet for architectural quote PDF output.

## Variables
- [BRAND] — Studio name (default: "Suisen Pond Studio"). Fictional architectural water-garden practice name shown in the masthead, 3D snapshot title block, and specification sheet.
- [CITY] — Studio locations (default: "Kyoto & Portland"). Operating cities displayed in the architectural masthead and specification footer.
- [TAGLINE] — Studio positioning line (default: "Architectural rooftop koi ecosystems engineered for stillness"). Concise subtitle beneath the studio mark and on exported dossiers.
- [PRIMARY_CTA] — Primary action label (default: "Export Specification"). Label for the main specification/export call-to-action button.
- [STUDIO_EMAIL] — Commission email (default: "atelier@suisenpond.example"). Fictional contact address shown in the commission inquiry drawer and printable dossier.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-rooftop-koi-water-garden-designer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-rooftop-koi-water-garden-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-rooftop-koi-water-garden-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
