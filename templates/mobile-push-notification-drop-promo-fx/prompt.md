# Mobile Push Notification Drop Promo FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps frosted daylight push notification cascade motion studio showcasing three spring-dropping milestone banners, a razor-sharp prismatic light-beam divider, a cumulative revenue odometer counter, Web Audio crystalline chimes, Frosted Daylight / Twilight Dark / Transparent Alpha backdrop modes, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, indie commerce owners, growth marketers, and product video creators announcing sales milestones and member growth.
- Goal: Present a clean, effortlessly readable frosted-glass notification cascade occupying 85%+ of the viewport with live customization, deterministic scrubbing, and instant watermark-free WebM/PNG and code export.
- Tone: Airy, luminous frosted daylight minimalism with optical glass depth, crisp typography, and celebratory milestone momentum.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve relatively and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before first canvas draw.
  - Keep all default sender labels, 3 milestone alerts, backdrop themes, and sender icon hues in a single src/content.ts file.
  - Implement a pure deterministic canvas renderer in src/engine/renderPushFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps animation, scrubbing, transparent 2x PNG snapshots, and 60fps WebM MediaRecorder export share the exact same renderer.
  - Synthesize gentle ascending crystalline glass notification chimes and tactile spring ticks in src/engine/sound.ts via Web Audio API unlocked strictly on user interaction.
  - Implement parameter-synced snippet generators for Web (Canvas/JS), HyperFrames, and Remotion in src/engine/codeExport.ts.

## Variables
- [BRAND] — Sender app name (default: "LedgerMint"). Invented SaaS or commerce app name displayed beside the procedural sender emblem.
- [ALERT_1_TITLE] — First notification title (default: "Payment Received"). Bold headline of the first dropping notification card.
- [ALERT_1_BODY] — First notification message (default: "Annual Team Plan · +$1,490"). Concise detail message with an optional dollar figure parsed into the cumulative counter.
- [ALERT_2_TITLE] — Second notification title (default: "New Pro Member"). Bold headline of the second dropping notification card.
- [ALERT_2_BODY] — Second notification message (default: "Studio Seat Upgraded · +$390"). Concise detail message with an optional dollar figure parsed into the cumulative counter.
- [ALERT_3_TITLE] — Third notification title (default: "Weekly Goal Hit"). Bold headline of the third dropping notification card.
- [ALERT_3_BODY] — Third notification message (default: "108% Target Reached · +$260"). Concise detail message with an optional dollar figure parsed into the cumulative counter.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-push-notification-drop-promo-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-push-notification-drop-promo-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-push-notification-drop-promo-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
