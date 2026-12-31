# Browser 3D Device Mockup Scene Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade, zero-backend browser Three.js 3D unbranded device mockup and product launch shot studio for [BRAND], featuring the active [PROJECT_NAME] workspace. The application opens directly into a dark-glass interactive WebGL stage displaying three sculpted, completely unbranded procedural 3D devices (a matte-titanium laptop with adjustable lid angle, a minimalist bezel-less smartphone, and a floating sculptural tablet). Users switch between 4 choreographed hero scene presets (Floating Duo, Isometric Grid, Dramatic Low Angle, Orbital Turntable), drag-and-drop any PNG/JPG/WebP screenshot onto individual device screens or choose from 4 razor-sharp built-in procedural UI screen artworks, adjust glossy specular screen reflections, chassis finishes, dual studio rim lights, and mesh-gradient backdrops, switch aspect-ratio framing (16:9, 4:3, 1:1, 9:16), audition subtle Web Audio mechanical shutter and detent foley, and export crisp 2x/4K PNG hero mockups (opaque or transparent) or 60fps orbital turntable WebM videos entirely offline inside the browser.

- Audience: Product designers, SaaS founders, indie makers, design engineers, and launch marketers crafting hero shots, changelog visuals, and turntable showcase videos.
- Goal: Open immediately into a dramatic, luminous 3D hardware studio framed in obsidian glass so visitors can orbit floating devices, swap screens, tune cinematic lighting, and export 4K PNG or 60fps WebM launch assets within seconds.
- Tone: Cinematic, architectural, precision-engineered, dark-glass industrial design studio — understated confidence with luminous dual-accent lighting and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TS + Three.js
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath with zero source maps.
  - Configure Tailwind CSS theme tokens for deep obsidian ground (#06080E), frosted glass panels (#0E131F), crisp titanium ink (#F3F6FC), steel secondary text (#8E99B2), electric cyan rim accent (#22D3EE), cinema coral-amber accent (#F97316), studio violet highlight (#818CF8), and export emerald (#10B981).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external font CDN calls.
  - Centralize all studio copy, variable defaults ([BRAND], [PROJECT_NAME], [TAGLINE], [EXPORT_PREFIX], [STUDIO_DOMAIN]), scene preset transforms/camera targets, chassis material configs, lighting moods, mesh-gradient backdrop recipes, built-in UI screen metadata, quick launch recipes, and keyboard shortcuts inside one src/content.ts module.
  - Architect the 3D & media engine into clean TypeScript modules: src/studio/deviceGeometry.ts (procedural unbranded 3D geometry builders for the beveled matte-titanium hinged laptop with milled keyboard recess, procedural keycap CanvasTexture, glass trackpad, aluminum hinge cylinder, minimalist bezel-less smartphone, and floating chamfered tablet — zero commercial hardware logos, notches, or camera islands), src/studio/screenArtworks.ts (4 crisp 2x high-DPI procedural Canvas2D UI artworks rendered in both 16:10 desktop/tablet and 9:19.5 mobile aspect ratios: Pulse Analytics, Aether IDE, Solstice Pay, and Verve Audio), src/studio/backdropCanvas.ts (procedural mesh-gradient backdrop & subtle studio floor reflection texture generator), src/studio/MockupStage.ts (vanilla Three.js scene controller with OrbitControls, smooth damped preset interpolation, live texture swapper, glossy anti-reflective specular glass reflection layer, turntable animation, ResizeObserver, and clean WebGL disposal), src/studio/studioAudio.ts (procedural Web Audio mechanical preset detent, camera shutter snap, and export chime initialized strictly after user interaction), and src/studio/exporter.ts (offline 2x/4K high-res PNG renderer supporting opaque backdrop or clean transparent cutout + 60fps MediaRecorder WebM orbital turntable capture with MIME negotiation).
  - WebGL Headless & Cross-GPU Reliability Rule: Initialize WebGLRenderer with { antialias: true, alpha: true, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping, toneMappingExposure = 1.12, SRGBColorSpace, and pixelRatio capped at Math.min(window.devicePixelRatio, 2). NEVER use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer float passes, or external HDRI/EXR files, which trigger black screens in headless Chromium and software WebGL. Instead, light all devices with a sculpted 5-light studio rig (HemisphereLight + soft-shadow Key DirectionalLight with PCFSoftShadowMap 2048x2048 + Electric Cyan Rim DirectionalLight + Warm Coral-Amber Counter-Rim DirectionalLight + Overhead Softbox PointLight) paired with procedural brushed-metal CanvasTexture roughness/bump maps and an angled translucent diagonal specular sheen plane over each device glass screen.
  - Ensure custom user screenshots uploaded via drag-and-drop or file picker load through FileReader data URLs into an offscreen cover-cropped CanvasTexture so WebGL and Canvas2D 4K PNG / WebM exports never taint or throw CORS errors.
  - Create ASSETS.md at project root documenting all self-hosted Fontsource packages, Lucide icons, and 100% procedural Three.js / Canvas2D / Web Audio assets.

## Variables
- [BRAND] — Studio brand name (default: "StageFrame 3D"). Fictional 3D browser mockup studio name shown in the top bar, window title, and footer.
- [PROJECT_NAME] — Default active scene project (default: "Orbital Launch Kit"). Editable scene name displayed in the top workspace header and embedded in export metadata.
- [TAGLINE] — Studio descriptor line (default: "Zero-Backend Three.js Device Mockup & Turntable Studio"). Concise subtitle shown in the launch recipes bar and footer colophon.
- [EXPORT_PREFIX] — Download filename prefix (default: "stageframe-mockup"). Lowercase slug prefix used when saving 4K PNG stills and 60fps WebM turntable videos.
- [STUDIO_DOMAIN] — Fictional studio domain (default: "stageframe.studio"). Displayed in mock address bars inside built-in screen artworks and the studio colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-3d-device-mockup-scene-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-3d-mockup-device-scene-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-3d-mockup-device-scene-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
