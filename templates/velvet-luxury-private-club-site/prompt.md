# Velvet Luxury Private Club Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sumptuous dark-burgundy private listening salon and members' parlor website for [BRAND] at [SALON_ADDRESS]. Grounded on deep cabernet velvet (#140A0E) and plush plum surfaces (#231118) accented with burnished rose-brass (#D6A77A), warm silk ivory ink (#F6EFEA), crushed wine sheen (#3A1B27), and muted champagne hairlines (#4A2833), the site features a subtle pointer-following velvet-nap radial light sheen, refined high-contrast display serifs (Playfair Display and Cormorant Garamond), an illuminated hero spinning vinyl turntable vitrine, a centerpiece Interactive Evening Vinyl Listening Program & Salon Seating Reservation Showcase (audition 4 nocturnal pressings with warm Web Audio jazz chords, select among 6 acoustic velvet booths on a bespoke inline SVG parlor floorplan, and complete local reservation persistence in localStorage), four nocturnal salon rooms with curatorial dossiers, a Velvet design grammar guide with click-to-copy pigment chips, and a visible gesture-gated Salon Audio toggle.

- Audience: Private listening clubs, boutique cocktail and vinyl parlors, luxury hospitality brands, interior art directors, and frontend craftspeople exploring tactile dark-velvet luxury interfaces.
- Goal: Translate the hushed acoustic intimacy, anisotropic fabric sheen, and burnished rose-brass restraint of a dark-burgundy velvet listening parlor into a museum-grade interactive web experience built 100% in code with zero external photos or CDNs.
- Tone: Hushed, sumptuous, tactile, and unhurried—rooted in analog vinyl warmth, velvet acoustic absorption, rose-brass craftsmanship, and candlelit hospitality with strictly zero calendar years or dated event schedules.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/playfair-display (400, 500, 600, 700, 400-italic, 600-italic), @fontsource/cormorant-garamond (400, 500, 600, 400-italic), and @fontsource/plus-jakarta-sans (400, 500, 600) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Define tactile velvet-nap micro-grain SVG data-URI surface texture (.velvet-nap-grain), CSS custom-property pointer-tracking radial sheen (.velvet-sheen-surface updating --sheen-x / --sheen-y via gentle requestAnimationFrame lerp with crushed-wine #3A1B27 and soft rose-brass highlight falloff), double rose-brass corner-filigree card frames, and subtle satin inset highlights in src/index.css.
  - Implement src/components/VelvetTurntableSvg.tsx rendering an intricate, museum-grade bespoke inline SVG analog listening turntable inside a recessed plush-plum (#231118) vitrine: concentric micro-groove vinyl disc with rotating rose-brass light reflections, sculpted brass gimbal tonearm that pivots smoothly into the playing groove when a session is auditioned, warm vacuum-tube amber filament glow, and live animated harmonic VU level bars (resting statically under prefers-reduced-motion).
  - Implement src/components/SalonFloorplanSvg.tsx rendering an interactive architectural inline SVG parlor map of [BRAND] showing dual walnut horn loudspeakers, acoustic velvet drapery curtains, the central turntable console, and 6 clickable upholstered booths/alcoves with soft acoustic sweet-spot propagation rings, hover brass outlines, and active reserved glow.
  - Implement src/lib/salonAudio.ts using the Web Audio API to synthesize lush, velvety warm electric-piano / acoustic-parlor jazz chords (rich maj9 / min9 voicings through a warm 1200 Hz lowpass filter with gentle sine/triangle overtones, subtle chorus detune, and long velvety release tailored to each of the 4 evening vinyl pressings), initialized strictly after a user gesture and controlled by a visible top-bar Salon Audio On/Off mute toggle.
  - Centralize salon copy, 4 nocturnal vinyl listening pressings (with pressing notes, RPM, duration, acoustic warmth profile, and Web Audio chord voicing), 6 parlor seating booths (coordinates, capacity, on-axis acoustic score, candlelit sightline), 4 club rooms, and Velvet design grammar essays in src/content.ts, persisting active vinyl selection and confirmed parlor booth reservation in localStorage.

## Variables
- [BRAND] — Fictional private velvet listening salon or members' parlor name (default: "Maison Velours Salon"). Fictional nocturnal listening parlor or private luxury club name.
- [TAGLINE] — Hero editorial parlor invitation statement (default: "Hushed cabernet velvet acoustics, rare evening vinyl pressings, and candlelit rose-brass parlors reserved for unhurried listening."). Refined one-sentence invitation beneath the high-contrast serif headline.
- [SALON_ADDRESS] — Fictional members' salon street address (default: "19 Rue de la Nuit · Marais & Belgravia"). Invented discreet parlor street address.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Reserve Evening Salon"). Smoothly scrolls to the interactive Evening Vinyl Program & Salon Seating Showcase.
- [CONTACT_EMAIL] — Fictional salon concierge inquiry email (default: "salon@maison-velours.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/velvet-luxury-private-club-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/velvet-luxury-private-club-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/velvet-luxury-private-club-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
