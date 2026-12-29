# Cassette Futurism Orbital Synth Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade late-70s analog aerospace and hardware synthesizer Cassette Futurism specimen website for [BRAND] ([UNIT_SERIAL]). Engineered around matte dark slate and anodized graphite chassis modules (#15181C, #1E2329), luminous warm amber CRT phosphor displays (#FFB000), olive aerospace panel plates (#5C6B50), and signal-orange physical toggle switches (#EA580C). Pairs a real-time glowing amber vector oscilloscope HTML5 Canvas with a playable interactive magnetic cassette tape transport deck (spinning dual reels, swappable mission tape loops, mechanical counter) and a full Web Audio API analog synthesizer oscillator, resonant low-pass filter, patchbay matrix, and 8-key tactile keyboard, plus orthographic hardware specification blueprint plates and gesture-gated mechanical relay clack audio with a prominent top-panel mute switch.

- Audience: Audio software designers, retro-futurist UI engineers, hardware synth enthusiasts, game UI artists, and design teams seeking an authentic late-70s tactile analog console system.
- Goal: Deliver unmistakable Cassette Futurism craft by making the entire page feel like a functioning rackmounted analog aerospace instrument—inviting visitors to spin magnetic tape reels, patch and play live analog synth tones, watch the amber CRT vector beam respond in real time, and inspect machined blueprint schematics.
- Tone: Technical, industrial, exact, and analog-authentic—silkscreened engineering legends, decibel/hertz figures, and physical switch nomenclature with zero modern SaaS fluff or calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/chakra-petch (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx so every font is self-hosted inside dist/ with zero external CDN requests.
  - Author physical beveled hardware chassis CSS utilities in src/index.css: brushed dark anodized metal grain (inline SVG noise at 3.5% opacity), chamfered top-edge specular 1px highlights, recessed module bays, beveled push-button travel (translateY(2px) with inverted top/bottom bevel shadow), CRT subtle scanline glass overlay, and warm amber phosphor text glow.
  - Build src/lib/synthEngine.ts using the Web Audio API: (1) a playable polyphonic/monophonic analog synthesizer voice (OscillatorNode supporting sine/triangle/sawtooth/square + optional sub-oscillator + white-noise tap routed through a resonant low-pass BiquadFilterNode with cutoff/Q controls, LFO modulation, and AnalyserNode tapped directly by the CRT oscilloscope Canvas); (2) a generative magnetic tape loop sequencer for 3 selectable mission tapes when PLAY is engaged; and (3) crisp mechanical relay clack & cassette solenoid click synthesis gated strictly on user gesture and controlled by the top-bar Relay Audio mute switch.
  - Keep all unit metadata, tape cartridge track specs, patchbay presets, blueprint dimensions, signal path schematics, and technical ledger specifications inside src/content.ts keyed by section, persisting active tape cartridge, filter settings, and audio preference in localStorage.

## Variables
- [BRAND] — Analog telemetry deck and hardware system name (default: "Kestrel Mk.IV Acoustic Telemetry"). Fictional late-70s aerospace acoustic telemetry deck and synthesizer name.
- [TAGLINE] — Technical console summary line (default: "Precision magnetic cassette telemetry deck and resonant analog signal console machined in anodized graphite and amber phosphor."). Concise instrument-grade description placed in the upper console hero.
- [UNIT_SERIAL] — Chassis serial and bus revision code (default: "UNIT K-04 · BUS REV B"). Short silkscreened hardware code stamped in the rack header and spec plate.
- [PRIMARY_CTA] — Primary physical actuator CTA label (default: "Engage Tape Deck"). Short hardware command label that scrolls to and starts the interactive tape/synth deck.
- [FACILITY_LOCATION] — Fictional aerospace telemetry test site (default: "Bay 04 Acoustic Range · Redrock Orbital Relay"). Fictional facility coordinates printed on the lower chassis plaque.
- [CONTACT_EMAIL] — Fictional bench engineering email (default: "telemetry@kestrel-acoustic.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cassette-futurism-orbital-synth-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cassette-futurism-orbital-synth-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cassette-futurism-orbital-synth-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
