# Feature Release Changelog Video Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a razor-sharp, high-converting Feature Release Changelog Video Lab for [STUDIO_NAME], preloaded with '[RELEASE_NAME]' ('[INSTALL_CMD]', '[SCENE_STACK]'). Styled with the unmistakable precision of an iconic dark-mode developer-tool launch film (`#090A0E` deep obsidian glass, `#13151D` precision panels, crisp subtle radial spotlight glows, emerald `#10B981` terminal success accents & electric violet/cyan highlights): (1) **6 Modular Choreographed Launch Scenes (00:00 → 00:18)** rendered crisp at 60fps on high-DPI Canvas2D — `Scene 1: Kinetic Release Teaser` (version pill `RELEASE v4.2`, sweeping gradient light beam, punchy headline 'COLD STARTS. SOLVED.'), `Scene 2: Live CLI Terminal Typing` (macOS-style sleek dark terminal window typing `[INSTALL_CMD]` character-by-character with crisp blinking block cursor, progress spinner ticks, and green `✓ Deployed to 42 edge regions in 180ms` log lines), `Scene 3: Head-to-Head Speed Benchmark Race` (animated horizontal millisecond race comparing `Legacy Worker (1,840ms)` vs `Nova v4.2 (140ms)` with dramatic `13.1× FASTER` badge burst!), `Scene 4: 3D-Tilted Product UI Spotlight` (sleek dark-glass live dashboard window tilting smoothly in perspective with an automated glowing spotlight cursor inspecting real-time latency graphs & deployment nodes), `Scene 5: 3-Column Kinetic Metric Counter Burst` (`0.4ms Cold Start`, `99.99% Uptime`, `42 Global PoPs` snapping in with spring scale & radial grid pulses), and `Scene 6: Brand Lock-Up & Copyable Install Command Closer`; (2) **4 Complete Editable Tech Launch Kits (Zero Real Brands, Zero Calendar Dates!)** — `Nova Edge Runtime v4.2`, `Strata Vector DB v3.0`, `Prism Token Compiler v2.4`, and `Orbit Realtime Video API v5.1`; (3) **Real-Time Scene Copy, CLI & Benchmark Editor** — click any of the 6 scenes to edit headline, version tag, CLI command & output lines, benchmark labels/ms values, metrics, brand accent color (`Electric Emerald`, `Cobalt Ice`, `Solar Amber`, `Hyper Violet`), and canvas theme (`Obsidian Glow`, `Clean Swiss Light`, `Terminal Matrix`), plus toggle/reorder scenes; (4) **Tactile Developer Sound Design (Web Audio)** — crisp realistic mechanical-keyboard keystroke clicks synchronized dynamically to EVERY typed CLI character, rising subtle synth hum during benchmark race, bright resonant success chime on finish, and sleek transition whooshes (with Mute toggle); (5) **Instant `16:9 Launch Video` / `9:16 Reels` / `1:1 X & LinkedIn Feed` Reflow**; and (6) **Real Offline Export** — genuine `MediaRecorder` `.webm` launch video (visuals + mechanical SFX!), 2x Changelog Social Banner `.png`, and JSON release-video script export!

- Audience: DevTool founders, AI startups, developer advocates, SaaS product marketers, and indie hackers.
- Goal: Deliver an immediately practical, conversion-magnet launch trailer studio where dev teams paste their release notes and install command and export a crisp WebM launch video in under a minute.
- Tone: Iconic flagship developer launch film: obsidian precision, crisp monospace telemetry, tactile keystroke rhythm, zero fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/launch/ (types.ts, scenes.ts all 6 high-DPI Canvas2D launch scenes — Teaser, Live CLI Typing, Benchmark Race, 3D UI Spotlight, Metric Burst, Outro Install Card, launchDirector.ts 18s 60fps timeline & 16:9/9:16/1:1 responsive composer), src/audio/ (devAudio.ts procedural mechanical keyboard clicks synced to character cadence, benchmark whoosh & success chimes with MediaStreamDestination), src/presets/ (releaseKits.ts 4 complete SaaS/AI/DevTool launch kits), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, LaunchStage.tsx, SceneSidebar.tsx, ReleaseInspector.tsx, LaunchTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed on a razor-sharp hero moment (e.g. Scene 2 CLI Terminal mid-output OR Scene 3 Speed Benchmark Race climax showing '13.1× FASTER' against obsidian radial lighting and crisp monospace bars) so the initial QA screenshot looks like a viral DevTool launch video!
  - Verify all 6 scenes, all 4 release kits, all 3 themes, 16:9/9:16/1:1 ratios, live CLI & benchmark number editing, mechanical keystroke audio, and Export modal at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Video lab name (default: "ShipCut"). Invented launch-video tool name
- [RELEASE_NAME] — Default product release (default: "Nova Edge Runtime · v4.2"). Initial feature release title
- [INSTALL_CMD] — Default CLI command (default: "npx create-nova-edge@latest"). Command typed live in CLI scene
- [SCENE_STACK] — Scene modules badge (default: "CLI · Benchmark · UI · Metrics"). Supported launch scene modules
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/feature-release-changelog-video-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/feature-release-changelog-video-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/feature-release-changelog-video-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
