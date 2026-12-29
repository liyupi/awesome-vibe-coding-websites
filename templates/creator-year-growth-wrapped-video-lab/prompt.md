# Creator Year Growth Wrapped Video Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is a browser-native annual growth recap dynamic video studio for [CREATOR_NAME] ([CREATOR_HANDLE]), running [CHANNEL_LABEL]. Creators customize audience gained, total views/reads, total likes/bookmarks, top three breakout works, and community milestones to play, scrub, and export a deterministic 60fps kinetic 9:16 vertical or 16:9 horizontal milestone data reel with rolling odometer counters, glowing rising sparkline charts, confetti bursts, procedural Web Audio synth beats, #wrapped= shareable URL hashes, 1-click 60fps WebM video recording, and crisp 2x PNG cover export.

- Audience: Independent creators, newsletter authors, video channel hosts, podcast producers, and indie publishers turning a 52-week audience growth cycle into a broadcast-grade social recap reel.
- Goal: Deliver an immediately alive, richly composed cinematic video canvas on first paint where creators customize every stat and breakout work in real time, preview both 16:9 widescreen and 9:16 vertical formats, share via stateless #wrapped= URL hashes, and export watermark-free 60fps WebM video clips and 2x PNG cover cards 100% locally in the browser.
- Tone: Cinematic kinetic motion lab meets luminous celebration: high-contrast obsidian stage lit by electric magenta, cyan, and solar gold accents—punchy, tactile, data-authentic, zero generic marketing filler.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve under any subpath with zero source maps.
  - Import Syne (600, 700, 800), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600, 700) from @fontsource packages in src/main.tsx; never load external font CDNs.
  - Centralize all default creator profile data, audience metrics, top three breakout works, community milestones, presets, color themes, and UI copy inside a single src/content.ts file.
  - Implement a pure deterministic Canvas 2D motion engine renderAt(ctx, width, height, timeSec, state) in src/lib/reelEngine.ts where every visual element—aurora lighting, rolling odometer digits, glowing rising sparkline, breakout work cards, and seeded confetti particle trajectories—is computed strictly as a function of timeSec in [0, 15]. Guarantee that t = 0 renders a richly composed, full-luminance hero opening frame (never a black or faded-out blank frame).
  - Implement URL hash state codec (#wrapped=<base64url>) in src/lib/shareHash.ts with safe try/catch parsing so malformed hashes gracefully fall back to defaults with zero console errors.
  - Implement procedural Web Audio API synth beat, chapter transition swells, UI clicks, and finale celebration chimes in src/lib/audio.ts with lazy unlock on first user gesture, global mute toggle, and optional MediaStreamDestination output for WebM muxing.
  - Implement 1-click offline 60fps MediaRecorder WebM recording (supporting both 1920x1080 16:9 and 1080x1920 9:16 canvases with graceful MIME fallback video/webm;codecs=vp9,opus -> video/webm;codecs=vp9 -> video/webm) and crisp 2x PNG cover export (2560x1440 for 16:9, 1440x2560 for 9:16) in src/lib/exporter.ts using strictly local Canvas 2D drawing so export never taints.

## Variables
- [BRAND] — Video Studio Brand (default: "PulseRecap"). Fictional creator growth wrapped video studio name shown in the top bar, video watermark badge, and footer.
- [CREATOR_NAME] — Default Creator Name (default: "Elena Sato"). Fictional creator or publisher name featured across the kinetic data reel and exported PNG cover.
- [CREATOR_HANDLE] — Default Creator Handle (default: "@elena.studio"). Creator handle displayed in the video HUD, opening title card, and shareable social cover.
- [CHANNEL_LABEL] — Channel or Publication Format (default: "Indie Video & Design Newsletter"). Generic medium description with zero real commercial platform names.
- [CREATOR_TIER] — Creator Archetype Stamp (default: "Breakout Storyteller"). Celebratory badge awarded in the finale confetti chapter and PNG cover.
- [HERO_MOTTO] — Annual Recap Tagline (default: "52 Weeks of Signal Over Noise"). Short evergreen motto shown on the opening hero frame (zero calendar years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/creator-year-growth-wrapped-video-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/creator-year-growth-wrapped-video-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/creator-year-growth-wrapped-video-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
