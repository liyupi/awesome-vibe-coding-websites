# Art Nouveau Botanical Poster Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An ornate, museum-grade Belle Epoque Art Nouveau botanical perfumery showcase for [BRAND] at [ATELIER_ADDRESS]. Built on warm ivory parchment (#F7F1E3) with antique sage (#4D6B59), burnished ochre gold (#C5963E), deep plum-umber ink (#2C1E24), pressed linen surfaces (#EDE3CE), and iris amethyst (#6E4B6B) accents, the site pairs sinuous bespoke inline SVG whiplash vine arches and stained-glass iris framing with Cinzel Decorative and Cormorant Garamond typography, an interactive Top/Heart/Base Fragrance Note Pyramid Blender that dynamically shifts the live stained-glass poster tint and exports crisp 2x PNG botanical posters offline, curated perfume monographs with olfactory notes drawers, an Art Nouveau ornament grammar specimen, and a gentle gesture-gated Web Audio harp-chord toggle.

- Audience: Luxury perfumery founders, botanical apothecaries, art directors, packaging designers, and frontend developers seeking an authentic, code-crafted Art Nouveau design system.
- Goal: Translate classical Art Nouveau lithographic poster framing, sinuous organic linework, and luminous botanical color harmony into an interactive, tactile web experience without external photography or heavy assets.
- Tone: Poetic, refined, tactile, and unhurried—evocative botanical nomenclature, maceration ratios, gilded apothecary craft, and sunlit conservatory warmth with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel-decorative (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/lora (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/cinzel-decorative (400, 700), @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 600-italic), and @fontsource/lora (400, 500, 600, 400-italic) directly in src/main.tsx so all fonts bundle locally into dist/ with zero CDN requests.
  - Define reusable parchment paper-grain SVG data-URI texture (.parchment-grain), gilded double-filigree arch card framing (.nouveau-cartouche), burnished gold hairline dividers, and sinuous corner ornament utilities in src/index.css.
  - Implement src/lib/harpAudio.ts using the Web Audio API to synthesize delicate plucked concert-harp arpeggios and botanical chime notes (layered triangle + sine harmonics with gentle exponential pluck envelope and warm low-pass decay), initialized strictly after a user gesture and controlled by a visible top-bar Harp Audio On/Off switch.
  - Implement src/lib/posterExport.ts to render the visitor's custom Art Nouveau botanical perfume poster (whiplash arch frame, stained-glass iris halo tinted to the active fragrance accord, custom apothecary bottle calligraphy, and Top/Heart/Base note pyramid recipe) cleanly onto an offscreen 2x HTML5 Canvas and download as PNG offline.
  - Centralize all perfumery metadata, 9 botanical essences (3 Top, 3 Heart, 3 Base), 4 signature perfume monographs, ornament grammar specimens, and mineral pigment tokens in src/content.ts, persisting active accord settings in localStorage.

## Variables
- [BRAND] — Fictional Belle Epoque botanical perfumery name (default: "Maison Verveine Parfums"). Fictional artisanal French or European botanical perfumery house name.
- [TAGLINE] — Hero poetic perfumery statement (default: "Botanical extracts composed beneath gilded whiplash arches, luminous iris glass, and slow copper-alembic distillation."). Graceful one-sentence editorial statement below the display headline.
- [ATELIER_ADDRESS] — Fictional conservatory or salon street address (default: "Passage des Iris 14 · Lyon"). Invented European gallery or arcade street address.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Blend Your Accord"). Smoothly scrolls to the interactive Fragrance Note Pyramid Blender.
- [CONCIERGE_EMAIL] — Fictional salon inquiry email (default: "atelier@maison-verveine.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/art-nouveau-botanical-poster-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/art-nouveau-botanical-poster-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/art-nouveau-botanical-poster-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
