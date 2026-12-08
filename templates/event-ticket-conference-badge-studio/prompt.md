# Event Ticket Conference Badge Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile offline-first conference badge and lanyard ticket studio called [BRAND], pre-populated with a sharp attendee pass for [EVENT_NAME] ([ATTENDEE_NAME] · [ATTENDEE_ORG] · [EVENT_DATES]). Lets organizers switch role tiers (Keynote Speaker, VIP All-Access, Builder, Press), test 5 distinctive visual themes, flip between Front Badge and Back Schedule/Wi-Fi Pass, and export crisp 2x PNG files locally via HTML5 Canvas or print clean PDF badge sheets.

- Audience: Conference producers, community organizers, developer-relations leads, and design teams generating crisp branded event passes.
- Goal: Produce print-ready and shareable digital/physical conference badges in seconds offline with tactile physical craft and deterministic QR codes.
- Tone: Editorial print studio — crisp Swiss typography, physical lanyard presence, zero gimmicky clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so HTML5 Canvas text export uses local bundled fonts without tainting
  - Write a pure TypeScript deterministic QR-like 2D finder-pattern matrix and Code-128 style linear barcode generator in src/barcode.ts (zero external APIs) and a dedicated 2x high-DPI (900x1320) HTML5 Canvas exporter in src/canvasExporter.ts that faithfully draws Front or Back badge artwork including punched lanyard slot, tier color ribbon, typography, geometric emblem, QR matrix, and barcode
  - Store default attendee preset, 5 badge themes, 4 tier badges, and back-side venue schedule in src/content.ts keyed off [BRAND], [EVENT_NAME], [ATTENDEE_NAME], [ATTENDEE_ORG], and [EVENT_DATES], saving edits to localStorage

## Variables
- [BRAND] — Studio app name (default: "PassPress"). Invented badge creator studio name
- [EVENT_NAME] — Conference title on badge (default: "SIGNAL SUMMIT // SF"). Fictional summit name
- [ATTENDEE_NAME] — Default attendee name (default: "Amina Patel"). Fictional pass holder name
- [ATTENDEE_ORG] — Attendee company or studio (default: "Meridian Spatial"). Displayed below attendee name
- [EVENT_DATES] — Month/day & hall line (no year) (default: "OCT 14–16 · PIER 27"). Never include a calendar year
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/event-ticket-conference-badge-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/event-ticket-conference-badge-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/event-ticket-conference-badge-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
