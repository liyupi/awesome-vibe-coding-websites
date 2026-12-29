---
name: "Indie Mobile App Press Kit Showcase"
rounded: "full"
colors:
  glacial_daylight_ground: "#F3F6FB"
  frosted_glass_panel: "#FFFFFF"
  mist_hairline: "#D8E2F0"
  obsidian_ink: "#0F172A"
  cool_slate: "#475569"
  alpine_cobalt: "#2563EB"
  glacier_sky_cyan: "#0EA5E9"
  warm_persimmon_coral: "#F97316"
  midnight_app_canvas: "#0B1120"
typography:
  product_display_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700, 800] }
  editorial_quote_reader_accent: { family: "Instrument Serif", weights: [400] }
  tokens_shortcuts_latencies: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1180px centered layout with airy 96px desktop section rhythm (56px on mobile); bento cells spaced with clean 16px–20px gutters and 24px–28px internal glass card padding."
radius: "Soft optical precision: 28px continuous-feel corners on floating frameless mobile app viewport cards, 20px on frosted bento & pricing cards, 12px on nested UI controls, and 999px pills on badges and segmented theme toggles."
---

# Indie Mobile App Press Kit Showcase — Design System

## Overview
A high-converting frosted-daylight launch landing page and interactive press showcase for [BRAND], a calm, local-first indie mobile note-taking app. The hero spotlights three tilted, borderless frosted-glass interactive mobile app frames (with strictly zero commercial smartphone bezels or hardware buttons) paired with a live Daylight/Midnight in-app theme switcher. Below the hero, visitors explore a tactile interactive bento feature grid, a side-by-side app theme reading bar, transparent one-time offline vs encrypted cloud sync pricing cards, a working interactive press kit with local PNG/SVG icon & fact-sheet downloads, and a concise indie FAQ.

- Audience: Design-conscious writers, researchers, indie makers, knowledge workers, and tech journalists evaluating calm local-first mobile productivity software.
- Tone: Airy, restrained, confident indie craftsmanship — human, direct, zero growth-hacking popups, zero buzzwords.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Glacial Daylight Ground** `#F3F6FB` — Primary airy daylight page ground with subtle atmospheric cobalt and coral ambient mesh blooms
- **Frosted Glass Panel** `#FFFFFF` — Translucent glass cards (74%–86% opacity with 20px backdrop blur) and luminous daylight app viewport surface
- **Mist Hairline** `#D8E2F0` — Crisp 1px borders framing frosted glass cards, bento cells, and pricing panels
- **Obsidian Ink** `#0F172A` — Primary headlines, display numbers, and high-contrast body text (WCAG AAA on daylight ground)
- **Cool Slate** `#475569` — Secondary copy, metadata captions, and subtle UI navigation labels
- **Alpine Cobalt** `#2563EB` — Primary interactive accent for CTAs, active tabs, selected tags, and hero atmospheric glow
- **Glacier Sky Cyan** `#0EA5E9` — Secondary luminous tint for audio capture bars, encrypted sync pulse, and light-mesh highlight
- **Warm Persimmon Coral** `#F97316` — Warm daylight counterpoint appearing in the hero mesh bloom, pinned note pills, and active checklist rings
- **Midnight App Canvas** `#0B1120` — Deep slate-obsidian surface used exclusively inside the live interactive mobile app frames when Midnight Ink theme is toggled

## Typography
- **Product Display & UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700/800. Self-host the font files.
- **Editorial Quote & Reader Accent** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Tokens, Shortcuts & Latencies** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1180px centered layout with airy 96px desktop section rhythm (56px on mobile); bento cells spaced with clean 16px–20px gutters and 24px–28px internal glass card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn frosted-glass UI cards, vector geometric [BRAND] icon marks (layered translucent folded-sheet emblem), interactive SVG backlink node graphs, procedural audio waveform bars, QR-style geometric SVG preview code, and HTML Canvas rendered 1024x1024 PNG press-kit icons. Strictly zero commercial smartphone bezels, hardware buttons, or external stock photos.

