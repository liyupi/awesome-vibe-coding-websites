# Kinetic Lyric Quote Reel Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a wildly expressive, museum-grade Kinetic Lyric Quote Reel Studio for [STUDIO_NAME], opening on '[SCRIPT_TITLE]' ('[CHOREO_LABEL]', '[FORMAT_BADGE]'). Styled like an elevated Swiss typography atelier (`#101115` quiet studio obsidian framing intensely art-directed editorial canvases with razor-sharp serif/sans scale contrast): (1) **6 Distinct Word-by-Word Kinetic Motion Engines on 60fps Canvas2D** — `3D Perspective Flip-In` (words rotating sharply along horizontal baselines with subtle depth scaling), `Elastic Spring Stack` (lines landing with weighty spring overshoot and pushing previous phrases gently upward), `Split-Mask Curtain` (each word slicing crisply out of invisible horizontal razor masks), `Cinematic Blur-Focus` (poetic atmospheric soft-to-sharp focal reveal with gentle tracking expansion), `Orbital Arc Drift` (phrases gliding across subtle curved typographic baselines), and `Rhythmic Scale Punch` (emphasis words exploding to monumental 2.2x italic display contrast on musical downbeats!); (2) **5 Original Built-In Scripts (100% Original Copy, Zero Copyrighted Lyrics, Zero Calendar Dates!)** — `Minimalist Craft Manifesto` ('Strip away the noise / until only the *signal* remains / craft is *silence* made visible...'), `Midnight Synthesizer Verse`, `Indie Builder Anthem`, `Rainy Window Poetry`, and `High-Energy Electronic Hook` — where wrapping any word in `*asterisks*` turns it into a stylized italic/accent-color kinetic emphasis hero word!; (3) **6 Editorial Visual Aesthetics** (`Warm Archival Film Paper`, `Swiss Brutalist Ink`, `Liquid Chrome Dark`, `Acid Poster Lime`, `Velvet Indigo Grain`, `Terracotta Editorial`) each featuring subtle procedural film grain, ambient geometric framing lines, and curated serif+grotesk font pairings; (4) **Live Procedural Web Audio BPM Groove** — 3 selectable backing vibes (`Lo-Fi Rhodes Chords`, `Midnight Synthwave Pulse`, `Minimal Metronome Click`) synced cleanly to BPM (`84–136 BPM`) and visual beat-markers on the timeline; (5) **Timed Script Editor + Instant `9:16 / 1:1 / 16:9` Reflow** — edit any line, toggle `*emphasis*` words, add/delete phrases, adjust line beat length, and scrub seamlessly across the 18s reel; and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` video (visuals + backing groove!), 2x Typographic Poster `.png`, and JSON script export.

- Audience: Independent musicians, creators, newsletter writers, design studios, and social storytellers.
- Goal: Make kinetic typography video creation feel effortless and art-gallery worthy—type a quote, wrap key words in `*stars*`, choose a choreography, and export a real WebM reel.
- Tone: Art-directed typographic cinema: dramatic serif/sans contrast, breathing paper grain, rhythmic editorial poise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/instrument-serif (400, 400 italic), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx and await document.fonts.ready.
  - Architect 14+ modular TypeScript files across src/kinetic/ (scriptTypes.ts *emphasis* parser & beat-timing engine, aesthetics.ts 6 complete editorial themes with procedural film grain & decorative framing marks, choreographies.ts all 6 mathematical word-entrance Canvas2D renderers, lyricEngine.ts 60fps multi-aspect canvas stage with subtle camera breathing), src/audio/ (beatGroove.ts 3 procedural BPM backing synths with MediaStreamDestination), src/presets/ (scripts.ts 5 original scripts), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, LyricStage.tsx, ScriptEditor.tsx, StyleInspector.tsx, BeatTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed on a breathtaking mid-manifesto climax phrase (e.g. t=5.4s 'craft is *silence* made visible' with dramatic italic emphasis word contrast, subtle film grain, and beat indicators) so the first QA capture looks like a museum-grade motion poster!
  - Verify all 6 kinetic engines, all 6 visual aesthetics, all 5 scripts, *emphasis* live editing, 9:16/1:1/16:9 reflow, Audio Beat playback, and Export modal at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "TypePulse"). Invented kinetic-lyric studio name
- [SCRIPT_TITLE] — Default script preset (default: "Minimalist Craft · Spoken Manifesto"). Initial loaded quote/lyric reel
- [CHOREO_LABEL] — Choreography badge (default: "6 Kinetic Engines · BPM Sync"). Motion capabilities label
- [FORMAT_BADGE] — Aspect ratios badge (default: "9:16 · 1:1 · 16:9 WebM"). Video format label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-lyric-quote-reel-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-lyric-quote-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-lyric-quote-reel-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
