# Usage Credit Tier Slider Checkout

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, museum-grade metered billing checkout component for [BRAND] that lets customers purchase [UNIT_NAME] packs through a tactile spring-detent volume slider with live tier discount unlocks, rolling tabular-numeral price updates, an auto-refill bonus toggle, and a simulated instant receipt state—staged alone on a pure uniform daylight canvas with a minimal corner chrome pill for presets, sound toggle, and copyable TSX code.

- Audience: Founders, product engineers, and design engineers building usage-based AI apps, API platforms, or compute dashboards who want a high-converting credit top-up checkout widget they can preview and copy directly.
- Goal: Let users feel the physical precision of tiered volume pricing in seconds, scrub through discount milestones effortlessly on desktop and mobile, test a realistic checkout confirmation flow, and copy the standalone React + Tailwind component code.
- Tone: Crisp, luminous, precise, and trustworthy fintech craft with tactile restraint and zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: framer-motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve via relative paths and no source maps ship to dist/.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700, 800) and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx and configure Tailwind fontFamily sans and mono to use them.
  - Centralize all default copy, tier definitions, pricing curves, preset packs, and copyable component source strings in src/content.ts so changing variables updates every visible label consistently.
  - Implement synthesized tactile detent clicks and harmonic tier-unlock chimes purely via the browser Web Audio API in src/lib/sound.ts, initializing AudioContext only after the first user pointer or keyboard interaction.
  - Add a CSS @media (prefers-reduced-motion: reduce) guard and Framer Motion MotionConfig reducedMotion='user' so spring transitions degrade to crisp instant state swaps.

## Variables
- [BRAND] — Product or platform name (default: "Kestrel Compute"). Fictional platform name shown in the card header badge and confirmation receipt.
- [UNIT_NAME] — Metered credit unit label (default: "Inference Credits"). Plural unit name displayed alongside slider volume counts and cost breakdown.
- [BASE_RATE_LABEL] — Starting list unit rate (default: "$1.00 / 1k credits"). Baseline undiscounted unit price displayed before volume discounts apply.
- [PRIMARY_CTA] — Checkout button action label (default: "Purchase Credits"). Primary button prefix paired with the live calculated total.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/usage-credit-tier-slider-checkout in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Alabaster `#F8FAFC` — Flat uniform full-viewport studio canvas backdrop with zero patterns or outer chrome
- Porcelain Card `#FFFFFF` — Primary checkout card surface with layered hairline rim and soft optical elevation
- Obsidian Slate `#0F172A` — Primary hero price numerals, headings, active slider thumb core, and primary CTA button fill
- Cobalt Pulse `#2563EB` — Active slider track gradient endpoint, active tier milestone border, keyboard focus ring, and interactive accent
- Mint Ledger `#059669` — Unlocked discount badges, savings highlight pill text, slider origin hue, and purchase confirmation seal
- Emerald Wash `#ECFDF5` — Soft luminous tint behind active volume discount pills and unlocked savings callouts
- Mist Rail `#F1F5F9` — Unfilled slider track trough, cadence toggle well, and compact breakdown ledger tray
- Slate Muted `#475569` — Secondary unit pricing captions, tier thresholds, and ledger labels maintaining >= 7:1 WCAG AA contrast
- Hairline Silver `#E2E8F0` — Crisp 1px structural borders, ledger dividers, and corner pill outline

### Typography
- Display & UI Controls: Plus Jakarta Sans (OFL), weights 500/600/700/800
- Tabular Pricing Numerals & TSX Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) framing a single checkout card constrained to max-w-[520px] w-full with 24px internal padding on desktop (20px on 390px mobile), 20px vertical rhythm between major zones, and 16px inset for the bottom-right corner chrome pill.
- Radius: 24px outer checkout card radius, 14px inner breakdown tray and tier chip radius, 12px primary CTA button radius, and full pill radius (9999px) for cadence switcher, savings badges, slider track, and corner chrome controls.
- Motion: Spring-detent slider thumb glides with stiffness 420 and damping 32, scaling subtly from 1 to 1.08 on pointer press and snapping smoothly when pulled within 2.5% of a tier threshold.
- Motion: Rolling tabular numeral transitions animate individual price and unit-rate updates over 180ms cubic-bezier(0.22, 1, 0.36, 1) with zero horizontal width jitter (font-variant-numeric: tabular-nums).
- Motion: Tier unlock badge triggers a 260ms micro-spring pop (scale 0.94 to 1.04 to 1) and emerald glow pulse whenever the slider crosses into a higher discount bracket.
- Motion: Checkout CTA transitions seamlessly via AnimatePresence (240ms) from purchase mode into an inline verified receipt state with an SVG path-drawn checkmark.
- Motion: All spring animations collapse to instant clean transitions when prefers-reduced-motion is enabled.
- Imagery: Pure code-crafted vector UI: custom inline SVG geometric brand mark for [BRAND], crisp 1.5px stroke icons from lucide-react, subtle radial emerald-cobalt sheen along the top 2px hairline of the card, and zero external bitmaps or photographic dependencies.

