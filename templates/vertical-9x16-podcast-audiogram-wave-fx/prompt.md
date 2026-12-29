# Vertical 9x16 Podcast Audiogram Wave FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps podcast audiogram and word-by-word highlighted quote caption motion generator supporting 9:16 vertical and 16:9 widescreen aspect ratios, Warm Charcoal Dark, Warm Cream Paper, and Transparent Alpha backdrops, Web Audio voice-rhythm pulse synthesis, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Podcasters, independent media producers, social video editors, and creators publishing short-form audio clips.
- Goal: Present one unmistakable, high-craft broadcast audiogram animation occupying 85%+ of the viewport with live customization, deterministic scrubbing, and instant watermark-free WebM/PNG and code export.
- Tone: Warm, editorial, tactile, broadcast-studio precision with refined literary typography and restrained acoustic motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve relatively and zero source maps ship.
  - Import @fontsource/fraunces (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500) locally in src/main.tsx and await document.fonts.ready before first canvas draw.
  - Keep all default show data, transcript copy, theme palettes, and accent swatches in a single src/content.ts module.
  - Implement a pure deterministic canvas engine in src/engine/renderAudiogram.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, scrubbing, 2x PNG export, and 60fps WebM MediaRecorder export share the exact same renderer.
  - Synthesize optional voice-cadence acoustic pulses and tactile UI clicks in src/engine/sound.ts via Web Audio API only after explicit user interaction.
  - Implement parameter-synced snippet generators for Web (Canvas/JS), HyperFrames, and Remotion in src/engine/codeExport.ts.

## Variables
- [BRAND] — Podcast show title (default: "Field Notes Audio"). Fictional podcast or audio show name shown beside the cover emblem.
- [EPISODE_LABEL] — Episode badge label (default: "EP 048 · ACOUSTIC CRAFT"). Short uppercase episode number and topic tag (never include calendar dates or years).
- [SPEAKER] — Speaker name (default: "Nadia Okafor"). Invented host or guest name shown in the lower attribution bar.
- [SPEAKER_ROLE] — Speaker role or title (default: "Spatial Audio Director"). Concise speaker title displayed beside or beneath the speaker name.
- [QUOTE] — Highlighted transcript quote (default: "Great audio design disappears until you remove it. The quiet breath between two sentences carries half the story."). 14 to 28 words rendered with word-by-word kinetic highlighting synced to playback progress.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vertical-9x16-podcast-audiogram-wave-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Charcoal Stage `#141210` — Default full-viewport studio canvas background in Dark Editorial mode
- Obsidian Card Surface `#1E1A17` — Inner audiogram frame surface in Dark Editorial mode with 1px warm hairline border
- Terracotta Signal `#D96846` — Primary accent for active spoken word highlight pill, harmonic waveform energy core, and live indicator
- Champagne Amber `#E8B86D` — Secondary warm accent for waveform spring peak caps, acoustic gauge ticks, and cover emblem rings
- Warm Alabaster Ink `#F5EFE6` — High-contrast primary headline and spoken transcript ink on dark surfaces
- Warm Paper Canvas `#F4EFE6` — Alternate editorial warm-paper preset stage background
- Espresso Ink `#1D1916` — High-contrast serif transcript ink and border accents in Warm Paper preset
- Muted Stone `#9A8F84` — Unspoken upcoming caption ink, timecode numerals, and secondary metadata

