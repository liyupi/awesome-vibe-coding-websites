# Bespoke Architectural Lighting Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sculptural architectural lighting foundry flagship website for [BRAND] ([STUDIO_CITY]), anchored by 4 original Nano Banana luminaire photographs downloaded from https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/. Atmospheric gallery palette: twilight charcoal plaster (#151412), dark limestone surface (#1E1C19), luminous warm alabaster (#F4E7CE), unlacquered brushed brass (#C69B53), warm plaster paper (#F6F2EA), and hairline stone (#332E28). Sections: (1) Minimal Transparent-to-Charcoal Sticky Header with linear-pendant geometric mark + [BRAND], links (#collection, #kelvin-lab, #materials, #trade-configurator), live Color Temp indicator ('2700K · CRI 97+'), and 'Book Showroom' CTA; (2) Full-Bleed Twilight Alabaster Pendant Hero above the fold at 1440x900 using light-hero-alabaster-pendant.webp (glowing Spanish alabaster cylinder suspended over basalt plinth right, calm twilight plaster negative space left holding monumental Cormorant Garamond serif headline '[HERO_HEADLINE]', concise lumen/foundry spec line, 'Explore Luminaires' warm-brass button, and 'Open Kelvin Dimmer Lab' ghost link); (3) Interactive 2200K-4000K Kelvin Dimming & Wall-Wash Atmosphere Lab (#kelvin-lab): paired with light-brass-dimmer-macro.webp — tactile rotary-style Kelvin Temperature slider (2200K Candle / 2700K Warm Gallery / 3000K Museum / 4000K Daylight) + Dimming Intensity slider (5%-100%) dynamically shifting an architectural wall-wash visual luminaire stage's CSS glow hue, radiance bloom, lumen readout, wattage, and shadow softness in real time; (4) Architectural Luminaires & Ribbed Opal Sconces Collection (#collection): showcasing light-blown-glass-sconces.webp + 4 filterable luminaire typologies (Linear Pendants / Wall Sconces / Table Monoliths / Chandeliers) each with clickable 'Trade Spec Tear-Sheet' modal displaying SVG dimensional elevation drawing, UL/CE photometric metrics, and one-click Print Tear-Sheet button; (5) Foundry Craftsmanship & Unlacquered Patina Spread (#materials): pairing light-foundry-bench-patina.webp with interactive material swatch inspector (Spanish Alabaster / Hand-Blown Ribbed Opal / Unlacquered Brass / Oil-Rubbed Bronze); (6) Custom Fixture Configurator & Showroom Consultation Drawer (#trade-configurator): configure Fixture Model, Metal Finish, Diffuser Stone/Glass, and Suspension Drop Length (cm) updating lead time & trade pricing live + 'Save to Project Schedule' list persisted in localStorage + interactive Showroom Consultation drawer modal + minimal footer ([CONTACT_EMAIL], zero calendar years).

- Audience: Interior architects, bespoke hospitality lighting specifiers, luxury residential studios, and sculptural lighting foundries.
- Goal: Deliver an unmistakably poetic, gallery-calm architectural lighting site pairing twilight alabaster photography with a tactile Kelvin dimming lab and printable trade tear-sheets.
- Tone: Luminous, unhurried, museum-tactile, architect-fluent — sculptural stone and warm grazing light.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 architectural lighting photographs from https://media.vibefather.ai/assets/2c489c53-6576-4690-917b-b3e5c2482df5/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Centralize luminaire catalog, photometric specs, Kelvin color-temperature curve data, material swatches, and configurator rules in src/content.ts; persist saved project fixture schedules in localStorage.

## Variables
- [BRAND] — Lighting foundry name (default: "Lumen & Stone"). Fictional sculptural architectural lighting brand
- [STUDIO_CITY] — Foundry city (default: "Milan & Antwerp · Foundry"). Foundry location label
- [HERO_HEADLINE] — Hero editorial headline (default: "Carved alabaster and brass shaped for twilight."). Poetic 6-8 word luminaire headline
- [CONTACT_EMAIL] — Trade showroom email (default: "trade@lumenstone.example"). Fictional architectural trade contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-architectural-lighting-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-architectural-lighting-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-architectural-lighting-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
