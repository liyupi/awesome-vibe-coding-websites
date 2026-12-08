# Cybersecurity Incident Postmortem Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 dark security-engineering & SRE incident postmortem presentation deck featuring keyboard/touch/grid navigation, collapsible presenter speaker notes, an interactive SVG Incident Blast-Radius & Timeline Replay Explorer slide, an interactive MTTD/MTTR Recovery Curve Simulator slide, a filterable Hardening Remediation Matrix slide, and landscape PDF Print export.

- Audience: CISOs, engineering VPs, board audit committees, enterprise security reviewers, and SRE incident commanders running blameless postmortem briefings.
- Goal: Communicate root cause, blast-radius containment, customer impact honesty, and concrete zero-trust remediation with unmistakable engineering rigor.
- Tone: Blameless, crisp, forensic, transparent, and calm—exact timestamps (`T+00m`), zero hand-waving, and disciplined visual hierarchy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Engineering organization (default: "Aegis Cloud Platform"). Invented cloud or SaaS platform publishing the review
- [INCIDENT_ID] — Incident reference code (default: "INC-4092 · SEV-1 Postmortem"). Timeless incident identifier (no calendar year)
- [COMMANDER] — Incident commander (default: "Elena Rostova, Staff SRE Lead"). Invented incident commander name and role
- [DURATION_HEADLINE] — Total impact duration (default: "47 Minutes · Zero Data Exfiltration"). Headline executive reassurance figure
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cybersecurity-incident-postmortem-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cybersecurity-incident-postmortem-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cybersecurity-incident-postmortem-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
