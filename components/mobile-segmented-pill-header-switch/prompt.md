# Mobile Segmented Pill Header Switch

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome frosted glass mobile segmented pill header component for [BRAND] centered on a clean studio backdrop. Features a spring-gliding translucent pill thumb across four view modes ([SEGMENT_LABELS]), subtle active icon morphs, an interactive unread pulse dot, an integrated frosted-light/smoked-dark surface toggle, optional Web Audio mechanical tick feedback, and a floating bottom-right Controls & Code corner pill.

- Audience: Product designers, frontend engineers, and design-system authors inspecting or copying a high-craft mobile navigation primitive.
- Goal: Present one singular, reusable tactile UI component at generous studio scale with immediate interactive gratification, live spring tuning, and one-click code copy.
- Tone: Crisp, tactile, precision-crafted, calm, and zero-clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Keep all editable variable defaults, segment metadata, and preview rows inside src/content.ts so changing variables updates all copy cleanly.
  - Keep the Web Audio tick synthesizer isolated in src/lib/sound.ts using pure AudioContext oscillators and filtered noise bursts unlocked only on user gesture.
  - Keep the standalone reusable component cleanly isolated in src/components/SegmentedPillHeader.tsx and mirror its clean copyable TSX/CSS snippet inside src/components/StageControls.tsx.

## Variables
- [BRAND] — App brand name (default: "Calyx"). Short invented workspace or app name shown in the compact header bar and code snippet.
- [SEGMENT_LABELS] — Four segment tab labels (default: "Inbox, Focus, Pulse, Vault"). Comma-separated list of four concise single-word view modes for the segmented pill.
- [ACCENT_COLOR] — Primary active accent hex (default: "#2563EB"). Crisp accent tint used for active icon highlights, focus rings, and interactive indicators.
- [UNREAD_BADGE_COLOR] — Unread indicator dot hex (default: "#F43F5E"). Vibrant pulse dot color indicating unread activity on the first segment.
- [DEFAULT_TAB] — Initial active segment (default: "Inbox"). Must match one of the four labels in SEGMENT_LABELS.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-segmented-pill-header-switch in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Porcelain `#F5F6F8` — Default zero-chrome studio stage background in daylight mode
- Optical Frost Surface `#FFFFFF` — Translucent glass header shell and gliding active pill thumb (at 76%–92% opacity with backdrop blur)
- Frosted Rail Well `#E9EDF4` — Recessed segmented track behind the sliding translucent pill thumb
- Slate Ink `#0F172A` — Primary active label text, crisp icons, and high-contrast headings
- Cool Slate Muted `#5B6578` — Inactive segment labels and subtle secondary metadata
- Cobalt Glacier `#2563EB` — Primary active icon tint, focus outlines, and interactive mode badges
- Coral Pulse `#F43F5E` — Animated unread notification dot and live attention indicator
- Smoked Obsidian Stage `#090A0E` — Alternate dark glass stage canvas when the component theme toggle is switched to smoked dark

### Typography
- Component UI & segment labels: Plus Jakarta Sans Variable (OFL), weights 500/600/700
- Code drawer & numeric telemetry: JetBrains Mono Variable (OFL), weights 400/500

### Layout & motion
- Spacing: Viewport-centered single-stage flex layout (min-h-[100dvh], p-4 on mobile 390px, p-8 on desktop 1440px) with zero page scroll. Main component assembly capped at max-w-[440px] w-full; pill track height 52px with 4px inner padding, 44px minimum touch target height per segment, 14px vertical gap to the compact contextual preview tray.
- Radius: Outer frosted header capsule 28px (rounded-[28px]), segmented rail full pill (9999px), gliding thumb full pill (9999px), compact preview card 22px, corner floating chrome pills full pill (9999px).
- Motion: Active pill thumb uses Motion layoutId spring transition (default Snappy: stiffness 460, damping 34, mass 0.78; user-selectable Silky and Crisp presets in Controls) with subtle specular sheen sweep on settle
- Motion: Each segment icon performs a 180ms spring scale-and-stroke morph (1.0 -> 1.12 -> 1.0, stroke weight shift and subtle inner fill reveal) when transitioning into active state
- Motion: Unread pulse dot breathes gently (scale 1.0 to 1.25 soft halo ring over 2200ms) and collapses with a 200ms spring pop when all unread items in the active preview strip are tapped
- Motion: Surface theme toggle smoothly crossfades backdrop, glass tint, border luminance, and shadow depth over 260ms while morphing the sun/moon glyph
- Motion: All motion respects prefers-reduced-motion by switching spring glides and morphs to instant crisp opacity transitions
- Imagery: 100% pure code-drawn glassmorphism, precision CSS multi-layer shadows, specular rim gradients, crisp inline/Lucide vector icons, and subtle SVG micro-sparklines inside the compact preview tray. Zero raster images or external files.

## Pages & Sections
### [BRAND] — Mobile Segmented Pill Header Switch (`index.html`)
1. **Zero-Chrome Studio Canvas** — Pure solid #F5F6F8 studio backdrop (transitioning smoothly to #090A0E when toggled to smoked dark mode) with an ultra-subtle radial optical light bloom directly behind the centered component so the frosted backdrop blur visibly refracts soft daylight tones (#2563EB at 8% opacity and #F43F5E at 6% opacity) without cluttering the solid studio perimeter. Zero outer navbar, zero page heading, zero descriptive copy, zero footer.
   Layout: Full-viewport centered flex stage (min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6) displaying ONLY the centered mobile segmented pill header assembly at generous studio scale (desktop scale ~1.08 via responsive width up to 440px, 390px mobile full-width with 16px side breathing room and 0px horizontal overflow).
   Motion: Smooth 260ms background color and optical glow transition when switching between Frosted Daylight and Smoked Glass surfaces.
