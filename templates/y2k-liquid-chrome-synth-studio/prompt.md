# Y2K Liquid Chrome Synth Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-gloss, turn-of-the-millennium Y2K iridescent chrome and translucent ice-blue interactive studio website for [BRAND] at [STUDIO_SECTOR]. Crafted with metallic silver specular bevels, electric cobalt (#2563EB), cyber cyan (#06B6D4), iridescent violet prism glints (#818CF8), and pearl white ice surfaces (#F2F6FF), the showcase unites crisp vector Y2K orbital stars and wireframe rings, glossy translucent gel-pill controls, a live interactive HTML5 Canvas liquid-chrome metallic blob shader, a playable Web Audio API 8-step synth arpeggiator with live oscilloscope and visible top-bar mute switch, and an interactive Y2K chrome sticker/badge designer with stamp board and local PNG export.

- Audience: Creative coders, electronic musicians, digital art directors, motion designers, and product builders seeking an authentic, high-polish Y2K chrome and translucent gel-UI design system.
- Goal: Deliver unmistakable turn-of-the-millennium futuristic joy through tactile specular chrome surfaces, reactive Canvas liquid-metal shading, playable browser synthesis, and customizable vector chrome badges.
- Tone: Kinetic, glossy, optimistic, and precision-engineered—vivid audio frequency readouts, chrome alloy names, crisp BPM telemetry, and playful cyber-studio energy with zero calendar years or nostalgic cliché dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/syne (600, 700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/space-mono (400, 700) directly in src/main.tsx so all typography is self-hosted in dist/ with zero external font requests.
  - Define reusable Y2K specular chrome panel (.y2k-chrome-panel), metallic bevel border (.y2k-bevel), glossy translucent gel pill (.y2k-gel-pill, .y2k-gel-cobalt, .y2k-gel-cyan) with curved top inner-gloss highlights (::before specular sheen), and subtle ice-grid backdrop utilities in src/index.css.
  - Build src/lib/y2kSynth.ts using the Web Audio API to synthesize a glossy detuned dual-oscillator Y2K arpeggiator (sawtooth + triangle waves through a resonant low-pass shimmer filter and soft delay echo) plus crisp cyber click/blip UI micro-SFX, initialized strictly after user gesture and governed by a prominent top-bar Synth Audio On/Off switch.
  - Centralize all studio metadata, alloy shader presets, arpeggiator scales/patterns, sticker badge presets, and design tokens in src/content.ts, persisting active sequencer pattern, alloy choice, and stamped badges in localStorage.

## Variables
- [BRAND] — Fictional Y2K audio and chrome studio name (default: "VeloChrome Audio Lab"). Fictional turn-of-the-millennium cyber-audio studio name.
- [TAGLINE] — Hero studio manifesto sentence (default: "Iridescent liquid chrome, translucent aqua gel controls, and live cyber-optimist synthesis engineered in the browser."). Bright, crisp futuristic sentence placed under the Syne display headline.
- [STUDIO_SECTOR] — Fictional futuristic studio location tag (default: "Shibuya Orbit Deck · Unit 09"). Fictional orbital/cyber studio address for eyebrow and footer.
- [PRIMARY_CTA] — Primary header and hero gel-pill button (default: "Launch Arp Studio"). Smoothly scrolls to the interactive Y2K synth arpeggiator deck.
- [LAB_EMAIL] — Fictional studio contact email (default: "hello@velochrome-lab.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/y2k-liquid-chrome-synth-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pearl Ice Ground `#F2F6FF` — Luminous crisp cool-pearl studio canvas providing airy brightness and high contrast for chrome bevels
- Electric Cobalt `#2563EB` — Signature Y2K vivid hyper-blue for active gel-pill buttons, chrome highlights, and orbital accent bands
- Cyber Cyan `#06B6D4` — Translucent aqua-ice glow for live arpeggiator steps, Fresnel reflections, and glossy LCD meters
- Liquid Silver Plate `#DCE4F2` — Polished metallic alloy midtone for beveled chrome panels and brushed studio frames
- Specular Glaze White `#FFFFFF` — Top-edge curved gel-pill gloss reflection and bright metallic catchlight strokes
- Chrome Steel Rim `#94A3B8` — Precision metallic bevel depth shadow, orbital wireframe ellipses, and chrome hairline ticks
- Iridescent Prism Violet `#818CF8` — Subtle holographic prism sheen inside the liquid-chrome blob shader and metallic stickers
- Deep Cobalt Obsidian `#0F172A` — High-contrast primary display headlines, technical labels, and crisp dark LCD wells (WCAG AAA on #F2F6FF)
- Cool Slate Ink `#334155` — Readable secondary descriptions, synth patch notes, and badge controls (WCAG AA on #F2F6FF)

### Typography
- Wide Futuristic Y2K Display: Syne (OFL), weights 600/700/800
- Glossy Studio UI & Narrative: Space Grotesk (OFL), weights 400/500/600/700
- BPM, Frequency & LCD Telemetry: Space Mono (OFL), weights 400/700

### Layout & motion
- Spacing: Crisp aero-modular layout inside a max-w-[1320px] centered container with metallic specular framing, 20px–28px beveled panel padding, rhythmic inline SVG orbital-star dividers, and 64px–88px desktop section cadence (44px on 390px mobile).
- Radius: Aerodynamic millennium curves: 24px–28px beveled chrome decks (rounded-[26px]), 9999px glossy translucent gel-pills with convex top specular sheen, and circular orbital dials.
- Motion: Snappy bouncy gel-pill feedback (220ms cubic-bezier(0.34, 1.56, 0.64, 1)): buttons compress softly with an animated top specular glint sweep on hover.
- Motion: Live HTML5 Canvas liquid-chrome metallic blob shader computes smooth iridescent multi-lobe metaball normal reflections at 60fps, rippling gently toward pointer coordinates and switching palettes instantaneously on alloy selection.
- Motion: Vector Y2K orbital wireframe ellipses and four-point starburst icons perform subtle continuous tilt/shimmer loops that halt cleanly under prefers-reduced-motion.
- Motion: All sections render immediately visible on first paint (never gated on opacity: 0 or clip-path reveal traps) and degrade gracefully under prefers-reduced-motion.
- Imagery: 100% bespoke code-crafted Y2K chrome visuals: live interactive HTML5 Canvas liquid-chrome metallic blob shader with Fresnel specular reflection gradients, crisp inline SVG orbital wireframe rings and four-point chrome starbursts, translucent aqua gel-pill specular highlights, real-time Canvas synth oscilloscope, and an SVG/Canvas holographic sticker & badge renderer with local PNG export—zero external images or paid raster generation.

## Pages & Sections
### Y2K Liquid Chrome Synth Studio (`index.html`)
1. **Chrome Bevel & Gel-Pill Header** — Luminous translucent ice-silver sticky navigation bar (#F2F6FF with metallic silver top/bottom bevel borders). Left side pairs a bespoke inline SVG four-point chrome starburst inside a tilted orbital ring with [BRAND] in Syne 700. Center offers 4 pill-spaced anchor links ('Liquid Chrome', 'Arp Studio', 'Badge Lab', 'Chrome Spec'). Right side houses a glossy aqua-gel 'Synth Audio: Off / On' pill toggle (highlighting in #06B6D4 cyan when active), a crisp LCD BPM indicator pill ('128 BPM'), and the vivid electric-cobalt gel-pill CTA ([PRIMARY_CTA]).
   Layout: Sticky 72px aerodynamic bar inside max-w-[1320px]; cleanly collapses into a glossy ice-chrome drawer on 390px mobile while keeping the brand emblem and Synth Audio toggle accessible with zero overflow.
   Motion: Smooth 220ms glossy sheen sweep on hover; activating Synth Audio plays a crisp shimmering cyber triad blip.
2. **Hero & Live Canvas Liquid-Chrome Blob Shader** — High-gloss millennium showcase framed by delicate inline SVG orbital wireframe rings and metallic four-point starburst accents. Left column (5 cols) features a crisp Space Mono capsule eyebrow ('Y2K CHROME SPECIMEN · [STUDIO_SECTOR]'), striking Syne 800 display headline ('Liquid Chrome, Gel Gloss, and Cyber Optimism'), [TAGLINE] in Space Grotesk, vivid electric-cobalt glossy gel-pill ([PRIMARY_CTA]) alongside a translucent ice-silver gel-pill ('Create Chrome Badge'), and a 3-capsule metallic telemetry strip ('Specular Index 98%', 'Shader Engine 60fps', 'Live Arp Ready'). Right column (7 cols) presents the show-stopping **Live Canvas Liquid-Chrome Metallic Blob Stage** framed inside an aerodynamic silver beveled chassis with curved top glass highlight and corner chrome rivets: an animated procedural HTML5 Canvas liquid-metal metaball shader reflecting Pearl Ice (#F2F6FF), Electric Cobalt (#2563EB), Cyber Cyan (#06B6D4), and Iridescent Violet (#818CF8) that morphs fluidly and reacts magnetically to cursor hover or click ripples! Beneath the canvas stage sits a compact integrated chrome control strip with 3 Alloy Finish gel pills ('Mercury Silver', 'Cobalt Ice', 'Prism Cyan'), a 'Fluidity' slider, and a 'Pulse Ripple' trigger button.
   Layout: 12-column high-impact split (5 cols expressive typography / 7 cols beveled Canvas chrome shader deck) inside max-w-[1320px]; stacks cleanly on 390px mobile with full-width square/4:3 Canvas shader and touch-friendly gel pills.
   Motion: Continuous 60fps procedural liquid-chrome surface morphing and Fresnel specular gleam, with instant pointer ripple impulses and static crystalline chrome fallback under prefers-reduced-motion.
3. **Interactive Y2K Synth Arpeggiator Playground** — A genuinely playable turn-of-the-millennium Web Audio API synthesizer deck crafted in brushed silver bezels and translucent gel-pill controls. Top console strip houses a glossy cobalt Play/Stop transport pill, 3 Chord Scale gel-pills ('Millennium Maj7', 'Hyper Trance Min', 'Orbital Pentatonic'), 3 one-click Pattern Presets ('Ice Drift', 'Starburst Arp', 'Chrome Pulse'), and a compact dark-cobalt LCD display (#0F172A) rendering a live Canvas cyber-cyan waveform oscilloscope + active note pitch readout (e.g. 'C5 · 523 Hz'). Center stage displays an interactive **8-Step × 5-Note Translucent Gel-Pill Sequencer Matrix**: visitors click any glossy aqua pad to toggle notes on/off while a luminous cyber-cyan (#06B6D4) playhead sweeps across columns 01–08 in real time. Bottom chrome rail provides tactile sliders for Tempo ('96–152 BPM'), Filter Shimmer ('400–6400 Hz'), and Delay Echo ('0–65%') plus a 'Randomize Groove' gel pill. All pattern steps and settings persist in localStorage.
   Layout: Full-width 26px-radius metallic silver beveled synthesizer deck inside max-w-[1320px] with crisp step grid spacing; adapts cleanly on 390px mobile with horizontally scrollable or compact 8-column touch pads and zero page overflow.
   Motion: Synchronized cyan step-head illumination, live Canvas oscilloscope waveform bounce, and bouncy gel-pill detent feedback on every pad click.
4. **Interactive Y2K Sticker & Chrome Badge Studio** — Playful holographic emblem workshop celebrating iconic Y2K graphic motifs. Left column (5 cols) offers crisp gel-pill selectors for: (1) Badge Shape ('Orbital Starburst', 'Aero Capsule', 'Wireframe Globe', 'Twin Chrome Rings'), (2) Metallic Alloy Sheen ('Mercury Silver', 'Cobalt Chrome', 'Aqua Gel', 'Prism Holo'), (3) Short Callsign Text input (default 'VELO-01', max 12 chars), and (4) Toggleable Y2K Vector Overlays ('Tilted Orbit', '4-Point Sparkles', 'Micro Barcode'). Right column (7 cols) pairs a gleaming real-time **Chrome Badge Live Preview** with two direct actions: 'Stamp to Sticker Deck' (adds the customized chrome badge onto an interactive sticker showcase board right below with click-to-rotate/remove and localStorage persistence, pre-populated with 3 signature [BRAND] chrome badges on first load!) and 'Export 2x PNG' (renders the badge via clean inline Canvas with zero external assets and downloads a crisp high-DPI PNG immediately).
   Layout: 12-column interactive studio workbench (5 cols customizer / 7 cols live metallic preview + pre-populated Y2K sticker deck tray) inside max-w-[1320px]; stacks cleanly into single column on 390px mobile.
   Motion: Smooth holographic sheen shimmer across stamped chrome stickers on hover and playful spring pop when stamping a new badge.
5. **Y2K Chrome Material Grammar & Gloss Swatches** — Three beveled metallic specimen cards detailing the visual engineering of Y2K design, each topped by a crisp inline SVG chrome motif diagram: (1) '01 · Specular Silver Bevels' (multi-stop linear chrome gradients paired with 1px white inner catchlights and #94A3B8 cast rims), (2) '02 · Translucent Aqua Gel-Pills' (curved upper gloss reflections over #2563EB electric cobalt and #06B6D4 cyan fills), (3) '03 · Orbital Wireframes & Starbursts' (tilted ellipses, sharp four-point stars, and Space Mono LCD telemetry labels). Underneath runs an interactive 5-pill **Y2K Chrome Palette Bar** (`#F2F6FF`, `#2563EB`, `#06B6D4`, `#DCE4F2`, `#0F172A`) letting visitors click any glossy swatch pill to copy its hex token.
   Layout: 3-column chrome beveled cards (24px gutters) above a horizontal gel-swatch strip; stacks cleanly to 1-column cards on 390px mobile.
   Motion: Crisp specular highlight glide across card headers on hover and instant copied-badge pop on swatch click.
6. **Orbital Chrome Colophon & Studio Footer** — Sleek pearl-silver closing band framed by a full-width inline SVG orbital horizon arc and four-point chrome starburst. Shows [BRAND] metallic emblem and concise cyber-craft statement, [STUDIO_SECTOR], audio lab demo hours ('Monday to Saturday · 11:00–20:00'), fictional contact email ([LAB_EMAIL]), section anchor links, and optional [CREDIT] link—strictly zero calendar years (including zero 1999/2000/2026 strings) or copyright dates.
   Layout: 3-column balanced chrome footer inside max-w-[1320px] on #DCE4F2 tinted metallic surface with 1px specular top highlight; stacks cleanly on 390px mobile.
   Motion: Calm metallic poise with crisp cobalt link hover states.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/syne (600, 700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/space-mono (400, 700), imported directly in src/main.tsx.
- icon: lucide-react (ISC license) for clean studio transport and utility icons (Play, Square, Volume2, VolumeX, Sparkles, Sliders, Download, Plus, Trash2, Copy, Check, Shuffle, Menu, X, Radio) paired with bespoke inline SVG four-point chrome starbursts and tilted orbital wireframe rings.
- image: 100% pure code-crafted artwork: live HTML5 Canvas liquid-chrome metallic blob shader, real-time Canvas synth oscilloscope, bespoke inline SVG Y2K orbital stars, wireframe globes, chrome sticker emblems, and browser-native Canvas 2x PNG badge export—zero external image URLs or paid generated rasters.

## Don'ts
- No calendar years (no 1999, 2000, 2024, 2025, 2026) or copyright dates anywhere on the front end.
- No external font CDNs, remote .mp3/.wav audio loops, stock photo hotlinks, third-party APIs, or paid raster image generation.
- No murky dark-muddy grunge or unreadable neon-on-white contrast; keep primary text in crisp #0F172A and #334155 on luminous #F2F6FF pearl ice.
- No real millennium audio hardware brands, game console logos, operating system trademarks, or competitor names anywhere in code or copy.
- No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; all sections must render visible on first paint and respect prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Centralize all studio presets, arpeggiator scales, badge templates, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/y2k-liquid-chrome-synth-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
