# Christmas Commercial Video Maker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship, commercial-grade **6-Scene 60fps Christmas Promo Video & Kinetic Holiday Commercial Studio** for '[BRAND_NAME]' featuring kinetic hook '[HERO_HOOK]', voucher code '[OFFER_CODE]', and closing wish '[CLOSING_WISH]'. Styled like a sleek Apple Pro-App / DaVinci holiday motion workstation (`#080A10` broadcast charcoal desk, `#121622` NLE inspector & timeline tracks, `#E11D48` Velvet Crimson holiday punch, `#F5C451` 24K kinetic foil gold, `#10B981` Emerald Gold accent, `#93C5FD` Nordic Ice sheen, `#F8FAFC` crisp broadcast display white), architect 24+ modular TypeScript files: (1) **Deterministic 60fps Multi-Scene Canvas2D Broadcast Motion Engine** — every pixel of all 6 choreographed scenes renders frame-accurately at `t ∈ [0, 20.0s]` inside a live `<canvas>` (supporting instant switching between `16:9 Cinema 1920x1080` and `9:16 Social Vertical 1080x1920`!): Scene 1 (`0.0–3.2s`) Golden Particle Swirl & Brand Crest Reveal (`[BRAND_NAME]`), Scene 2 (`3.2–6.8s`) Apple-Style Fast-Cut Kinetic Word-Stomp (`[HERO_HOOK]` snapping on musical beats with subtle chromatic bloom & depth-of-field snow!), Scene 3 (`6.8–10.8s`) 3 Floating Glassmorphic Holiday Offer/Feature Cards flipping in 2.5D perspective with specular sheen, Scene 4 (`10.8–14.2s`) Luminous Ribbon Sweep & Holiday Stat/Gratitude Callout, Scene 5 (`14.2–17.2s`) Peeling Gold-Foil Voucher Reveal (`[OFFER_CODE]`), Scene 6 (`17.2–20.0s`) Signature Brand Lockup & Warm Bokeh Finale (`[CLOSING_WISH]`); (2) **Interactive Pro NLE Timeline Scrubber** — sleek bottom multi-track timeline showing all 6 color-coded Scene Blocks, musical Beat Ticks, live draggable Playhead (`00:00.00 / 00:20.00`), Play/Pause, Loop, Step Frame, and 1-click Scene Jump buttons; (3) **Real-Time Script, Offer & Luxury Palette Studio** — left inspector editing `[BRAND_NAME]`, `[HERO_HOOK]`, all 3 Feature/Gift Cards, `[OFFER_CODE]`, `[CLOSING_WISH]`, `4 Luxury Commercial Palettes` (`Velvet Crimson`, `Champagne Obsidian`, `Nordic Ice`, `Emerald Gold`), `Snow & Sparkle Density`, and `Aspect Ratio (16:9 / 9:16)` with ZERO-LATENCY canvas updates; (4) **Beat-Synced Procedural Holiday Electro-Orchestral Soundtrack** — crisp Web Audio rhythmic sleigh-bell pulse, sparkling celesta arpeggio, warm analog brass pad, deep punchy beat drops, and cinematic whoosh/chime scene transitions tightly synced to the 20s timeline playhead!; and (5) **One-Click Synced-Audio 60fps `.webm` Commercial Video Renderer, 2x High-DPI Thumbnail PNG & `#gift=` Project Link**!

- Audience: Founders, SaaS marketers, e-commerce store owners, agencies, and content creators needing an instant agency-grade Christmas commercial video.
- Goal: Blow visitors away with buttery Apple-keynote kinetic motion running live on canvas—edit your own brand name and render a real 20s 60fps holiday promo video in seconds.
- Tone: High-energy luxury broadcast craft: razor-sharp kinetic typography, warm gold particle sweeps, satisfying beat-synced cuts, and clean pro-app control.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/fraunces (600, 700), @fontsource/plus-jakarta-sans (500, 600, 700, 800), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/engine/ (easingAndMath.ts cubic-bezier, spring, smoothstep & beat-pulse helpers, palettes.ts 4 luxury commercial themes, particleLayer.ts deterministic snow, golden bokeh & burst trails seeded by time t so scrubbing backward/forward is 100% smooth!, scenes1to3.ts Scene 1 Brand Spark Opener, Scene 2 Fast-Cut Kinetic Word-Stomp & Scene 3 Orbiting 2.5D Offer Cards, scenes4to6.ts Scene 4 Ribbon Callout, Scene 5 Gold-Foil Code Peel & Scene 6 Brand Finale, compositor.ts unified 16:9 / 9:16 high-DPI Canvas2D renderer with cinematic crossfades & subtle film grain), src/audio/ (commercialScoreAudio.ts timeline-synced procedural Web Audio holiday electro-orchestral soundtrack + transition whooshes/chimes + MediaStreamDestination), src/store/ (videoStore.ts with #gift= project share codec), src/exporters/ (renderCommercial.ts real-time 60fps MediaRecorder synced-audio WebM exporter + 2x Cover Thumbnail PNG), and src/components/ (NleHeader.tsx, StagePreviewCanvas.tsx, ScriptInspectorRail.tsx, MultiTrackTimeline.tsx, RenderExportModal.tsx).
  - Open immediately auto-playing smoothly (or looping gracefully across the 6 kinetic scenes) in 'Velvet Crimson' 16:9 Cinema mode showing rich glowing kinetic typography, floating bokeh, and a crisp NLE timeline playhead gliding across the 6 scene blocks.
  - Respect prefers-reduced-motion gracefully (pause auto-play on a heroic mid-scene frame), zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion: jump across all 6 scenes via timeline, switch 16:9 and 9:16 vertical aspect ratios, switch all 4 commercial palettes, edit brand name & code and verify canvas updates live, and test Render Modal.

## Variables
- [BRAND_NAME] — Featured brand name (default: "Lumina"). Brand spotlighted across all 6 commercial scenes
- [HERO_HOOK] — Kinetic headline hook (default: "GIFT PURE WINTER WONDER"). High-impact 3-5 word kinetic word-stomp headline
- [OFFER_CODE] — Holiday voucher code (default: "HOLIDAY30"). Revealed in the peeling gold-foil Scene 5 card
- [CLOSING_WISH] — Finale greeting line (default: "Warmest Holiday Wishes from the Lumina Studio"). Displayed on the Scene 6 brand finale lockup
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/christmas-commercial-video-maker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/christmas-commercial-video-maker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/christmas-commercial-video-maker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
