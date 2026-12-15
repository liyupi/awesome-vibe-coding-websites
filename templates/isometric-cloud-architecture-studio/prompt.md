# Isometric Cloud Architecture Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, publication-ready 2.5D Isometric Cloud & Microservices Architecture Studio for [BRAND] preloaded with '[BLUEPRINT_NAME]' ([TRAFFIC_TARGET], [CURRENCY]). Styled like a Stripe/Vercel-era architectural technical monograph in warm drafting ivory (`#F6F7FA`) with crisp 30° extruded isometric planes, architectural ink (`#0F172A`), primary traffic cobalt (`#2563EB`), healthy emerald (`#059669`), AI GPU amber (`#D97706`), and outage blast-radius crimson (`#DC2626`) — PLUS an instant Obsidian Dark Blueprint theme toggle! Features: (1) True 30° Isometric SVG Projection Engine with proper Z-depth painter's sorting, translucent extruded VPC / Region / Availability-Zone base pads, 18 bespoke vendor-neutral 2.5D extruded service blocks (Edge CDN, API Gateway, L7 Load Balancer, Kubernetes Cluster, AI GPU Inference Pool, Serverless Edge Worker, Primary Relational DB, Read Replica, In-Memory Cache, Event Stream Bus, Object Storage, Vector Database, Secrets Vault, Metrics/Tracing Stack, CI/CD Runner, Queue Worker, WAF Firewall, DNS Router) supporting click-to-add, grid-snap drag repositioning, edge wiring between nodes, label/replica/spec editing, and 50-step Undo/Redo; (2) Live Animated Traffic Flow & Latency Engine animating glowing request packets along orthogonal isometric pipes at rates proportional to the global **Peak QPS Traffic Slider (`1K–100K req/s`)**, showing per-link protocol badges (`gRPC`, `HTTPS`, `SQL`, `Stream`); (3) **Interactive Chaos & Failover Blast-Radius Simulator** — toggle Chaos Mode and click ANY node to toggle it `FAILED`; a real BFS graph dependency analyzer immediately highlights affected downstream services in crimson (`Degraded / Outage`) or emerald (`Failover Rerouted` when a redundant replica/region exists!), reporting Live Availability %, Surviving QPS %, and Affected Blast Radius!; (4) **Live Monthly Cloud Infrastructure BOM Estimator** summing realistic vendor-neutral compute, GPU, database, cache, and egress costs per node and total $/mo dynamically as you scale replicas or QPS; (5) 5 Production Reference Blueprints; and (6) True Offline Exports (crisp standalone Isometric `.svg`, 2x High-DPI Presentation `.png` with title & cost legend, starter vendor-neutral **Terraform HCL `.tf` scaffold**, and JSON diagram save/load).

- Audience: Staff/principal software engineers, cloud solution architects, startup CTOs, technical writers, and DevTools marketing teams.
- Goal: Turn technical architecture docs and investor pitch slides into jaw-dropping interactive 2.5D isometric diagrams with real resilience simulation and BOM economics.
- Tone: Swiss architectural technical drawing: crisp 30° isometric geometry, luminous clarity, authentic systems engineering rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (isoProjection.ts clean 30° iso-to-screen & inverse screen-to-iso grid math + depth sort comparator, cloudCatalog.ts 18 vendor-neutral extruded block definitions with height, top/left/right shade colors, unit hourly/monthly cost & QPS capacity, chaosEngine.ts BFS reachability & failover propagation analyzer detecting single-point-of-failure vs redundant failover paths, bomCost.ts computing per-node & total monthly cloud spend + p99 latency estimate, terraformGen.ts emitting clean structured Terraform HCL resources & modules), src/presets/ (blueprints.ts with 5 richly composed multi-zone production architectures), src/store/ (isoStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, BlockCatalogRail.tsx, IsometricCanvas.tsx, InspectorChaosPanel.tsx, TerraformDrawer.tsx), and src/exporters/ (exportIso.ts).
  - In IsometricCanvas.tsx, render crisp 2.5D extruded isometric prisms with clean top/left/right faceted lighting, subtle drop shadows on the VPC zone pads, orthographic snap-drag repositioning, right-angled isometric connector pipes with smooth animated traffic packets (`requestAnimationFrame` or SVG motion respecting prefers-reduced-motion), and bold floating outage/failover badges in Chaos Mode.
  - Keep node labels crystal-clear and collision-free on all 5 blueprints at 1440×900 initial load so the diagram immediately looks like a flagship technical illustration.
  - Implement true offline exports: standalone publication-quality Isometric `.svg`, 2x `.png` render, starter Terraform HCL `.tf`, JSON save/load, and `@media print` Architecture RFC Sheet.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 blueprints, Light/Dark mode, Chaos Failover clicking, QPS scaling, Terraform drawer, and SVG/PNG exports with zero console errors.

## Variables
- [BRAND] — Diagram studio name (default: "IsoCloud"). Invented cloud architecture tool name
- [BLUEPRINT_NAME] — Default reference architecture (default: "Multi-Region AI Inference"). Initial loaded cloud diagram title
- [TRAFFIC_TARGET] — Target traffic label (default: "12,500 req/s"). Peak traffic throughput display
- [CURRENCY] — Cloud BOM currency (default: "USD"). Currency code for monthly cloud cost estimate
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/isometric-cloud-architecture-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/isometric-cloud-architecture-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/isometric-cloud-architecture-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
