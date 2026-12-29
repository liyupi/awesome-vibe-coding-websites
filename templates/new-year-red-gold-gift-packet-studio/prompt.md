# New Year Red-Gold Gift Packet Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a high-craft neo-Chinese vermilion-crimson and embossed champagne-gold digital New Year & Lunar New Year gift packet and blind-box voucher studio crafted with luxury fashion house refinement (zero cheap clipart). Visitors customize tactile silk-cotton packet finishes, sculpted metallic crests, layered foil blessings, and four interactive scratch-to-reveal experience vouchers (Dinner on Me, Weekend Getaway, Coffee Month, Secret Wish), pull the woven gold silk drawstring or crack the embossed metallic crest with spring physics amid glowing amber lantern particles and procedural Web Audio silk rustle + festive bell chimes, share a self-contained #gift= recipient link, and export a crisp 2x PNG keepsake gift card.

- Audience: Gift-givers, partners, families, founders, and creative studios sending an elevated, tactile digital New Year or Lunar New Year red packet and bespoke experience vouchers without cheap cartoon clipart.
- Goal: Create an unforgettable luxury neo-Chinese gifting studio that opens directly onto a tactile vermilion-and-champagne-gold gift packet with interactive silk drawstring spring physics, layered foil reveal, authentic Canvas scratch-off gift vouchers, #gift= URL reconstruction, procedural Web Audio foley, and crisp 2x PNG keepsake export.
- Tone: Luxury neo-Chinese couture paper maison — Imperial Cinnabar silk-cotton weave, architectural Huiwen & Ruyi geometry, hot-stamped champagne gold foil, warm Xuan rice-paper light, and refined, heartfelt seasonal blessings.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds deploy cleanly under any subpath with zero source maps.
  - Import self-hosted @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 600-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx so DOM typography and the 2x offline HTML5 Canvas PNG keepsake card exporter render exact bundled typefaces offline.
  - Centralize all default brand variables, 4 couture packet paper finishes, 5 architectural gold-foil crest specs, 3 poetic New Year & Lunar New Year blessing presets, 4 default scratch-to-reveal experience vouchers (Dinner on Me, Weekend Getaway, Coffee Month, Secret Wish) plus optional swap presets, and UI labels in src/content.ts.
  - Organize modular TypeScript files cleanly: src/types.ts, src/content.ts, src/audio/packetFoley.ts (100% procedural Web Audio API foley — woven silk drawstring rustle via filtered noise sweep, brass crest latch snap, festive pentatonic bronze-bell & celesta opening chime, metallic scratch-foil micro-shimmer, and voucher reveal sparkle, with instant mute toggle), src/utils/giftCodec.ts (UTF-8 safe base64url #gift= URL hash encoder/decoder with graceful fallback & localStorage autosave), src/components/LanternEmbersCanvas.tsx (lightweight 60fps ambient glowing amber lantern particle field respecting prefers-reduced-motion), src/components/FoilCrestEmblem.tsx (5 bespoke architectural neo-Chinese SVG metallic relief crests with sheen highlight), src/components/GiftPacketStage.tsx (tactile crimson silk-cotton packet with interactive draggable woven gold drawstring spring physics, tap-to-crack crest seal, and 3D Ruyi-curve flap opening), src/components/ScratchVoucherCard.tsx (interactive HTML5 Canvas metallic gold scratch-off foil card with pointer/touch brush clearing, automatic 45% unlock completion, gold-spark burst, and accessible Reveal button), src/components/PacketCraftPanel.tsx (compact 3-tab studio customization console), src/components/AtelierTopBar.tsx, and src/export/keepsakeCardExporter.ts (dedicated 2x high-DPI 1600x2160 Canvas PNG keepsake card renderer).
  - Include a clean @media print stylesheet in src/index.css hiding studio chrome and printing the embossed blessing card and gift vouchers cleanly on one page.
  - Verify npx tsc --noEmit && npm run build cleanly with zero errors and confirm crisp layout and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Couture gifting maison name (default: "Cinnabar & Silk Maison"). Fictional luxury neo-Chinese stationery house shown on the atelier header, packet backstamp, and keepsake seal.
- [SENDER_NAME] — Default gift sender name (default: "Mei-Ling Zhou"). Fictional sender signed on the embossed foil blessing slip and gift voucher cards.
- [RECIPIENT_NAME] — Default gift recipient name (default: "David & Hannah"). Recipient dedication printed on the crimson packet plaque and inner gold-foil blessing.
- [BLESSING_HEADLINE] — Primary foil blessing headline (default: "Warmth, Wonder & Bright Horizons"). Evergreen New Year & Lunar New Year blessing headline stamped in champagne gold foil (zero calendar years).
- [PACKET_EDITION] — Atelier seasonal edition subtitle (default: "New Year & Lunar New Year · Silk-Foil Gift Packet"). Evergreen seasonal edition caption with zero hardcoded calendar years or fixed dates.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-red-gold-gift-packet-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-red-gold-gift-packet-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-red-gold-gift-packet-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
