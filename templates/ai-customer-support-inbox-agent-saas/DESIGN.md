---
name: "AI Customer Support Inbox Agent SaaS"
rounded: "full"
colors:
  warm_linen: "#FAF7F2"
  oatmeal_tray: "#F2ECE2"
  vellum_white: "#FFFFFF"
  espresso_ink: "#1C1917"
  warm_stone: "#57534E"
  terracotta_coral: "#C84B31"
  botanical_sage: "#1B5E4B"
  ochre_guardrail: "#B4691E"
  sandstone_rule: "#E5DDD2"
typography:
  editorial_display_headings: { family: "Fraunces", weights: [500, 600, 700] }
  ui_controls_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  ticket_ids_lookup_logs_roi_metrics: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Generous calm-workspace cadence: 1280px max container with 24px desktop horizontal padding (16px mobile), 88px vertical rhythm between editorial sections, 20px–28px interior card padding, and comfortable 1.6 line-height on customer and agent dialogue."
radius: "Soft humanist tactile corners: 18px on the interactive hero inbox shell and calculator panels, 12px on inner cards and ticket items, 999px pill radius on status badges, tone switches, and primary buttons."
---

# AI Customer Support Inbox Agent SaaS — Design System

## Overview
A high-conversion warm humanist SaaS landing page for [BRAND], an autonomous customer support inbox and instant knowledge-base resolution agent headquartered in [CITY]. The hero showcases an interactive multi-ticket inbox simulator where visitors click 3 realistic customer issues to observe live order lookups, verified policy citations, empathetic draft generation, and human-in-the-loop escalation, paired with a live monthly support savings calculator and routing guardrail studio.

- Audience: Heads of Customer Experience, support operations managers, and growing e-commerce or SaaS founders seeking fast, empathetic AI ticket resolution without sacrificing brand voice or refund safety.
- Tone: Warm, articulate, grounded, and reassuring—like a calm editorial workspace built around human empathy and verifiable software precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen** `#FAF7F2` — Primary warm daylight editorial background across the page.
- **Oatmeal Tray** `#F2ECE2` — Inbox sidebar rail, tool-lookup trace well, and secondary tinted surface.
- **Vellum White** `#FFFFFF` — Primary elevated cards, active ticket conversation pane, and pricing tiers.
- **Espresso Ink** `#1C1917` — Primary editorial serif headlines, body copy, and high-contrast values.
- **Warm Stone** `#57534E` — Secondary copy, ticket metadata, and subtle technical labels.
- **Terracotta Coral** `#C84B31` — Primary warm humanist accent for CTA buttons, active ticket highlights, and human escalation badges.
- **Botanical Sage** `#1B5E4B` — Secondary strong color for verified tool lookups, policy citations, resolved pills, and savings charts.
- **Ochre Guardrail** `#B4691E` — Refund-limit guardrail indicator, policy rule toggle accent, and review warning chips.
- **Sandstone Rule** `#E5DDD2` — Crisp 1px structural borders separating inbox panes, cards, and editorial bands.

## Typography
- **Editorial Display Headings** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Body Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Ticket IDs, Lookup Logs & ROI Metrics** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous calm-workspace cadence: 1280px max container with 24px desktop horizontal padding (16px mobile), 88px vertical rhythm between editorial sections, 20px–28px interior card padding, and comfortable 1.6 line-height on customer and agent dialogue.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp interactive product interface and bespoke inline SVG visualizations: the working multi-pane AI support inbox simulator with clickable citations and tool traces, custom SVG geometric customer initials/status badges, live SVG cost-comparison chart, and an interactive SVG routing pipeline diagram. Zero external images or stock photos.

## Shapes
- Border radius: Soft humanist tactile corners: 18px on the interactive hero inbox shell and calculator panels, 12px on inner cards and ticket items, 999px pill radius on status badges, tone switches, and primary buttons. (token: `full`)

## Components
- Warm Minimal Top Navigation Bar (Centered 1280px flex container with generous whitespace and clear active link affordances.)
- Hero Header & Interactive 3-Ticket AI Support Inbox Simulator (Centered `max-w-3xl` editorial header above a 12-column bordered inbox shell (3 cols queue / 5 cols conversation & draft / 4 cols verified tool lookups & citations); cleanly stacks into vertical tabbed/stacked panes on mobile 390px with strictly 0px horizontal overflow.)
- Three-Pillar Grounded Resolution Architecture (3-column bordered vellum card grid (`grid-cols-1 md:grid-cols-3 gap-6`) with warm index numbers and crisp Botanical Sage & Terracotta iconography.)
- Interactive Monthly Support Savings & ROI Calculator (Split 5/7 warm vellum card (`bg-white border border-[#E5DDD2] rounded-2xl p-6 lg:p-8`) with full mobile stacking.)
- Interactive Guardrail & Triage Routing Sandbox (Split 5/7 bordered oatmeal-and-vellum panel (`grid-cols-1 lg:grid-cols-12 gap-6`).)
- Transparent Resolution Pricing & Team Voices (3-column pricing grid above a 3-column editorial testimonial strip separated by `#E5DDD2` hairlines.)

## Do's and Don'ts
- Don't: Never mention or imitate any real customer support, helpdesk, CRM, e-commerce, or payment brand names or logos; all connected tools, merchants, and team names must be 100% fictional.
- Don't: Never display any calendar year, copyright year, or calendar date anywhere in ticket threads, logs, pricing, or footer; use relative durations such as Just now, 2m ago, or 14s resolved.
- Don't: Never replace the interactive 3-ticket inbox simulator or ROI calculator with static fake screenshots; visitors must be able to click all 3 tickets, inspect tool traces and citations, toggle tone, and scrub savings sliders live.
- Don't: Never fetch external fonts, CDNs, images, or backend APIs; all logic, ticket replays, and modal confirmations must run 100% client-side.
- Don't: Never ship source maps (build.sourcemap must be false) or copy src/ into dist/; keep dist/ under 20 MB and use Vite base: './'.
- Don't: Never allow horizontal overflow at 1440x900 desktop or 390x844 mobile.
- Don't: Never hide sections behind opacity: 0 or clip-path awaiting IntersectionObserver; keep content visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather inside site copy except the optional [CREDIT] link in the footer, and never mention any competitor product names.

## Motion
- Sequential 220ms step-reveal of the 3 verified tool-lookup cards whenever a visitor clicks a different customer ticket (or instant state under prefers-reduced-motion).
- Smooth 180ms cross-fade when switching agent reply tone between Warm Humanist and Concise Pro.
- Live 200ms SVG bar height/width animation and tabular-nums counter transition inside the Monthly Support Savings calculator.
- Crisp 180ms SVG path color/pulse update in the Guardrail Routing diagram whenever a policy rule is toggled.

## Imagery
100% crisp interactive product interface and bespoke inline SVG visualizations: the working multi-pane AI support inbox simulator with clickable citations and tool traces, custom SVG geometric customer initials/status badges, live SVG cost-comparison chart, and an interactive SVG routing pipeline diagram. Zero external images or stock photos.

## Tone
Warm, articulate, grounded, and reassuring—like a calm editorial workspace built around human empathy and verifiable software precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-customer-support-inbox-agent-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
