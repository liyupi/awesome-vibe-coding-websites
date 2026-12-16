# Christmas Pop-Up Paper Theater

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinary, heirloom-quality Victorian Cut-Paper Pop-Up Christmas Theater & Sendable Gift Studio by [STUDIO_NAME], opening on an already-unfolded golden-backlit spread dedicated to [RECIPIENT_NAME] from [SENDER_NAME] titled '[GIFT_HEADLINE]'. Styled like a museum-grade illuminated paper shadowbox on a warm mahogany & velvet desk (`#171110` study table, `#FBF6EC` deckle-edge cotton rag cardstock, `#A6262F` Venetian crimson ribbon, `#1E4638` deep fir, `#D4A853` hot-stamped gold foil, warm `#FFB85C` backstage LED glow), engineer a rich multi-module WebGL/Three.js + Canvas2D pop-up engine: (1) **5 Turnable Kirigami Pop-Up Chapters** (`01 · Snow-Arched Pine Forest`, `02 · Lantern Alpine Hamlet`, `03 · Hearthside Toymaker Mantel`, `04 · Midnight Sleigh & Constellation Sky`, `05 · Engraved Gold-Foil Dedication`), each composed of **7 precision depth-layered paper silhouettes** mounted on animated folding V-hinges that physically rise up (`0° → 180°` fold slider or smooth chapter-turn choreography) with real directional cast paper shadows, procedural fibrous cotton-paper normal/bump texture, and warm amber backlit window apertures; (2) **Silky Parallax & Clickable Story Charms** — smooth damped pointer/drag orbit parallax letting visitors peek between paper arches, drifting depth-sorted snow particles passing in front of and behind cut-paper trees, plus 3 interactive clickable charms per chapter (chimney owl flutter, twinkling North Star chime, sleigh-bell burst, hearth ember flare, secret love-note ribbon); (3) **Procedural Web Audio Paper-Fold & Celesta Soundscape** — tactile crisp paper crease/turn foley when changing chapters, warm shimmering celesta music-box arpeggios across 4 original winter melodies, gentle hearth/wind ambience slider, and mute-safe gesture unlock; (4) **Gift Personalization Studio & Recipient Unwrap Mode** — toggle between *Theater Stage* (clean full-bleed gift experience) and *Customize Gift* drawer to edit Recipient, Sender, Headline, 3-line Dedication Letter, Backlight Warmth, Snowfall Density, and 4 Luxury Paper Editions (`Heirloom Ivory & Crimson`, `Prussian Midnight & Gold`, `Nordic Pine & Birch`, `Champagne Frost`), encoding the entire customized theater into a **zero-backend shareable `#gift=` URL** (which opens directly in Recipient Unwrap Mode with an animated ribbon-lift intro!); and (5) **Genuine Offline Keepsake Exports** — real **`MediaRecorder` 60fps Animated Pop-Up Greeting `.webm`** with synced celesta audio, **2x High-DPI Printable Greeting Card `.png`** (with gold-foil frame & dedication), and JSON gift backup.

- Audience: Design lovers, couples, families, creatives, and brands wanting to send an unforgettable tactile interactive Christmas keepsake instead of flat e-cards.
- Goal: Make visitors feel the awe of holding an illuminated handmade Victorian paper theater in their browser, customize it in 30 seconds, and share it as a heartfelt holiday gift.
- Tone: Warm, poetic, tactile museum craftsmanship: paper fiber, gold-foil typography, amber lantern glow, and delicate celesta chimes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700, 600-italic), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 18+ modular TypeScript files across src/engine/ (paperTextures.ts procedural cotton-rag fiber + deckle-edge alpha masks + gold foil specular canvas textures, chapterSilhouettes.ts high-detail procedural SVG/Path2D die-cut silhouette generators for all 5 chapters x 7 depth layers including layered pine bows, alpine roofs with cut-out glowing windows, Victorian mantel clock/stockings, reindeer sleigh silhouette, constellation filigree & botanical wreath, popupStage.ts Three.js hinged paper-plane geometry with shadow-casting directional light, backstage amber volumetric light planes, snow particle layers, raycasted clickable story charms & smooth camera parallax, paperAudio.ts procedural Web Audio celesta music box + crisp paper-turn noise envelope + sleigh bell chimes + MediaStreamDestination capture, filmExporter.ts real 60fps WebM & 2x Printable Card PNG generator), src/presets/ (chapters.ts, paperEditions.ts), src/store/ (theaterStore.ts with #gift= URL base64url encode/decode & localStorage), and src/components/ (TopHeader.tsx, TheaterCanvas.tsx, ChapterRail.tsx, GiftCustomizerDrawer.tsx, DedicationOverlay.tsx, ShareExportModal.tsx).
  - Open immediately onto Chapter 02 ('Lantern Alpine Hamlet') already unfolded to 100% with glowing backlit alpine cottages, layered cream/crimson/pine cut-paper arches, gold-foil '[GIFT_HEADLINE]' title banner, and subtle snow drifting through warm amber rays so the hero desktop & mobile screenshots look breathtaking.
  - Ensure graceful Canvas2D parallax fallback if WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 chapters, fold lever scrubbing, paper edition switching, charm clicking, gift URL generation, and export modal.

## Variables
- [STUDIO_NAME] — Paper theater atelier name (default: "Atelier Papier"). Invented stationery atelier brand
- [RECIPIENT_NAME] — Gift recipient name (default: "Clara"). Person receiving the Christmas theater
- [SENDER_NAME] — Gift sender name (default: "Arthur & Mei"). Who the holiday gift is from
- [GIFT_HEADLINE] — Pop-up theater title (default: "A Winter Eve Keepsake"). Gold-foil title displayed on the theater proscenium
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/christmas-pop-up-paper-theater in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/christmas-pop-up-paper-theater?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/christmas-pop-up-paper-theater · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
