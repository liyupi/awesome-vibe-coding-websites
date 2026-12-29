# Mobile QR Member Code Brightness Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome studio stage showcasing one standalone interactive Mobile VIP Member QR & Linear Barcode Scan Pass Card on a deep obsidian canvas (#0A0B0F). The pass features a physical 3D Y-axis flip between a live-refreshing deterministic QR matrix with a 30-second circular countdown ring and a high-contrast linear barcode face, a simulated screen-brightness boost mode with optical luminance halo and stage dimming, switchable editorial metallic tiers, subtle pointer specular sheen, optional Web Audio tactile feedback, and a collapsible compact Controls + Copyable React/TSX Code pill strictly pinned at fixed bottom-4 right-4.

- Audience: Design engineers, mobile product designers, and frontend developers integrating tactile loyalty, lounge access, or check-in pass UI into web and mobile apps.
- Goal: Deliver a museum-grade, drop-in standalone mobile scan pass component that feels authentically weighted, immediately legible for optical scanners, and effortless to inspect or copy.
- Tone: Quiet editorial luxury, precise optical instrumentation, tactile and uncluttered.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly as static files from any subpath.
  - Import @fontsource/instrument-serif/400.css, @fontsource/plus-jakarta-sans (400/500/600/700), and @fontsource/jetbrains-mono (400/500/600) directly in src/main.tsx with zero remote font requests.
  - Keep all editable defaults, tier presets, and copyable component source strings in src/content.ts; isolate the reusable pass component in src/components/MemberPassCard.tsx, deterministic QR + Code-128 SVG generators in src/lib/codeGen.ts, and synthesized Web Audio sounds in src/lib/sound.ts.
  - Add custom 3D perspective utilities (.preserve-3d, .backface-hidden, .rotate-y-180) and gentle laser-sweep/halo keyframes in src/index.css, wrapped with @media (prefers-reduced-motion: reduce) fallbacks.

## Variables
- [BRAND] — Club or hospitality brand name (default: "Solstice Atelier"). Invented membership club, lounge, cinema, or studio name shown in editorial serif on the card header.
- [MEMBER_NAME] — Cardholder display name (default: "Maren Lindqvist"). Fictional member name printed in the pass footer.
- [TIER_LABEL] — Active membership tier badge (default: "Obsidian Key"). Short 2-word tier name displayed in the metallic badge.
- [MEMBER_CODE] — Static member serial code (default: "SA-8490-2741"). Alphanumeric code encoded in the linear barcode and combined with the 30s salt for the rotating QR matrix.
- [POINTS_BALANCE] — Rewards points or lounge credits (default: "4,820 pts"). Compact numeric reward readout paired with perk access tags.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-qr-member-code-brightness-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-qr-member-code-brightness-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
