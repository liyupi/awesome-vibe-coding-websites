# Mobile Horizontal Snap Promo Carousel

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Horizontal Scroll-Snap Promo Carousel UI component for [BRAND], centered alone on a crisp #F5F7FA light studio canvas at generous scale. Features smooth pointer/touch drag-and-snap across 5 bespoke tonal-expressive SVG feature cards, continuous scroll-driven center-scale and artwork parallax, a morphing pill-dot pagination bar with auto-advance toggle, and a compact Controls & Code pill strictly pinned at fixed bottom-4 right-4 with data-vf-stage-chrome.

- Audience: UI/UX engineers, design-system teams, mobile web developers, and indie makers seeking a drop-in high-craft touch-and-pointer promo carousel component.
- Goal: Deliver an immediately reusable, physically tactile horizontal snap carousel on a pure studio stage with zero surrounding webpage chrome, live interactive prop controls, and clean copyable TSX source.
- Tone: Tonal-expressive daylight studio clarity — buoyant, sculptural, spring-snappy, and effortlessly minimal.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath without source maps.
  - Import @fontsource/outfit (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Keep the reusable PromoSnapCarousel component cleanly isolated in src/components/PromoSnapCarousel.tsx and all 5 card definitions, variable defaults, and copyable code snippet strings in src/content.ts.
  - Implement a lightweight Web Audio tactile detent tick in src/utils/audio.ts (lazy AudioContext unlocked only after first user interaction, subtle 35ms soft wood/glass tick when snapping to a new slide, controlled via the Controls drawer).
  - Mark the bottom-right floating Controls & Code pill container AND its pop-up drawers with data-vf-stage-chrome so thumbnail/video capture can hide stage chrome cleanly while keeping it 100% interactive in live preview.

## Variables
- [BRAND] — Product suite name (default: "Veloa"). Fictional mobile app suite name referenced in subtle card tags and code snippet.
- [HERO_CARD_TITLE] — Center featured card title (default: "Adaptive Focus Timer"). Headline on Card 2 (centered by default on initial load).
- [HERO_CARD_BADGE] — Center featured card pill label (default: "Editor's Pick"). Short badge pill shown in the top-left of the default centered card.
- [AUTOPLAY_MS] — Default auto-advance interval (ms) (default: "3800"). Millisecond duration per slide when auto-advance is enabled.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-horizontal-snap-promo-carousel in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-horizontal-snap-promo-carousel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-horizontal-snap-promo-carousel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