## Pages & Sections
### [BRAND] — Usage Credit Tier Slider Checkout (`index.html`)
1. **Pure Studio Canvas Stage** — A completely flat, uniform daylight studio stage (#F8FAFC) containing solely the centered Usage Credit Tier Slider Checkout card and the tucked bottom-right floating corner chrome pill. Zero top navigation bars, zero marketing hero copy, zero outer device frames, and zero page footers.
   Layout: Full viewport height flex container (min-h-[100dvh] w-full flex items-center justify-center bg-[#F8FAFC] px-4 py-8 sm:px-8) centering the single interactive checkout card at realistic production component dimensions (w-full max-w-[520px]) with zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.
   Motion: Static zero-distraction canvas so every visual focus stays on the luminous checkout component; card renders visible immediately on initial paint without hidden opacity traps.
2. **Checkout Card Header & Cadence Switch** — Top strip inside the Porcelain Card (#FFFFFF) displaying a crisp geometric inline SVG emblem for [BRAND], pack title '[BRAND] · [UNIT_NAME]', active unlocked tier pill ('Growth Tier · 20% off' in Emerald Wash #ECFDF5 with Mint Ledger #059669 text and sparkle/shield icon), and a tactile segmented toggle switching between 'One-time' and 'Auto-refill (-5%)'. Defaults on load to 'One-time' at the signature Growth tier (250,000 credits, 20% off).
   Layout: Responsive flex row on desktop (justify-between items-center gap-3) stacking cleanly into two balanced rows on 390px mobile; segmented toggle uses a Mist Rail (#F1F5F9) pill container with a sliding white elevated active indicator.
   Motion: Shared-element spring indicator (layoutId) glides across the cadence toggle in 220ms; active tier pill pops subtly when a new volume threshold unlocks.
3. **Live Price Readout & Effective Unit Cost** — Primary financial summary block showing the selected volume ('250,000 [UNIT_NAME]'), bold tabular-nums final total ('$200.00' in 40px Plus Jakarta Sans 800 / JetBrains Mono numerals), struck-through undiscounted list price ('$250.00'), bright emerald savings badge ('Save $50.00'), and right-aligned effective unit rate chip ('$0.80 / 1k credits' vs baseline [BASE_RATE_LABEL]).
   Layout: Two-column metric header (flex flex-wrap items-end justify-between gap-3) with clear visual hierarchy so total cost anchors left and per-unit rate + savings anchor right; adapts cleanly on 390px without clipping or wrapping mid-number.
   Motion: Animated numeric interpolation smoothly counts total price, savings, and per-1k unit cost over 180ms on tier clicks while tracking 1:1 at 60fps during direct slider scrubbing.
4. **Spring-Detent Volume Slider & Tier Unlock Rail** — Custom accessible pointer-draggable and keyboard-navigable range slider spanning 25,000 to 5,000,000 credits on a piecewise perceptual scale across four volume tiers: Starter (50k, 0% off), Growth (250k, 20% off — default active position), Scale (1M, 35% off), and Enterprise (5M, 48% off). Includes glowing Mint-to-Cobalt gradient active fill (#059669 to #2563EB), four crisp detent tick notches along the rail, tactile pill thumb with micro-grip ridges and floating volume tooltip while dragging, plus four clickable tier cards directly below showing tier name, minimum credits, discount badge, checkmark for unlocked states, and a contextual next-tier nudge ('Add 750k more to unlock 35% off').
   Layout: Full-width interactive rail with generous 44px touch hit area (for effortless thumb dragging on 390px mobile), followed by a 4-column tier chip grid on desktop (grid-cols-2 sm:grid-cols-4 gap-2) so each tier remains legible and >= 44px tall on mobile.
   Motion: Magnetic detent snap gently pulls within 2.5% of tier thresholds; clicking any tier chip spring-glides the thumb and fill bar smoothly; optional Web Audio API plays a crisp soft mechanical tick on step changes and a warm two-note harmonic chime upon unlocking a higher tier.
5. **Breakdown Ledger & Instant Checkout CTA** — Compact Mist Rail (#F1F5F9/80) summary tray with 1px Hairline Silver (#E2E8F0) border listing exact line items: 'Included allocation' ('250,000 [UNIT_NAME]'), 'Volume discount (20%)' ('-$50.00' in #059669), optional 'Auto-refill bonus (5%)' when enabled, and 'Estimated capacity' ('~830k standard requests · Never expire'). Directly below sits the full-width primary Obsidian Slate (#0F172A) CTA button reading '[PRIMARY_CTA] · $200.00' with an arrow icon and subtle top highlight. Clicking it enters an inline verified receipt confirmation view showing an animated Mint Ledger checkmark seal, generated receipt code (e.g. 'KC-4829'), summary of credited units, a 'Download Receipt (.json)' local blob export button, and a 'Buy another pack' reset button.
   Layout: Rounded-14px ledger card with 12px padding and aligned left/right tabular rows, followed by a 48px-tall full-width CTA button and a muted single-line security/rollover caption ('Instant balance credit · Unused credits roll over automatically').
   Motion: Primary CTA features subtle hover lift (-1px) and tactile active press (scale 0.985); submitting swaps smoothly into the receipt card via 240ms crossfade + SVG stroke draw.
6. **Corner Stage Chrome Pill & TSX Code Drawer** — Minimal floating daylight pill tucked into the outer bottom-right corner carrying the mandatory HTML attribute data-vf-stage-chrome on both the corner pill container and the collapsible code drawer overlay. Contains three compact controls: (1) a quick scenario preset cycler ('AI Credits' / 'Render Min' / 'API Calls') that live-updates unit names and pricing scales, (2) a tactile Web Audio mute/unmute toggle icon button with tooltip, and (3) a 'TSX Code' button that opens a clean slide-over drawer displaying syntax-highlighted copyable UsageCreditCheckout.tsx code and prop interface docs with one-click copy confirmation.
   Layout: Fixed bottom-right wrapper (fixed bottom-4 right-4 z-40) with attribute data-vf-stage-chrome='' styled as a translucent porcelain pill (bg-white/90 backdrop-blur-md border border-[#E2E8F0] rounded-full p-1 shadow-sm flex items-center gap-1). The code drawer stays closed by default so the stage remains 100% pure on initial load and opens as a 460px-wide right sheet (full-width sheet on 390px mobile) also carrying data-vf-stage-chrome=''.
   Motion: Code drawer slides in smoothly over 240ms cubic-bezier(0.22, 1, 0.36, 1) with soft backdrop dim; copy button morphs icon from Copy to Check for 1800ms.

## Assets
- font: Self-host Plus Jakarta Sans (weights 500, 600, 700, 800, OFL) via @fontsource/plus-jakarta-sans.
- font: Self-host JetBrains Mono (weights 400, 500, 600, OFL) via @fontsource/jetbrains-mono.
- icon: Use lucide-react (ISC license) for crisp 1.5px stroke icons (Sparkles, Check, ArrowRight, Volume2, VolumeX, Code2, Copy, Download, RotateCcw, SlidersHorizontal, Zap, X) plus a custom inline SVG geometric mark for [BRAND].

## Don'ts
- Do not add page headers, navigation bars, marketing hero text, feature grids, testimonials, or footers around the standalone component—keep the viewport a pure uniform #F8FAFC studio canvas.
- Do not omit the exact attribute data-vf-stage-chrome on the bottom-right corner chrome pill wrapper and its collapsible code drawer overlay.
- Do not distort or stretch the checkout card to 1440px wide; keep it at realistic reusable UI width (max-w-[520px]) centered on the studio stage.
- Do not start the component in an empty, zero-credit, or collapsed state; always open directly in the rich active Growth tier state (250,000 credits, 20% discount unlocked).
- Do not include any real payment processor names, card network logos, competitor names, or calendar years/dates anywhere in the UI copy or sample receipts.
- Do not load external Google Fonts, CDN scripts, remote images, or external audio files; self-host all Fontsource fonts and synthesize detent sounds purely via Web Audio API.
- Do not ship source maps or backend API calls; set build.sourcemap: false and base: './' in vite.config.ts and keep all interactions 100% client-side.
- Do not allow horizontal overflow or cramped controls at 390x844 mobile; keep touch targets >= 44px and tabular numerals aligned.

---
— Prompt by VibeFather · https://vibefather.ai/t/usage-credit-tier-slider-checkout · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
