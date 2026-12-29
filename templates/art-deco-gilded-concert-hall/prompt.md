# Art Deco Gilded Concert Hall

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An opulent museum-grade Art Deco symphony palace and grand cinema specimen website for [BRAND], anchored by a deep obsidian-emerald velvet ground, stepped sunburst champagne gold borders, wide-tracked geometric Art Deco display typography, custom SVG fan and chevron architectural ornaments, an interactive tiered auditorium seating and acoustics explorer, seasonal concert program cards, and subtle Web Audio harp and celesta chime accents with an explicit mute toggle.

- Audience: Symphony patrons, architectural heritage enthusiasts, grand cinema audiences, gala hosts, and cultural institutions seeking timeless Art Deco digital craft.
- Goal: Evoke the ceremonial acoustics and gilded architectural symmetry of a flagship concert palace while guiding visitors to explore seating acoustics and reserve seasonal gala seats.
- Tone: Ceremonial, cultivated, poised, and luminous — written like a gilded concert hall program monograph with exact acoustic and musical detail.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), clsx (MIT), @fontsource/cinzel (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/josefin-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so the static bundle runs cleanly from any relative subpath without source maps.
  - Import @fontsource/cinzel (400, 500, 600, 700), @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/josefin-sans (300, 400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx with zero external font CDNs.
  - Define CSS custom properties and Tailwind theme colors in src/index.css and tailwind.config.ts for Obsidian Emerald Velvet, Malachite Salon, Ivory Marble, Sunburst Champagne Gold, Burnished Brass, Antique Bronze, and Crimson Velvet Loge.
  - Implement a procedural Web Audio API sound engine in src/lib/chimes.ts using gentle sine + triangle harmonic envelopes (pentatonic harp plucks in D major and soft brass celesta chimes at low gain), muted by default and activated strictly after explicit user click on the header Acoustic Chimes toggle.
  - Centralize all venue metadata, auditorium tiers, acoustic curves, seat map blocks, seasonal concert programs, architectural specifications, and gala reservation details inside src/content.ts.
  - Include a clean @media print stylesheet for printing a gilded keepsake seat pass preview directly from the browser.

## Variables
- [BRAND] — Concert hall and grand cinema palace name (default: "Palais Aurelia Grand Hall"). Fictional opulent Art Deco symphony palace name.
- [VENUE_DISTRICT] — Boulevard address and cultural district (default: "42 Boulevard Lumiere · Grand Canal Quarter"). Fictional grand boulevard location.
- [RESIDENT_ENSEMBLE] — Resident philharmonic orchestra name (default: "Aurelia Philharmonic & Brass Ensemble"). Fictional house orchestra performing the seasonal cycle.
- [PRIMARY_CTA] — Primary header and hero action label (default: "Explore Hall & Seats"). Concise button text scrolling to or opening the auditorium explorer.
- [BOX_OFFICE_EMAIL] — Concierge and box office email (default: "boxoffice@palais-aurelia.example"). Fictional box office contact address.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/art-deco-gilded-concert-hall in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/art-deco-gilded-concert-hall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/art-deco-gilded-concert-hall · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