2. **Frosted Mobile Segmented Pill Header** — A refined floating mobile header bar for [BRAND] with a compact top utility strip (subtle brand mark + brand name on the left; interactive Web Audio tick mute/unmute button and frosted light/dark mode toggle on the right) seamlessly unified above the hero 4-segment pill switcher rail ([SEGMENT_LABELS], defaulting to Inbox, Focus, Pulse, Vault). Each segment pairs a crisp vector icon (Inbox tray, Spark/Target, Activity wave, Shield/Lock) with a tight 13px semibold label. The first segment displays an animated Coral Pulse (#F43F5E) unread dot (showing unread count tooltip/dot state) that can be cleared by reading items or re-armed from Controls. Full arrow-key (Left/Right/Home/End) and ARIA tablist accessibility.
   Layout: Single floating frosted-glass capsule (max-w-[440px] w-full, backdrop-blur-2xl, layered top specular rim highlight, soft ambient elevation shadow). Inside, the 4-tab segmented track uses an equal-width 4-column CSS grid (min-h-[46px], p-1, rounded-full) so each tap target exceeds 44px height and never wraps or overflows at 390px width.
   Motion: Gliding translucent pill thumb powered by Motion spring physics tracks the active segment immediately on click, tap, or keyboard navigation, accompanied by icon micro-morphs and a soft synthesized Web Audio mechanical tick (bandpass-filtered 1.8kHz transient, 18ms decay) when audio is enabled.
3. **Synchronized Compact Frosted View Strip** — Attached visually as a slim companion frosted card (12px below the header capsule, matching 440px width) that reflects the active segment in real time without bloating into a full app: Inbox lists 3 compact tappable notification rows (e.g., 'Design tokens synced · 2m', 'Spring curve review · 9m', 'Build check passed · 24m') where tapping an unread row marks it read and dynamically clears the header unread dot once all are read; Focus displays a 25:00 deep-work ring chip with a live Play/Pause timer toggle; Pulse shows a crisp inline SVG latency sparkline and 3 telemetry chips ('99.98% uptime', '14ms p50', '4 active'); Vault lists 3 locked/unlocked quick-pass items with instant lock toggle. All copy adapts automatically to [BRAND] and [SEGMENT_LABELS].
   Layout: Compact fixed-height (~176px) frosted glass card matching the header's corner radius and specular border so switching segments produces zero vertical layout jump on desktop or 390px mobile.
   Motion: Direction-aware horizontal slide + opacity crossfade (180ms cubic-bezier or spring) keyed to the segment index delta (slides left when moving right, right when moving left).
4. **Floating Corner Controls & Code Chrome** — Minimal compact floating dual-button pill ('Controls' with Sliders icon and 'Code' with Code2 icon) pinned strictly to the bottom-right corner and wrapped with the HTML attribute data-vf-stage-chrome so automated thumbnail/video capture hides it cleanly while live users can open either compact floating popover drawer. Controls drawer includes: Spring Feel selector (Snappy / Silky / Crisp), Surface Theme switcher (Frosted Daylight / Smoked Glass), Unread Dot toggle (Armed / Cleared), Web Audio Tick toggle (On / Muted), Companion Preview Strip toggle (Shown / Pill Only), plus a subtle divider and the optional [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai/t/mobile-segmented-pill-header-switch) placed neatly at the bottom of the Controls drawer. Code drawer shows a clean tabbed TSX + CSS snippet of the reusable SegmentedPillHeader component with a one-click Copy button.
   Layout: Wrapper strictly positioned fixed bottom-4 right-4 z-50 with data-vf-stage-chrome attribute. Popover drawers open upward above the pill (max-w-[calc(100vw-32px)] w-[340px] for Controls, w-[460px] max-w-[calc(100vw-32px)] for Code) with crisp frosted styling and Escape/backdrop dismiss.
   Motion: Drawers expand smoothly from bottom-right origin (scale 0.96 -> 1.0, translateY 8px -> 0, 180ms spring) and unmount cleanly.

## Assets
- icon: Lucide React (ISC) icons imported directly from lucide-react for segment glyphs, theme sun/moon toggle, volume/mute icon, and Controls/Code chrome buttons.
- font: Self-hosted via @fontsource-variable/plus-jakarta-sans (OFL-1.1) and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled into dist/ with zero external font requests.

## Don'ts
- Do NOT add any outer page title, top navigation bar, marketing description paragraph, feature list, or visible page footer around the studio stage — keep the viewport a pure zero-chrome studio stage.
- Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill and its open drawers.
- Do NOT place any VibeFather branding or credit directly on the studio canvas; keep the [CREDIT] link exclusively inside the collapsible Controls drawer.
- Do NOT draw a fake phone bezel, notch, status bar clock, or proprietary hardware frame around the component.
- Do NOT use any real brand names, operating system names, or competitor names anywhere in copy, code comments, or labels.
- Do NOT display any calendar dates or years anywhere on the frontend UI.
- Do NOT load external fonts, CDN scripts, remote audio files, or external network requests — synthesize all UI ticks locally with the Web Audio API and bundle all fonts via Fontsource.
- Do NOT emit source maps in production build and ensure 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-segmented-pill-header-switch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
