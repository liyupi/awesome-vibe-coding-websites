# Developer Year in Code Wrapped Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is a browser-native developer annual coding and open-source Wrapped generator studio for [DEV_NAME] ([DEV_HANDLE]). Visitors explore a rotatable Three.js 3D luminous isometric 52-week contribution city, step through a six-slide kinetic Year in Code story, live-edit commits, shipped repositories, programming language mix, longest streak, peak late-night coding hour, and AI coding workflow ([AI_WORKFLOW]), share exact states via #wrapped= URL hashes, record 60fps WebM orbit clips, and export crisp 2x PNG social flex cards in 16:9 and 4:5 formats.

- Audience: Software engineers, open-source maintainers, systems programmers, and indie developers celebrating a 52-week shipping cycle and sharing visual coding recaps on social feeds.
- Goal: Deliver an immediate, high-craft 3D interactive studio on first paint that lets any developer customize their coding telemetry, preview a cinematic multi-slide recap, copy a stateless #wrapped= share link, and download watermark-free 60fps WebM orbit clips and 2x PNG social cards entirely offline in the browser.
- Tone: Precision engineering telemetry meets luminous dark-mode celebration: razor-sharp, data-dense yet breathable, playful without gimmickry, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve under any subpath with no source maps.
  - Import Space Grotesk (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600, 700) from @fontsource packages in src/main.tsx; never reference external font CDNs.
  - Centralize all default developer stats, archetype catalog, preset profiles, theme palettes, repository samples, and UI copy inside a single src/content.ts module so every variable swaps cleanly.
  - Implement deterministic seeded 52-week x 7-day daily contribution matrix generation in src/lib/matrix.ts driven strictly by totalCommits, longestStreak, peakHour, and weekendBias so edits immediately reshape both the 3D Three.js city and the synchronized 2D heatmap.
  - Implement URL hash state codec (#wrapped=<base64url>) in src/lib/shareHash.ts with safe try/catch parsing so malformed hashes silently fall back to default state with zero console errors.
  - Implement procedural Web Audio synthesis (keyclicks, slide chimes, hover ticks, export completion chord) in src/lib/audio.ts with lazy AudioContext unlock on first user interaction and global mute control.
  - Implement offline 2x PNG social flex card rendering (2400x1350 for 16:9 and 2160x2700 for 4:5) and 60fps MediaRecorder WebM orbit clip recording in src/lib/exporter.ts using local Canvas 2D and WebGL preserveDrawingBuffer capture with graceful MIME fallback (video/webm;codecs=vp9 then video/webm).
  - Provide a rich procedural 2.5D Canvas isometric skyline fallback inside the 3D stage component whenever WebGL context creation fails, guaranteeing the hero stage is always rendered cleanly.

## Variables
- [BRAND] — Studio Brand Name (default: "CommitAtlas"). Fictional developer wrapped studio name shown in the top bar, exported flex cards, and footer.
- [DEV_HANDLE] — Default Developer Handle (default: "@mira.k"). Default developer username preloaded in the 3D stage, wrapped slides, and flex card exports.
- [DEV_NAME] — Default Developer Name (default: "Mira Kovacs"). Fictional engineer name shown on the archetype badge and recap header.
- [ARCHETYPE] — Default Developer Archetype (default: "Midnight Systems Architect"). Signature title awarded on the hero HUD and final Wrapped archetype card.
- [AI_WORKFLOW] — Preferred AI Coding Workflow (default: "Terminal Pair + Spec-First Agent"). Generic AI assistant workflow description with zero commercial brand names.
- [PRIMARY_FOCUS] — Primary Engineering Focus (default: "Distributed Runtime & CLI Tooling"). Short domain focus descriptor displayed in the profile strip and social cards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/developer-year-in-code-wrapped-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/developer-year-in-code-wrapped-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/developer-year-in-code-wrapped-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
