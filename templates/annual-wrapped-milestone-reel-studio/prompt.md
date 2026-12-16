# Annual Wrapped Milestone Reel Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an electrifying, joyfully crafted Annual Wrapped Milestone Reel Studio for [STUDIO_NAME], preloaded with '[RECAP_TITLE]' ('[CARD_COUNT]', '[PALETTE_TAG]'). Styled with an infectious high-fashion graphic-poster aesthetic (`#0D0D12` studio workspace framing ultra-vivid editorial story canvases bursting with acid-lime `#C8FF00`, electric cobalt `#3B5BFF`, warm coral `#FF4D6D`, and ultraviolet `#9333EA` chromatic meshes): (1) **7 Distinct Kinetic Story Cards (3.0s each, 21s Total Seamless Reel)** — `Card 1: Kinetic Opener Poster` (scrolling tilted typography marquees + morphing liquid mesh blobs introducing 'YOUR SEASON IN MOTION'), `Card 2: Giant Animated Hero Metric` (elastic roll-up counter e.g. `148,920 MINUTES CREATED` surrounded by expanding concentric radial pulses), `Card 3: Top-5 Ranked Cascade` (staggered spring-sliding ranked pill cards with animated horizontal progress meters), `Card 4: Peak Streak & Rhythm Visualizer` (kinetic bar-wave intensity burst highlighting '47-DAY UNBROKEN FLOW'), `Card 5: Creative Archetype Reveal` (dramatic geometric prism rotation unveiling a signature title like 'THE NIGHT ARCHITECT' with bold editorial trait chips), `Card 6: Global Reach Orbit` (animated spinning globe/ring constellation with floating milestone nodes), and `Card 7: Shareable Summary Poster` (all key metrics locked into a high-impact downloadable poster with festive geometric ribbon confetti!); (2) **4 Complete Editable Recap Kits (ZERO Calendar Years, ZERO Real Brands!)** — `Creator Season Recap`, `Engineering Velocity Edition`, `Design Studio Highlights`, and `Endurance Runner Milestones`; (3) **5 Chromatic Art Direction Packs** (`Acid Editorial`, `Electric Bauhaus`, `Sunset Risograph`, `Velvet Cyber`, `Swiss Monochrome Pop`) with procedural subtle print-grain overlay; (4) **Upbeat Procedural Web Audio Synth-Pop Beat** — crisp 124 BPM bass synth, bright plucky arpeggio chords, snap percussion, and crisp card-flip transition sweeps locked to the 3s story card rhythm (with Mute toggle); (5) **Instant `9:16 Story Reel` ↔ `16:9 Widescreen Recap` Reflow** + click-any-card inline metric/copy editor; and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` video (visuals + upbeat synth track!), 2x Shareable Summary `.png`, and full 7-card Contact Sheet `.png` export!

- Audience: Creators, SaaS growth teams, community managers, social marketers, and developer-relations teams.
- Goal: Deliver a viral, irresistibly colorful kinetic milestone video builder where visitors customize their own stats in seconds and export genuine WebM recap reels.
- Tone: Bold editorial poster energy: joyful kinetic typography, vivid chromatic mesh art, snappy rhythmic pacing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/reel/ (meshBackdrop.ts animated 60fps chromatic fluid mesh + risograph grain + sunburst geometry, cards.ts all 7 distinct kinetic story card renderers with spring typography & confetti physics, reelDirector.ts 21s multi-card transition orchestrator supporting both 9:16 & 16:9 reflow), src/audio/ (synthGroove.ts upbeat 124 BPM procedural Web Audio bass/arp/whoosh engine with MediaStreamDestination), src/presets/ (recapKits.ts 4 complete 7-card editable kits with zero calendar years or real brands), src/exporters/ (webmExporter.ts + contactSheet.ts), and src/components/ (TopBar.tsx, ReelStage.tsx, CardStrip.tsx, CardEditor.tsx, StoryTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed on a visually iconic, vibrant frame (e.g. Card 2 Hero Metric or Card 5 Archetype Reveal around t=4.6s) with crisp animated chromatic mesh, bold editorial display numbers, and top story progress bars so the first QA capture bursts off the screen!
  - Verify all 7 cards, all 4 recap kits, all 5 color palettes, 9:16 ↔ 16:9 reflow, inline metric editing, Play/Scrub transport, and Export modal at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "PulseWrap"). Invented recap reel studio name
- [RECAP_TITLE] — Default milestone kit (default: "Creator Season · Milestone Edition"). Initial story kit title (no calendar year)
- [CARD_COUNT] — Story deck badge (default: "7 Kinetic Story Cards · 21s"). Card count and duration
- [PALETTE_TAG] — Aesthetic badge (default: "Chromatic Mesh + Synth"). Visual & audio summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/annual-wrapped-milestone-reel-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/annual-wrapped-milestone-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/annual-wrapped-milestone-reel-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
