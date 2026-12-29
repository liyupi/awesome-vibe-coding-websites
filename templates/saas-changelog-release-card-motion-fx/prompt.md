# SaaS Changelog Release Card Motion FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps dark SaaS product changelog and version release announcement motion generator featuring a mechanical version badge odometer, travelling luminous perimeter border beam, 3 staggered shipped feature rows with emerald checkmarks and animated procedural micro-demos, Web Audio chimes, transparent/solid backdrop toggles, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: SaaS founders, indie hackers, developer relations teams, and product engineers announcing new software releases.
- Goal: Deliver one crisp, unmistakable dark engineering release card animation occupying 85%+ of the viewport with live customization, deterministic timeline scrubbing, and instant watermark-free WebM/PNG and code export.
- Tone: Razor-sharp, high-craft dark SaaS engineering precision with luminous fintech mesh energy and emerald verification clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve relatively and zero source maps ship.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before first canvas draw.
  - Keep all default release copy, version strings, shipped rows, theme modes, and accent swatches in a single src/content.ts file.
  - Implement a pure deterministic canvas renderer in src/engine/renderChangelogFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, scrubbing, 2x PNG snapshots, and 60fps WebM MediaRecorder export share the exact same pipeline.
  - Synthesize subtle crystalline release chimes and soft mechanical odometer ticks in src/engine/sound.ts via Web Audio API unlocked strictly on user interaction.
  - Implement parameter-synced snippet generators for Web (Canvas/JS), HyperFrames, and Remotion in src/engine/codeExport.ts.

## Variables
- [BRAND] — SaaS product name (default: "PulseGrid Cloud"). Fictional software or SaaS platform name shown beside the procedural product emblem.
- [HEADLINE] — Release card headline (default: "Engine Release"). Concise 2-3 word release heading (never include calendar dates or years).
- [VERSION] — Semantic version tag (default: "v2.4.0"). Version string animated via the mechanical odometer pill (e.g. v2.4.0).
- [FEATURE_1] — First shipped feature (default: "Sub-12ms Edge Query Cache"). First shipped changelog item paired with the animated latency sparkline micro-demo.
- [FEATURE_2] — Second shipped feature (default: "Zero-Downtime Schema Migrations"). Second shipped changelog item paired with the dual-node sync progress micro-demo.
- [FEATURE_3] — Third shipped feature (default: "Instant Replay Webhook Inspector"). Third shipped changelog item paired with the live packet trace 200 OK micro-demo.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/saas-changelog-release-card-motion-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/saas-changelog-release-card-motion-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/saas-changelog-release-card-motion-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
