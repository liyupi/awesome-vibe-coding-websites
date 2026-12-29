# Sports Physio Recovery Book Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first athletic physiotherapy, sports massage, and cold-plunge recovery booking mini-program at [CLINIC_SUITE], led by [LEAD_CLINICIAN], with [SESSION_RATE] standard 60-minute sessions and live [CRYO_TEMP] contrast suites. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted architectural mobile viewport showcase beside a synchronized clinical intake overview rail. Core workflows include an interactive front/back SVG body-zone tension map selector with soreness sliders, targeted therapy cards (Deep Tissue / Mobility / Cryo) dynamically matched to selected zones, licensed therapist credentials with relative booking slots, and multi-session recovery pack checkout generating a digital check-in pass — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Runners, lifters, and recreational athletes booking targeted sports recovery, physiotherapy studios modernizing mobile intake, and clinical minimal UI builders.
- Goal: Let athletes pinpoint exact muscle tension zones on an interactive anatomical SVG map, pick a matched Deep Tissue, Mobility, or Cryo session with a credentialed therapist, and check out with a recovery pack pass in under a minute.
- Tone: Clinical frosted daylight, Swiss-minimal athletic precision, calm high-trust medical clarity with sharp diagnostic visual anchors.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [CLINIC_SUITE], [LEAD_CLINICIAN], [SESSION_RATE], [CRYO_TEMP]), 8 interactive front/back anatomical body zones with SVG hotspot coordinates, 5 targeted recovery protocols (Deep Tissue, Mobility, Cryo Cold Plunge, Decompression, Dual Recovery), 4 fictional licensed sports therapists with credentials and relative availability slots, and 3 recovery session pack tiers in src/content.ts.
  - Persist selected body-map tension zones and soreness scores (1-10), active view side (front/back), selected therapy protocol, optional cold-plunge add-on, chosen therapist and relative arrival slot, selected session pack tier, and confirmed clinical intake pass in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/bodymap, #/therapies, #/team, #/packs), defaulting cleanly to #/bodymap when opened with no hash.

## Variables
- [BRAND] — Sports physio recovery clinic name (default: "Kinetix Lab"). Fictional athletic physiotherapy and recovery studio brand shown in header and intake pass.
- [CLINIC_SUITE] — Clinic location & floor suite (default: "Northgate Performance · 4F"). Short fictional clinic wing label displayed in the top bar and digital intake pass.
- [LEAD_CLINICIAN] — Clinical lead physiotherapist (default: "Dr. Maya Chen, DPT"). Fictional lead sports physiotherapist featured on the team tab and desktop intake rail.
- [SESSION_RATE] — Standard 60-minute therapy price (default: "$110"). Base single-session price displayed on Deep Tissue cards and pack savings calculator.
- [CRYO_TEMP] — Cold-plunge suite telemetry tag (default: "3°C Plunge"). Live cold-plunge temperature badge shown in the top header and cryo therapy card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sports-physio-recovery-book-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/sports-physio-recovery-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/sports-physio-recovery-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
