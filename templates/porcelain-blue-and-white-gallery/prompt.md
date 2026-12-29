# Porcelain Blue-and-White Gallery

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade contemporary fine cobalt-on-porcelain ceramics and design exhibition for [BRAND] at [GALLERY_ADDRESS]. Grounded on luminous translucent bone-china (#FAFBFD) with kiln cobalt glaze (#1D4ED8), deep sapphire ink (#1E3A8A), hairline celadon borders (#E2E8F0), glaze-mist plinths (#F1F5FA), and azure wash accents (#60A5FA), the gallery weaves bespoke inline SVG cobalt botanical lotus and cloud-scroll border motifs with classical Cinzel, Cormorant Garamond, and Lora typography, a centerpiece Ceramic Vessel Profile & Glaze-Cobalt Density Inspector featuring live SVG glaze shimmer, cross-section mode, cobalt oxide modulation, and real-time kiln firing curves persisted in localStorage, four archival vessel plates with curatorial drawers, a Porcelain design grammar showcase, and a serene gesture-gated Web Audio porcelain-bowl chime toggle.

- Audience: Contemporary ceramic ateliers, fine craft museums, luxury homeware galleries, editorial art directors, and frontend craftspeople exploring luminous blue-and-white porcelain aesthetics.
- Goal: Translate the quiet radiance of vitrified bone-china porcelain and mineral cobalt brushwork into an interactive, museum-calibrated web exhibition built 100% in code with zero stock photography or external requests.
- Tone: Serene, archival, refined, and materially grounded—rooted in kaolin clay translucency, reduction-kiln temperatures, mineral cobalt wash ratios, and quiet gallery whitespace with strictly zero calendar years or historical dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/lora (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/cinzel (400, 500, 600, 700), @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 600-italic), and @fontsource/lora (400, 500, 600, 400-italic) directly in src/main.tsx so all fonts bundle locally into dist/ with zero external CDN requests.
  - Define luminous bone-china glaze surface utilities (.bone-china-surface), subtle porcelain specular sheen gradients, delicate double celadon/cobalt vitrine borders (.porcelain-vitrine), and crisp cobalt botanical divider styles in src/index.css.
  - Implement src/components/PorcelainVesselSvg.tsx to render 4 museum-grade bespoke inline SVG ceramic silhouettes (Meiping Plum Vase, Bianhu Moonflask, Gaiwan Covered Bowl, Gu Trumpet Beaker) complete with intricate cobalt lotus, peony-vine, and cloud-scroll (ruyi) underglaze brushwork whose ink depth responds smoothly to Cobalt Oxide percentage (0.4%–3.8%), a translucent specular glaze highlight shifted by shimmer angle and kiln vitrification temperature, and an interactive Wall Cross-Section cutaway showing kaolin body, cobalt pigment layer, and clear feldspathic overglaze.
  - Implement src/lib/porcelainChime.ts using the Web Audio API to synthesize authentic crystalline porcelain-bowl chimes (pure harmonic sine partials at 1.0, 2.756, and 5.404 ratios with shimmering slow exponential decay tuned dynamically by vessel profile and kiln vitrification temperature), initialized strictly after a user gesture and controlled by a visible top-bar Porcelain Chime On/Off toggle.
  - Centralize exhibition copy, 4 vessel geometries and curatorial metadata, kiln firing phase telemetry curves, cobalt glaze recipes, and Porcelain grammar essays in src/content.ts, persisting active inspector settings in localStorage.

## Variables
- [BRAND] — Fictional fine porcelain gallery or ceramic atelier name (default: "Qinghua Porcelain Atelier"). Fictional contemporary ceramics exhibition or porcelain studio name.
- [TAGLINE] — Hero museum curatorial statement (default: "Translucent kaolin bodies, hand-brushed mineral cobalt vines, and quiet luminous vitrification shaped for contemplative spaces."). Refined one-sentence exhibition statement below the serif display headline.
- [GALLERY_ADDRESS] — Fictional gallery hall address (default: "No. 18 Porcelain Pavilion · West Courtyard"). Invented museum wing or gallery courtyard address.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Open Glaze Inspector"). Smoothly scrolls to the Interactive Ceramic Vessel Profile & Glaze-Cobalt Density Inspector.
- [CONTACT_EMAIL] — Fictional curatorial inquiry email (default: "exhibition@qinghua-atelier.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/porcelain-blue-and-white-gallery in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/porcelain-blue-and-white-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/porcelain-blue-and-white-gallery · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
