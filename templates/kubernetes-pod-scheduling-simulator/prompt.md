# Kubernetes Pod Scheduling Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss Kubernetes pod scheduling simulator ([BRAND], cluster '[CLUSTER_NAME]', namespace '[DEFAULT_NAMESPACE]'). Implements deterministic Filter + Score bin-packing placement across 4 heterogeneous nodes with live CPU/RAM meters, taints/tolerations, anti-affinity, Cordon/Drain failover, scheduler event stream, and copyable Deployment YAML.

- Audience: Site reliability engineers, platform architects, DevOps leads, and backend developers mastering container orchestration scheduling rules.
- Goal: Make invisible cluster scheduling failures (untolerated taints, resource fragmentation, anti-affinity deadlocks, node drain cascades) immediately visual and interactive.
- Tone: Daylight Swiss operations engineering console — warm technical stone canvas, crisp 1px borders, tabular CPU/GiB meters, cobalt running pods, and amber/vermilion pending diagnostics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a real deterministic scheduler engine (`src/lib/schedulerEngine.ts`) executing Filter phase (Unschedulable/Cordoned check, Taints vs Tolerations check, NodeSelector match, Pod Anti-Affinity zone check, Allocatable CPU/RAM fit) and Score phase (LeastAllocated vs MostAllocated bin-packing toggle), emitting crisp per-node rejection logs for any Pending pod.
  - Generate live valid Kubernetes Deployment YAML synchronized to the user's workload composer with one-click Copy confirmation.

## Variables
- [BRAND] — Cluster scheduling simulator name (default: "KubePack"). Invented DevOps simulator workbench
- [CLUSTER_NAME] — Synthetic cluster context label (default: "prod-us-west-core"). Displayed in top console context pill
- [DEFAULT_NAMESPACE] — Default workload namespace (default: "inference-api"). Used in pods and generated YAML
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kubernetes-pod-scheduling-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kubernetes-pod-scheduling-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kubernetes-pod-scheduling-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
