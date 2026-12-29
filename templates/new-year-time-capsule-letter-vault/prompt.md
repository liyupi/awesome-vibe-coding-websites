# New Year Time Capsule Letter Vault

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a museum-grade heirloom mechanical brass-dial New Year time capsule & letter-to-future-self vault studio. Visitors compose a heartfelt letter, three structured annual promises, and keepsake intention tags on procedural cotton rag stationery, stamp a molten gold or vermilion wax seal with custom engraved emblems, spin an interactive tactile rotary brass combination dial with procedural Web Audio safe clicks to seal and lock the vault, share the complete sealed capsule via a self-contained #capsule= URL hash with live dynamic countdown and ceremonial wax-break unseal animation, and export a print-ready 2x PNG keepsake card or clean @media print heirloom letter.

- Audience: Thoughtful gift-givers, journalers, couples, families, and creative studios crafting an unforgettable digital New Year letter-to-future-self keepsake or interactive time-locked greeting.
- Goal: Deliver a tactile luxury stationery and horological desk experience that opens immediately onto a richly composed cotton letter folio and gleaming rotary brass combination vault, guides visitors effortlessly from Compose to Sealed Vault to Ceremonial Unseal, reconstructs shared #capsule= URLs with zero backend, and exports crisp archival PNG and print-ready PDF keepsakes.
- Tone: Quiet luxury bookbinder and horological atelier — warm sunlit cotton rag paper, stitched dark walnut leather blotter, anisotropic brushed brass hardware, molten sealing wax, and deeply human, unhurried prose.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds deploy cleanly under any subpath with zero source maps.
  - Import self-hosted @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic, 600-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx so both DOM typography and the 2x offline HTML5 Canvas keepsake PNG exporter render exact bundled typefaces offline.
  - Centralize all default brand variables, 3 pre-written heirloom letter presets, default annual promises, keepsake mood tag options, archival cotton paper palettes, molten wax color styles, 5 engraved emblem definitions, and unlock horizon options in src/content.ts.
  - Organize modular TypeScript files cleanly: src/types.ts, src/content.ts, src/audio/vaultFoley.ts (100% procedural Web Audio API foley — metallic brass detent ticks, tumbler bolt clunk, molten wax stamp press, wax crack snap, and warm harmonic celesta unlock chord, muted cleanly by toggle), src/utils/capsuleCodec.ts (UTF-8 safe base64url #capsule= URL hash encoder/decoder with validation & localStorage autosave), src/utils/countdown.ts (pure dynamic new Date() relative unlock countdown calculator with zero hardcoded calendar years or fixed date strings), src/export/keepsakeExporter.ts (dedicated 2x high-DPI Canvas archival stationery PNG renderer at 1600x2160 with paper fiber grain, blind-debossed frame, monogram, letter body, 3 promises, tags, and dimensional wax seal), src/components/AtelierHeader.tsx, src/components/StationeryFolio.tsx, src/components/BrassVaultDial.tsx, src/components/VaultControlsPanel.tsx, src/components/WaxSealEmblem.tsx, src/components/SealedEnvelopeStage.tsx, and src/components/ExportKeepsakeModal.tsx.
  - Include a dedicated @media print stylesheet in src/index.css that hides all interactive chrome, desk panels, dial controls, and toolbars while formatting the cotton rag letter folio, 3 annual promises, keepsake tags, and vector wax seal as a balanced, crisp single-page heirloom letter ready for Save as PDF.
  - Verify npx tsc --noEmit && npm run build with zero warnings or errors and confirm zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Heirloom stationery house name (default: "Alder & Brass Atelier"). Fictional bookbinder and horological stationery brand displayed on the embossed crest, header nameplate, and vault plate.
- [SENDER_NAME] — Default letter author name (default: "Eleanor Vance"). Fictional sender signature pre-filled on the default New Year time capsule letter.
- [RECIPIENT_NAME] — Default letter recipient salutation (default: "My Future Self"). Recipient displayed in the opening salutation and sealed brass nameplate.
- [VAULT_SUBTITLE] — Atelier edition subtitle (default: "New Year Time Capsule · Sealed Cotton Folio"). Evergreen edition line with zero hardcoded calendar years or dates.
- [DEFAULT_WAX_COLOR] — Default molten wax color key (default: "vermilion"). Initial molten sealing wax hue on load: vermilion, gold, forest, or midnight.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-time-capsule-letter-vault in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-time-capsule-letter-vault?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-time-capsule-letter-vault · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
