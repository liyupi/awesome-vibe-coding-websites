# Handcrafted Kitchen Knife Forge

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dramatic, tactile dark-forge craft atelier website for [BRAND] ([FORGE_LOCATION]), led by master bladesmith [MASTER_SMITH] forging [SIGNATURE_STEEL] culinary knives ([LEAD_TIME]). Anchored by 4 real forge photography plates alongside an interactive Blade Profile & Handle Configurator, a Waterstone Honing Guide, and a Commission Allocation Estimator.

- Audience: Executive chefs, culinary collectors, and discerning home cooks commissioning hand-forged heirloom kitchen knives.
- Goal: Convey museum-grade metallurgical mastery immediately above the fold while letting chefs dial in blade silhouette, core steel, and handle wood before requesting a forge slot.
- Tone: Quiet elemental mastery — charcoal soot, warm glowing ember, brushed brass, zero loud e-commerce hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/509ef148-ffde-4f8b-85bd-2111047fb269/ into public/images/ and reference via relative ./images/... paths
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Store 4 blade profiles, 3 steel claddings, 3 handle woods, waterstone grit specs, and forge steps in src/content.ts keyed off [BRAND], [FORGE_LOCATION], [MASTER_SMITH], [SIGNATURE_STEEL], and [LEAD_TIME], persisting saved custom blade builds in localStorage

## Variables
- [BRAND] — Blacksmith forge name (default: "Kurogane Forge"). Invented culinary knife forge brand
- [FORGE_LOCATION] — Workshop origin line (default: "Mountain Charcoal Forge · Hand-Hammered"). Displayed in masthead
- [MASTER_SMITH] — Head bladesmith name (default: "Haruto Sato"). Fictional master bladesmith
- [SIGNATURE_STEEL] — Flagship steel specification (default: "63 HRC Folded High-Carbon Core"). Hero craft spec pill
- [LEAD_TIME] — Commission queue lead time (default: "12-Week Seasonal Allocation"). Displayed on commission estimator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/handcrafted-kitchen-knife-forge in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/handcrafted-kitchen-knife-forge?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/handcrafted-kitchen-knife-forge · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
