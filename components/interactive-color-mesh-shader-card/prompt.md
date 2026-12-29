# Interactive Color Mesh Shader Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure minimalist dark studio stage for [BRAND] rendered on a full-bleed 100dvh pitch obsidian (#040507) canvas centering a single sculptural 60fps interactive Canvas/WebGL iridescent liquid-silk mesh gradient card at heroic scale (~58% focal dominance). The card reacts fluidly to pointer velocity advection, expanding click/tap chromatic ripples, and spring-damped 3D specular rim tilt, showcasing an ultra-clean surface typographic readout ([CARD_LABEL] · [SHADER_TAG]) and an unobtrusive clickable corner seed-cycle micro-trigger right on the card. Zero top navbar, zero permanent open control/preset panels, zero open code bar, and zero footer—only one compact floating translucent pill in the bottom-right corner (Controls + Code, <= 40px tall, collapsed by default) opening a glass Controls popover (one unified 4-palette switcher, shader/tilt sliders, gesture-gated Web Audio SFX toggle) and a slide-over 1-click Copy TSX drawer backed by a cleanly isolated standalone React 19 + Tailwind CSS 4 component.

- Audience: Creative developers, design engineers, and product teams crafting interactive WebGL/Canvas shader cards, optical hero surfaces, and tactile generative UI elements in React.
- Goal: Put the live 60fps iridescent liquid-silk shader card front and center on deep pitch obsidian so visitors can immediately sweep their pointer for velocity swirl and 3D specular rim tilt, click anywhere to spawn expanding chromatic ripples, cycle generative seeds from the card corner, tune shader presets and physics inside a collapsed floating popover, and copy a self-contained reusable React TSX module in one click.
- Tone: Gallery-grade optical minimalism: pitch obsidian void, lustrous liquid-silk chromatics, razor-sharp hairline specular lighting, and zero interface noise.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so every typeface bundles locally with zero CDN requests.
  - Define Tailwind CSS v4 @import "tailwindcss";, custom @theme font tokens, pitch obsidian #040507 base stage tokens, perspective 3D card utilities, a touch-aware .kbd-chip rule (@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }), and prefers-reduced-motion styles inside src/index.css.
  - Structure the project across 20 clean modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/shader.ts, src/data/palettes.ts, src/lib/glslShaders.ts, src/lib/webglRenderer.ts, src/lib/canvasFallbackRenderer.ts, src/lib/tiltPhysics.ts, src/lib/harmonicAudio.ts, src/lib/tsxGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useReducedMotion.ts, src/hooks/useShaderTelemetry.ts, src/components/ColorMeshShaderCard.tsx, src/components/StudioStage.tsx, src/components/FloatingStudioPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeSlideOverDrawer.tsx.
  - Isolate the standalone reusable component inside src/components/ColorMeshShaderCard.tsx with typed props (palette, seed, onCycleSeed, flowSpeed, turbulence, tiltDepth, rippleStrength, paused, label, shaderTag, seedLabel, onRipple, className) and zero studio demo chrome so developers can copy or import it directly.
  - Implement a custom WebGL GLSL fragment shader in src/lib/glslShaders.ts and src/lib/webglRenderer.ts using multi-octave domain-warped simplex/trigonometric silk advection, a 4-slot uniform ripple ring buffer, pointer velocity displacement, and subtle procedural film grain, paired with an automatic high-DPI 2D Canvas fluid fallback in src/lib/canvasFallbackRenderer.ts whenever WebGL context creation is unavailable.
  - Centralize [BRAND], [CARD_LABEL], [SHADER_TAG], [SEED_LABEL], [ACCENT_HEX], curated 4-palette chromatic definitions, and 8 deterministic flow seeds inside src/content.ts and src/data/palettes.ts so swapping variables updates both the live card and generated Copy TSX output cleanly.

## Variables
- [BRAND] — Invented shader studio brand name (default: "Kroma"). Short invented product name used in the document title and TSX integration snippet.
- [CARD_LABEL] — Card surface typographic title (default: "Kroma Mesh"). Ultra-clean 2-word title anchored on the lower-left surface of the sculptural shader card.
- [SHADER_TAG] — Card surface framerate readout tag (default: "60fps"). Concise technical readout shown beside [CARD_LABEL] (e.g. 'Kroma Mesh · 60fps').
- [SEED_LABEL] — Corner seed-cycle trigger prefix (default: "Seed"). Short 1-word label paired with the numeric seed index on the clickable card corner trigger.
- [ACCENT_HEX] — Primary chromatic lobe and CTA hex (default: "#3B82F6"). Luminous electric accent applied to the active popover controls and Copy TSX button.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-color-mesh-shader-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/interactive-color-mesh-shader-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-color-mesh-shader-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
