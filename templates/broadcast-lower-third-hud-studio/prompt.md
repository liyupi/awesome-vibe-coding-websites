# Broadcast Lower-Third HUD Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a razor-sharp, studio-authentic Broadcast Lower-Third HUD Studio for [STUDIO_NAME], preloaded with '[PACKAGE_NAME]' ('[OVERLAY_COUNT]', '[EXPORT_SPEC]'). Designed like a real broadcast television switcher & Chyron control desk (`#0C0E13` control-room dark graphite, `#161922` switcher button banks, crimson `#EF4444` ON-AIR tally LEDs, emerald `#10B981` preview bus accents): (1) **6 Independent Animated On-Air Overlays (Canvas2D 60fps State Machines)** — each fires smoothly via `IN → HOLD → OUT` clipped reveal masks, sliding accent bars, and crisp staggered text: `[1] Speaker Lower-Third` (name, title, live tag pill & vertical accent sweep), `[2] Scrolling Ticker Ribbon` (smooth marquee breaking/update headlines with category slug pill), `[3] Full-Impact Chapter Slate` (centered geometric wipe chapter number & title), `[4] Split Metric Comparison Card` (dual-column animated stat duel card), `[5] Corner Social Handle & Topic Pill` (compact top-right animated callout bug), and `[6] End-Screen Next Episode & Subscribe Card` (framed dual-window outro); (2) **4 Cohesive Broadcast Graphics Packages** (`Swiss Editorial News`, `Minimalist Documentary`, `Esports Cyber HUD`, `Financial Market Desk`) transforming typography layout, accent bars, corner bevels, and animation timing across all 6 overlays simultaneously; (3) **4 Compositing Preview Modes** — `Simulated Studio Feed` (subtle softly-lit architectural studio bokeh canvas so overlays feel immediately real on load!), `Chroma-Key Green (#00B140)`, `Chroma-Key Blue (#0047BB)`, and `Alpha Checkerboard` for checking transparency; (4) **Live Director Cue Deck & Automated 16s Demo Sequence** — click any switcher pad (or press keys `1–6`) to fire/retract overlays live with glowing red `ON AIR` tally indicators, OR press `Play Cue Show` to run a polished 16-second automated sequence demonstrating every overlay smoothly! Includes subtle procedural Web Audio broadcast stinger whooshes & tally chimes; (5) **Live Copy & Accent Customization** — edit speaker name, title, ticker text, chapter heading, social handle, brand color, scale, and safe-zone margin guides (`Title Safe / Action Safe` toggle); and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` recording (automatically switching to Chroma-Key Green if selected, ready to drop straight into Premiere/Resolve/Final Cut!), 2x Transparent PNG Overlay snapshot, AND a **Standalone Self-Contained HTML Overlay Export** (single `.html` file ready to drop into streaming browser sources!).

- Audience: Video editors, YouTube creators, live-streamers, podcast producers, and corporate webinar teams.
- Goal: Provide an authentic, immediately useful broadcast motion-graphics desk where users trigger silky lower-thirds in one click and export real chroma-key WebM clips or standalone HTML overlays.
- Tone: Authoritative broadcast control room: precision tally lights, silky masked typography wipes, zero amateur clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/broadcast/ (types.ts, easing.ts broadcast-grade masked slide/clip curves, backdrops.ts simulated studio bokeh feed + Chroma Green/Blue + Alpha Checker + Safe-Zone guides, packages.ts 4 distinct visual design systems, overlays.ts all 6 IN/HOLD/OUT animated overlay renderers on 60fps Canvas2D, switcherEngine.ts live multi-overlay state machine + 16s automated cue timeline), src/audio/ (stingerAudio.ts Web Audio crisp broadcast whoosh & chime cues with MediaStreamDestination), src/exporters/ (webmExporter.ts + standaloneHtmlExporter.ts generating a working self-contained transparent HTML lower-third file!), and src/components/ (TopBar.tsx, ProgramMonitor.tsx, SwitcherDeck.tsx, CopyInspector.tsx, ExportModal.tsx).
  - Open immediately with the simulated warm architectural studio bokeh feed AND Overlay [1] Speaker Lower-Third + Overlay [2] Live Ticker + Overlay [5] Corner Topic Bug already cleanly ON AIR so the first-load QA screenshot looks like a high-budget broadcast control monitor!
  - Verify all 6 overlays, hotkeys 1–6, all 4 graphics packages, all 4 chroma/studio backdrops, Safe-Zone toggle, automated 16s Cue Show, and WebM/PNG/HTML exports at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Broadcast tool name (default: "ChyronOS"). Invented broadcast graphics tool name
- [PACKAGE_NAME] — Default graphics package (default: "Swiss Editorial · Live Overlay Deck"). Active broadcast style label
- [OVERLAY_COUNT] — Overlay channels badge (default: "6 On-Air Graphics · Hotkeys 1–6"). Channel count summary
- [EXPORT_SPEC] — Export formats badge (default: "Chroma WebM + Standalone HTML"). Output format summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/broadcast-lower-third-hud-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/broadcast-lower-third-hud-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/broadcast-lower-third-hud-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
