# Mobile Expandable Story Feature Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Expandable Story Feature Card centered on a crisp light daylight studio backdrop (#F5F7FA). In its signature collapsed portrait state, the tactile rounded-[30px] editorial spotlight card combines bespoke layered geometric vector hero artwork, a tracked [STORY_KICKER] eyebrow, bold display headline [STORY_HEADLINE], and a frosted-glass lower bar featuring a geometric emblem for [BRAND] ([APP_CATEGORY]) alongside a morphing GET -> radial progress -> OPEN pill button. Tapping the card smoothly expands it via shared-element spring geometry into a full scrollable editorial story sheet containing a crisp close button, vertical rubber-band drag-down-to-dismiss physics, a 3-column rating/metrics strip, curated editorial story highlights, and an interactive share pill. All extra playground controls, copyable TSX code, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile frontend engineers, editorial product designers, and design-system builders crafting shared-element card-to-sheet transitions and frosted glass consumer showcases.
- Goal: Deliver an immediately interactive, museum-grade expandable editorial feature card primitive with shared-element spring expansion, interactive drag-down dismissal, morphing GET action pill, bespoke vector artwork, and copyable React + Tailwind TSX code.
- Tone: Frosted daylight editorial poise, lush geometric optical glass, smooth tactile consumer craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static CDN subpath deployments work cleanly with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource/instrument-serif (400 regular and italic), and @fontsource/jetbrains-mono in src/main.tsx; configure Tailwind fontFamily sans, editorial (Instrument Serif), and mono.
  - Centralize [BRAND], [STORY_KICKER], [STORY_HEADLINE], [APP_CATEGORY], hero artwork palette presets (Cobalt Dawn, Amber Dusk, Emerald Mist), editorial story paragraphs, 3-column rating metrics, interactive highlight cards, and copyable TSX snippet in src/content.ts.
  - Implement smooth pointer-driven vertical drag-down-to-dismiss on the expanded editorial sheet: when scrolled to top (scrollTop <= 0), downward pointer drag applies damped translation, progressive scale (1 -> 0.88), and border-radius tightening; releasing past 96px springs smoothly back to the collapsed portrait card.
  - Implement a lightweight procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first gesture) producing a soft tactile press tap, airy spring expand whoosh, gentle dismiss tick, and subtle ascending completion chime when the GET pill reaches OPEN.
  - Set document <title> to '[BRAND] — Mobile Expandable Story Feature Card' and include an inline cobalt-glass prism SVG favicon in index.html.

## Variables
- [BRAND] — Fictional featured app name (default: "Sonora Field"). Fictional creative or wellness app showcased in the frosted spotlight bar and editorial story sheet.
- [STORY_KICKER] — Short editorial eyebrow tag (default: "EDITORS' PICK"). Uppercase 2-3 word editorial kicker displayed above the hero headline.
- [STORY_HEADLINE] — Featured editorial story headline (default: "Sculpt Quiet Focus With Spatial Sound"). Concise 5-7 word editorial title overlaid cleanly across the geometric vector hero artwork.
- [APP_CATEGORY] — Compact app category tagline (default: "Ambient Soundscapes"). 2-3 word subtitle shown beneath [BRAND] in the frosted app bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-expandable-story-feature-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-expandable-story-feature-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-story-feature-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
