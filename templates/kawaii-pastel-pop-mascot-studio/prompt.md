# Kawaii Pastel Pop Mascot Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A joyful kawaii pastel cute-pop digital stationery and sticker craft studio website for [BRAND] at [SHOP_CORNER]. Grounded on creamy milk white (#FFFDF9) and soft peach cream (#FFF4EA) painted with strawberry milk pink (#FF8FAB), buttercup yellow (#FFE066), mint soda (#80ED99), blueberry sky pastel (#A2D2FF), and cozy 2.5px espresso-brown rounded borders and text (#432818) with offset hard pastel shadows, the studio pairs bouncy Fredoka display typography and friendly Nunito copy with 100% original bespoke inline SVG cloud/mochi/star/froglet/pudding mascot stickers (zero third-party character likeness), an interactive Hero Kawaii Sticker Blister-Pack Showcase with 3 stationery theme moods, a centerpiece Interactive Drag-and-Stamp Sticker Sheet Designer (stamp from 8 bespoke SVG mascots, drag placed stickers via pointer events, customize paper backing pattern, title, sticker scale & tilt, save to localStorage, and export a genuine offline 2x high-DPI PNG via HTML5 Canvas), four tactile stationery craft kit cards with an interactive Craft Basket counter, a Kawaii Pastel Pop design grammar section with copyable candy swatches, and a visible gesture-gated Web Audio xylophone pop sound toggle.

- Audience: Indie sticker shops, stationery and journal makers, playful consumer apps, character illustrators, and frontend makers crafting joyful pastel-pop interactive web toys.
- Goal: Capture the tactile delight of glossy Japanese-inspired pastel die-cut sticker sheets, chunky espresso-brown storybook outlines, and bouncy studio crafting in a 100% original pure-code web experience with genuine offline PNG export.
- Tone: Joyful, cozy, bouncy, and lovingly hand-crafted—full of sweet stationery charm, crisp die-cut polish, and tactile playfulness with strictly zero calendar years or copyrighted character references.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/fredoka (OFL-1.1), @fontsource/nunito (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/fredoka (500, 600, 700), @fontsource/nunito (500, 600, 700, 800), and @fontsource/jetbrains-mono (500, 600) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Define kawaii stationery craft utilities in src/index.css: subtle creamy dot-grid stationery canvas (.stationery-dot-bg), signature 2.5px espresso-brown rounded borders (.kawaii-card with border: 2.5px solid #432818 and offset hard pastel/espresso shadows like 4px 4px 0 #432818 or 5px 5px 0 #FF8FAB), tactile press-down active detents (translate(2px, 2px)), scalloped pastel tape dividers, and cute spring-bounce hover keyframes disabled cleanly under prefers-reduced-motion.
  - Implement src/components/MascotStickers.tsx providing 8 100% original, ultra-charming geometric die-cut SVG mascot stickers (each rendered with a thick cream #FFFDF9 die-cut border outline, cozy #432818 espresso linework, rosy #FF8FAB blush cheeks, and glossy sparkle highlights—strictly original shapes, zero likeness to real franchises): (1) Mochi Cloud Buddy, (2) Sleepy Buttercup Star, (3) Mint Soda Froglet, (4) Strawberry Milk Pudding, (5) Blueberry Teacup Cub, (6) Sugar Ribbon Bow, (7) Peach Crescent Dreamer, and (8) Happy Postcard Envelope. Export both React SVG components AND pure standalone SVG string builders so the offline Canvas PNG exporter can draw every mascot at crystal-clear 2x resolution without tainting the canvas.
  - Implement src/components/StickerSheetDesigner.tsx rendering the centerpiece interactive Drag-and-Stamp Sticker Sheet Designer: pre-populated on first load with 5 playfully composed stickers on a bordered stationery sheet, supporting 4 sheet paper patterns ('Cream Grid', 'Strawberry Polka', 'Mint Checker', 'Buttercup Stripes'), live editable sheet title input, click-to-stamp using the active mascot from the 8-sticker tray, smooth pointer-event drag repositioning inside sheet bounds, sticker selection ring with scale ('S' / 'M' / 'L'), rotation (-18° to +18°), duplicate, and delete controls, 'Reset Cute Layout' & 'Clear Sheet' buttons, full localStorage persistence, and a genuinely working 'Export Sticker Sheet PNG' button that renders the paper backing, decorative border, custom title text, and all stamped SVG stickers onto a 2x offscreen HTML5 Canvas and triggers a clean browser PNG download.
  - Implement src/lib/xylophoneAudio.ts using the Web Audio API to synthesize cheerful, soft pentatonic xylophone / marimba pop notes (bright sine + subtle 3rd-harmonic overtone bell pops across C5–E5–G5–A5–C6–D6, plus a twinkling 3-note arpeggio on PNG export and gentle pop on sticker stamp/drop), initialized strictly after a user gesture and controlled by a visible top-bar Xylophone Audio toggle.
  - Centralize all shop copy, 8 mascot sticker definitions, default initial sticker sheet composition, 4 stationery craft packs (price, contents, badge color, SVG preview type), 3 hero stationery mood themes, and Kawaii grammar essays in src/content.ts, persisting placed stickers, sheet theme/title, and Craft Basket items in localStorage.

## Variables
- [BRAND] — Fictional kawaii pastel stationery and sticker craft studio name (default: "MochiCloud Craft Shop"). Fictional joyful pastel sticker shop or kawaii digital stationery studio name.
- [TAGLINE] — Hero pastel stationery storefront welcome line (default: "Bouncy pastel die-cut stickers, cozy stationery sheets, and cheerful pocket mascots ready to stamp, arrange, and export."). Sweet, concise one-sentence welcome beneath the rounded Fredoka headline.
- [SHOP_CORNER] — Fictional craft studio neighborhood or booth label (default: "Clover Arcade · Booth 12"). Invented charming shop corner with no real brand or calendar year.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Open Sticker Studio"). Smoothly scrolls to the Interactive Drag-and-Stamp Sticker Sheet Designer.
- [CONTACT_EMAIL] — Fictional craft shop contact email (default: "studio@mochicloud-craft.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kawaii-pastel-pop-mascot-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kawaii-pastel-pop-mascot-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kawaii-pastel-pop-mascot-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
