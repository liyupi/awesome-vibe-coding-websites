# AI Credit Balance Usage Meter Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone dark volt-fintech AI credit balance and token consumption meter card for [BRAND], centered on a zero-chrome uniform obsidian studio stage (#0B0D0C). Opens directly in its highest-recognition active state featuring a crisp remaining-balance readout, a multi-segment fictional engine consumption bar with interactive hover/click breakdown popover, a smooth tactile recharge pack slider with live projected meter extension and bonus tier pill, an auto-reload toggle, and a high-contrast electric volt-lime top-up CTA with genuine live balance commit animation. Includes a discreet bottom-right corner chrome pill tagged with data-vf-stage-chrome housing usage scenario presets, Web Audio toggle, and a copyable React/Tailwind TSX drawer.

- Audience: AI product engineers, fintech/billing UI developers, and SaaS founders building transparent credit meters and instant top-up widgets.
- Goal: Deliver a razor-sharp, realistic-proportion billing meter card with interactive telemetry breakdowns, tactile slider preview mechanics, crisp 390px mobile fit, and clean copy-ready TSX.
- Tone: High-precision, electric, confident, and restrained — dark fintech instrument legibility with kinetic volt-lime feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), framer-motion (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false for portable static hosting.
  - Import self-hosted Fontsource packages in src/main.tsx: @fontsource/space-grotesk/500.css, @fontsource/space-grotesk/600.css, @fontsource/space-grotesk/700.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/400.css, @fontsource/jetbrains-mono/500.css, and @fontsource/jetbrains-mono/600.css.
  - Configure tailwind.config.js fontFamily tokens: display -> ['Space Grotesk', 'system-ui', 'sans-serif'], sans -> ['Inter', 'system-ui', 'sans-serif'], mono -> ['JetBrains Mono', 'monospace'].
  - Keep all fictional workspace metadata, engine breakdown segments, recharge pack tiers, and scenario presets centralized in src/content.ts.
  - Implement src/sound.ts using pure Web Audio API synthesis (subtle precision ratchet ticks on recharge slider stops and a soft ascending synth chime on credit top-up commit; muted until enabled by user gesture).
  - Wrap root in Framer Motion MotionConfig reducedMotion='user' and apply font-variant-numeric: tabular-nums on all credit and dollar counters.

## Variables
- [BRAND] — AI workspace name (default: "Helios Compute"). Fictional platform name in the meter header and TSX defaults.
- [PLAN_TIER] — Current subscription tier badge (default: "Scale Workspace"). Plan badge rendered beside the workspace label.
- [UNIT_LABEL] — Credit or token unit label (default: "credits"). Unit displayed beside remaining and recharge quantities.
- [CTA_VERB] — Primary top-up action phrase (default: "Add Credits"). Verb prefix used on the high-contrast volt upgrade/top-up button.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-credit-balance-usage-meter-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Studio `#0B0D0C` — Uniform zero-chrome dark studio canvas backdrop surrounding the centered meter card
- Carbon Card `#131715` — Primary standalone credit meter card shell with crisp hairline border
- Graphite Well `#1A201D` — Recharge slider preview panel, floating breakdown popover surface, and recessed bar track
- Chalk Ink `#F4F7F5` — Primary balance figures, headings, active legend labels, and high-contrast values
- Steel Sage `#8B9891` — Secondary telemetry captions, burn-rate sublabels, and inactive step ticks
- Carbon Hairline `#26302B` — 1px outer card borders, sub-panel dividers, and popover rims
- Volt Lime `#C8FF2E` — Primary CTA fill (paired with #0B0D0C text), active recharge slider track/thumb, top engine bar segment, and projected credit preview pulse
- Signal Cyan `#2EE6D6` — Second engine telemetry segment (Aether Vision HD) and bonus credit tier badge
- Solar Amber `#FFB020` — Third engine telemetry segment (Pulse Flash Lite) and low-balance warning chip
- Orchid Pulse `#A78BFA` — Fourth engine telemetry segment (Vector Embed v4) and secondary accent dots

### Typography
- Balance Readout & Card Title: Space Grotesk (OFL), weights 500/600/700
- UI Controls & Breakdown Labels: Inter (OFL), weights 400/500/600
- Tabular Numbers, Pricing & Code: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Uniform obsidian studio padding 24px on desktop and 16px on mobile; centered credit meter card max-width 490px with 22px–24px internal card padding, 16px–18px vertical section rhythm, and crisp visual balance so the standalone card sits framed cleanly inside 1440x900 desktop and 390x844 mobile.
- Radius: 22px outer card shell, 16px inner recharge slider panel, 10px segmented meter track, 12px breakdown popover and primary CTA button, 9999px status pills and slider thumb.
- Motion: Segmented consumption bar widths animate smoothly via Framer Motion spring (stiffness: 340, damping: 30) whenever a usage preset changes or a simulated top-up is committed.
- Motion: Hovering or focusing any bar segment or legend item elevates that segment with a subtle luminous halo, softens sibling opacity to 0.5, and glides a floating breakdown popover smoothly to align above the active segment (default state opens with an inline active breakdown strip visible so telemetry is immediately legible on first paint).
- Motion: Dragging the recharge pack slider animates the dashed Volt Lime projected-balance extension live on the meter track and smoothly transitions the credit total and cost figures.
- Motion: Clicking the Volt Lime CTA triggers a tactile press detent and morphs into a crisp confirmation pill ('+250,000 credits added') for 1800ms while genuinely increasing the available credit pool.
- Motion: All motion respects prefers-reduced-motion.
- Imagery: Pure code-drawn dark volt-fintech telemetry graphics with subtle hatched volt projection pattern, crisp SVG sparkline/segment precision, subtle top specular inner rim, and Lucide icons. Zero external images or raster bitmaps.

## Pages & Sections
### [BRAND] — AI Credit Usage Meter (`index.html`)
1. **Pure Obsidian Studio Stage** — A full-viewport uniform Obsidian Studio (#0B0D0C) backdrop with zero top header, zero sidebar, zero marketing paragraph, and zero page footer. Holds exclusively the centered AI Credit Balance Usage Meter Card and the discreet bottom-right corner chrome pill.
   Layout: min-h-screen w-full flex items-center justify-center bg-[#0B0D0C] px-4 py-8 transition-colors duration-300.
   Motion: Crisp 240ms subtle fade-and-settle mount; all figures and meter segments are immediately visible.
2. **Balance Hero Header & Burn Telemetry** — Top section of the centered carbon card (`max-w-[490px]`, `#131715`, `1px solid #26302B`, subtle top specular inner edge and deep obsidian shadow). Displays a crisp workspace pill ([BRAND] with Zap icon) and [PLAN_TIER] badge on top, followed by the large tabular remaining balance readout (`143,000` [UNIT_LABEL] remaining of `500,000`) paired with a right-aligned usage status badge (`71.4% used` in Solar Amber / Volt Lime pill) and a clean evergreen pace line (`Avg burn 12.4k / cycle · ~11 cycles left`).
   Layout: Clean stacked header with flex-wrap alignment ensuring zero truncation or horizontal overflow at 390px mobile.
   Motion: Smooth tabular number transitions when top-up credits are committed or scenario presets change.
3. **Segmented Model-Breakdown Bar & Interactive Popover** — A 14px-tall segmented telemetry bar divided by clean 3px obsidian gaps across four 100% fictional AI engines: (1) 'Helios Pro Reason' (Volt Lime `#C8FF2E`, 46% · 164,200 credits · reasoning & agents), (2) 'Aether Vision HD' (Signal Cyan `#2EE6D6`, 27% · 96,400 credits · image & canvas), (3) 'Pulse Flash Lite' (Solar Amber `#FFB020`, 17% · 60,700 credits · rapid drafts), and (4) 'Vector Embed v4' (Orchid Pulse `#A78BFA`, 10% · 35,700 credits · semantic retrieval), followed by the recessed remaining-capacity track plus a subtle hatched Volt Lime projected-capacity extension preview driven by the recharge slider below. Hovering or clicking any segment (or its corresponding item in the compact 2x2 interactive breakdown grid directly underneath) displays a crisp breakdown popover / active inspector card detailing that engine's share, exact credit spend, and cost per 1k calls. Opens with 'Helios Pro Reason' subtly highlighted in the active inspector pill so visitors immediately read the engine telemetry at a glance.
   Layout: Full-width segmented track inside the card (`rounded-[10px] p-1 bg-[#1A201D] border border-[#26302B]`), anchored relative container for the hover popover (clamped safely within card bounds so it never clips on 390px mobile), followed by a crisp 2-column legend grid (`grid-cols-2 gap-2`).
   Motion: Spring-animated segment width recalculation, smooth popover slide/fade on hover or tap, and subtle highlight glow on the active engine.
4. **Animated Recharge Slider Preview & High-Contrast CTA** — Elevated Graphite Well (`#1A201D`, `rounded-2xl`, `p-4`, `border border-[#26302B]`) dedicated to instant top-up simulation. Shows 'Quick Top-Up Preview' + live animated projected balance (`143k → 393k` [UNIT_LABEL]) and a Signal Cyan bonus pill (`+12% bonus` when tier >= $75, `+20% bonus` at $150+). Includes a custom tactile 5-stop stepped slider (`$15 · +100k`, `$35 · +250k` [default active stop], `$75 · +600k`, `$150 · +1.35M`, `$300 · +3.0M`) with clickable stop labels, draggable Volt Lime thumb, and live effective unit rate readout (`$0.14 / 1k`). Beneath the slider well sits a compact 'Auto-reload below 10%' toggle switch row, followed by the full-width high-contrast Electric Volt Lime (`#C8FF2E`, `#0B0D0C` ink) primary button (`[CTA_VERB] · +250,000 ($35)`). Clicking commits the recharge locally: the card's remaining credit pool genuinely increases, the segmented usage bar recalculates smoothly to reflect expanded headroom, and the CTA morphs into a confirmation state (`+250,000 credits added`) before resetting cleanly.
   Layout: Spacious vertical stack inside the card footer with >=44px touch targets on the slider thumb, preset stop buttons, auto-reload toggle, and primary volt button.
   Motion: Tactile stepped slider spring fill, dashed projected-capacity bar shimmer, and CTA confirmation morph with optional Web Audio chime.
5. **Minimal Corner Stage Chrome & Copyable TSX Drawer** — Discreet floating dark glass utility pill pinned to the bottom-right corner (`fixed bottom-4 right-4 z-40`) with `data-vf-stage-chrome` on its outermost wrapper element so automated thumbnails and hover video capture only the pure credit meter card. Contains: (1) Usage scenario preset cycler (`71% Active` / `92% Low` / `24% Fresh`), (2) Web Audio detent sound toggle, and (3) 'Copy TSX' drawer trigger opening a clean obsidian code sheet with copyable standalone React + TypeScript + Tailwind code for `<AiCreditMeterCard />`.
   Layout: Compact floating pill (`rounded-full px-2 py-1.5 bg-[#131715]/92 backdrop-blur-md border border-[#26302B] shadow-lg flex items-center gap-1`); clean scrollable code drawer max-w-[640px] with one-click copy button.
   Motion: 200ms opacity + scale drawer spring and subtle Volt Lime focus highlights.

## Assets
- icon: Install lucide-react (ISC) for all crisp UI icons (Zap, Sparkles, ArrowUpRight, Check, RefreshCw, SlidersHorizontal, Volume2, VolumeX, Code2, Copy, X, Layers, Info).
- font: Self-host Space Grotesk (OFL), Inter (OFL), and JetBrains Mono (OFL) via @fontsource packages bundled locally into dist/.

## Don'ts
- Never add a top navigation bar, billing page sidebar, marketing heading outside the card, or footer chrome around the meter card — keep the #0B0D0C studio backdrop pure and uniform.
- Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Never mention real AI labs, real model names, real payment processors, or fintech brands anywhere in copy, legend items, or code.
- Never include calendar dates, billing cycle year strings, or real API/payment endpoints anywhere in the UI or code.
- Never load external fonts, CDNs, analytics, or external media files.
- Never allow horizontal overflow or clipped hover popovers at 390x844 mobile viewport.
- Never ship source maps in dist/ (keep build.sourcemap: false) or include any backend requests.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-credit-balance-usage-meter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
