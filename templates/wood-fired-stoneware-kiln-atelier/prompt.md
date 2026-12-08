# Wood-Fired Stoneware Kiln Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Quiet rural ceramic monograph flagship for [BRAND], a fictional hillside wood-fired anagama stoneware kiln atelier in [KILN_VALLEY]. Opens into a sunlit raw lime-plaster hero anchored by three sculptural natural ash-glazed stoneware vessels on a pale timber shelf (./images/hero-woodfired-stoneware-shelf.webp) with uncluttered warm plaster negative space on the left framing Cormorant Garamond display typography, kiln firing telemetry, and primary actions to the Interactive Anagama Kiln Studio and Allocation Dossier Drawer. Flows through a Signature Interactive Anagama Kiln Firing & Ash-Glaze Curve Studio (select Vessel Form Chawan Tea Bowl / Tokkuri Pouring Flask / Architectural Storage Jar, Clay Body Coarse Feldspar Stoneware / Iron-Rich Dark Stoneware / Pale Semi-Porcelain, and Kiln Chamber Zone Front Firebox 1320°C / Mid-Chamber Ash Drift 1280°C / Rear Reduction Shelf 1230°C while live-plotting an SVG 110-Hour Thermal Firing & Reduction Soak Curve plus Ash-Glaze Melt Profile alongside wall mass grams, natural ash-crust mm, and firing allocation fee saved into a slide-over Kiln Allocation Dossier Drawer persisted in localStorage), a Three-Plate Fired Vessel Archive (Matte Iron Chawan & Flask on Charred Cedar, Wheel-Thrown Raw Chawan in Process, Natural Pine-Ash Melt Shoulder Macro), a Five-Day Red-Pine Stoking & Cooling Protocol (./images/anagama-red-pine-cordwood.webp and ./images/potter-bamboo-tools-bench.webp), and a Kiln Opening & Collector Viewing Desk.

- Audience: Tea ceremony collectors, interior architects, hospitality ceramic curators, and studio pottery enthusiasts.
- Goal: Honor slow wild-clay throwing, five-day red-pine wood firing, and unpredictable natural pine-ash glaze vitrification while converting collectors into private kiln-opening viewing appointments and vessel allocations.
- Tone: Still, earthen, elemental, unhurried — hillside wood-kiln quietude meets architectural monograph restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Keep all brand variables, 3 vessel forms with SVG 110h thermal curves and ash-melt cross-sections, 3 clay bodies, 3 kiln chamber temperature zones, 3 fired archive plates, and 4 wood-firing stages in src/content.ts.
  - Download all 6 generated photographs into public/images/ and reference via ./images/<file>.

## Variables
- [BRAND] — Kiln atelier name (default: "Kama & Pine"). Fictional wood-fired stoneware kiln studio name
- [KILN_VALLEY] — Hillside kiln region (default: "Tambasasayama Ridge"). Fictional rural valley kiln location
- [HERO_HEADLINE] — Hero headline (default: "Wild hillside clay vitrified by five days of red pine."). 8-10 word wood-fired stoneware headline
- [VESSEL_BASE] — Starting chawan price (default: "$340"). Starting wood-fired stoneware tea bowl price
- [KILN_EMAIL] — Kiln opening desk email (default: "kiln@kamapine.example"). Fictional ceramic kiln studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/wood-fired-stoneware-kiln-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/wood-fired-stoneware-kiln-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/wood-fired-stoneware-kiln-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
