---
name: "Kubernetes Pod Scheduling Simulator"
colors:
  swiss_paper_stone: "#F6F5F1"
  node_card_white: "#FFFFFF"
  operations_ink: "#12151A"
  running_pod_cobalt: "#1D4ED8"
  pending_alert_amber: "#B45309"
  cordoned_drain_vermilion: "#C83E2B"
typography:
  console_title_node_hostnames_scenario_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  scheduler_explanations_filter_labels_form_controls: { family: "Inter", weights: [400, 500, 600] }
  cpu_1500m_memory_4_gib_taint_strings_gpu_a100_noschedule_yaml_manifest: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 12-column Swiss workbench (top scenario bar + 8-col 2x2 Cluster Nodes Grid + 4-col Workload Composer & Pending Queue + bottom Event Stream / YAML split) fitting cleanly at 1440x900; tidy vertical stack at 390x844 mobile."
radius: "Architectural 4px–6px panels and crisp pod tile blocks with 1px `#E2E0D8` borders."
---

# Kubernetes Pod Scheduling Simulator — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Swiss Paper Stone** `#F6F5F1` — Clean daylight engineering console background
- **Node Card White** `#FFFFFF` — Cluster node housings, workload composer, and YAML drawer
- **Operations Ink** `#12151A` — Headings, resource capacities, and crisp Swiss hairlines
- **Running Pod Cobalt** `#1D4ED8` — Scheduled pods, CPU utilization bars, and primary Deploy CTA
- **Pending Alert Amber** `#B45309` — Unschedulable Pending queue pods and GPU node taint chips
- **Cordoned Drain Vermilion** `#C83E2B` — Cordoned/Drained nodes and insufficient-resource rejection badges

## Typography
- **Console title, node hostnames & scenario headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Scheduler explanations, filter labels & form controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **CPU (`1500m`), Memory (`4 GiB`), taint strings (`gpu=a100:NoSchedule`), YAML manifest** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 12-column Swiss workbench (top scenario bar + 8-col 2x2 Cluster Nodes Grid + 4-col Workload Composer & Pending Queue + bottom Event Stream / YAML split) fitting cleanly at 1440x900; tidy vertical stack at 390x844 mobile.
- Radius: Architectural 4px–6px panels and crisp pod tile blocks with 1px `#E2E0D8` borders.

## Motion
- Smooth stacked CPU/RAM bar fill transitions and crisp pod-placement arrival highlights
- Instant Pending-queue badge pulse with detailed Filter-reason breakdown when a workload fails placement

## Imagery
100% deterministic pure vector cluster node diagrams, stacked capacity bars, and formatted YAML (zero external images).

## Tone
Daylight Swiss operations engineering console — warm technical stone canvas, crisp 1px borders, tabular CPU/GiB meters, cobalt running pods, and amber/vermilion pending diagnostics.

---
— Prompt by VibeFather · https://vibefather.ai/t/kubernetes-pod-scheduling-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
