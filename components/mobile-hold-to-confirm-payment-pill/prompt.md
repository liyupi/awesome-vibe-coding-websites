# Mobile Hold-to-Confirm Payment Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome pure obsidian minimalist stage (#07090E) showcasing ONE atomic Mobile Press-and-Hold Payment Confirmation Pill component for [BRAND] (transferring [AMOUNT] to [RECIPIENT], default hold duration [HOLD_DURATION]s). Holding pointer, touch, or Space/Enter smoothly sweeps a molten emerald-gold radial fill and luminous SVG rounded-pill perimeter edge trace with a glowing leading glint around a generously scaled 72px machined pill, morphing at 100% via spring physics into a verified checkmark burst with radiating gold-emerald sparks and a subtle synthesized Web Audio confirmation chime. Tucks a single compact Controls & Code pill strictly at fixed bottom-4 right-4 with data-vf-stage-chrome (collapsed by default) offering Reset, speed/theme/accent controls, audio mute, and copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, fintech UI specialists, and React developers building tactile high-value confirmation controls with obsidian-gold luxury polish and physical spring responsiveness.
- Goal: Deliver one unmistakable, museum-grade dark luxury hold-to-confirm payment pill centered on a spotless obsidian stage with zero external page chrome, rich resting optical depth, silky 60fps press-and-hold radial and perimeter sweeps, spring verification burst, and clean copyable TSX source.
- Tone: Horology-inspired private banking minimalism: matte pitch obsidian surfaces, brushed titanium bevels, molten emerald and brushed champagne-gold luminescence, crisp tabular numerals, and deliberate tactile weight.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so static assets load cleanly from any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure sans and mono font families in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [AMOUNT], [RECIPIENT], [HOLD_DURATION]), metallurgy accent presets (Emerald Gold: #10B981 + #E5B85B; Solar Amber: #F59E0B + #FDE68A; Jade Platinum: #14B8A6 + #E2E8F0), speed presets (0.8s, 1.2s, 1.8s), fictional non-trademarked vault funding account string ('Treasury Vault •••• 4820'), and self-contained copyable React/Tailwind/shadcn HoldToConfirmPill.tsx code in src/content.ts.
  - Build src/components/HoldPaymentPill.tsx with a 60fps requestAnimationFrame progress & spring-physics loop supporting pointerdown/pointerup/pointerleave/pointercancel, touch hold (touch-none select-none), keyboard Space/Enter hold, and a one-click 'Simulate Hold' hands-free preview trigger. Releasing before 100% smoothly springs progress back to 0 with damped velocity; reaching 100% locks into Verified state with spring overshoot scale, animated SVG checkmark stroke draw, and 12 radially expanding emerald-gold geometric spark particles.
  - Render the pill's luminous edge sweep using an exact-geometry inline SVG rounded <rect> perimeter trace whose pathLength='100' animates smoothly from strokeDashoffset 100 to 0 in a molten emerald-to-champagne-gold gradient, paired with an illuminated leading specular dot travelling along the pill edge and a resting ambient chamfer highlight so the pill looks richly sculptural even before the first touch.
  - Implement zero-dependency Web Audio API synthesis in src/lib/paymentAudio.ts (NEVER create or resume AudioContext on initial page load — instantiate strictly inside a user pointer/click/key gesture when sound is enabled): emit a subtle soft mechanical press click at hold start, a gentle rising filtered harmonic shimmer proportional to hold progress (0% -> 100%), a soft muted release thud if cancelled early, and a warm two-tier crystalline emerald-gold major-9th chord chime on 100% verification.
  - Honor prefers-reduced-motion: reduce by disabling ambient glint shimmer and radial spark motion while preserving clean linear progress fill and instant verified checkmark confirmation.

## Variables
- [BRAND] — Fictional private treasury brand (default: "Aurelia Vault"). Short invented luxury fintech or treasury name shown in the capsule header.
- [AMOUNT] — Formatted payment amount (default: "$2,480.00"). Formatted transfer amount rendered in large tabular numerals and inside the hold pill.
- [RECIPIENT] — Fictional payment recipient (default: "Studio Kestrel"). Invented payee name shown cleanly below the payment amount.
- [HOLD_DURATION] — Default hold confirmation duration in seconds (default: "1.2"). Seconds the user must hold the pill to confirm payment (e.g. 1.2).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-hold-to-confirm-payment-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-hold-to-confirm-payment-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-hold-to-confirm-payment-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
