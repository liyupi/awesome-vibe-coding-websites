# Mobile Interactive Emoji Slider Poll

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Interactive Emoji Slider Poll UI component centered on a luminous frosted-daylight studio stage (#F5F7FA) for [BRAND] ('[POLL_BADGE]', asking '[POLL_QUESTION]', spanning '[LOW_LABEL]' to '[HIGH_LABEL]', with initial crowd average [CROWD_AVG]%). Dragging the pointer-captured custom glossy SVG expressive face thumb across a vibrant gradient track dynamically scales, velocity-tilts, and morphs its expression intensity in real time; releasing bursts crisp radial micro-sparks, recalculates and springs the crowd-average marker pill into place, and fires a playful gesture-unlocked Web Audio pop chime — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Mobile product designers, creative frontend engineers, and indie app makers crafting joyful frosted-glass reaction polls, physics-driven sliders, and playful micro-interactions in React and TypeScript.
- Goal: Deliver a tactile, museum-grade interactive emoji slider poll card with parametric code-drawn vector expressive faces (zero mismatched OS emoji bitmaps), velocity-sensitive tilt physics, luminous gradient track fill, radial micro-spark release bursts, animated crowd-average pill, keyboard accessibility, and copyable self-contained TSX source code.
- Tone: Playful frosted daylight optical glass: crisp translucent white sheen over cool studio mist, luminous candy-sunset track gradients, buoyant elastic bounce, and tactile joy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static paths resolve cleanly on any subpath without source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map sans/display and mono font families in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [POLL_BADGE], [POLL_QUESTION], [LOW_LABEL], [HIGH_LABEL], [CROWD_AVG]), initial vote count (1428), 5 intensity tier labels ('Chill', 'Curious', 'Warming Up', 'Hyped!', 'All In!'), 3 custom hand-coded vector expression packs ('Radiant Orb', 'Blazing Flame', 'Starry Heart'), and 3 luminous track gradient presets ('Sunset Berry', 'Sky Iris', 'Citrus Mint') in src/content.ts.
  - Author 100% custom code-drawn glossy SVG expressive reaction faces in src/components/ExpressiveFaceSvg.tsx so every expression tier (0-20%, 21-40%, 41-60%, 61-80%, 81-100%) renders identically across all platforms with smooth interpolated mouth curve, eye sparkle/star scaling, eyebrow angle, blush opacity, and specular glass highlight.
  - Implement a pure Web Audio API playful synthesizer in src/lib/pollAudio.ts that unlocks strictly after first user gesture, honors a mute toggle, and emits soft pitch-rising marimba-like ticks as the thumb crosses every 10% threshold plus an effervescent chord pop on release.
  - Implement smooth pointer-captured horizontal slider dragging with touch-action: none, velocity-derived rotational tilt clamped to [-16deg, +16deg] that springs back smoothly to 0deg on pause/release, radial micro-spark particle burst animation on release, and full keyboard ARIA slider support (role='slider', aria-valuemin=0, aria-valuemax=100, aria-valuenow, ArrowLeft/ArrowRight +/-5%, Shift+Arrow +/-10%, Enter/Space to trigger release celebration).
  - Respect @media (prefers-reduced-motion: reduce) across micro-spark bursts, elastic thumb scale, and crowd-average glide transitions.

## Variables
- [BRAND] — Fictional creator or host name (default: "Sunbeam Club"). Short invented host or community name shown subtly in the frosted poll card header.
- [POLL_BADGE] — Poll category pill label (default: "Community Pulse"). Short badge displayed alongside the live participant tally at the top of the card.
- [POLL_QUESTION] — Poll prompt headline (default: "How hyped are you for the rooftop synth set?"). Concise, playful poll question displayed cleanly in two lines inside the glass card (no dates or years).
- [LOW_LABEL] — Left low-intensity track label (default: "Low-key"). Short caption positioned beneath the 0% left end of the reaction track.
- [HIGH_LABEL] — Right max-intensity track label (default: "All in!"). Short caption positioned beneath the 100% right end of the reaction track.
- [CROWD_AVG] — Initial crowd-average percentage (default: "72"). Starting community average (integer 10 to 90) displayed by the animated crowd-average marker pill.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-interactive-emoji-slider-poll in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Porcelain Daylight Canvas `#F5F7FA` — Pure uniform zero-chrome full-viewport bright studio canvas
- Frosted Optical Glass `#FFFFFF` — Translucent white glass poll card body (bg-white/85 backdrop-blur-xl), floating readout bubbles, and thumb bezel
- Cool Mist Track Well `#E6ECF5` — Recessed unfilled slider track trough and subtle inactive preset pills
- Luminous Berry Magenta `#FF4D8D` — Vibrant heart of the active slider track gradient, micro-spark burst accents, and active reaction highlights
- Radiant Sunset Amber `#FF9F1C` — Warm high-intensity right stop of the track gradient and celebratory spark gold
- Playful Iris Violet `#7C5CFF` — Cool left-to-mid stop of the gradient track, crowd-average marker highlight, and subtle glass aura
- Daylight Sky Cyan `#38BDF8` — Fresh low-intensity gradient accent and crisp micro-spark cyan accents
- Deep Slate Ink `#0F172A` — Crisp high-contrast poll question headline, percentage readouts, and primary icons
- Soft Graphite Meta `#5B677D` — Secondary host label, vote tally, low/high track labels, and drawer metadata

