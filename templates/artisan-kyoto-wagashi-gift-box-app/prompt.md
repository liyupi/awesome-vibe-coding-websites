# Artisan Kyoto Wagashi Gift Box App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a serene, hyper-tactile **Artisan Kyoto Wagashi Boutique Mobile App & 3D Lacquer Gift Box Studio** (`[ATELIER_NAME]`) crafting a seasonal gift box for `[RECIPIENT]` from `[SENDER]` with blessing `[BLESSING]`. Daylight wabi-sabi palette: warm unbleached washi paper (`#F5EFE4`), pale hinoki cypress (`#E7DAC3`), deep urushi charcoal-lacquer (`#1E1A18`), Uji matcha moss (`#4B6E47`), camellia vermilion (`#B83B35`), and pale yuzu gold (`#D9A84E`). Architect 24+ modular TypeScript files: (1) **Split-Stage Desktop Showcase + Native Mobile App Handset** — on 1440px desktop, present a sunlit **Interactive Three.js 3D Hinoki-and-Urushi Wagashi Gift Box** resting on a pale hinoki counter with warm shoji window shadows on the left (~56%), paired with a sleek **390px Native-Feel Mobile Boutique Handset** (3 crisp tabs: `Curate`, `Wrap`, `Gift Card`) on the right (~44%); on 390px mobile, render cleanly as the full-screen native app with a compact interactive 3D box header!; (2) **6 Sculpted Procedural 3D Seasonal Wagashi** — fill the 6 lined compartments of the lacquer box from a curated collection (`Snow Rabbit Usagi`, `Crimson Camellia Nerikiri`, `Uji Matcha Kinton`, `Yuzu Blossom Mochi`, `Plum Amber Yokan`, `Gold-Leaf Chestnut Kuri`), each crafted with distinct procedural Three.js geometry (carved petal ridges, matte powdered mochi, translucent agar jelly, gold leaf flecks), gently popping into place with tactile spring animation and a soft koto pluck!; (3) **Animated Silk Furoshiki Cloth Wrapping & Mizuhiki Cord** — inside the `Wrap` tab, pick 4 woven silk cloth patterns (`Indigo Hemp Asanoha`, `Camellia Crimson`, `Matcha Moss`, `Warm Persimmon`) & gold/crimson Mizuhiki cord, then tap `Wrap Gift Box` to smoothly fold the 3D silk cloth corners over the box and tie the ceremonial bow (or unwrap to admire the confections!); (4) **Personalized Vertical Washi Dedication Card (`#gift=`), Subtle Koto & Washi-Fold Web Audio, 2x Gift Box Folio PNG & Wrapping Reel `.webm` Export**.

- Audience: Mobile UI designers, luxury retail/food brands, gift senders, and lovers of refined Japanese craft aesthetics.
- Goal: Blend five-star mobile-commerce tactility with the calm, ceremonial beauty of selecting and wrapping handcrafted Kyoto wagashi.
- Tone: Quiet Kyoto wabi-sabi luxury: warm sunlit washi, pale hinoki cedar, deep lacquer contrast, and calm editorial typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and split three into its own manualChunk.
  - Bundle local OFL @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Architect 24+ TypeScript modules across src/wagashi/ (scene.ts, boxGeometry.ts, wagashiMeshes.ts 6 sculpted procedural confections, furoshikiWrap.ts animated folding silk cloth & mizuhiki knot, catalog.ts, proceduralTextures.ts), src/audio/ (kyotoAudio.ts subtle koto plucks, wooden box tap & washi paper rustle + MediaStreamDestination), src/store/ (wagashiStore.ts with #gift= codec), src/exporters/ (exportGiftFolio.ts 2x PNG + Wrapping WebM), and src/components/ (AtelierHeader.tsx, MobileBoutiqueApp.tsx, CurateTab.tsx, WrapTab.tsx, GiftCardTab.tsx, ExportModal.tsx).
  - Open immediately in sunlit washi luxury showing the open 6-compartment lacquer box brimming with sculpted winter wagashi on the left and the active Curate tab inside the sleek mobile handset on the right.
  - Always initialize standard Three.js WebGLRenderer cleanly (never refuse WebGL2 on failIfMajorPerformanceCaveat or software renderer probes); cap pixelRatio to Math.min(window.devicePixelRatio, 1.5).

## Variables
- [ATELIER_NAME] — Kyoto atelier name (default: "Kaho Kyoto"). Confectionery brand crest
- [RECIPIENT] — Gift recipient (default: "Mei"). Inscribed on the washi noshi card
- [SENDER] — Sender name (default: "Kenji"). Signed beneath the blessing
- [BLESSING] — Seasonal blessing (default: "May the quiet sweetness of winter bring warmth to your table."). Note printed on the gift card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-kyoto-wagashi-gift-box-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-kyoto-wagashi-gift-box-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-kyoto-wagashi-gift-box-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
