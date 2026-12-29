# Vaporwave Synth Sunset Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A vivid retro-futurist Vaporwave audio and visual horizon studio for [BRAND] on [STUDIO_CHANNEL]. Crafted in deep dusk indigo (#110826), glowing electric magenta (#FF4FD8), neon aqua (#00F5D4), sunset tangerine (#FF8C42), and solar gold (#FFD166), the experience centers on a live 60fps HTML5 Canvas animated perspective laser horizon grid receding toward a sliced retro sun, crisp inline SVG wireframe vector palm trees and classical bust silhouettes, an interactive Web Audio API retrowave chord synthesizer and 8-step bassline deck coupled to a live BPM horizon-speed dial with a prominent top-bar audio mute switch, a playable cassette tracklist with live equalizer bars, and a Vaporwave neon visual grammar.

- Audience: Electronic music producers, creative technologists, synthwave artists, visual designers, and indie builders seeking an authentic, high-contrast Vaporwave and retrowave interactive web system.
- Goal: Fuse hypnotic receding laser-grid visuals, warm analog-style Web Audio polyphonic chords, and iconic wireframe palm and classical-bust motifs into one responsive, zero-dependency browser studio.
- Tone: Dreamy, electric, nocturnal, and tactile—crisp synth chord voicings, tape-channel callsigns, resonant filter telemetry, and neon boardwalk warmth with strictly zero calendar years or decade dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/orbitron (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/space-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/orbitron (600, 700, 800, 900), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/space-mono (400, 700) directly in src/main.tsx so all fonts bundle inside dist/ with zero external font CDNs.
  - Define reusable dusk-indigo glass-deck panels (.vapor-deck), crisp neon magenta/aqua border glow utilities (.neon-magenta-ring, .neon-aqua-ring), chrome-gradient sunset headline fills, and an optional toggleable CSS CRT scanline overlay (.crt-scanlines) in src/index.css.
  - Build src/lib/retroSynth.ts using the Web Audio API to synthesize warm detuned retrowave brass poly-chords (dual slightly detuned sawtooth oscillators through a resonant low-pass envelope + stereo-feel chorus + soft feedback tape delay) and a punchy octave synth-bass arpeggiator, initialized strictly after user gesture and governed by a prominent top-bar Synth Audio On/Off switch.
  - Implement src/components/HorizonCanvas.tsx rendering a crisp 60fps HTML5 Canvas perspective laser horizon grid, horizontally sliced multi-stop retro sun (#FFD166 to #FF8C42 to #FF4FD8), twinkling dusk starfield, low-poly silhouetted mountain horizon, and subtle pointer parallax—whose scroll velocity tracks the live BPM Horizon-Speed Dial and gracefully pauses into a razor-sharp still horizon under prefers-reduced-motion.
  - Centralize all studio copy, 8 retrowave poly-chord voicings, 3 horizon atmosphere palettes, 4 playable cassette deck tracks, and neon design tokens in src/content.ts, persisting BPM, active palette, scanline toggle, and step pattern in localStorage.

## Variables
- [BRAND] — Fictional Vaporwave synth and visual studio name (default: "PalmGrid Horizon Audio"). Fictional retro-futurist audio/visual studio name.
- [TAGLINE] — Hero retrowave manifesto sentence (default: "Receding neon laser horizons, sliced twilight suns, and warm polyphonic synth chords performed live in your browser."). Evocative single-sentence studio intro under the Orbitron headline.
- [STUDIO_CHANNEL] — Fictional broadcast channel or arcade location tag (default: "Pacific Neon Arcade · Pier 09"). Fictional coastal arcade or broadcast bay label.
- [PRIMARY_CTA] — Primary header and hero CTA button label (default: "Launch Synth Deck"). Smoothly scrolls to the interactive Retrowave Chord Synthesizer.
- [SIGNAL_EMAIL] — Fictional studio signal contact email (default: "signal@palmgrid-audio.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vaporwave-synth-sunset-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Deep Dusk Indigo `#110826` — Primary nocturnal sky and studio canvas giving deep twilight contrast for luminous neon lines
- Electric Magenta `#FF4FD8` — Signature receding laser-grid strokes, sliced sunset lower gradient, and active primary buttons
- Neon Aqua `#00F5D4` — Wireframe palm and classical bust glow, active chord pads, oscilloscope bars, and telemetry accents
- Sunset Tangerine `#FF8C42` — Warm sliced horizon sun mid-band, cassette progress tracks, and BPM overdrive highlights
- Twilight Violet Surface `#1C0F3D` — Elevated synthesizer console panels, cassette deck housing, and visual grammar cards
- Starlight Mist `#F5EEFF` — Crisp high-contrast primary display headlines, pad labels, and body copy (WCAG AAA on #110826)
- Lavender Static `#C4B5FD` — Readable secondary descriptions, chord interval tags, and deck metadata (WCAG AA on #110826)
- Solar Gold `#FFD166` — Retro sun zenith crown highlight and active equalizer peak indicator

### Typography
- Retro-Futurist Chrome Display: Orbitron (OFL), weights 600/700/800/900
- Console UI & Studio Narrative: Space Grotesk (OFL), weights 400/500/600/700
- BPM, Chord Voicing & Channel Telemetry: Space Mono (OFL), weights 400/700

### Layout & motion
- Spacing: Crisp broadcast-console geometry inside a max-w-[1320px] container with 20px–28px framed console padding, neon horizon hairline dividers, and 64px–88px desktop vertical cadence (44px on 390px mobile).
- Radius: Clean geometric arcade chamfers and crisp 10px–14px synth rack panels paired with circular rotary BPM dials (9999px) and sharp 6px illuminated chord pads.
- Motion: 60fps HTML5 Canvas perspective laser horizon grid scrolls smoothly toward the viewer at a velocity directly proportional to the live BPM Horizon-Speed Dial (60–160 BPM).
- Motion: Sliced retro sun emits subtle horizontal scan-bar breathing while wireframe palm fronds sway gently; both settle cleanly into static high-craft frames under prefers-reduced-motion.
- Motion: Crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) neon pad illumination, rotary dial indicator sweep, and live equalizer bar pulse synced to Web Audio chord triggers.
- Motion: Every section renders visible immediately on first paint (zero opacity: 0 or clip-path reveal traps) with full prefers-reduced-motion compliance.
- Imagery: 100% pure code-crafted Vaporwave visuals: live 60fps HTML5 Canvas perspective laser horizon grid with sliced multi-stop sunset and mountain ridges, crisp bespoke inline SVG wireframe vector palm silhouettes and classical Greco-Roman bust artwork, live Canvas audio equalizer bars, and cassette reel geometry—zero external images or paid raster generation.

## Pages & Sections
### Vaporwave Synth Sunset Studio (`index.html`)
1. **Neon Horizon & Audio Mute Header** — Sleek deep-indigo sticky broadcast header (#110826/95 with crisp #FF4FD8 magenta bottom hairline glow). Left side pairs a bespoke inline SVG sliced-sun emblem with [BRAND] in Orbitron 800. Center offers 4 mono-spaced anchor links ('Horizon Stage', 'Chord Synth', 'Wireframe Vault', 'Neon Spec'). Right side houses a prominent neon-aqua 'Synth Audio: Off / On' mute toggle button (glowing in #00F5D4 when active), a live BPM speed pill ('112 BPM'), and the glowing magenta CTA ([PRIMARY_CTA]).
   Layout: Sticky 72px console header inside max-w-[1320px]; cleanly collapses on 390px mobile into a single-row bar keeping the sun emblem, brand name, Audio toggle, and menu button neatly aligned with zero horizontal overflow.
   Motion: Instant 180ms neon-aqua border illumination on hover; toggling Synth Audio On plays a warm iconic Fm9 retrowave brass swell.
2. **Hero & Live 60fps Canvas Perspective Laser Horizon** — An unforgettable Vaporwave horizon showcase combining crisp typography with a live interactive sunset stage. Left column (5 cols) features a Space Mono eyebrow badge ('VAPORWAVE HORIZON SPECIMEN · [STUDIO_CHANNEL]'), striking Orbitron 900 display headline ('Laser Horizons, Sliced Suns, and Analog Twilight') with subtle tangerine-to-magenta gradient accent on the final phrase, [TAGLINE] in Space Grotesk (#F5EEFF / #C4B5FD), electric magenta CTA ([PRIMARY_CTA]) beside an aqua-outlined button ('Play Cassette Deck'), and a 3-box console readout strip ('Grid Engine 60fps', 'Poly Synth 8 Chords', 'Horizon Sync Live'). Right column (7 cols) hosts the centerpiece **Live 60fps Canvas Perspective Laser Horizon Stage** framed inside a twilight-violet CRT monitor bezel with crisp corner crosshairs: a full-color procedural HTML5 Canvas animating a deep indigo dusk starfield, glowing horizontally sliced sunset (#FFD166 -> #FF8C42 -> #FF4FD8), jagged distant violet mountain silhouettes, and an infinite receding neon-magenta/aqua perspective laser grid flanked by crisp foreground inline SVG wireframe palm tree silhouettes and a floating translucent wireframe classical bust crest! Directly below the Canvas viewport runs a sleek integrated control bar with 3 Atmosphere Theme buttons ('Magenta Sunset', 'Miami Aqua', 'Chrome Midnight'), a quick BPM Speed mini-slider, and a 'CRT Scanlines' toggle.
   Layout: 12-column widescreen studio split (5 cols typography & telemetry / 7 cols framed 16:10 live Canvas horizon stage with integrated atmosphere controls) inside max-w-[1320px]; stacks cleanly on 390px mobile with full-width Canvas above controls.
   Motion: 60fps perspective grid scrolling coupled live to the BPM Horizon-Speed Dial, subtle cursor-driven mountain/sun parallax, and crisp static horizon fallback under prefers-reduced-motion.
3. **Interactive Web Audio Retrowave Chord Synth & BPM Horizon-Speed Dial** — A genuinely playable analog-inspired retrowave workstation crafted in #1C0F3D twilight violet with crisp #FF4FD8 and #00F5D4 border rules. Left console module (4 cols) houses the tactile **BPM Horizon-Speed Dial**—a large interactive rotary dial SVG + range control (`60–160 BPM`, default `112 BPM`) that visually rotates its glowing aqua needle and immediately speeds up or slows down both the hero Canvas perspective grid and the synth sequencer—alongside Warm Filter Cutoff (`400–5200 Hz`), Tape Echo Mix (`0–65%`), and Transport controls ('Play Auto-Cruise', 'Stop', 'Mute'). Right console module (8 cols) presents an **8-Pad Retrowave Poly-Chord Keyboard** (`Fm9`, `DbMaj7`, `AbMaj7`, `Eb6`, `Cm7`, `Bbm9`, `G7alt`, `Ab6/9`, clickable or playable via keys `1–8`, each displaying its chord notes and lighting up in #00F5D4 / #FF4FD8 when triggered) paired with a live Canvas **Stereo Spectrum & Sun-Waveform Visualizer** and a toggleable **8-Step Octave Bassline Sequencer** strip synced to the BPM dial. All dial values, active chord progression, and bass steps persist in localStorage.
   Layout: 12-column synth rack inside max-w-[1320px] (4 cols rotary BPM Horizon-Speed Dial & analog knobs / 8 cols 8-pad chord grid + Canvas spectrum + 8-step bassline); adapts cleanly to single-column touch layout on 390px mobile.
   Motion: Rotary BPM needle tracks live tempo smoothly; active chord pads emit crisp neon glow ripples while real-time spectrum bars bounce to every Web Audio note.
4. **Wireframe Palm, Classical Bust Vault & Cassette Tracklist Deck** — A two-panel tribute to iconic Vaporwave visual contrasts. Left panel (6 cols) displays an interactive **Wireframe Vector Art Specimen Switcher** featuring 3 intricate, gallery-grade bespoke inline SVG artworks rendered in glowing neon aqua (#00F5D4) and electric magenta (#FF4FD8) wireframe geometry on deep dusk indigo: (1) **Classical Apollo Wireframe Bust** (sculpted geometric polygonal head silhouette with horizontal scan cuts and floating magenta halo), (2) **Twin Coastal Wireframe Palms** (crossed perspective fronds over an isometric checkerboard lagoon), and (3) **Isometric Sunset Prism Arcade** (floating wireframe pyramid and chrome rings over horizon grid). Visitors switch artworks, toggle Wireframe vs. Duotone Glow mode, and inspect vector grid metrics. Right panel (6 cols) hosts a fictional **Night-Drive Cassette Deck** with 4 playable synthesized chord-progression tracks ('01 · Neon Causeway', '02 · Pastel Lagoon', '03 · Marble Arcade', '04 · Midnight Pier')—clicking Play spins crisp inline SVG dual cassette reels, drives the Web Audio synth through each track's signature chord progression, and displays live track duration and tempo badges (zero calendar years).
   Layout: 2-column balanced 6/6 grid inside max-w-[1320px] with 24px gutters; stacks cleanly on 390px mobile.
   Motion: Smooth dual cassette reel rotation while playing (halted cleanly under prefers-reduced-motion) and glowing wireframe stroke reveal on specimen switch.
5. **Vaporwave Visual Grammar & Neon Swatch Strip** — Three dark-indigo console cards detailing the foundational pillars of Vaporwave design, each headed by a sharp miniature inline SVG schematic: (1) **01 · Sliced Horizon Sun** (horizontal scan-band cuts tapering upward from #FF4FD8 through #FF8C42 to #FFD166), (2) **02 · One-Point Laser Perspective** (converging neon grid vectors anchored to a central vanishing line for effortless depth), and (3) **03 · Classical-Digital Juxtaposition** (sculptural Greco-Roman wireframe busts and tropical palms contrasted against strict Space Mono telemetry). Underneath stretches an interactive 6-chip **Vaporwave Neon Swatch Bar** (`#110826`, `#FF4FD8`, `#00F5D4`, `#FF8C42`, `#1C0F3D`, `#FFD166`) where clicking any chip copies its HEX value with an instant aqua confirmation toast.
   Layout: 3-column grid (24px gutters) over a 6-chip horizontal swatch bar inside max-w-[1320px]; stacks to 1 column on 390px mobile.
   Motion: Crisp 180ms neon-aqua border shift on hover and snappy copied confirmation state.
6. **Twilight Horizon Colophon & Studio Footer** — Deep dusk-indigo closing band topped by a full-width inline SVG neon laser horizon line and miniature sliced sun. Lists [BRAND] emblem and brief twilight-synth statement, [STUDIO_CHANNEL], broadcast stream schedule ('Nightly Horizon Sessions · 19:00–02:00'), fictional contact email ([SIGNAL_EMAIL]), section anchor links, and optional [CREDIT] link—strictly zero calendar years or decade dates anywhere.
   Layout: 3-column balanced console footer inside max-w-[1320px] with subtle #1C0F3D panel surface and magenta top rule; stacks cleanly on 390px mobile.
   Motion: Restrained twilight glow with aqua hover states on navigation links.

## Assets
- font: Self-hosted OFL fonts installed via npm: @fontsource/orbitron (600, 700, 800, 900), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/space-mono (400, 700), imported directly in src/main.tsx.
- icon: lucide-react (ISC license) for clean transport and utility icons (Play, Square, Volume2, VolumeX, Disc3, Sliders, Sparkles, Copy, Check, Menu, X, Radio, Tv, RotateCcw) paired with bespoke inline SVG sliced suns, wireframe palms, classical busts, and cassette reels.
- image: 100% pure code-crafted artwork: live 60fps HTML5 Canvas animated perspective laser horizon grid with sliced retro sun and dusk mountains, real-time Canvas synth equalizer visualizer, and intricate bespoke inline SVG wireframe vector palm silhouettes, classical bust vault specimens, and spinning cassette deck reels—zero external image URLs or paid raster generation.

## Don'ts
- No calendar years or decade strings (no 1980, 1984, 1980s, 1990s, 2024, 2025, 2026) anywhere on the front end.
- No external font CDNs, remote .mp3/.wav audio loops, stock photos, third-party APIs, or paid raster image generation.
- No unreadable low-contrast magenta text on dark backgrounds; keep primary text in crisp #F5EEFF Starlight Mist and secondary text in #C4B5FD Lavender Static (WCAG AA/AAA on #110826).
- No real hardware synthesizer brands, game console logos, cassette manufacturer trademarks, or competitor names anywhere in code or copy.
- No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and honor prefers-reduced-motion.
- No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Centralize all chord voicings, cassette track progressions, atmosphere themes, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/vaporwave-synth-sunset-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
