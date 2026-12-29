# Self Photo Booth Studio Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first unmanned self-shoot monochrome and color portrait studio booking mini-program at [STUDIO_LOFT], starting from [SESSION_PRICE] per 15-minute session with [BOOTH_COUNT] and signature [FILM_SIGNATURE] lighting. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist editorial monochrome architectural mobile viewport showcase beside a synchronized studio-booking overview rail. Core workflows include an interactive SVG studio backdrop color & B&W/Color film previewer with live shutter-flash button, a 15/30-minute booth slot booking picker across relative arrival times, a live 4-cut photo-strip border frame, stamp & caption customizer, and a print add-on checkout generating an unmanned booth QR unlock code — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Friends, couples, and solo creatives booking unmanned self-portrait booths, boutique 4-cut photo studios launching mobile booking, and editorial playful UI builders.
- Goal: Let guests preview backdrop colors and B&W vs Color aesthetics, reserve a 15- or 30-minute unmanned booth slot, customize their 4-cut photo-strip frame, and check out print add-ons in under a minute.
- Tone: Editorial darkroom contact-sheet clarity paired with playful tactile color swatches: high-contrast monochrome ink and gallery paper punctuated by cheerful studio accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/playfair-display (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [STUDIO_LOFT], [SESSION_PRICE], [BOOTH_COUNT], [FILM_SIGNATURE]), 6 studio paper backdrop presets, 3 unmanned booth rooms, 2 duration tiers (15-min & 30-min), 6 relative arrival booking slots, 6 photo-strip border frame palettes, 3 strip layout formats, 5 playful vector stamp packs, and 4 print/digital add-ons in src/content.ts.
  - Persist selected backdrop color, film mode (B&W Silver vs Color Pop), subject pose preset (Solo vs Duo), shutter click count, duration tier, chosen booth room & relative arrival slot, 4-cut strip border color/layout/stamp/caption, selected print add-ons, and confirmed unmanned booth unlock pass in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/studio, #/slots, #/strip, #/pass), defaulting cleanly to #/studio when opened with no hash.

## Variables
- [BRAND] — Self-photo studio brand name (default: "ShutterBox"). Fictional unmanned self-shoot portrait studio name shown in header, photo strip, and unlock pass.
- [STUDIO_LOFT] — Studio loft location label (default: "Mercer Arcade · Suite 2B"). Short fictional studio loft address shown in the sticky top bar and booth entry pass.
- [SESSION_PRICE] — Base 15-minute booth rate (default: "$26"). Starting 15-minute unmanned studio rate used in slot selector and print checkout totals.
- [BOOTH_COUNT] — Live booth availability badge (default: "3 Booths Ready"). Compact readiness chip displayed in the sticky top bar and desktop studio rail.
- [FILM_SIGNATURE] — Signature monochrome film tone (default: "Silver 400 B&W"). Signature studio lighting and monochrome grade badge featured in the backdrop previewer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/self-photo-booth-studio-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/self-photo-booth-studio-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/self-photo-booth-studio-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
