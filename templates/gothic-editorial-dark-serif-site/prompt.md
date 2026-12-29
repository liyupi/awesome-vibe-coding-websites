# Gothic Editorial Dark Serif Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dramatic neo-gothic rare-book press and nocturnal perfumery website for [BRAND] located at [PRESS_ADDRESS]. Built on pitch velvet obsidian (#09080A) and raised cloister slate (#131116) accented with bone parchment ink (#EAE4D7), deep oxblood crimson (#8C1D2C), rubricated wax crimson (#B82D40), pewter silver hairline borders (#3A363D), and weathered limestone secondary prose (#B8B0A4), the site weaves bespoke inline SVG pointed lancet-arch dividers and multi-ring cathedral rose-window geometry with stately high-contrast display serifs (Cinzel and Cormorant Garamond), a silky pointer-following candlelight radial vignette with selectable illumination modes, a hero Cathedral Rose-Window Lancet Vitrine, a centerpiece interactive Manuscript Folio & Nocturnal Perfume Explorer (4 double-page spreads with bespoke SVG woodcut plates, scent accord rings, toggleable marginalia, wax-seal selector, and localStorage collector bookmarking), a four-card Apothecary & Bindery Cabinet with expandable dossiers, a Gothic editorial design grammar section with click-to-copy material swatches, and a visible gesture-gated Web Audio pipe-organ chord chime toggle.

- Audience: Rare-book letterpress studios, niche nocturnal perfumery houses, literary imprints, dark luxury cultural venues, and frontend craftspeople exploring neo-gothic editorial design systems.
- Goal: Translate the austere majesty of pointed cathedral tracery, oxblood rubricated manuscripts, and candlelit stone cloisters into a tactile, zero-CDN interactive web experience crafted 100% in pure code.
- Tone: Solemn, poetic, architectural, and tactile—steeped in rag-paper bookbinding, smoked myrrh resin, wrought-iron filigree, and hushed nocturnal ceremony, with strictly zero calendar years or dated events.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/cinzel (400, 500, 600, 700), @fontsource/cormorant-garamond (400, 500, 600, 400-italic, 600-italic), and @fontsource/inter (400, 500, 600) directly in src/main.tsx so all fonts bundle locally into dist/ with zero external CDN requests.
  - Define an obsidian micro-velvet grain overlay (.obsidian-vellum-grain), pointer-following candlelight radial vignette (.candlelight-vignette driven by smooth requestAnimationFrame CSS variables --candle-x / --candle-y supporting three selectable illumination intensities: Tallow Glow, Oxblood Vespers, and Silver Cloister), double pewter hairline frames, and pointed lancet-arch CSS clip/border utilities in src/index.css.
  - Implement src/components/RoseWindowSvg.tsx rendering an intricate, museum-grade bespoke inline SVG Gothic Cathedral Rose Window enclosed inside a pointed lancet arch: concentric pewter tracery ribs, 12 trefoil lancet petals with subtle deep oxblood (#8C1D2C) and bone-parchment (#EAE4D7) stained-glass luminance segments, inner geometric quatrefoil rosette, and gentle architectural rotation tied to the active illumination mood (static under prefers-reduced-motion).
  - Implement src/components/GothicOrnaments.tsx exporting bespoke inline SVG pointed lancet-arch section dividers, symmetrical fleur-and-compass rose colophon dividers, 4 distinct folio woodcut SVG plates (Alchemical Bell Tower, Nocturnal Botanical Moth, Iron Astrolabe Press, Twin Cloister Lanterns), and 3 Gothic design grammar diagrams.
  - Implement src/lib/organAudio.ts using the Web Audio API to synthesize a soft, resonant cathedral pipe-organ chime (layered principal 8' and octave 4' harmonic sine/triangle partials in D minor / A fifth / Fmaj7 voicings passed through a gentle 1400 Hz lowpass filter and lush cathedral envelope decay), strictly initialized after a user gesture and controlled by a visible top-bar Organ Chime toggle.
  - Centralize all copy, 4 manuscript folio & nocturnal perfume pairings (title, Latin subtitle, edition numeral, paper stock, binding craft, scent accord percentages, marginalia glosses, SVG plate key, organ chord preset), 4 apothecary cabinet items, wax-seal crests, and Gothic grammar essays in src/content.ts, persisting active illumination mode, selected wax seal, and collector folio bookmarks in localStorage.

## Variables
- [BRAND] — Fictional neo-gothic rare-book press and nocturnal perfumery name (default: "Nocturne Abbey Press"). Fictional gothic letterpress house or nocturnal apothecary name.
- [TAGLINE] — Hero editorial press and perfumery manifesto line (default: "Letterpress folios printed on rag vellum and paired with nocturnal resin extracts distilled by candlelight."). Poetic one-sentence statement below the gothic display serif headline.
- [PRESS_ADDRESS] — Fictional scriptorium and apothecary street address (default: "13 Lantern Close · Old Cloister"). Invented atmospheric street address with no real trademarked landmark.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Open Folio Lectern"). Smoothly scrolls to the interactive Manuscript Folio & Nocturnal Perfume Explorer.
- [CONTACT_EMAIL] — Fictional press archivist email (default: "scriptorium@nocturne-abbey.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/gothic-editorial-dark-serif-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/gothic-editorial-dark-serif-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/gothic-editorial-dark-serif-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
