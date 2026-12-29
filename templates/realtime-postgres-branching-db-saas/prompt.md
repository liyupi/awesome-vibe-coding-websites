# Realtime Postgres Branching DB SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Flagship developer SaaS website for [BRAND], a serverless [ENGINE_NAME] platform with instant copy-on-write database branching, sub-second scale-to-zero compute, a live interactive branch tree visualizer, an executable SQL query latency sandbox, a separated storage-and-compute autoscaling visualizer, and a transparent monthly usage pricing calculator.

- Audience: Backend engineers, full-stack product teams, platform architects, and technical founders evaluating serverless SQL infrastructure with Git-like preview environments.
- Goal: Prove sub-second copy-on-write database branching, predictable query latency, and transparent usage economics directly on the landing page through interactive engineering sandboxes that convert visitors into console trials.
- Tone: Crisp, technical, restrained, telemetry-driven engineering prose with concrete millisecond, gigabyte, and compute-unit figures and zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static bundle runs cleanly from any nested path with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Define custom color tokens and font families (display: Space Grotesk, sans: Inter, mono: JetBrains Mono) inside tailwind.config.js.
  - Centralize all brand variables, branch fixtures, SQL workload definitions, CLI/SDK code templates, pricing unit rates, and FAQ copy in src/content.ts so swapping variables updates the entire application cleanly.
  - Implement a lightweight optional Web Audio API tactile click synthesizer in src/utils/sound.ts that stays muted until the visitor enables audio via the top-bar sound toggle and uses zero external audio files.
  - Provide a single-file deterministic client-side simulation engine in src/engine/dbSim.ts that powers shared branch state across the Hero Branch Tree, SQL Query Latency Sandbox, and Pricing Calculator.

## Variables
- [BRAND] — Platform brand name (default: "BranchBase"). Fictional developer database brand displayed in header, diagrams, and code snippets.
- [CLI_BIN] — CLI binary name (default: "bbctl"). Short lowercase CLI command used in quickstart pills and CI workflow examples.
- [ENGINE_NAME] — Database engine label (default: "Postgres 17"). SQL engine name shown in hero badge, sandbox, and architecture labels.
- [REGION_PRIMARY] — Default cloud region code (default: "us-east-va"). Region slug used in connection strings, status pills, and telemetry readouts.
- [HERO_TAGLINE] — Primary hero headline (default: "Branch your database like Git. Scale to zero in milliseconds."). Crisp two-sentence developer headline in the hero section.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/realtime-postgres-branching-db-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/realtime-postgres-branching-db-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/realtime-postgres-branching-db-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
