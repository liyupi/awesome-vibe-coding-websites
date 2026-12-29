# Acid Graphics Kinetic Rave Poster

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An experimental avant-garde Acid Graphics foundry and kinetic poster studio for [BRAND] at [BUNKER_CODE]. Built on pitch black (#070709), ultra-vivid acid lime (#CCFF00), hyper-violet (#8B5CF6), liquid chrome silver (#E4E4E7), and raw gunmetal hairlines (#27272A), the site unites a live 60fps HTML5 Canvas warped perspective wireframe mesh, monumental oversized grotesque display typography (Unbounded, Syne, Space Grotesk, Space Mono), an interactive Generative Acid-Poster Composer featuring live warp frequency and mesh density sliders, clickable chrome and acid vector sticker stamps persisted in localStorage, 4-way colorway switcher, and crisp offline 2x PNG export, plus a kinetic type warp lab, print edition archive, and punchy gesture-gated Web Audio modular synth click audio.

- Audience: Experimental graphic designers, poster artists, independent type foundries, music collectives, and frontend creative technologists seeking an uncompromising Acid Graphics brutalist design system.
- Goal: Deliver genuine kinetic rave-poster intensity through reactive Canvas wireframe distortions, sharp brutalist registration grids, tactile generative poster composition with offline PNG export, and punchy modular audio feedback.
- Tone: Raw, high-voltage, surgical, and kinetic—monospaced registration coordinates, print-press edition numbers, frequency hertz readouts, and zero-fluff brutalist precision with strictly zero calendar years or dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/unbounded (OFL-1.1), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/unbounded (600, 700, 800, 900), @fontsource/syne (700, 800), @fontsource/space-grotesk (400, 500, 700), and @fontsource/space-mono (400, 700) directly in src/main.tsx so all fonts bundle inside dist/ with zero external font CDNs.
  - Define hard brutalist grid rules (0px–2px sharp corners, 1px #27272A and 2px #CCFF00 accent frames), registration crosshair utilities (.acid-crosshair), chrome metallic text fill (.acid-chrome-text), and crisp inverted hazard hover states in src/index.css.
  - Build src/lib/modularAudio.ts using the Web Audio API to synthesize punchy modular synth click transients (short resonant sine-to-triangle pitch-drop clicks, 303-style resonant acid filter zaps on warp slider moves, and 4 playable rave stab hits), initialized strictly after a user gesture and governed by a prominent top-bar Modular SFX On/Off toggle.
  - Build src/lib/acidPosterExport.ts to render the exact active poster composition (colorway background, warped mathematical perspective wireframe mesh matching current warp frequency & density, oversized bold typography, registration corner marks, and every placed chrome/acid sticker stamp) onto an offscreen 1600×2000 high-DPI HTML5 Canvas and download as a crisp PNG offline.
  - Centralize all foundry metadata, 4 acid colorway presets, 6 bespoke vector sticker stamps (Chrome Tribal Star, Bio-Ring Seal, Wireframe Globe, Acid Smashed Smiley, Barcode Spec Block, 'RAW // 001' Pill), 4 print archive editions, and kinetic type presets in src/content.ts, persisting composer state and placed stickers in localStorage.

## Variables
- [BRAND] — Fictional Acid Graphics foundry and poster studio name (default: "Kinetik Acid Press"). Fictional experimental print foundry or graphic studio name.
- [TAGLINE] — Hero brutalist foundry statement (default: "Warped perspective wireframe meshes, acid-lime ink, liquid chrome stamps, and kinetic grotesque posters rendered live in code."). Direct, high-voltage one-sentence studio manifesto.
- [BUNKER_CODE] — Fictional studio press bay or hall identifier (default: "Berlin Print Bunker · Hall K4"). Fictional industrial studio address for eyebrow and colophon.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Compose Poster"). Smoothly scrolls to the interactive Generative Acid-Poster Composer.
- [PRESS_EMAIL] — Fictional studio press email (default: "press@kinetik-acid.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/acid-graphics-kinetic-rave-poster in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/acid-graphics-kinetic-rave-poster?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/acid-graphics-kinetic-rave-poster · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
