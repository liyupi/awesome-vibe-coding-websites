# 3D Porcelain Tea Ceremony Pavilion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a deeply serene, museum-grade **Three.js 3D Japanese Wabi-Sabi Porcelain Tea Ceremony Pavilion** ('[PAVILION_NAME]') hosting honored guest [GUEST_NAME] by [HOST_NAME] beneath hanging scroll motto '[SCROLL_MOTTO]'. Styled in pale hinoki cedar, natural washi parchment, celadon jade, and stoneware charcoal (`#F3EEE4` washi paper UI, `#E7DFD0` tatami linen controls, `#25221E` sumi ink charcoal, `#2E6F4E` ceremonial emerald matcha & celadon glaze, `#B88B44` kintsugi gold lacquer repair veins, `#A83232` winter plum blossom & hanko vermilion seal), architect 24+ modular TypeScript files: (1) **Hinoki Timber & Shoji Pavilion Opening onto a Snowy Zen Courtyard** — woven tatami mat floor, translucent warm-lit sliding *shoji* lattice panels framing a tranquil snow-blanketed garden pond with gentle water ripples, carved granite *toro* stone lantern, mossy rocks, an arching winter plum branch with crimson blossoms dropping drifting petals, and a vertical hanging *kakemono* calligraphy scroll dynamically rendering `[SCROLL_MOTTO]`; (2) **Tactile 4-Step 3D Tea Ceremony Table & Ceramic Glaze Switcher** — low cedar tea tray holding a steaming cast-iron *tetsubin* kettle over glowing charcoal brazier, bamboo *chashaku* scoop, sculpted ribbed bamboo *chasen* whisk, and hand-thrown lathe 3D *chawan* tea bowl switchable across 4 authentic glazes (`Kyoto Celadon`, `Black Raku`, `Kintsugi Gold Vein`, `Shino Snow`); interact step-by-step (`1. Scoop Matcha`, `2. Pour Steaming Water` — animates tilting iron kettle + glistening pouring water arc + curling steam!, `3. Whisk Foam` — move/click bamboo whisk to swirl & build creamy luminous emerald micro-foam across the bowl surface!, `4. Present Bowl to [GUEST_NAME]`); (3) **4 Meditative Cameras & 3 Atmospheric Seasons** — `Pavilion Tatami Hero`, `Chawan Whisk Macro`, `Snowy Courtyard Garden`, and `Shoji Dusk Vista`; switch `Winter Snow Morning` (default sunlit calm!), `Golden Autumn Maple`, and `Moonlit Candle Tea`; (4) **Procedural Bamboo *Shishi-Odoshi*, Pouring Water, Whisk Rustle & Pentatonic Koto Web Audio**; and (5) **Shareable Calligraphy Tea Invitation `#gift=` Link, 2x Editorial Tea Folio PNG & 20s Ceremony `.webm` Export**!

- Audience: Design connoisseurs, mindfulness seekers, Japanese craft enthusiasts, and gift senders looking for a serene, unforgettable interactive work of art.
- Goal: Create an immediate wave of calm beauty—sunlight filtering past shoji frames onto curling kettle steam, kintsugi stoneware, and swirling emerald matcha foam.
- Tone: Museum-grade Japanese wabi-sabi stillness: pale hinoki warmth, jade celadon, soft pouring water, delicate koto plucks, and unhurried presence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/pavilion/ (teaHouseArch.ts hinoki timber posts, woven tatami floor, sliding shoji screens & dynamic `[SCROLL_MOTTO]` hanging scroll, zenCourtyard.ts rippling garden pond, snow-dusted stones, granite toro lantern, crimson winter plum branch, falling snow/petals & 3 seasonal palettes, teaUtensils.ts lathe-turned chawan tea bowl with 4 procedural ceramic/kintsugi glazes, cast-iron tetsubin kettle with animated tilt-pour stream & curling steam, bamboo chashaku scoop & chasen whisk + swirling animated emerald matcha foam shader, teaEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 4-step interactive ceremony choreography & 4 meditative cameras), src/audio/ (chadoAudio.ts Web Audio hollow bamboo shishi-odoshi clack, hot water pour stream, brisk bamboo whisk rustle & sparse pentatonic koto plucks + MediaStreamDestination), src/store/ (teaStore.ts with #gift= encode/decode), src/exporters/ (exportTea.ts 20s Ceremony WebM + 2x Editorial Tea Invitation PNG), and src/components/ (PavilionHeader.tsx, TeaViewport.tsx, RitualStepsDock.tsx, ScrollInvitationDrawer.tsx, ExportModal.tsx).
  - Open immediately in serene sunlit 'Winter Snow Morning' framing the warm hinoki tea tray, steaming cast-iron kettle, gleaming 'Kyoto Celadon' bowl, open shoji view onto the snowy pond & plum branch, and crisp 4-step ritual bar.
  - Include a rich illustrated Canvas2D tea-pavilion fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [PAVILION_NAME] — Tea pavilion title (default: "Seiran Tea Pavilion"). Invented Kyoto-inspired tea house
- [GUEST_NAME] — Invited tea guest (default: "Hana"). Named on the tea invitation scroll
- [HOST_NAME] — Tea host signature (default: "Sora"). Signed with red hanko crest on the invitation
- [SCROLL_MOTTO] — Hanging scroll proverb (default: "Peace in a single quiet bowl."). Rendered on the pavilion's hanging scroll & card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-porcelain-tea-ceremony-pavilion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-porcelain-tea-ceremony-pavilion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-porcelain-tea-ceremony-pavilion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
