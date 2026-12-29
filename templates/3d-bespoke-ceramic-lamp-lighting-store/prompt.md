# 3D Bespoke Ceramic Lamp Lighting Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A wabi-sabi warm-paper editorial luxury Three.js 3D sculptural ceramic and frosted-glass table lamp configurator and design gallery for [BRAND] ('Lumiere Terre' — fictional). Features an interactive 3D table lamp with real-time dimmable warm-to-cool Kelvin bulb and brightness sliders casting soft room lighting shifts onto a curved limewash plaster wall, live swaps across procedural kiln glazes (Raw Travertine, Smoked Terracotta, Matte Bone), sculpted shade silhouettes, solid brass/bronze/pewter rotary dimmer hardware, photometric mood presets, and a slide-over collector bag drawer.

- Audience: Luxury architectural lighting brands, ceramic atelier founders, interior architects, and collectible design-object DTC studios.
- Goal: Deliver a tactile, gallery-grade zero-backend Three.js 3D sculptural lamp storefront where warm-to-cool Kelvin dimming physically shifts the 3D lamp glow and surrounding plaster wall illumination at 60fps alongside realistic procedural ceramic glazes and seamless checkout across 1440x900 desktop and 390x844 mobile.
- Tone: Quiet wabi-sabi warmth, tactile raw stoneware honesty, refined French-Japanese editorial serif restraint, luminous candlelight atmosphere, and gallery-monograph composure.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/cormorant-garamond (weights 400, 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500) locally in src/main.tsx.
  - Centralize all storefront variables ([BRAND], [MODEL_NAME], [TAGLINE], [ATELIER_ADDRESS], [WARRANTY_TERM], [ACCENT_COLOR]), glaze recipes, shade silhouettes, dimmer hardware finishes, scale sizes, Kelvin-to-RGB color conversion math, lighting presets, engineering schematics, interior studio stories, and FAQ entries in src/content.ts.
  - Generate high-resolution procedural PBR stoneware glaze diffuse, bump, and roughness textures (Raw Travertine porous mineral speckle, Smoked Terracotta kiln ash warmth, Matte Bone wheel-thrown grog texture), frosted/fluted glass bump textures, brushed brass/bronze/pewter metal maps, and limewash plaster wall textures purely via HTML5 Canvas in src/three/materials.ts — zero external texture or HDRI URLs.
  - Build a modular Three.js sculptural lamp gallery scene in src/three/LampViewport.tsx using RoomEnvironment via PMREMGenerator, PCFSoftShadowMap lighting, a curved limewash gallery cyclorama wall & honed travertine plinth that visibly catch real-time Kelvin light bounce, damped OrbitControls with 4 smooth camera presets, custom LatheGeometry sculptural ceramic base with wheel-thrown organic waist, interchangeable 3D shades (Frosted Opal Dome, Pleated Alabaster Bell, Fluted Smoked Glass), knurled machined rotary dimmer dial & braided cord, and physically interpolated Kelvin (2200K–4000K) + Dimmer (0%–100%) PointLight, downward SpotLight, and translucent diffuser emissive shading.
  - Synthesize optional subtle tactile Web Audio foley (precision knurled brass rotary-dimmer micro-clicks when sliding Kelvin/Dimmer + soft muted stoneware chime on swatch change) in src/audio/sound.ts via Web Audio API unlocked strictly after user interaction, with a clear mute/unmute toggle in the top header.

## Variables
- [BRAND] — Sculptural lighting atelier name (default: "Lumiere Terre"). Fictional ceramic lighting studio name displayed in the editorial header, hero, and footer.
- [MODEL_NAME] — Signature ceramic lamp edition (default: "Terre Vessel 01"). Edition name displayed above the 3D sculptural lamp configurator.
- [TAGLINE] — Editorial hero subheadline (default: "Wheel-thrown stoneware and hand-blown frosted glass tuned from 2200K candlelight to quiet daylight."). One refined gallery-editorial sentence beneath the primary hero heading.
- [ATELIER_ADDRESS] — Fictional ceramic kiln & gallery address (default: "42 Passage des Argiles, Marseille, France"). Invented atelier address placed quietly in the editorial footer.
- [WARRANTY_TERM] — Craft & electrical guarantee badge (default: "10-Year Brass & Optic Guarantee"). Duration-only atelier craftsmanship guarantee (zero calendar years).
- [ACCENT_COLOR] — Kiln terracotta earth hex (default: "#A65B3E"). Warm smoked-terracotta editorial accent used for active Kelvin markers, glaze indicators, and gallery highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-bespoke-ceramic-lamp-lighting-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-bespoke-ceramic-lamp-lighting-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-ceramic-lamp-lighting-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
