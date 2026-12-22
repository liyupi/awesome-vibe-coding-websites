# 3D Parisian Patisserie Holiday Window

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an enchanting, museum-grade **3D Parisian Patisserie Holiday Window & Custom Gift Box Studio** (`[PATISSERIE_NAME]`) celebrating `[RECIPIENT]` from `[SENDER]` with dedication `[GREETING]`. Palette: deep Saint-Germain emerald-pine millwork (`#0F2922`), warm Parisian twilight navy (`#0B1220`), burnished champagne gold leaf (`#DFB466`), ivory marble display plinths (`#F4ECE0`), ganache espresso (`#2D1B14`), and raspberry-crimson velvet ribbon (`#A92638`). Architect 24+ modular TypeScript files: (1) **Full-Viewport Three.js 3D Gilded Holiday Vitrine** — sculpted fluted pilasters, gilded `[PATISSERIE_NAME]` transom sign, bevel-glass storefront window with subtle frost vignette, Carrara marble pedestals holding a detailed 3D chocolate Bûche de Noël (bark texture, meringue mushrooms, dusted powdered sugar, holly sprigs), rotating tiered pastel Macaron Pyramid (pistachio, rose, champagne, cacao, berry, lemon), spun-caramel Croquembouche, miniature brass clockwork carousel, warm glowing sconces with flickering candle-halo, and 800 gently drifting exterior snowflakes; (2) **4 Cinema Cameras & 3 Atmosphere Moods** (`Vitrine Hero`, `Bûche Macro`, `Macaron Spire`, `Snowy Street`; `Twilight Gold`, `Midnight Snow`, `Candlelit Eve`) with smooth damped camera transitions and OrbitControls; (3) **Interactive 6-Piece Ribbon Gift Box Composer** — sleek slide-out drawer lets visitors curate 6 holiday confections into a satin gift box, pick ribbon color (Crimson Velvet / Pine Silk / Champagne Gold) & wax seal, and see the chosen box gleaming on the center marble plinth; (4) **Procedural French Celesta & Musette Web Audio + `#gift=` Shareable Link + 2x Keepsake Postcard PNG & 20s Window Film `.webm` Export**.

- Audience: Holiday gift senders, creative studios, hospitality/bakery brands, and 3D web design enthusiasts.
- Goal: Capture the nostalgic wonder of pressing your nose against a glowing Parisian pastry shop window on a snowy winter evening.
- Tone: Warm Parisian heritage luxury: gilded emerald millwork, candlelit pastry craft, tactile ribbon details, and serene typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and split three into its own manualChunk.
  - Bundle local OFL @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Architect 24+ TypeScript modules across src/vitrine/ (scene.ts, storefrontMesh.ts, bucheDeNoel.ts, macaronTower.ts, croquembouche.ts, giftBoxMesh.ts, snowfall.ts, proceduralMaterials.ts, cameras.ts), src/audio/ (parisianAudio.ts procedural celesta/accordion + chimes + MediaStreamDestination), src/store/ (patisserieStore.ts with #gift= URL codec), src/exporters/ (exportPostcard.ts 2x PNG + 20s WebM), and src/components/ (VitrineHeader.tsx, CameraMoodBar.tsx, GiftBoxDrawer.tsx, DedicationModal.tsx, ExportModal.tsx).
  - Always initialize standard Three.js WebGLRenderer cleanly (never refuse WebGL2 on failIfMajorPerformanceCaveat or software renderer probes); cap pixelRatio to Math.min(window.devicePixelRatio, 1.5).

## Variables
- [PATISSERIE_NAME] — Patisserie name (default: "Maison Étoile"). Gilded storefront transom name
- [RECIPIENT] — Gift recipient (default: "Camille"). Displayed on the gilded ribbon & gift card
- [SENDER] — Sender signature (default: "Henri"). Signed beneath the greeting
- [GREETING] — Holiday dedication (default: "Sweetest winter evenings and warm lights from Saint-Germain."). Message inside the gift box card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-parisian-patisserie-holiday-window in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-parisian-patisserie-holiday-window?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-parisian-patisserie-holiday-window · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
