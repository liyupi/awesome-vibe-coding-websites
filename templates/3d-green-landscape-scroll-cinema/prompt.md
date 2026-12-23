# 3D Green Landscape Scroll Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a breathtaking, museum-grade **Three.js 3D Classical Blue-Green Mineral Landscape Scroll Cinema** ('[SCROLL_TITLE]') stamped with cinnabar seal '[SCROLL_SEAL]', poetic line '[POEM_LINE]', and colophon '[COLLECTOR_MARK]'. Palette honors classical mineral-on-silk pigments (`#EFE4C8` aged imperial silk sky, `#1F6B5C` malachite green peak crests, `#1C4E73` azurite deep mineral ridges, `#C59B5F` warm ochre cliff strata, `#B33A2E` cinnabar seal stamp & Export CTA, `#181F26` translucent ink-stone HUD). Architect 24+ modular TypeScript files: (1) **Custom Mineral-Pigment 3D Mountain Panorama** — sculpted multi-layer mountain ranges with custom vertex/fragment shading blending warm ochre bases into mineral malachite green and azurite blue summits with delicate brushwork contour highlights, framed by a subtle silk-scroll golden border; (2) **Living Valley World** — animated reflective jade river winding through the valley, terraced cliffside wooden pavilions with upturned eaves, arched timber footbridge, cascading animated ribbon waterfalls with rising spray mist, 200+ instanced gnarled pine trees, drifting volumetric cloud banks, flocking white cranes, and a gently gliding wooden skiff; (3) **Interactive Horizontal Scroll Unfurl (`0%–100%`) & 5 Poetic Cameras** — `Grand Panorama`, `Jade River Skiff`, `Waterfall Pavilion`, `Cloud Sea Ridge`, and `Aerial Silk Scroll`, plus 4 transformative atmospheres (`Morning Mist`, `Golden Silk Dusk`, `Winter Ink Snow`, `Firefly Twilight`) and toggleable poetic calligraphy annotations; (4) **Procedural Pentatonic Guzheng & Bamboo Xiao Web Audio** + live `Mist Density`, `Wind & Water`, and `Scroll Speed`; and (5) **20s 60fps Silk-Scroll Cinema `.webm` & 2x Panoramic Postcard PNG Export**!

- Audience: Art lovers, cultural filmmakers, aesthetic collectors, and designers seeking extraordinary Eastern 3D WebGL visual craft.
- Goal: Deliver an awe-inspiring first frame that looks like a living three-dimensional mineral-pigment silk painting unfolding in real time.
- Tone: Serene classical Chinese landscape poetry: luminous mineral greens and azurite blues, warm aged silk, drifting mist, and delicate guzheng harmonics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/scroll/ (mineralTerrain.ts procedural multi-ridge mountains with custom malachite/azurite/ochre mineral shader, riverAndFalls.ts reflective jade river + animated ribbon waterfalls + drifting skiff, pavilionsAndPines.ts cliffside timber pavilions + arched bridges + instanced gnarled pines + cranes, mistAndAtmosphere.ts volumetric valley mist + 4 lighting moods + snow/fireflies, scrollEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 0-100% scroll unfurl camera rail & 20s director reel), src/audio/ (guzhengAudio.ts pentatonic plucked guzheng + airy bamboo xiao Web Audio + MediaStreamDestination), src/exporters/ (exportScrollFilm.ts 20s 60fps WebM + 2x Silk Scroll PNG), and src/components/ (ScrollHeader.tsx, ScrollViewport.tsx, UnfurlDock.tsx, InscriptionModal.tsx).
  - Open immediately in 'Grand Panorama' under 'Morning Mist' framing iconic layered malachite & azurite peaks, drifting golden mist, waterfall, wooden pavilion, and cinnabar seal stamp cleanly above the 1440x900 fold.
  - Include an illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [SCROLL_TITLE] — Landscape scroll title (default: "Azure Peaks Scroll"). Poetic English title for the 3D panorama
- [SCROLL_SEAL] — Cinnabar seal characters (default: "青绿"). 2 characters stamped in the red cinnabar seal
- [POEM_LINE] — Scroll poetic inscription (default: "Layered mineral peaks emerging through quiet river mist."). Subtle calligraphic caption on the scroll
- [COLLECTOR_MARK] — Atelier colophon signature (default: "Studio Shanhe"). Invented art studio signature
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-green-landscape-scroll-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-green-landscape-scroll-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-green-landscape-scroll-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
