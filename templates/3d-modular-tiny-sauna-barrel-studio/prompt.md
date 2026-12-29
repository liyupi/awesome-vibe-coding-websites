# 3D Modular Tiny Sauna Barrel Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion Three.js 3D Nordic backyard cedar barrel and panoramic cube sauna configurator storefront for [BRAND] ('HearthWood Sauna' — fictional). Shoppers switch silhouettes in real time (Classic Barrel vs. Panoramic Cube), customize procedural cedar wood stains, panoramic tinted glass backwalls, electric vs. wood-burning stove glow with insulated flue chimney, snow clearing vs. pine forest ground moods, capacity lengths, live thermal heat-up telemetry curves, architectural engineering schematics, and a turnkey delivery quote drawer.

- Audience: Outdoor wellness DTC founders, Nordic timber cabin makers, backyard architecture studios, and luxury hospitality operators selling customizable modular saunas.
- Goal: Deliver an atmospheric, fast, zero-backend Three.js 3D outdoor cedar sauna storefront with realistic procedural PBR timber staves, warm glowing interior stove lighting, live snow/forest ground moods, interactive thermal heat-up telemetry, and persistent slide-over turnkey quote checkout across 1440x900 desktop and 390x844 mobile.
- Tone: Serene Nordic-spa warm paper editorial calm fused with precision blackened-steel architectural joinery: warm linen stone, oiled cedar grain, ember-hearth glow, and crisp millimeter technical rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500, 600) locally in src/main.tsx.
  - Centralize all storefront variables ([BRAND], [MODEL_NAME], [TAGLINE], [SHOWROOM_ADDRESS], [WARRANTY_TERM], [ACCENT_COLOR]), silhouette specs, cedar stain finishes, glass backwall options, stove configurations, ground mood presets, pricing rules, thermal formulas, engineering tabs, owner stories, and FAQ entries in src/content.ts.
  - Generate high-resolution procedural PBR timber stave textures (Western Red Cedar, Kiln Thermowood, Charred Architectural Spruce), brushed blackened steel cinch-band textures, dark volcanic sauna-stone bump maps, and natural snow/forest-gravel ground textures purely via HTML5 Canvas in src/three/materials.ts — zero external texture or HDRI URLs.
  - Build a modular Three.js outdoor sauna scene in src/three/SaunaViewport.tsx using RoomEnvironment via PMREMGenerator, PCFSoftShadowMap lighting, damped OrbitControls with 4 smooth camera presets, real-time silhouette geometry switching (Classic Barrel with individual staved cylinder, steel hoops, support cradles, porch deck & benches vs. Panoramic Cube with timber slats, overhanging black steel eaves & wide panoramic glazing), dynamic bronze-tinted glass backwall options, glowing interior electric tower vs. wood-burning stove with animated warm ember point light & insulated roof chimney, and Snow Clearing vs. Pine Forest ground environment moods.
  - Synthesize optional subtle tactile Web Audio foley (gentle wood-hearth crackle / soft steam löyly hiss + crisp timber detent clicks) in src/audio/sound.ts via Web Audio API unlocked strictly after user interaction, with an obvious mute/unmute toggle in the top header.

## Variables
- [BRAND] — Nordic sauna studio name (default: "HearthWood Sauna"). Fictional outdoor cedar sauna studio name shown in the header, hero, and architectural footer.
- [MODEL_NAME] — Flagship modular sauna series (default: "HearthWood Series 06"). Flagship model name shown above the 3D configurator controls.
- [TAGLINE] — Hero editorial subheadline (default: "Clear kiln-dried cedar sanctuaries crafted to reach 90°C in any climate."). One crisp Nordic-architectural sentence beneath the primary hero headline.
- [SHOWROOM_ADDRESS] — Invented timber yard & showroom address (default: "740 Alder Creek Wharf, Bellingham, WA"). Fictional showroom street address placed quietly in the footer.
- [WARRANTY_TERM] — Structural timber warranty badge (default: "12-Year Cedar & Steel Warranty"). Duration-only structural guarantee shown in configurator reassurance and FAQ (zero calendar years).
- [ACCENT_COLOR] — Hearth ember signal hex (default: "#C2582C"). Warm hearth-terracotta accent used for active stove telemetry, selected hardware pills, and thermal curve highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-tiny-sauna-barrel-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-tiny-sauna-barrel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-tiny-sauna-barrel-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
