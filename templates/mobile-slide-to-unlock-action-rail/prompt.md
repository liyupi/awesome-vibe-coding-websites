# Mobile Slide-to-Unlock Action Rail

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone Mobile Slide-to-Unlock / Slide-to-Confirm Action Rail component presented on a zero-chrome obsidian studio stage (#090A0E). Users drag a tactile smoked-glass thumb across a shimmering chevron track to authorize a high-trust mobile transaction for [BRAND], watching progressive luminous emerald track fill bloom toward the threshold before snapping smoothly into a verifying spinner and animated checkmark badge with Web Audio feedback and one-tap reset.

- Audience: Frontend engineers, design engineers, and mobile product teams building high-confidence confirmation controls for payments, transfers, and sensitive approvals.
- Goal: Deliver an immediately playable, copy-ready React and TypeScript tactile slide-to-confirm primitive with spring return physics, clean state transitions, synthesized Web Audio feedback, and a corner-tucked Controls and Code inspector.
- Tone: Precise, calm, high-craft hardware-inspired fintech minimalism with zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve relatively in static hosting with zero source maps.
  - Import '@fontsource-variable/plus-jakarta-sans' and '@fontsource-variable/jetbrains-mono' in src/main.tsx and map them in tailwind.config.ts as sans and mono font families.
  - Define custom CSS keyframes in src/index.css for the directional chevron shimmer wave, luminous text sheen sweep, subtle emerald ring pulse, and SVG checkmark stroke-draw transition, all guarded by @media (prefers-reduced-motion: reduce).
  - Centralize all default brand, recipient, amount, label, and preset strings in src/content.ts so swapping variables updates the entire component cleanly.
  - Implement a zero-dependency Web Audio API synthesizer module in src/lib/hapticAudio.ts that lazily initializes AudioContext on first user gesture and synthesizes soft tick detents (short filtered sine/triangle burst), threshold click, and a gentle two-note harmonic completion chime.

## Variables
- [BRAND] — Fictional product or payment brand (default: "Kestrel Pay"). Short invented fintech or app name; never use real payment brands.
- [RECIPIENT] — Payment recipient or target action (default: "Vespera Studio"). Merchant, recipient account, or protected destination shown above the rail.
- [AMOUNT] — Primary amount or value (default: "$248.00"). Formatted numeric amount displayed in tabular numerals.
- [ACTION_LABEL] — Idle rail prompt label (default: "Slide to confirm"). Short imperative phrase displayed inside the rail track.
- [CONFIRMED_LABEL] — Post-confirmation status label (default: "Payment confirmed"). Brief confirmation text revealed beside the animated checkmark.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-slide-to-unlock-action-rail in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Obsidian Studio Backdrop `#090A0E` — Pure solid full-viewport studio stage canvas
- Smoked Glass Card Surface `#12151E` — Elevated standalone confirmation card housing with subtle translucent depth
- Rail Track Recessed Well `#0D1017` — Recessed inner channel for the slide track with 1px specular rim
- Luminous Emerald Accent `#10B981` — Progressive drag fill, verifying spinner ring, and verified badge core
- Mint Glow Highlight `#34D399` — Threshold peak glow, active chevron illumination, and checkmark stroke
- Crisp Porcelain Ink `#F4F6FB` — Primary numeric amount and thumb icon contrast
- Muted Slate Ink `#8B93A7` — Secondary recipient metadata, subtle captions, and idle chevrons

### Typography
- UI Display & Labels: Plus Jakarta Sans (OFL), weights 500/600/700
- Tabular Figures & Code Inspector: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Centered studio composition with zero outer page chrome. The standalone confirmation module spans w-[min(368px,calc(100vw-32px))] with 20px internal card padding, 16px vertical rhythm between the compact transaction summary and the 68px-tall slide rail, and 6px inner track gutter around the 56px circular thumb.
- Radius: 28px outer confirmation module card, 9999px full pill rail track and circular drag thumb, 14px internal status chips and Controls/Code floating drawers.
- Motion: Directional 3-chevron cascade shimmer sweeps left-to-right across the idle track every 2.2s with staggered opacity peaks.
- Motion: Pointer-captured thumb tracks horizontal pointer delta 1:1 with touch-action: none, dynamically scaling emerald fill width and border luminance with progress (0 to 1).
- Motion: Unfinished drags released below the confirmation threshold (default 86%) rebound smoothly back to 0 using a requestAnimationFrame damped spring simulation (stiffness 260, damping 24) rather than a flat linear transition.
- Motion: Crossing the threshold triggers an immediate subtle thumb scale detent (1.0 -> 1.06 -> 1.0) and a crisp Web Audio click; releasing past threshold snaps to 100%, morphs the rail cleanly into a 780ms verifying spinner state, then draws the emerald checkmark stroke and emits a gentle radial ring pulse.
- Motion: All continuous shimmer, spring rebound, and pulse animations degrade to instant crisp transitions when prefers-reduced-motion: reduce is active.
- Imagery: Zero raster photography or external artwork. All visuals are pure geometric code: custom crisp SVG geometric brand emblem for [BRAND], layered directional chevron SVGs, animated SVG spinner arc and stroke-drawn checkmark, subtle CSS specular borders, and a restrained obsidian radial light bloom centered strictly behind the card.

## Pages & Sections
### [BRAND] — Mobile Slide-to-Unlock Action Rail (`index.html`)
1. **Zero-Chrome Obsidian Studio Stage** — A full-viewport pure obsidian studio backdrop (#090A0E) containing ONLY the centered standalone Mobile Slide-to-Confirm Action Rail component and the detached corner stage-chrome pill. There is no outer navbar, no page headline, no explanatory paragraph, no marketing badges, and no visible page footer. At first paint, the standalone component sits optically centered in its signature ready state at generous, realistic mobile-card scale.
   Layout: min-h-screen w-full overflow-x-hidden bg-[#090A0E] flex items-center justify-center p-4 relative, with a soft non-interactive radial emerald-slate ambient halo strictly behind the centered component.
   Motion: Static studio backdrop with zero distracting floating particles or page-level scroll gimmicks; subtle ambient emerald intensity responds gently to rail drag progress (0.06 to 0.16 opacity).
2. **Standalone Slide-to-Confirm Card & Haptic Rail** — A compact, jewel-like smoked-glass confirmation card housing two tightly coupled elements: (1) a minimal top transaction strip displaying [BRAND]'s small geometric SVG emblem, [RECIPIENT] label with subtle verified dot, and right-aligned tabular [AMOUNT] (default '$248.00') with a live micro-status tag ('Ready', 'Release to confirm', 'Verifying', 'Authorized · Ref #KS-8942' — strictly zero dates or years); and (2) the centerpiece 68px-tall pill Slide-to-Confirm Action Rail. Inside the recessed track sit centered shimmering text ('[ACTION_LABEL]') flanked by three directional right-pointing chevrons, a progressive luminous emerald gradient fill anchored to the left edge behind the thumb, and a 56px brushed dark-glass circular drag thumb with a crisp right-arrow icon. Dragging past the threshold (default 86%) illuminates the emerald rim and flips the track hint to 'Release to confirm'. Releasing triggers a 780ms verifying spinner state, followed by a verified emerald state showing an animated SVG checkmark, '[CONFIRMED_LABEL]', and a sleek inline 'Reset' pill button directly below the rail to replay immediately. Full keyboard accessibility: focusing the thumb lets users hold ArrowRight or press Enter/Space to run the confirmation smoothly.
   Layout: w-[min(368px,calc(100vw-32px))] rounded-[28px] bg-[#12151E]/95 border border-white/10 shadow-[0_28px_80px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.08)] p-5 flex flex-col gap-4. Track rail is relative h-[68px] w-full rounded-full bg-[#0D1017] p-[6px] border border-white/[0.08] overflow-hidden select-none touch-none. Inline Reset pill animates smoothly into a dedicated compact slot when confirmed without causing horizontal overflow at 390px.
   Motion: Smooth pointer-capture horizontal dragging with 1:1 thumb tracking, progressive emerald fill width and edge glow, text cross-fade as thumb advances, spring-damper rebound on early release, threshold detent scale pulse, smooth spinner-to-checkmark SVG stroke morph, and synthesized Web Audio ticks at 25%, 50%, 75%, threshold detent at 86%, and warm harmonic completion chime.
3. **Floating Corner Controls & Code Chrome** — A single detached floating pill wrapper fixed at bottom-4 right-4 with the mandatory HTML attribute data-vf-stage-chrome so automated thumbnail/video capture hides it while live visitors retain full control. The pill holds three compact buttons: (1) Audio toggle icon button (Sound On / Muted), (2) 'Controls' toggle opening a compact floating frosted-obsidian popover anchored above the pill containing live preset chips ('Checkout Pay', 'Vault Unlock', 'Wire Transfer'), accent theme swatches ('Emerald', 'Cyan', 'Amber'), confirmation threshold range slider (70% to 95%, default 86%), spring feel toggle ('Snappy' / 'Silky'), quick 'Simulate Slide' and 'Reset Rail' action buttons, and a subtle muted [CREDIT] attribution row tucked cleanly at the bottom of the Controls drawer; and (3) 'Code' toggle opening a sleek floating code viewer panel with clean, self-contained React + TypeScript source for the SlideActionRail component and a one-click 'Copy TSX' button.
   Layout: fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popover drawers constrain width to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto so they fit cleanly on 390x844 mobile screens with 0px horizontal overflow.
   Motion: Crisp 160ms opacity and 6px upward translate entrance when opening Controls or Code panels, with Escape key and click-outside dismissal.

## Assets
- font: Self-host Plus Jakarta Sans via @fontsource-variable/plus-jakarta-sans (OFL-1.1) imported directly in src/main.tsx.
- font: Self-host JetBrains Mono via @fontsource-variable/jetbrains-mono (OFL-1.1) imported directly in src/main.tsx.
- icon: Use lucide-react (ISC) icons for UI controls (Volume2, VolumeX, SlidersHorizontal, Code2, RotateCcw, Copy, Check, ArrowRight, ShieldCheck) and hand-coded crisp SVG directional chevrons, spinner arc, and checkmark stroke path.

## Don'ts
- Do NOT render any outer page header, navbar, hero title, description paragraph, feature list, or visible page footer outside the standalone component; keep the studio backdrop pure #090A0E obsidian.
- Do NOT forget the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code floating wrapper (including its popover/code drawer and the subtle [CREDIT] link inside the Controls drawer).
- Do NOT draw a fake smartphone frame, notch, bezel, carrier bar, or any real hardware silhouette around the component.
- Do NOT mention any real payment networks, banks, mobile operating systems, or third-party commercial brands.
- Do NOT display any dates, calendar months, timestamps, or years anywhere in the frontend UI or transaction metadata.
- Do NOT make any external network requests, CDN font loads, external audio file fetches, or backend API calls; synthesize all audio locally with the Web Audio API after a user gesture.
- Do NOT emit source maps in dist/ or use absolute /assets/ paths; keep vite base set to './' and guarantee zero horizontal overflow at 390x844 mobile and zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-slide-to-unlock-action-rail · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
