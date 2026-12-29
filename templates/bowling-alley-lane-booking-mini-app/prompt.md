# Bowling Alley Lane Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first boutique bowling lounge lane booking, bowler shoe-size & ball-weight selector, live 10-frame scoreboard simulator, lane-side snack platter cart, and split-pay checkout mini-app for [LOUNGE_HALL] at [LANE_RATE] hourly lanes, [SHOE_FEE] house shoes, and live [NIGHT_VIBE] lounge ambiance. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer chrome; on desktop (>640px) it pairs a clean minimalist architectural mobile viewport shell with a synchronized retro lounge overview rail. Selected alley bays, bowler shoe/ball roster, live 10-frame strike/spare scores, snack platter quantities, and per-player split-pay settlements all persist in localStorage with zero backend calls.

- Audience: Groups booking Friday-night bowling lanes and splitting bills, boutique bowling lounges modernizing lane-side ordering and scorekeeping, and lovers of playful retro-dark mobile UI.
- Goal: Let groups pick a Regular, Bumper, or VIP Lounge lane on a visual alley map, log shoe sizes, roll live 10-frame scores together, order lane-side snacks, and split the check in seconds.
- Tone: Playful mid-century retro arcade, warm dark-mode lounge glow, kinetic neon scoreboard charm, social and effortless in dim light.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and configure display, sans, and mono font stacks in tailwind.config.ts.
  - Centralize all brand variables ([BRAND], [LOUNGE_HALL], [LANE_RATE], [SHOE_FEE], [NIGHT_VIBE]), the 8-lane SVG bowling alley map (Regular, Bumper, VIP Lounge), pre-populated 4-bowler roster with US shoe sizes and ball weights, mid-game Frame 6 bowling rolls (computed via real 10-frame bowling scoring math), 7 retro lane-side snack and soda platter items, and split-pay presets in src/content.ts.
  - Persist selected lane, relative time slot, duration, bowler roster with shoe sizes and ball weights, live 10-frame roll arrays, snack platter cart quantities, split-pay mode, and individual paid/pending statuses in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/lanes, #/score, #/snacks, #/checkout), defaulting cleanly to #/lanes when opened with no hash.

## Variables
- [BRAND] — Boutique bowling lounge brand (default: "StrikeBay"). Fictional retro bowling lounge brand displayed in header, scoreboard banner, and lane check-in pass.
- [LOUNGE_HALL] — Venue hall & total lane count (default: "Neon Pier · 8 Lanes"). Compact fictional lounge hall label displayed on the sticky top bar and alley map.
- [LANE_RATE] — Standard hourly lane booking rate (default: "$48/hr"). Transparent hourly lane price tag used across alley bay cards and split-pay checkout.
- [SHOE_FEE] — Bowling shoe rental fee per bowler (default: "$5/pair"). Per-bowler house shoe fee displayed on shoe selectors and itemized bill.
- [NIGHT_VIBE] — Lounge vinyl DJ & ambiance badge (default: "Disco Vinyl · 116 BPM"). Playful live lounge music mood pill displayed in the desktop rail and top bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bowling-alley-lane-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bowling-alley-lane-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bowling-alley-lane-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