### Typography
- Poll question headline, host badge, intensity labels, quick-jump pills, and drawer controls: Plus Jakarta Sans Variable (OFL), weights 500/600/700/800
- Tabular intensity percentage bubble, crowd-average readout, vote tally, and TSX code inspector: JetBrains Mono (OFL), weights 400/500/600/700

### Layout & motion
- Spacing: Optically centered zero-chrome bright studio composition (`min-h-screen w-full bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 overflow-x-hidden`). The standalone frosted-glass poll card measures `w-[min(396px,calc(100vw-32px))]` with `p-6` internal breathing room, ample vertical clearance above the slider track (`pt-11 pb-8`) so the scaling thumb, floating readout pill, radial micro-sparks, and crowd-average marker pill NEVER clip or collide at any slider value from 0% to 100%, and >=44px touch targets at both 1440x900 desktop and 390x844 mobile.
- Radius: 32px frosted optical glass poll card with specular 1px white rim, 9999px luminous gradient track, circular expressive thumb, floating intensity bubble, crowd-average pill, and corner floating chrome pill, 18px Controls/Code popovers.
- Motion: Dragging the pointer-captured thumb smoothly updates track fill at 60fps, dynamically scales the custom glossy vector expressive face from 1.0x (at 0%) up to 1.28x (at 100%, boosting +0.08x while actively pressed), and tilts the face up to +/-16deg proportional to horizontal drag velocity with spring return to 0deg.
- Motion: Crossing each 20% intensity band morphs the vector SVG face's eyes, brows, rosy blush glow, and smile curve smoothly across 5 expressive moods with a subtle pitch-rising Web Audio pop.
- Motion: Releasing the thumb triggers a 650ms radial burst of 16 colorful geometric micro-sparks (circles, four-point stars, confetti capsules) radiating cleanly from the thumb center with gravity decay and opacity fade.
- Motion: Immediately after release, the frosted Crowd-Average Marker Pill glides smoothly along the track over 420ms cubic-bezier(0.34, 1.45, 0.64, 1) to the recalculated blended community average while the participant tally ticks up by +1.
- Motion: All micro-spark bursts, velocity tilts, and spring glides honor prefers-reduced-motion: reduce with crisp instant visual feedback.
- Imagery: 100% pure code-drawn glossy 3D-shaded vector SVG expressive faces (with layered radial gradients, specular white catchlights, dynamic eyebrows, shimmering star eyes at peak intensity, and morphing smile paths), procedural SVG/DOM micro-spark burst particles, and lucide-react fine icons. Zero external images or OS-dependent emoji bitmaps.

