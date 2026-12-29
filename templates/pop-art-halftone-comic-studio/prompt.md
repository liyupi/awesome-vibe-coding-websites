# Pop Art Halftone Comic Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An energetic Pop Art graphic-novel and Ben-Day halftone print collective website for [BRAND] at [STUDIO_ADDRESS]. Defined by crisp 3px pitch-black comic panel borders (#111111), hard offset ink drop shadows, archival newsprint cream (#FFFDF5), canary yellow (#FACC15), signal scarlet (#EF4444), and cyan halftone (#06B6D4), the site pairs Bangers display lettering and procedural inline SVG Ben-Day dot patterns with an interactive Comic-Panel and Speech-Bubble Poster Creator (live exclamation and caption editing, halftone colorway swaps, starburst toggles, localStorage persistence, and crisp offline 2x PNG Canvas export), four silkscreen editions with ink-layer breakdowns, a Pop Art craft grammar showcase, and a playful gesture-gated Web Audio comic-pop toggle.

- Audience: Graphic-novel studios, independent screenprint collectives, playful brand designers, zine publishers, and frontend developers exploring bold Pop Art halftone interfaces.
- Goal: Translate classic four-color comic screenprinting—Ben-Day halftone dots, jagged starbursts, thick black panel gutters, and tactile hard-offset shadows—into a responsive, deeply interactive web studio with genuine offline PNG poster export.
- Tone: Punchy, witty, confident, and printmaker-authentic—celebrating ink registration, silkscreen mesh counts, halftone dot screens, and playful comic exclamations with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/bangers (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/bangers (400), @fontsource/space-grotesk (500, 700), and @fontsource/dm-sans (400, 500, 700) directly in src/main.tsx so all fonts bundle locally into dist/ with zero external CDN requests.
  - Define reusable 3px pitch-black comic panel borders (.comic-panel), hard offset ink drop-shadow utilities (6px 6px 0 #111111 and 4px 4px 0 #111111), active press-depress hover transitions, and procedural SVG Ben-Day halftone dot CSS/SVG pattern definitions in src/index.css.
  - Implement src/lib/comicAudio.ts using the Web Audio API to synthesize playful comic-pop bubble snaps, upbeat pitch-bent boings, and crisp screenprint squeegee swipes strictly after a user gesture, controlled by a visible top-bar Pop SFX On/Off toggle.
  - Implement src/lib/comicPosterExport.ts to render the visitor's customized Pop Art comic poster (3px black ink frame, procedural Ben-Day halftone dot grid, optional jagged starburst action burst, bold offset-shadowed exclamation lettering, speech-bubble tail with custom caption, and corner registration marks) onto an offscreen high-DPI 1200x1500 HTML5 Canvas and download as a crisp PNG offline.
  - Centralize collective copy, 4 halftone colorway palettes, 4 comic exclamation presets, 4 limited screenprint editions with CMYK ink separation plates, and Pop Art design grammar notes in src/content.ts, persisting the active poster studio state in localStorage.

## Variables
- [BRAND] — Fictional Pop Art comic and print collective name (default: "Kapow Print Collective"). Energetic fictional screenprint or graphic-novel studio name.
- [TAGLINE] — Hero comic studio punchline statement (default: "High-voltage Ben-Day halftones, razor-sharp 3px ink panels, and hand-pulled silkscreen posters bursting off the page."). Bold one-sentence editorial statement placed inside a crisp speech-bubble callout.
- [STUDIO_ADDRESS] — Fictional print shop street address (default: "208 Presswork Lane · Chicago"). Invented street address and city.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Launch Poster Maker"). Smoothly scrolls to the interactive Comic-Panel & Speech-Bubble Poster Creator.
- [CONTACT_EMAIL] — Fictional print collective email (default: "ink@kapow-collective.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pop-art-halftone-comic-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pop-art-halftone-comic-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pop-art-halftone-comic-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
