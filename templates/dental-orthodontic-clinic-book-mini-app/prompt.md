# Dental & Aligner Clinic Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a calm, ultra-clean responsive dental clinic appointment booking and clear-aligner care-plan mini-app for [BRAND] in [CITY]. The app opens directly into a rich, pre-populated patient Care Hub featuring an interactive anatomical SVG dental arch focus selector, specialist dentist schedule grid, live daily clear-aligner wear-hour progress ring with tray-change tracker, and a transparent treatment fee estimator—all persisting smoothly in localStorage with zero backend dependencies.

- Audience: Existing clear-aligner orthodontic patients tracking daily wear habits and prospective dental patients comparing transparent fees and booking specialist chair visits from mobile or desktop.
- Goal: Reduce dental booking friction and clinical anxiety by pairing serene warm-paper frosted-glass aesthetics with immediate interactive tools: visual dental-arch treatment selection, two-tap specialist slot booking, live aligner compliance tracking, and honest upfront cost estimation.
- Tone: Calm, reassuring, clinically precise, transparent, and tactile—like a Scandinavian architectural wellness clinic rather than a sterile hospital portal.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle serves cleanly from any subdirectory without source maps.
  - Configure Tailwind CSS 3.4 with custom font families (serif: Fraunces, sans: Plus Jakarta Sans, mono: JetBrains Mono) and custom color tokens matching the Design section.
  - Import @fontsource/fraunces (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so all fonts are 100% self-hosted.
  - Keep every variable-dependent string, treatment definition, specialist bio, aligner stage note, default appointment, and pricing tier inside a single src/content.ts file so swapping variables updates the entire app cleanly.
  - Use hash-based client routing (#/, #/book, #/aligner, #/fees) with window.location.hash synchronization so direct links and browser back/forward navigation work identically on static hosting.
  - Persist all interactive state (selected dental arch focus, booked/cancelled appointments, active wear timer and elapsed daily seconds, meal-pause countdown, current tray number, daily hygiene checklist, and saved fee estimates) under a single versioned localStorage key derived from the brand slug, with safe JSON parsing and a subtle Reset Demo Data option inside the clinic info drawer.

## Variables
- [BRAND] — Clinic Name (default: "Lumina Dental Care"). Fictional dental and orthodontic clinic name shown in navigation, page title, and booking receipts.
- [TAGLINE] — Clinic Subline (default: "Calm restorative dentistry & clear aligner care"). Short reassuring descriptor shown in the clinic rail and confirmation summary.
- [CITY] — Clinic City (default: "Seattle, WA"). City displayed alongside clinic hours and suite directions.
- [CLINIC_ADDRESS] — Studio Street Address (default: "742 Mercer Ave, Suite 300"). Fictional studio street address shown in appointment confirmation cards.
- [SUPPORT_EMAIL] — Care Concierge Email (default: "hello@luminadental.example"). Fictional clinic contact email displayed on booking confirmation details.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dental-aligner-clinic-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dental-orthodontic-clinic-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dental-orthodontic-clinic-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
