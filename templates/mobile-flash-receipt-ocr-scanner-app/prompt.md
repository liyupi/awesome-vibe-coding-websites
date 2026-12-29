# Mobile Flash Receipt OCR Scanner App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first flash receipt OCR capture simulator, auto-categorized business expense ledger, interactive cycle budget donut, and one-tap reimbursement batch app for [BRAND] ([WORKSPACE]). Renders as an edge-to-edge native mobile shell at 640px and below, and inside an unbranded Swiss architectural mobile showcase frame with synced live OCR telemetry on desktop.

- Audience: Consultants, startup founders, remote field staff, freelancers, and product designers building clean mobile fintech and expense tools.
- Goal: Let users simulate instant flash receipt scanning with optical bounding-box field extraction, verify itemized tax and category tags, track cycle spend in an interactive SVG donut chart, and submit a reimbursement batch persisted to localStorage.
- Tone: Swiss calm-workspace clarity — crisp paper-and-ink hierarchy, tabular numeric rigor, optical scanner precision, and zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize brand variables, sample scan receipts, initial categorized ledger entries, category policies, and cost-center defaults in src/content.ts.
  - Implement a lightweight Web Audio synthesizer in src/utils/audio.ts (lazy AudioContext unlocked on first interaction: crisp optical camera shutter click for flash scan, subtle tactile tap for category tags, clean dual-tone verification chime on batch submission, plus a visible mute/unmute toggle).
  - Persist saved receipts, active batch selections, submitted batch history, and mute preference in localStorage under a brand-namespaced key.

## Variables
- [BRAND] — App brand name (default: "TallySnap"). Fictional mobile receipt scanner and expense app name.
- [WORKSPACE] — Workspace subtitle (default: "Field Ops Ledger"). Short workspace or team ledger title shown in the app header.
- [MEMBER_NAME] — Account holder name (default: "Claire Novak"). Fictional team member name attached to submitted expense batches.
- [CYCLE_CAP] — Cycle budget cap (default: "$2,400"). Target spending cap shown in the interactive budget donut chart.
- [COST_CENTER] — Default cost center code (default: "CC-408 Product Travel"). Fictional accounting cost center tag attached to reimbursement batches.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-flash-receipt-ocr-scanner-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-flash-receipt-ocr-scanner-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-flash-receipt-ocr-scanner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
