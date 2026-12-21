# Vinyl Record Shop & Listening App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an irresistibly cozy, tactile **Boutique Vinyl Record Shop & Turntable Listening App** ('[SHOP_NAME]') gifting a curated LP pressing to [RECIPIENT_NAME] from [SENDER_NAME] with handwritten sleeve dedication '[SLEEVE_NOTE]'. Styled like a sunlit Tokyo Jazz Kissa listening bar (`#F5EFE4` warm archival sleeve cream, `#E8DEC9` listening-bar linen, `#261A14` roasted walnut record crate & ink, `#C83E2B` audiophile cartridge vermilion, `#D9A441` machined brass tonearm & gold obi-strip, `#1F4A42` emerald vinyl accent), architect 24+ modular TypeScript files: (1) **Interactive 3D Perspective Wooden Record Crate (8 Bespoke Illustrated Albums!)** — physically flip forward/backward through 8 original boutique LP sleeves (`01 · Midnight Kissa Jazz`, `02 · Copacabana Rain Bossa`, `03 · Fireside Holiday Swing`, `04 · Kyoto Station Lo-Fi`, `05 · Neon Expressway Synth`, `06 · Vienna Winter Strings`, `07 · Fjord Ambient Drift`, `08 · Velvet Analog Soul`), each displaying unique procedural Canvas2D/SVG modernist album artwork, Japanese-inspired gold Obi-Strip, translucent vinyl colorway (`Amber Gold`, `Ruby Smoke`, `Cobalt Ice`, `Emerald Splatter`, `Cream Marble`, etc.), and crisp liner notes; (2) **Direct-Drive Listening Station Canvas (`60fps`)** — selecting a record animates the colored vinyl sliding smoothly out of its jacket onto the brushed-metal platter; clicking **`Drop Needle / Play`** swings the articulated brass tonearm smoothly onto the spinning grooves with authentic stylus drop `thump-kshhh!`, rotating specular light-sheen grooves, live `33 / 45 RPM` & `±8% Pitch` fader, interactive **Platter Drag Cue/Scratch**, and subtle analog VU level needles; (3) **8 Distinct Procedural Web Audio Musical Compositions + Vinyl Crackle Engine** — every single one of the 8 albums triggers its own distinct chord progression, timbre, tempo & rhythm pattern (Rhodes/upright jazz, nylon bossa, sleigh-bell holiday swing, dusty lo-fi Rhodes, Juno arpeggio synthwave, warm string quartet, glacial pad, Rhodes soul) layered under controllable `Vinyl Crackle` & `Warmth EQ`; and (4) **Handwritten Gift Mixtape Sleeve (`#gift=`), 2x Collector LP Jacket PNG & Spinning Vinyl `.webm` Reel Export**!

- Audience: Music lovers, audiophiles, indie designers, mobile-app fans, and friends sharing curated musical gifts.
- Goal: Make flipping through a wooden crate of gorgeous album sleeves and dropping the needle on 8 distinct colored vinyls feel effortlessly warm, authentic, and addictive.
- Tone: Tokyo Jazz Kissa analog warmth: sunlit cream paper, hand-rubbed walnut crates, glistening colored vinyl grooves, and inviting musical craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/fraunces (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/shop/ (catalogData.ts 8 original records with distinct vinyl colors, BPMs, keys, tracklists & liner notes, AlbumArtCanvas.tsx bespoke procedural Canvas2D/SVG cover art for all 8 albums, RecordCrate3D.tsx interactive 3D perspective crate browser with flip physics & slide-out disc animation, TurntableCanvas.tsx 60fps direct-drive platter with translucent colored vinyl grooves, spinning center label, specular sheen, articulated brass tonearm & draggable platter scratch/cue), src/audio/ (vinylSynthEngine.ts 8 genuinely distinct procedural Web Audio genre loops + needle-drop foley + adjustable dust crackle + 33/45 RPM pitch scaling + MediaStreamDestination), src/store/ (shopStore.ts with #gift= curated record dedication codec), src/exporters/ (exportVinyl.ts 2x Collector LP Cover & Obi-Strip PNG + 15s Spinning Vinyl WebM), and src/components/ (ShopHeader.tsx, ListeningDeckControls.tsx, LinerNotesCard.tsx, GiftSleeveModal.tsx, ExportModal.tsx).
  - Open immediately in sunlit warm-cream Kissa aesthetics with '01 · Midnight Kissa Jazz' poised on the direct-drive walnut turntable beside the browsable 8-record wooden crate and a prominent vermilion 'Drop Needle · Play LP' CTA.
  - Ensure ZERO calendar years on record labels or catalog codes, crisp 390x844 mobile record-shop listening ergonomics, zero console errors, and zero <a href='./'> links.

## Variables
- [SHOP_NAME] — Boutique record shop name (default: "Kissa Wax Records"). Invented Tokyo-inspired vinyl listening shop
- [RECIPIENT_NAME] — Dedicated listener name (default: "Maya"). Handwritten on the gift LP Obi-strip & sleeve
- [SENDER_NAME] — Curator signature (default: "Kenji"). Signed on the curated vinyl gift card
- [SLEEVE_NOTE] — Handwritten sleeve note (default: "Drop the needle, pour something warm, and let Side A spin."). Note displayed on the gift sleeve & PNG
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vinyl-record-shop-listening-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vinyl-record-shop-listening-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vinyl-record-shop-listening-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