### Typography
- Editorial Quote Display: Fraunces (OFL), weights 500/600/700
- Show & UI Sans: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Timecode & Code Mono: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; audiogram composition occupies 85%+ of viewport height on 9:16 (with >= 28px safe margin on desktop and >= 16px on 390px mobile) and scales proportionally to fill width cleanly on 16:9. Bottom-right corner chrome pill sits 16px inset on desktop (12px on mobile).
- Radius: 24px outer audiogram frame corners, 14px procedural cover emblem badge, 10px active word highlight pill, 9999px waveform bars and floating studio control pill, 16px collapsible studio drawer.
- Motion: Deterministic 60fps renderAt(t) timeline over a 12.0s seamless loop with automatic playback on load (paused cleanly into an iconic mid-quote active frame when prefers-reduced-motion is enabled).
- Motion: Word-by-word kinetic highlighting: upcoming words sit at 42% opacity, active word springs smoothly to 1.03x scale with a sliding warm terracotta highlight capsule (#D96846) and subtle lift (-2px), spoken words settle to crisp 100% ink.
- Motion: 56-bar symmetric multi-band harmonic waveform driven by deterministic syllable emphasis envelopes synced to each word's active interval, topped with spring-damped falling peak-hold dots in #E8B86D.
- Motion: Procedural cover emblem features gently breathing concentric acoustic resonance arcs rotating slowly at 6 deg/sec in sync with t.
- Motion: Compact drawer opens with crisp 220ms cubic-bezier(0.22, 1, 0.36, 1) scale-and-fade anchored from bottom-right.
- Imagery: 100% code-drawn high-DPI HTML5 Canvas editorial graphic with fine procedural warm paper/film grain texture overlay, geometric vinyl-wave episode emblem, calibrated acoustic scale ticks, and vector monogram speaker badge. Zero external images or photographs.

## Pages & Sections
### [BRAND] — 9:16 Podcast Audiogram Wave FX (`index.html`)
1. **Full-Viewport Deterministic Audiogram Canvas Stage** — Fills 100vw x 100dvh with a uniform studio backdrop (Warm Charcoal #141210, Warm Paper #F4EFE6, or subtle architectural checkerboard preview when Transparent Alpha mode is enabled; exported WebM/PNG honors genuine alpha transparency). Centered prominently occupying 85%+ of the viewport height (for 9:16 vertical default) or clean cinematic width (for 16:9 widescreen mode) is the crisp live HTML5 Canvas audiogram frame. Inside the frame: (1) Top broadcast masthead with a procedural 56x56 geometric acoustic cover emblem (terracotta and champagne concentric wave arcs), [BRAND] show title, [EPISODE_LABEL] monospace tag, and live pulsing studio dot + elapsed/total timecode (00:04.2 / 00:12.0). (2) Center kinetic serif quote block displaying [QUOTE] wrapped cleanly into balanced lines with word-by-word synchronized highlighting, sliding terracotta pill glow on the active word, and smooth typographic contrast between spoken, active, and upcoming words. (3) Multi-band reactive harmonic waveform (56 rounded vertical bars in terracotta-to-amber gradient with floating spring peak caps and hairline decibel ticks) reacting rhythmically to syllable accents in [QUOTE]. (4) Lower speaker attribution bar showing a procedural circular vector monogram emblem, [SPEAKER], [SPEAKER_ROLE], and an ultra-clean hairline playback progress bar along the bottom edge. Clicking directly on the stage toggles Play/Pause gently.
   Layout: Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 sm:p-7`). Canvas container dynamically computes exact responsive CSS display dimensions matching 9:16 or 16:9 while keeping DPR-scaled crisp backing resolution so nothing ever clips or overflows at 1440x900 or 390x844.
   Motion: Runs continuously at 60fps via requestAnimationFrame updating t = (t + dt * speed) % 12.0. Opens already mid-cadence (initial t = 3.6s on static/reduced-motion snapshot, or live smoothly progressing from 1.2s) so the waveform is vibrant and a featured word is immediately highlighted in the hero state.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Wrapped in a single outer container marked with the required attribute `data-vf-stage-chrome` pinned to the bottom-right corner. In its default collapsed state, renders one sleek compact translucent pill containing: Play/Pause icon button, compact range timeline scrubber with live monospace timecode (e.g. 04.2s), Web Audio voice-rhythm pulse mute/unmute icon button, Backdrop mode cycle button (Solid Dark / Warm Paper / Transparent Alpha), and a 'Studio' button that toggles the collapsible drawer. When expanded, a clean floating drawer opens upward from the bottom-right (max-height capped cleanly for 390x844 mobile with internal scroll and zero overflow) with 3 tabs: (1) Customize — live inputs for Show Title ([BRAND]), Episode Tag ([EPISODE_LABEL]), Speaker ([SPEAKER]), Speaker Role ([SPEAKER_ROLE]), Transcript Quote ([QUOTE]), Aspect Ratio toggle (9:16 Vertical / 16:9 Widescreen), Theme preset pills (Charcoal Dark / Warm Paper / Transparent), 4 Accent color swatches (#D96846 Terracotta, #E8B86D Ochre, #6BA389 Sage, #5B8DEF Cobalt), Speed selector (0.75x / 1x / 1.25x), and Reset defaults. (2) Export — 'Export 60fps WebM' button that deterministically captures a clean 12-second loop via canvas.captureStream(60) + MediaRecorder with live recording progress bar and automatic watermark-free download, plus 'Export 2x PNG' button that renders a crisp 2x high-resolution frame snapshot (preserving alpha transparency when Transparent mode is active). (3) Code — 3 sub-tabs for Web (Canvas/JS), HyperFrames, and Remotion (TSX) displaying clean, syntax-formatted, parameter-synced code reflecting current copy, aspect ratio, theme, and accent color, with a one-click Copy button. Inside the expanded drawer footer sits the subtle [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai).
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on narrow 390px screens so the pill and drawer stay compact, legible, and inside safe bounds with zero clipping.
   Motion: Spring-eased 220ms drawer expand/collapse transition; subtle tactile scale-down (0.96) on button press; Web Audio synthesized soft mechanical click when audio is unmuted.

## Assets
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono (OFL).
- icon: Minimal studio control icons imported from lucide-react (ISC).
- image: All artwork — procedural cover emblem, paper grain overlay, multi-band waveform, and speaker monogram badge — rendered purely in code via HTML5 Canvas 2D API with zero external images.

## Don'ts
- Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image URLs.
- Do not include any real podcast or audio streaming platform names, logos, player marks, or trademarked palettes.
- Do not draw a fake smartphone hardware bezel or commercial device frame around the 9:16 audiogram.
- Do not display any calendar dates, publication years, or release dates anywhere in the UI or default data.
- Do not surround the canvas stage with permanent sidebars, marketing headers, hero paragraphs, or page footers.
- Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Do not start Web Audio automatically before a user click gesture; keep sound muted by default with a clear one-click toggle.

---
— Prompt by VibeFather · https://vibefather.ai/t/vertical-9x16-podcast-audiogram-wave-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