## Pages & Sections
### [BRAND] — Interactive Emoji Slider Poll (`index.html`)
1. **Zero-Chrome Frosted Daylight Studio Stage** — A full-viewport pure bright studio canvas (#F5F7FA) displaying ONLY the optically centered standalone Mobile Interactive Emoji Slider Poll glass card and ONE detached compact floating Controls/Code pill at fixed bottom-4 right-4. Strictly NO outer navbar, NO page headline, NO descriptive paragraphs, NO marketing badges, and NO visible footer outside the Controls drawer. Opens directly in its vibrant, unmistakable interactive state poised at 78% with the glowing multi-stop gradient track, expressive radiant face thumb, floating readout pill, and visible crowd-average marker pill ready to grab and slide immediately.
   Layout: min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 pb-20 sm:p-6 relative, with ultra-soft restrained pastel iris and rose radial light strictly behind the glass card.
   Motion: Airy, tranquil frosted-daylight gallery stage with zero background clutter and zero scrollbars.
2. **Standalone Frosted Glass Emoji Slider Poll Card** — One tactile frosted-daylight optical glass card (`w-[min(396px,calc(100vw-32px))]`) built in four airy, impeccably balanced bands: (1) Card Header Bar: compact circular pastel emblem + [BRAND] name, crisp frosted [POLL_BADGE] pill, and live tabular participant tally (`1,428 votes`, updating to `1,429 votes` upon release); (2) Poll Question Headline: bold, warm two-line typography displaying [POLL_QUESTION] in Deep Slate Ink (#0F172A); (3) Interactive Gradient Reaction Slider Stage: generous vertical staging housing (a) a floating frosted intensity readout pill (`78% · Hyped!`) clamped smoothly within card bounds above the thumb, (b) the 18px-tall recessed track well (#E6ECF5) illuminated by the luminous multi-stop gradient fill, (c) the 56px pointer-captured custom glossy SVG expressive face thumb that scales, velocity-tilts, and morphs across 5 moods while dragging and emits a 16-particle geometric micro-spark burst upon release, (d) an animated translucent Crowd-Average Marker Pill (`Crowd avg · 72%`) pinned beneath the track with a crisp upward indicator pip that springs to the newly blended average when a vote lands, and (e) clean `[LOW_LABEL]` / `[HIGH_LABEL]` endpoint captions; and (4) Quick-Mood & Vote Feedback Footer: a sleek row of 4 crisp intensity shortcut pills (`20%`, `50%`, `78%`, `96%`) that animate the thumb smoothly and burst mini-sparks on tap, paired with a subtle status line showing `'Slide & release to vote'` (morphing into `'Vote counted · +6% above crowd'` + compact reset button once locked).
   Layout: w-[min(396px,calc(100vw-32px))] rounded-[32px] bg-white/85 backdrop-blur-xl border border-white shadow-[0_28px_72px_-20px_rgba(15,23,42,0.12),0_4px_16px_-4px_rgba(124,92,255,0.08),inset_0_1px_0_rgba(255,255,255,0.95)] p-6 flex flex-col gap-5. Track container enforces `touch-none select-none cursor-grab active:cursor-grabbing` and guarantees zero clipping of the scaling thumb or floating pill at 0% and 100%.
   Motion: 60fps pointer-captured slide with velocity tilt, parametric 5-tier SVG face morphing, 16-particle micro-spark burst on release, and elastic crowd-average marker pill recalculation.
3. **Floating Corner Controls & Code Chrome** — One compact detached frosted-glass floating pill wrapper anchored strictly at `fixed bottom-4 right-4` carrying the mandatory HTML attribute `data-vf-stage-chrome` so automated thumbnail and hover-video capture hides it automatically while interactive visitors retain full controls. Contains three sleek controls: (1) Web Audio pop sound mute/unmute icon button; (2) 'Controls' popover opening upward with Expressive Face Pack chips (`Radiant Orb`, `Blazing Flame`, `Starry Heart`), Track Gradient Palette chips (`Sunset Berry`, `Sky Iris`, `Citrus Mint`), Quick Action buttons (`Burst Sparks`, `Reset Vote`), Crowd Average visibility toggle, and ONE subtle muted [CREDIT] attribution link ('Template by VibeFather') tucked cleanly at the bottom inside the Controls drawer; and (3) 'Code' popover displaying clean, self-contained React + TypeScript source code for the `EmojiSliderPoll` component with a one-click 'Copy TSX' button and 'Copied!' confirmation.
   Layout: fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with `data-vf-stage-chrome` on the outer wrapper. Popovers constrain cleanly to `min(340px, calc(100vw - 32px))` and `max-h-[70vh] overflow-y-auto` with 0px horizontal overflow at 390x844 mobile.
   Motion: 160ms opacity and 6px upward float reveal on open, closing cleanly via Escape or outside click.

## Assets
- font: Self-host Plus Jakarta Sans Variable via @fontsource-variable/plus-jakarta-sans (OFL-1.1) imported in src/main.tsx.
- font: Self-host JetBrains Mono via @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx.
- icon: Use lucide-react (ISC) icons (Sparkles, RotateCcw, Users, SlidersHorizontal, Code2, Volume2, VolumeX, Copy, Check, Flame, Heart, Smile) alongside 100% custom code-drawn glossy SVG expressive reaction faces and procedural micro-spark shapes.

## Don'ts
- Do NOT render any outer page navbar, hero headline, descriptive paragraph, marketing cards, or visible footer outside the standalone glass slider poll card; keep the full studio backdrop pure #F5F7FA.
- Do NOT omit the `data-vf-stage-chrome` attribute on the `fixed bottom-4 right-4` floating Controls/Code wrapper, and keep the subtle [CREDIT] ('Template by VibeFather') link strictly inside the Controls drawer.
- Do NOT rely on raw system Unicode emoji characters as the main slider face (which vary wildly across OS and headless Linux); draw crisp glossy parametric vector SVG expressive faces so every tier looks museum-grade everywhere.
- Do NOT draw a recognizable commercial smartphone bezel, notch, story progress bar clone, or real mobile OS status bar around the component.
- Do NOT mention any real social media platforms, messaging apps, or trademarked emoji sets anywhere in copy, code, or comments.
- Do NOT display any calendar years, dates, or timestamps anywhere in the UI (only percentages like `78%`, `72%`, and participant counts like `1,428 votes`).
- Do NOT make any external network requests, CDN font loads, remote image fetches, or external audio downloads; synthesize all slider pops purely via Web Audio API unlocked after user gesture.
- Do NOT ship source maps in dist/ or allow the scaling thumb, readout pill, or spark burst to cause horizontal overflow or clipping at 390x844 mobile or 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-interactive-emoji-slider-poll · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
