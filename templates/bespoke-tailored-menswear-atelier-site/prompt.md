# Bespoke Tailored Menswear Atelier Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-fashion bespoke menswear tailoring house flagship designed in a sharp Runway Lookbook aesthetic. Features bespoke full-bleed editorial suit and cloth photography, an interactive wool/cashmere fabric swatch loupe inspector, a live lapel and interior monogram configurator, a numbered lookbook dossier, and a private fitting appointment booking flow.

- Audience: Bespoke menswear clients, executives commissioning tailored wardrobes, grooms, stylists, and luxury textile connoisseurs.
- Goal: Project sartorial authority and runway-editorial restraint while letting prospective clients inspect cloth weave geometry, personalize jacket architecture, and schedule private salon fittings.
- Tone: Razor-sharp, authoritative, unhurried, and architectural—evoking European and Milanese pattern-cutting rooms in crisp monochrome with silk-lining warmth.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bodoni-moda (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly.
  - Import @fontsource/bodoni-moda (400, 500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and map them in tailwind.config.ts.
  - Store all cloth swatch specifications, lapel/lining configuration options, lookbook captions, atelier hours, FAQs, and image paths inside src/content.ts.
  - Persist the client's saved bespoke jacket specification and latest private fitting dossier in localStorage under a key derived from [BRAND].

## Variables
- [BRAND] — Tailoring house name (default: "Maison Varek"). Fictional bespoke menswear atelier name
- [CITY] — Atelier city and address (default: "18 Corso Velluto, Milan"). Address printed in header meta and fitting dossier
- [TAGLINE] — Editorial manifesto subtitle (default: "Full-canvas silhouettes cut by hand from individual paper patterns, shaped across three private atelier fittings."). 1–2 authoritative sentences
- [MASTER_CUTTER] — Head master cutter (default: "Matteo Valenti"). Fictional master cutter credited in tailoring specs
- [PRIMARY_CTA] — Primary hero CTA (default: "Request Private Fitting"). Opens the private fitting booking drawer or scrolls to booking
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-tailored-menswear-atelier-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-tailored-menswear-atelier-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-tailored-menswear-atelier-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
