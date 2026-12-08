# Hand-Stitched Bridle Leather Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A bespoke real-photo bridle leather saddlery & heirloom luggage atelier showcase for [BRAND] in [CITY] ('[BENCH_NOTE]', '[QUEUE_BADGE]'). Pairs 4 museum-grade leathercraft studio plates with an interactive Bag Silhouette / Hide / Solid Brass Hardware Configurator, a live Leather Patina Age Simulator, and a client-side Monogram Commission Builder.

- Audience: Discerning travel-goods collectors, menswear/womenswear heirloom buyers, bespoke gift seekers, and independent leathercraft ateliers.
- Goal: Make visitors practically smell oak-bark tallow and feel hand-waxed linen saddle stitches while letting them design their own custom piece, preview its 10-year honey patina, and reserve a numbered bench slot.
- Tone: Quiet heritage saddlery — unhurried craft authority, warm tactile leather surfaces, and honest material specifications.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/8977151d-e1cd-4c95-a6b7-8b52181091df/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Persist bespoke commission specs (silhouette, tannage, thread color, brass finish, blind-debossed 3-letter monogram) cleanly in localStorage with zero backend calls.

## Variables
- [BRAND] — Bespoke leather atelier name (default: "Alder & Bridle"). Invented heritage leathercraft house
- [BRAND_SLUG] — Lowercase domain handle (default: "alderandbridle"). Used in atelier email contact
- [CITY] — Workshop origin town/region (default: "Walsall & Somerset"). Craft heritage location
- [BENCH_NOTE] — Core tanning & stitch proof (default: "12-Month Oak-Bark Pit Tanned · Dual-Needle Linen"). Hero craft subheadline
- [QUEUE_BADGE] — Current bench commission queue (default: "Bench #094 · 10-Week Hand-Stitch Queue"). Scarcity craft status badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hand-stitched-bridle-leather-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hand-stitched-bridle-leather-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hand-stitched-bridle-leather-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
