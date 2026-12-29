# Mobile Stacked Notification Center

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Stacked Notification Center centered over a soft misty alpine daylight gradient backdrop. Opens in its signature depth-compressed stack of 4 layered translucent frosted-glass push cards (featuring progressive scale, vertical peeking offsets, 24px backdrop blur, and crisp 1px specular white rims). Tapping the stack smoothly fans the cards into an interactive vertical list where individual banners support horizontal pointer swipe-to-dismiss with height reflow, 'Clear All' sweeps cards away in a staggered spring cascade, and an inline 'Trigger Push' demo pill spawns fresh fictional alerts from above. All extra playground controls, backdrop presets, TSX code export, and optional credit live strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile UI engineers, spatial interface designers, and design-system teams crafting translucent glass notification stacks, swipe physics, and layered spring list transitions.
- Goal: Deliver an immediately interactive, museum-grade frosted glass stacked notification center primitive with perspective depth compression, tap-to-fan expansion, horizontal swipe-to-dismiss gestures, spring-cascade clearing, live push generation, and copyable React + Tailwind TSX code.
- Tone: Refined translucent frosted glass, airy misty alpine stillness, crisp spring-physics clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static CDN subpath deployments work cleanly with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono in src/main.tsx; configure Tailwind fontFamily sans and mono with tabular-nums on notification counters and relative arrival tags.
  - Centralize [BRAND], [PRIMARY_SENDER], [PUSH_BUTTON_LABEL], [EMPTY_LABEL], the 4 default frosted notification payloads, an extra pool of 6 fictional push alerts for 'Trigger Push' cycling, 3 misty alpine gradient presets (Alpine Dawn, Glacier Dusk, Lavender Cloud), and copyable TSX snippet in src/content.ts.
  - Implement smooth pointer-capture horizontal swipe-to-dismiss on each notification banner (supporting both mouse drag and touch swipe with live translateX, subtle tilt, threshold glow at 92px, fling exit animation, and smooth remaining-card spring reflow) without hijacking vertical scroll.
  - Implement a lightweight procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first user gesture) producing airy frosted glass fan clicks, crisp ascending push-arrival chimes, soft swipe-dismiss whooshes, and a staggered cascade sweep for Clear All.
  - Set document <title> to '[BRAND] — Mobile Stacked Notification Center' and include an inline frosted stacked-cards SVG favicon in index.html.

## Variables
- [BRAND] — Fictional workspace or OS suite brand name (default: "Luma Studio"). Fictional design workspace name featured on the lead push notification and page title.
- [PRIMARY_SENDER] — Lead notification headline (default: "Prototype Review Ready"). Concise 2-4 word alert title displayed on the frontmost frosted glass card.
- [PUSH_BUTTON_LABEL] — Live demo push generator pill label (default: "Trigger Push"). Compact 2-word action pill directly above the notification stack that injects a fresh push banner.
- [EMPTY_LABEL] — Empty notification center message (default: "All caught up"). Calm short phrase shown after swiping away or clearing every notification card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-stacked-notification-center in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-stacked-notification-center?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-stacked-notification-center · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
