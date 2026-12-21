# 3D Sunlit Ceramic Pottery Wheel Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a tactile, sunlit Kinfolk-magazine **Three.js 3D Interactive Ceramic Pottery Wheel & Kiln Glaze Studio** ('[STUDIO_NAME]') throwing a bespoke vessel stamped '[MAKER_MARK]' for [RECIPIENT_NAME] with collector card note '[VESSEL_NOTE]'. Styled in warm sunlit plaster, raw stoneware terracotta, speckled oat, and kiln charcoal (`#F4EFE7` sunlit plaster studio backdrop, `#EAE1D3` linen workbench drawers, `#2B2520` kiln charcoal ink, `#B8613E` wet raw terracotta clay, `#4D7B6A` Celadon Crackle glaze, `#9E2F2B` Copper Oxblood kiln glaze, `#D49B4B` warm kiln firing glow), architect 24+ modular TypeScript files: (1) **Sunlit Ceramic Atelier & Real-Time Spinning 3D Clay Lathe Vessel** — diagonal sunlit window shadows falling across warm plaster walls, wooden studio shelf holding minimalist bisque silhouettes, heavy rotating brushed-metal wheelhead spinning a smooth high-resolution deformable 3D `LatheGeometry` vessel (inner wall, rounded lip, exterior throwing grooves & foot ring!); (2) **Silky Direct Pointer/Touch Clay-Throwing Sculptor** — drag directly across the spinning 3D clay vessel to smoothly push inward (narrow neck/waist), pull outward (widen belly/flare rim), or drag vertically (pull taller!) using Gaussian-smoothed vertical spline weights so every gesture forms genuinely graceful, museum-worthy pottery (never spiky glitches!), paired with `Brush Width`, `Smooth Rib`, `Undo`, `Wheel Speed`, and 5 Instant Master Silhouettes (`Tea Bowl`, `Amphora Vase`, `Bottle Carafe`, `Fluted Planter`, `Wide Platter`); (3) **Kiln Firing Transition & 6 Authentic Reactive Studio Glazes** — switch seamlessly between **`Throw Wet Clay`** mode and **`Fire & Glaze Showcase`** mode (animated warm amber kiln glow transforming raw clay into glossy vitrified stoneware across 6 rich procedural Canvas2D reactive glazes: `Celadon Crackle`, `Tenmoku Iron`, `Speckled Oat`, `Cobalt Ash`, `Copper Oxblood`, and `Matte Terracotta`, each with realistic dripping rim fade & clearcoat sheen!); (4) **Custom Ceramic Foot-Ring Maker's Stamp & Resonant Ceramic Tap Audio** — inspect the bottom foot ring embossed with `[MAKER_MARK]` + `FOR [RECIPIENT_NAME]`, tap the fired vessel to hear a realistic **volume-reactive Web Audio stoneware ring**, plus soothing wet wheel motor hum & clay-slip hiss during throwing!; and (5) **Shareable Bespoke Vessel `#gift=` URL (preserving exact sculpted profile + glaze!!), 2x Studio Portrait PNG & 360° Turntable `.webm` Export**!

- Audience: Designers, craft lovers, tactile-toy fans, and gift senders who adore warm sunlit studio artistry and hands-on making.
- Goal: Deliver the deeply therapeutic joy of shaping spinning wet clay with your own cursor, watching it emerge from the kiln in lustrous reactive glaze, and gifting your exact sculpted silhouette.
- Tone: Sunlit artisan serenity: warm plaster daylight, damp stoneware tactility, lustrous reactive glazes, gentle wheel hum, and timeless studio craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/pottery/ (vesselProfile.ts 32-control-point smooth spline profile with Gaussian sculpting math, wall thickness, 5 classic presets & compact URL serialization, clayLatheBuilder.ts real-time 3D lathe vessel mesh with exterior throwing grooves, rounded rim, interior hollow & engraved foot-ring canvas stamp, reactiveGlazes.ts procedural Canvas2D textures & clearcoat materials for raw clay + 6 authentic reactive glazes with rim drip & crackle maps, sunlitStudioStage.ts warm plaster wall with window sunbeams, wooden shelf vessels, brushed-aluminum wheelhead & kiln firing glow light, potteryEngine.ts Three.js controller with pixelRatio <= 1.5, smart Drag-to-Sculpt vs Orbit toggle, kiln glow animation & 360-degree showcase camera), src/audio/ (potteryAudio.ts Web Audio low wheel motor hum, velocity-sensitive wet clay slip friction, warm kiln whoosh & vessel-volume-reactive fired ceramic chime + MediaStreamDestination), src/store/ (potteryStore.ts with #gift= exact profile+glaze codec), src/exporters/ (exportVessel.ts 360-degree Turntable WebM + 2x Studio Vessel Portrait PNG), and src/components/ (AtelierHeader.tsx, WheelViewport.tsx, SculptAndGlazeRail.tsx, StampGiftDrawer.tsx, ExportModal.tsx).
  - Open immediately in sunlit studio daylight on a graceful spinning 'Amphora Vase' ready to sculpt directly with cursor drag (with clear 'Drag Clay to Shape · Fire in Kiln' cues and instant 6-Glaze preview).
  - Include a rich interactive Canvas2D pottery wheel profile sculptor fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [STUDIO_NAME] — Ceramic atelier title (default: "Atelier Kiln"). Invented sunlit pottery studio
- [RECIPIENT_NAME] — Gift card recipient (default: "Clara"). Printed on the studio vessel gift card & base stamp
- [MAKER_MARK] — Foot-ring maker's stamp (default: "A. KOVA · POTTERY"). Stamped onto the ceramic vessel's underside
- [VESSEL_NOTE] — Collector card note (default: "Thrown on the wheel and kiln-glazed uniquely for your home."). Note printed on the 2x Studio Vessel Portrait card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-sunlit-ceramic-pottery-wheel-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-sunlit-ceramic-pottery-wheel-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-sunlit-ceramic-pottery-wheel-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
