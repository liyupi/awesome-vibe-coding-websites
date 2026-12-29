# 3D Modular Greenhouse Garden Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An editorial architectural showcase and live Three.js 3D configurator for [BRAND], a maker of modular glass conservatories and backyard raised-bed garden structures based in [LOCATION]. Visitors configure frame finishes, bay lengths, automated roof vents, interior cedar benches, raised herb beds, and seasonal sun angles in real time, then open an itemized turnkey build quote drawer.

- Audience: Design-conscious homeowners, kitchen gardeners, botanical collectors, and residential landscape architects planning a permanent backyard conservatory.
- Goal: Let buyers visually compose their exact greenhouse footprint, test daylight shadow patterns across seasons, understand structural glazing craft, and request a tailored turnkey quote.
- Tone: Calm, architectural, tactile, and precise — like a printed monograph from a master conservatory workshop rather than a generic hardware catalog.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled JS, CSS, and font files resolve via relative paths with zero source maps.
  - Import self-hosted weights from @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: serif ('Cormorant Garamond', Georgia, serif), sans ('Plus Jakarta Sans', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Centralize all brand copy, finish definitions, pricing line items, planting data, testimonials, and FAQs in src/content.ts so changing variables rewrites the entire experience cleanly.
  - Build the 3D conservatory procedurally with vanilla Three.js (THREE.WebGLRenderer, PCFSoftShadowMap, ACESFilmicToneMapping, OrbitControls from three/examples/jsm/controls/OrbitControls.js) inside a dedicated React component using ResizeObserver for zero clipping at 1440px and 390px.

## Variables
- [BRAND] — Brand name (default: "VerdantFrame"). Fictional greenhouse and conservatory studio name
- [TAGLINE] — Hero subtitle (default: "Architectural glass conservatories and raised-bed gardens, tailored to your site."). One crisp editorial sentence under the hero title
- [LOCATION] — Workshop location (default: "Burlington, Vermont"). City and region where structures are fabricated
- [BASE_PRICE] — 2-bay base price (USD) (default: "14500"). Numeric USD starting price for the 2-bay conservatory
- [PRIMARY_CTA] — Primary CTA button (default: "Open Turnkey Quote"). Action button that opens the itemized build quote drawer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-greenhouse-garden-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-greenhouse-garden-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-greenhouse-garden-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
