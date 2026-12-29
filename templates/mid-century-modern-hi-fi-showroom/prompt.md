# Mid-Century Modern Hi-Fi Showroom

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm golden-age Mid-Century Modern acoustic furniture and hi-fi audio showroom website for [BRAND] in [SHOWROOM_DISTRICT]. Anchored in warm linen cream (#F6F1E5), walnut teak (#5C3D2E), mustard ochre (#D99B26), avocado olive (#556B2F), and burnt terracotta (#D45B2A), the showroom pairs crisp inline SVG atomic starbursts, boomerang curves, and splayed-leg furniture schematics with a playable interactive wooden hi-fi console turntable featuring tonearm drop animation, spinning LP grooves, live Web Audio API warm jazz-chord and vinyl crackle synthesis (with visible header mute switch), real-time wood veneer switcher, filterable credenza catalog, and an interactive listening-room acoustic curve tuner.

- Audience: Acoustic furniture makers, industrial design studios, analog audio collectors, and web designers looking for an authentic, joyful Mid-Century Modern editorial and showroom aesthetic.
- Goal: Fuse architectural modernist color harmony and tactile hardwood craft with an immediately delightful interactive hi-fi console turntable experience directly in the browser.
- Tone: Warm, measured, architectural, and inviting—focused on timber grain, acoustic resonance, speaker baffle weave, and listening-room calm, with strictly zero calendar years or decade dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/jost (OFL-1.1), @fontsource/fraunces (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and both @tailwindcss/vite and @vitejs/plugin-react.
  - Import @fontsource/jost (400, 500, 600, 700), @fontsource/fraunces (500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) directly in src/main.tsx so all fonts are self-hosted inside dist/ with zero external network requests.
  - Define reusable mid-century architectural rules, procedural subtle walnut/teak/ash wood-grain SVG patterns and CSS textures, acoustic cloth weave patterns, and smooth turntable/tonearm keyframes in src/index.css.
  - Build src/lib/vinylAudio.ts using purely the Web Audio API (zero external .mp3/.wav files): synthesize warm filtered electric-piano/organ jazz chord progressions (3 selectable LP records: Velvet Evening Maj9, Kyoto Lounge Min9, Sunburst Bossa 6/9) blended with soft, procedural vinyl surface crackle and a gentle needle-drop thump; initialize strictly on user gesture and synchronize cleanly with a prominent top-bar Audio On/Off toggle.
  - Centralize all showroom catalog items, veneer definitions, vinyl record tracks, acoustic room presets, and brand strings in src/content.ts, persisting active veneer, selected LP, and listening appointment requests in localStorage.

## Variables
- [BRAND] — Fictional Mid-Century Modern hi-fi and acoustic furniture showroom name (default: "Aurelius Hi-Fi Credenza"). Fictional modernist hi-fi cabinet and audio maker name.
- [TAGLINE] — Hero showroom craft statement (default: "Sculpted walnut credenzas, woven acoustic baffles, and warm analog hi-fi consoles engineered for living architecture."). Concise architectural sentence beneath the geometric display headline.
- [SHOWROOM_DISTRICT] — Fictional showroom neighborhood and pavilion address (default: "Canyon Pavilion · Suite 04"). Fictional architectural showroom district for eyebrow and colophon.
- [PRIMARY_CTA] — Primary header and hero action button (default: "Play Hi-Fi Console"). Scrolls smoothly to or activates the interactive wooden hi-fi console turntable.
- [SHOWROOM_EMAIL] — Fictional showroom contact email (default: "showroom@aurelius-hifi.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mid-century-modern-hi-fi-showroom in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mid-century-modern-hi-fi-showroom?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mid-century-modern-hi-fi-showroom · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
