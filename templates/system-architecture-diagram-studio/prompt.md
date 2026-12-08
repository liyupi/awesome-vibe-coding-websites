# System Architecture Diagram Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG, vector SVG, and Mermaid system-architecture diagram studio ([BRAND], default '[DEFAULT_ARCH]', '[EXPORT_BADGE]', '[SLA_FOOTER]'). Auto-layouts clean orthogonal 4-tier SaaS architecture cards (Client/Edge → API/Gateway → Async Workers/Queue → Primary DB & Cache) with editable labels, stack tags, latency pills, and 4 Swiss/Blueprint/Obsidian themes.

- Audience: Staff engineers writing RFCs, startup CTOs building technical pitch slides, open-source maintainers illustrating READMEs, and DevRel speakers.
- Goal: Generate crisp, perfectly aligned engineering architecture graphics in 30 seconds with zero manual arrow dragging and guaranteed offline 2x PNG + SVG + Mermaid export.
- Tone: Swiss engineering blueprint clarity — orthogonal line precision, monospace protocol labels, distraction-free proofing surface, and instant downloads.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a shared deterministic orthogonal SVG diagram renderer (`src/lib/archRenderer.ts`) that automatically lays out 4 architectural columns (Edge/Client, Compute/API, Async/Streaming, Data/Storage), cleanly routes orthogonal SVG connectors with arrowhead markers and protocol pills (`HTTPS`, `gRPC`, `TLS`, `SQL`, `Pub/Sub`), and exports both standalone `.svg`, offscreen 2x HTML5 Canvas `.png`, and valid `flowchart LR` Mermaid syntax.
  - Persist custom saved diagrams in localStorage and never use proprietary cloud vendor trademark logos.

## Variables
- [BRAND] — Architecture diagram studio name (default: "TierDraft"). Invented Swiss engineering diagram tool
- [BRAND_SLUG] — Lowercase domain handle (default: "tierdraft"). Used in exported PNG/SVG filename
- [DEFAULT_ARCH] — Default starter diagram title (default: "Modern Multi-Region Edge SaaS Stack"). Editable diagram title
- [EXPORT_BADGE] — Export formats capability pill (default: "2x Retina PNG · Crisp SVG · Mermaid"). Top bar capability tag
- [SLA_FOOTER] — Default diagram telemetry footer (default: "P99 38ms Global · Zero-Downtime Failover"). Editable bottom banner telemetry
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/system-architecture-diagram-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/system-architecture-diagram-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/system-architecture-diagram-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
