---
name: "Help Desk Ticketing App"
colors:
  inbox_surface_mist: "#F7F8FA"
  thread_paper_white: "#FFFFFF"
  operations_ink: "#111622"
  action_indigo: "#4338CA"
  internal_note_amber: "#FEF3C7"
  urgent_sla_crimson: "#DC2626"
  resolved_emerald: "#059669"
typography:
  app_header_ticket_subject_lines_and_analytics_headlines: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  conversation_messages_internal_notes_macros_and_customer_profiles: { family: "Inter", weights: [400, 500, 600] }
  ticket_ids_tkt_4082_sla_countdowns_response_times_and_mrr_figures: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport 4-column B2B inbox at 1440x900 (220px queues, 320px list, fluid thread, 290px customer context); clean mobile drill-down navigation (Queues -> List -> Thread -> Context drawer) at 390x844."
radius: "Crisp 8px-10px enterprise cards with 1px slate dividers."
---

# Help Desk Ticketing App — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Inbox Surface Mist** `#F7F8FA` — Left queue rail and customer context sidebar
- **Thread Paper White** `#FFFFFF` — Active ticket thread, composer, and analytics cards
- **Operations Ink** `#111622` — Primary ticket subjects, thread copy, and KPI figures
- **Action Indigo** `#4338CA` — Active queue highlight, Send Reply button, and macro tags
- **Internal Note Amber** `#FEF3C7` — Distinct warm tint for private internal agent notes (#B45309 text)
- **Urgent SLA Crimson** `#DC2626` — Breach-risk SLA countdown pills and Urgent priority dots
- **Resolved Emerald** `#059669` — Resolved status badges and CSAT target indicators

## Typography
- **App header, ticket subject lines, and analytics headlines** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Conversation messages, internal notes, macros, and customer profiles** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Ticket IDs (TKT-4082), SLA countdowns, response times, and MRR figures** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport 4-column B2B inbox at 1440x900 (220px queues, 320px list, fluid thread, 290px customer context); clean mobile drill-down navigation (Queues -> List -> Thread -> Context drawer) at 390x844.
- Radius: Crisp 8px-10px enterprise cards with 1px slate dividers.

## Motion
- Instant queue filter transitions, clear Public/Internal composer border tint shift, smooth toast confirmations, honoring prefers-reduced-motion.

## Imagery
Pure code-drawn SVG daily ticket volume & first-response analytics charts, SLA compliance bar, and crisp geometric initials/company marks.

## Tone
Crisp, calm under pressure, efficient, high-signal — modern engineering-grade support operations.

---
— Prompt by VibeFather · https://vibefather.ai/t/help-desk-ticketing-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
