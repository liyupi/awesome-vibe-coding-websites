# Cloud FinOps Kubernetes Cost Dashboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A B2B Kubernetes FinOps and cloud spend optimization dashboard named [BRAND] monitoring `[CLUSTER_NAME]` for [ORG_NAME] ([ENV_REGION], baseline `[MONTHLY_BASE]/mo`). Lets platform engineers click namespaces inside an interactive Cost-vs-Waste SVG Treemap, tune Right-Sizing, Spot Mix, and Savings Commitment sliders live, and one-click apply concrete waste recommendations to watch projected annual savings and cluster efficiency update in real time.

- Audience: Platform engineers, SRE leads, VP Engineering, and Cloud FinOps analysts cutting Kubernetes idle compute waste.
- Goal: Turn opaque container billing into immediate, quantified dollar savings with zero cloud-credential setup required in the interactive demo.
- Tone: Swiss cloud-finance clarity — crisp tabular numerals, high-contrast savings vs waste visual semantics, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Pre-populate 6 realistic Kubernetes namespaces, 6 concrete waste-elimination actions, 30-day burn telemetry, and cluster right-sizing math in src/content.ts keyed off [BRAND], [CLUSTER_NAME], [ORG_NAME], [MONTHLY_BASE], and [ENV_REGION], persisting applied optimizations and slider presets in localStorage

## Variables
- [BRAND] — FinOps SaaS product name (default: "KubeLedger"). Invented FinOps platform brand
- [CLUSTER_NAME] — Active Kubernetes cluster ID (default: "prod-us-east-mesh-01"). Displayed in cluster switcher
- [ORG_NAME] — Organization name (default: "Vektor Systems"). Shown in left rail header
- [MONTHLY_BASE] — Current unoptimized monthly spend (default: "$98,400"). Baseline monthly cluster bill
- [ENV_REGION] — Cluster size summary pill (default: "Production · 62 Worker Nodes"). Shown in top header
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cloud-finops-kubernetes-cost-dashboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cloud-finops-kubernetes-cost-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cloud-finops-kubernetes-cost-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
