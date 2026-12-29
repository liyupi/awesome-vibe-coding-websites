# Dental Clinic Appointment Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first dental and orthodontics clinic booking, tooth-chart triage, and oral care timeline mini-program for [BRAND] in [CLINIC_BRANCH]. On mobile viewports (<=640px) the app runs edge-to-edge as a native mini-program with zero horizontal overflow; on desktop (>640px) it presents a bright frosted architectural framed mobile viewport paired with an interactive quick-scenario control panel.

- Audience: Dental patients, clear-aligner wearers, families managing checkups, and modern dental clinic operators seeking low-anxiety mobile scheduling, visual symptom triage, and contactless check-in.
- Goal: Let patients tap teeth on an interactive SVG dental arch to log symptoms, choose a care package and specialist time slot, track daily clear-aligner wear hours and streaks, and check in with a contactless SVG QR card persisted in localStorage.
- Tone: Calm, airy, clinical yet reassuring, uncluttered, and daylight-luminous—like a serene ceramic architectural clinic turned into a pocket care companion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset resolves via relative paths with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Centralize all clinic copy, branch details, tooth-chart metadata, symptom tags, treatment packages, dentists, time slots, aligner milestones, and family profiles in src/content.ts so variable swaps update every view cleanly.
  - Persist selected teeth symptoms, confirmed appointments, aligner wear timer and logged hours, check-in status, and family profiles in localStorage under a namespace derived from [BRAND], with a one-click reset inside the desktop showcase panel.
  - Apply subtle frosted-glass translucency (backdrop-blur-md) with solid WCAG AA text contrast and full prefers-reduced-motion support that pauses continuous canvas motion gracefully.

## Variables
- [BRAND] — Dental clinic brand name (default: "ClearSmile Dental"). Fictional dental or orthodontics studio name.
- [CLINIC_BRANCH] — Clinic district & city (default: "Bayview Suite, Seattle"). Fictional clinic neighborhood and city shown in the top header.
- [SIGNATURE_CARE] — Flagship orthodontic or care service (default: "ClearAlign 3D Scan"). Featured treatment package highlighted in the booking list.
- [PASS_LABEL] — Digital check-in pass name (default: "CarePlus Smile Pass"). Title printed on the contactless digital clinic check-in card.
- [ROOM_CAPACITY] — Active treatment suites (default: "5 Clinical Suites"). Clinic suite capacity indicator shown in live availability headers.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dental-clinic-appointment-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dental-clinic-appointment-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dental-clinic-appointment-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
