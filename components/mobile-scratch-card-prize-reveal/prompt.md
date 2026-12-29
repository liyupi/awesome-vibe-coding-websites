# Mobile Scratch Card Prize Reveal

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Real HTML5 Canvas Metallic Foil Scratch-Off Reward Card UI component centered on a warm ivory studio backdrop (#F6F3EC). Pointer and touch strokes smoothly rub away a procedurally textured brushed-gold foil canvas layer with metallic dust shavings and optional synthesized Web Audio scratch texture, revealing an editorial letterpress discount reward underneath, auto-completing with a celebratory confetti burst at 55% scratched, unlocking a one-tap Copy Code action and a New Card deal button, plus a compact floating Controls/Code pill at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Mobile frontend engineers, growth product designers, and e-commerce builders adding high-delight tactile loyalty and reward reveal mechanics to React apps.
- Goal: Deliver a Pro-grade, museum-tactile HTML5 Canvas scratch-off ticket component with authentic procedural metallic foil, crisp mobile touch physics, and clean copyable TSX code.
- Tone: Warm, tactile, editorial, and celebratory—evoking thick letterpress cotton stationery and real hot-stamped foil.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/fraunces (OFL-1.1), @fontsource-variable/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so static assets resolve cleanly from any subpath without exposing source maps.
  - Import @fontsource-variable/fraunces, @fontsource-variable/dm-sans, and @fontsource/jetbrains-mono directly in src/main.tsx with zero external CDN font calls.
  - Store all copy, 4 rotatable reward ticket prizes, 3 metallic foil finish palettes (Brushed Gold, Sterling Silver, Rose Copper), and copyable TSX integration snippets in src/content.ts.
  - Implement synthesized Web Audio velocity-modulated metallic foil scratch grain, button clicks, and a warm celebratory harp/bell unlock chime in src/lib/sound.ts gated strictly behind first user gesture.
  - Encapsulate the reusable Canvas scratch engine and confetti layer in src/components/FoilScratchCard.tsx with clean typed props matching the Code drawer snippet.

## Variables
- [BRAND] — Fictional shop or studio name on the ticket (default: "Kestrel Coffee Atelier"). Set in editorial serif at the top of the letterpress ticket.
- [CARD_SUBTITLE] — Short prompt encouraging the user to rub the foil (default: "Rub the brushed gold foil to uncover your studio reward."). Concise 8-12 word instruction beneath the brand heading.
- [PRIZE_HEADLINE] — Primary revealed discount or reward headline (default: "25% OFF"). Large display prize text revealed beneath the metallic foil.
- [PRIZE_DETAIL] — Supporting description of what the reward applies to (default: "Any single-origin roast or ceramic pour-over set"). Short non-dated line directly beneath the prize headline.
- [REWARD_CODE] — Default monospace promo voucher code (default: "KESTREL25"). Unlocked in the perforated bottom stub with one-tap Copy Code.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-scratch-card-prize-reveal in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-scratch-card-prize-reveal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
