# Artisan Kyoto Matcha Ceremony Storefront

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An artisanal Kyoto single-cultivar ceremonial matcha and handcrafted chawan DTC storefront in a Neo-Zen / Neo-Chinese organic paper aesthetic. Features bespoke sunlit macro matcha photography, an interactive cultivar flavor-profile selector with SVG sensory chart, a ceremonial Usucha/Koicha whisking timer, a subscription tin configurator, and a slide-out cart drawer.

- Audience: Specialty tea enthusiasts, home matcha practitioners, boutique cafe buyers, and design-minded culinary gift shoppers.
- Goal: Educate buyers on single-cultivar terroir and ceremonial whisking craft while driving repeat tin subscriptions and handcrafted teaware purchases.
- Tone: Serene, precise, botanical, and reverent toward craft—combining gallery editorial calm with effortless direct-to-consumer clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static output works under any nested hosting path.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all cultivar tasting profiles, whisking timer sequences, subscription pricing tiers, teaware items, FAQs, and image paths inside src/content.ts.
  - Persist shopping bag items and active cultivar selection in localStorage using a key derived from [BRAND].

## Variables
- [BRAND] — Matcha atelier name (default: "Kirioka Tea Atelier"). Fictional Kyoto ceremonial matcha house name
- [ORIGIN] — Growing region label (default: "Uji River Valley · Kyoto"). Origin shown in header stamp and mill dossier
- [TAGLINE] — Hero botanical statement (default: "Single-cultivar first-harvest tencha shaded under reed screens and stone-milled to order in small granite batches."). Concise hero paragraph
- [MILL_MASTER] — Head tea miller (default: "Haruto Sato"). Fictional artisan credited in the stone-mill section
- [PRIMARY_CTA] — Primary hero CTA (default: "Build Matcha Subscription"). Scrolls smoothly to the tin subscription configurator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/artisan-kyoto-matcha-ceremony-storefront in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/artisan-kyoto-matcha-ceremony-storefront?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/artisan-kyoto-matcha-ceremony-storefront · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