## Shapes
- Border radius: Soft optical precision: 28px continuous-feel corners on floating frameless mobile app viewport cards, 20px on frosted bento & pricing cards, 12px on nested UI controls, and 999px pills on badges and segmented theme toggles. (token: `full`)

## Components
- Frosted Floating Top Navigation (Floating centered 1140px frosted glass pill bar (56px height, top offset 16px, backdrop-blur-xl, 1px #D8E2F0 border); collapses cleanly to compact mobile menu drawer below 768px.)
- Hero Showcase & Tilted Interactive Mobile Frames (Centered hero column (max-width 740px) above a wide 1160px 3-frame showcase stage with subtle perspective overlap on desktop and clean tabbed single-frame layout on mobile.)
- Interactive Bento Feature Grid (12-column bento grid (rows of 7+5, 4+4+4, or 8+4 alternating rhythm) with 18px gutters, crisp 1px #D8E2F0 glass borders, collapsing cleanly to 1-column stack on mobile.)
- App Theme & Contrast Studio Strip (Single wide frosted glass showcase card (1160px) with interactive before/after horizontal split slider and 3-column contrast readout strip beneath.)
- Transparent Indie Pricing (2-column centered pricing grid (max-width 880px) on desktop, stacked on mobile, with balanced card heights and subtle frosted elevation.)
- Interactive Press Kit & Media Showcase (2x2 frosted glass studio grid (1160px max width) with crisp monospace labels, interactive copy states, and local download controls.)

## Do's and Don'ts
- Don't: Do not draw any commercial smartphone hardware bezel, dynamic island, top notch, camera bump, home indicator bar mimicking a specific handset brand, or side volume buttons around the mobile demo frames; render pure frameless frosted-glass floating viewport cards.
- Don't: Do not mention any real tech, phone, operating system, app store, or note-taking brand names or trademarks (no iPhone, iOS, Android, Apple, Google Play, App Store, Notion, Obsidian, Bear, Craft, etc.).
- Don't: Do not include any calendar years or dates (such as 2024, 2025, 2026, 2027, or release/copyright dates) anywhere in the visible UI, sample notes, fact sheet, or footer.
- Don't: Do not load external CDN scripts, external fonts, analytics, or remote stock images; keep all icons, fonts, and press-kit downloads 100% local and client-side.
- Don't: Do not generate source maps in dist/ and keep dist/ under 20 MB using relative base: './' paths.
- Don't: Do not hide any content section at opacity 0 or clip-path inset waiting for an IntersectionObserver trigger; all sections must render visible by default.
- Don't: Do not add backend API calls or external form submissions; all theme switches, note edits, and press-kit downloads must work offline in the browser.

## Motion
- Gentle spring-eased perspective lift (300ms cubic-bezier(0.22, 1, 0.36, 1)) when hovering or selecting the tilted left/right mobile app frames, smoothly bringing the hovered screen subtly forward without obscuring the center interactive frame
- Smooth 260ms cross-fade color and surface transition across all three mobile demo canvases whenever the user toggles between Daylight Paper, Warm Linen, Midnight Ink, and Nordic Slate app themes
- Crisp micro-interaction detents on checklist completions, simulated voice-note waveform bars, live bento search highlight updates, and clipboard copy toast notifications
- Full prefers-reduced-motion compliance disabling perspective hover tilt and snapping theme switches cleanly

## Imagery
100% crisp code-drawn frosted-glass UI cards, vector geometric [BRAND] icon marks (layered translucent folded-sheet emblem), interactive SVG backlink node graphs, procedural audio waveform bars, QR-style geometric SVG preview code, and HTML Canvas rendered 1024x1024 PNG press-kit icons. Strictly zero commercial smartphone bezels, hardware buttons, or external stock photos.

## Tone
Airy, restrained, confident indie craftsmanship — human, direct, zero growth-hacking popups, zero buzzwords.

---
— Prompt by VibeFather · https://vibefather.ai/t/indie-mobile-app-press-kit-showcase · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
