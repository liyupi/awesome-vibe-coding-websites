# Serverless Edge Database Cloud Platform

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship Precision Dark SaaS platform website for [BRAND], a global serverless edge SQL database. Combines a live luminous edge-circuit topology hero, an interactive SQL branching & sub-15ms global region latency playground, an architectural bento showcase, a live usage-based pricing calculator, and a multi-language developer docs quickstart.

- Audience: Backend engineers, technical founders, full-stack teams, and platform architects evaluating modern serverless SQL infrastructure.
- Goal: Establish instant technical credibility above the fold and convert developers by letting them fork branches, execute SQL queries, inspect global edge read times, and calculate exact monthly spend directly on the landing page.
- Tone: Precision-engineered, ultra-crisp, calm, technical, zero marketing fluff, and deeply responsive to user interaction.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } so relative static hosting works cleanly.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize brand variables, CLI prefixes, PoP region telemetry, SQL branch presets, query result datasets, pricing unit rates, and SDK quickstart snippets in src/content.ts so changing [BRAND] and [CLI_BIN] updates every code sample and command cleanly.
  - Render the hero luminous edge-circuit board using crisp high-DPI HTML5 Canvas + interactive SVG node overlays with continuous light-packet pulse animations and immediate frame-1 paint.
  - Keep every section visible by default without opacity: 0 or clip-path IntersectionObserver traps, and respect prefers-reduced-motion for all circuit pulse animations.

## Variables
- [BRAND] — Database platform name (default: "Shardline"). Fictional serverless database cloud platform name.
- [CLI_BIN] — CLI binary and package scope (default: "shardline"). Lowercase identifier used inside CLI commands and SDK import snippets.
- [TAGLINE] — Short technical positioning line (default: "Serverless SQL with instant copy-on-write branching and sub-15ms edge reads."). Used in the hero subtitle and footer.
- [PRIMARY_CTA] — Primary signup / sandbox CTA (default: "Start Free Cluster"). Opens the local interactive cluster provisioning modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/serverless-edge-database-cloud-platform in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/serverless-edge-database-cloud-platform?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/serverless-edge-database-cloud-platform · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
