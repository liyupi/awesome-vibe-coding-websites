# Kinetic Price Drop Discount Slam FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic price-drop promo slam motion studio for [BRAND] exposing renderAt(t) and window.__VF_RENDER_AT__(t). Set on a dark obsidian volt-fintech stage with playful kinetic bounce, a luminous offer card is already crisp and clearly composed by t=0.4s as an animated diagonal laser slash strikes through [ORIGINAL_PRICE] and [OFFER_PRICE] slams onto center stage with an elastic shockwave ring, deterministic geometric spark burst, [OFFER_BADGE] lock-in, and gesture-unlocked Web Audio impact thump + chime. Includes responsive 16:9 / 1:1 / 9:16 framing, Transparent/Solid backdrop toggle, editable copy/prices/accent, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: SaaS founders, indie product makers, growth marketers, and motion editors creating punchy launch discount reels, pricing announcement clips, and transparent promo overlays.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D price-drop impact studio occupying 85%+ of the viewport with bold readable hero typography already framed by t=0.4s-0.8s, clean mobile portrait and desktop widescreen responsiveness, genuine transparent WebM/PNG export, and zero external requests.
- Tone: Playful kinetic energy meets electric volt-fintech dark precision: bold oversized tabular pricing, crisp obsidian card sheen, high-contrast neon acid and coral bursts, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [OFFER_BADGE], [ORIGINAL_PRICE], [OFFER_PRICE], [ACCENT_COLOR]), editable CTA sub-label ('Lifetime Pro License · Instant Access'), accent swatches, backdrop modes ('volt-dark', 'obsidian', 'transparent'), aspect ratios ('16:9', '1:1', '9:16'), and UI copy inside src/content.ts.
  - Build the deterministic HTML5 Canvas 2D motion engine in src/engine/renderPriceSlamFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls (use deterministic trig/hash seeds for all sparks and shockwave particles), and bind window.__VF_RENDER_AT__ = (t: number) => void on mount so automated frame capture or external scrubbers can jump deterministically to any timestamp t in seconds.
  - Synthesize punchy Web Audio API laser slash whoosh, damped bass impact thump, and bright crystalline launch chime in src/engine/sound.ts, strictly unlocked on user gesture and muted by default.
  - Build live parameter-synced code snippet generators for Web (standalone Canvas/HTML), HyperFrames (deterministic timeline composition), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Product or offer name (default: "PulseKit Pro"). Fictional product or plan headline displayed prominently across the top of the hero offer card.
- [OFFER_BADGE] — Discount badge pill copy (default: "SAVE 75% · LAUNCH OFFER"). Punchy promotional badge displayed above or beside the slammed offer price (no dates or years).
- [ORIGINAL_PRICE] — Original list price (default: "$199"). Pre-discount price struck through by the animated diagonal laser slash.
- [OFFER_PRICE] — Slammed promo price (default: "$49"). Oversized discounted price that slams onto center stage with elastic shockwave impact.
- [ACCENT_COLOR] — Primary electric accent hex (default: "#B6FF3B"). Primary volt-fintech highlight color for the offer price glow, shockwave rings, and savings badge.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-price-drop-discount-slam-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-price-drop-discount-slam-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-price-drop-discount-slam-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
