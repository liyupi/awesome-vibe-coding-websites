---
name: "Customer Onboarding Checklist Portal"
colors:
  portal_canvas: "#F7F8FA"
  card_pure: "#FFFFFF"
  ink_slate: "#0F172A"
  muted_slate: "#64748B"
  trust_cobalt: "#2563EB"
  done_emerald: "#059669"
  risk_amber: "#D97706"
typography:
  headings_checklist_tasks_instructions_modals: { family: "Inter", weights: [400, 500, 600, 700] }
  completion_phase_indices_01_04_relative_deadlines_csv_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Balanced max-w-6xl two-column executive portal (8-col Phased Mutual Action Plan left + 4-col Readiness Ring, Lead Contact, Resource Vault & Activity Rail right), stacking cleanly on 390x844 mobile."
radius: "8px on buttons/pills, 12px on phase containers and preview modals."
---

# Customer Onboarding Checklist Portal — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **portal-canvas** `#F7F8FA` — Calm light neutral backdrop
- **card-pure** `#FFFFFF` — Elevated phase cards, task rows & resource modals
- **ink-slate** `#0F172A` — Primary headings, task titles & completion % numerals
- **muted-slate** `#64748B` — Secondary descriptions, owner badges & due labels
- **trust-cobalt** `#2563EB` — Primary active phase accents & interactive CTA buttons
- **done-emerald** `#059669` — Completed milestones & SVG Go-Live progress ring
- **risk-amber** `#D97706` — Blocked / Needs Attention escalation pill

## Typography
- **Headings, checklist tasks, instructions & modals** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Completion %, phase indices (01/04), relative deadlines & CSV specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Balanced max-w-6xl two-column executive portal (8-col Phased Mutual Action Plan left + 4-col Readiness Ring, Lead Contact, Resource Vault & Activity Rail right), stacking cleanly on 390x844 mobile.
- Radius: 8px on buttons/pills, 12px on phase containers and preview modals.

## Motion
- Smooth SVG circular progress ring animation whenever any onboarding milestone is checked off
- Crisp accordion expansion for task instructions and CSM internal note badges

## Imagery
Pure code-drawn executive UI: animated SVG Go-Live Readiness donut gauge, co-branded geometric logomarks ([VENDOR_BRAND] x [CLIENT_NAME]), monogram contact avatars, and crisp resource preview sheets. Zero external images.

## Tone
Composed, executive, reassuring, and structured—clean white surfaces, calm emerald completion states, and crystal-clear accountability.

---
— Prompt by VibeFather · https://vibefather.ai/t/customer-onboarding-checklist-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
