# Independent Film Director Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 anamorphic 35mm director's treatment and film financing lookbook deck for [BRAND] presenting the feature film '[FILM_TITLE]' directed by [DIRECTOR_NAME] ([BUDGET_TIER]). Nocturnal cinema projection aesthetic: dark theater obsidian (#0B0C0F), warm projector charcoal (#16181F), 35mm tungsten amber (#E09F3E), cinema tally crimson (#C83737), and silver screen ivory (#F2EFE9), anchored by 4 original Nano Banana cinema photographs downloaded from https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/. 12 widescreen cinematic slides with restrained monograph poise: (01) Anamorphic Title Card using film-hero-rain-neon-street.webp (wet blue-hour alley with warm shoji doorway right, monumental serif '[FILM_TITLE]' + 'A Film by [DIRECTOR_NAME]' + [BRAND] on deep charcoal left); (02) Logline & Thematic Spine (single sharp logline + 3-act structural rhythm); (03) Director's Visual Statement & Color Script featuring a 5-swatch widescreen nocturnal color progression bar (Rain Blue / Shoji Amber / Sodium Crimson / Cedar Fog / Sodium Black); (04) Cinematography, Lenses & Aspect Ratio featuring film-anamorphic-lens-macro.webp + 2.39:1 anamorphic optical grammar notes; (05) Location Scouting & Atmospheric World featuring film-dusk-coastal-highway.webp in full-bleed widescreen framing with sparse atmospheric location captions; (06) Character Portraits & Casting Direction (3 lead archetypes described via dramatic tension, arc, and tonal notes — invented fictional roles, zero real actor names); (07) Editorial Rhythm & Soundscape Blueprint featuring film-editing-lighttable-frames.webp + analog foley & score notes; (08) Comparable Independent Box-Office Archetypes (3 generic breakout indie market benchmarks with budget-to-worldwide multiple SVG bars — never real copyrighted movie titles); (09) Interactive Production Financing & Recoupment Waterfall Simulator (GENUINELY INTERACTIVE: live sliders for Total Budget $2M-$12M, Regional Tax Rebate 20%-40%, Foreign Pre-Sales % 15%-45%, and Projected Festival/Streaming Acquisition Multiple 1.2x-3.5x recalculating Equity Needed, Recoupment Corridor, Net Equity Profit, and Investor IRR with an animated SVG financing-stack waterfall); (10) Production Schedule (Prep -> 28-Day Principal Photography -> Offline Edit & Sound Mix -> World Premiere Circuit, using Week counts, zero calendar years); (11) Creative Team & Production Pedigree (invented credits for [DIRECTOR_NAME], Cinematographer, and Executive Producer at [BRAND]); (12) Closing Script Request & Financier Screening Contact ([CONTACT_EMAIL]). Complete keyboard (Left/Right/Space/Home/End), touch swipe, subtle tungsten-amber bottom progress rail + 01/12 counter, G slide overview grid, N presenter notes + live timer, F fullscreen, and dedicated @media print 1-slide-per-page PDF export.

- Audience: Independent film directors, showrunners, boutique production studios, cinematographers, and entertainment financiers.
- Goal: Deliver an unmistakably theatrical 16:9 film lookbook deck pairing 35mm-grade Nano Banana production stills with an interactive film financing & recoupment waterfall.
- Tone: Atmospheric, poetic, disciplined, financier-credible — arthouse cinema monograph meets film financing precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 cinema photographs from https://media.vibefather.ai/assets/d03dbf7e-090b-465a-9bc7-17fa0e9e6511/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } printing exactly 1 clean 16:9 slide per page with UI controls hidden.
  - Centralize all 12 slides, 3-act notes, color-script swatches, financing waterfall model, and presenter notes in src/content.ts.

## Variables
- [BRAND] — Production studio name (default: "Nocturne Pictures"). Fictional independent film production studio
- [FILM_TITLE] — Feature film working title (default: "After the Last Ferry"). Poetic independent feature title
- [DIRECTOR_NAME] — Writer-director name (default: "Mina Harada"). Fictional director full name
- [BUDGET_TIER] — Target production budget (default: "$4.8M Feature · 35mm"). Budget and format pill
- [CONTACT_EMAIL] — Producer & sales email (default: "slate@nocturnepictures.example"). Fictional production office email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/independent-film-director-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/independent-film-director-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/independent-film-director-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
