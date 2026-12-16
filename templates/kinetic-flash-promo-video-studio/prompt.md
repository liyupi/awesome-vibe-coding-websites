# Kinetic Flash Promo Video Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an electrifying, ultra-polished Keynote Flash-Cut Kinetic Promo Video Studio for [BRAND] preloaded with '[CAMPAIGN_NAME]' ('[DEFAULT_BPM]', '[ASPECT_LABEL]'). Styled like a razor-sharp Swiss cinema edit bay (`#0E0F12` dark grading console, `#17191E` timeline deck, stark `#FFFFFF` / `#0A0A0C` / `#FF3B1F` vermilion strobe frames inside the canvas stage), it runs a genuine 60fps HTML5 Canvas2D motion-graphics renderer coupled with a procedural Web Audio beat synthesizer: (1) **12-Scene Beat-Locked Flash Director** — preloaded with 5 complete commercial launch campaigns (Flagship Titanium Hardware, AI Agent OS Launch, Minimalist Fintech Card, Industrial Design Tool, Electric Performance Coupe) where every scene (0.8s–2.2s, exact multiples of 1/2/4 musical beats!) renders razor-crisp kinetic typography, geometric graphic motifs (animated circular counters, optical grid sweeps, minimalist device outlines, sweeping light streaks, giant bold kinetic words `DON'T BLINK / PURE TITANIUM / 0.4ms LATENCY / BUILT FOR SPEED`), with crisp directional motion blur and spring-overshoot curves; (2) **8 Signature High-Velocity Transitions** (`Whip-Pan`, `Strobe-Invert`, `Iris-Circle Wipe`, `Split-Curtain`, `Spring-Slam Zoom`, `Shutter-Slice`, `Diagonal Sweep`, `Kinetic Type Morph`); (3) **Procedural Web Audio Beat & Impact Engine** — generates crisp minimalist keynote percussion (tight muted rim clicks, snappy finger snaps, punchy kick on downbeats, filtered noise transition whooshes, rising tension bass swells) synchronized sample-accurately to BPM (`100–156 BPM`) and visual cut markers with live waveform bars & Mute toggle; (4) **Interactive Multi-Track Scene & Beat Timeline** — scrub seamlessly across `00:00.00 → 00:18.00`, click any scene block to edit headline, sub-label, visual motif, theme polarity (`Pure White / Pitch Black / Vermilion Accent / Cobalt Flash`), beat duration (`1–4 beats`), and transition style, reorder/duplicate/add/delete scenes with 50-step Undo/Redo; (5) **Instant Aspect Ratio Reflow** (`16:9 Keynote`, `9:16 Reels/Shorts`, `1:1 Feed`) recomposing every kinetic frame cleanly without clipping; and (6) **Genuine Offline Video & Asset Export** — real `canvas.captureStream(60)` + Web Audio `MediaStreamDestination` **`MediaRecorder` `.webm` Video Exporter** with live encoding progress modal (capturing BOTH 60fps visuals AND synced percussion audio into a playable `.webm` download!), plus 2x High-DPI Keyframe `.png`, Storyboard Contact Sheet `.png`, and JSON project save/load.

- Audience: Startup founders, product marketers, motion designers, indie makers, and creative agencies shipping viral product launch videos.
- Goal: Deliver an immediately addictive, broadcast-grade kinetic flash-cut video studio where visitors click Play, feel the razor-sharp beat-synced visual punch, edit their own product name, and export a real WebM launch commercial in seconds.
- Tone: Iconic minimalist keynote cinema: brutal typographic discipline, blistering rhythm, high-contrast stark black/white/vermilion punches.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx and await document.fonts.ready before Canvas rendering.
  - Architect 14+ modular TypeScript files across src/engine/ (flashTypes.ts, easing.ts spring/quint/overshoot curves, sceneRenderer.ts crisp high-DPI Canvas2D kinetic typography & geometric motif renderer with 8 visual layout motifs — Giant Word Slam, Split Counter Metric, Concentric Rings Pulse, Minimal Hardware Silhouette, Rapid Word Cascade, Grid Strobe Matrix, Kinetic Pill Stack, Clean Closer Mark, transitions.ts implementing all 8 genuine pixel/clip/transform GPU-smooth Canvas2D transitions, beatAudio.ts procedural Web Audio percussion/whoosh/riser engine supporting both live playback AND MediaStreamDestination capture, videoExporter.ts real MediaRecorder .webm renderer with live progress + graceful fallback), src/presets/ (campaigns.ts with 5 complete 10–12 scene launch scripts using zero real brand names or calendar dates), src/store/ (studioStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, CinemaStage.tsx, BeatTimeline.tsx, SceneInspector.tsx, ExportModal.tsx), and src/exporters/ (exportAssets.ts).
  - Open pre-scrubbed to a dramatic, bold hero frame (e.g. Scene 3 '0.4ms · PURE TITANIUM' on high-contrast stark typography with geometric ring motion lines) AND smoothly auto-previewing or ready-to-play so the first-screen QA screenshot looks like an iconic keynote still!
  - Make sure AudioContext never throws before user gesture; cleanly start audio on Play click and visually pulse the beat waveform bars on the timeline.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 launch campaigns, 16:9/9:16/1:1 aspect switches, scene copy/transition editing, Play/Scrub transport, and Export modal with zero console errors.

## Variables
- [BRAND] — Video studio name (default: "KinoCut"). Invented motion-video tool name
- [CAMPAIGN_NAME] — Default launch reel (default: "Aura One — 18s Keynote Flash"). Initial loaded flash commercial script
- [DEFAULT_BPM] — Tempo badge label (default: "132 BPM · Beat-Locked"). Music beat tempo stamp
- [ASPECT_LABEL] — Format ratios badge (default: "16:9 · 9:16 · 1:1"). Supported social aspect ratios label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-flash-promo-video-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-flash-promo-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-flash-promo-video-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
