# Veterinary Telehealth Triage Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first veterinary clinic appointment booking, pet symptom urgency triage checklist, and 24/7 vet video-consult mini-app serving [SERVICE_AREA] with emergency routing to [ER_CLINIC], on-duty care led by [LEAD_VET], and transparent [CONSULT_FEE] telehealth sessions. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Key workflows include an interactive symptom urgency triage engine, a multi-pet weight and medication dosing calculator card, a nearest 24/7 emergency vet distance badge with vector clinic map and appointment booking, and an instant 24/7 vet video-consult queue room — all backed by localStorage with zero external network calls.

- Audience: Dog and cat owners checking sudden pet symptoms at home, independent veterinary clinics offering after-hours tele-triage, and digital pet-health product teams.
- Goal: Help pet owners rapidly evaluate symptom urgency, verify safe weight-based routine care dosing, see distance to the nearest open 24/7 emergency vet, join a live video-consult queue, or book a clinic slot in under a minute.
- Tone: Warm, calm, clinically grounded, empathetic, and immediately scannable without alarming clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables, multi-pet profiles (with weight kg, species, breed, age-stage label, allergy tags, and weight-scaled wellness dosing formulas), categorized symptom checklist rules with urgency weights, on-duty vets, nearby clinics with vector map coordinates, and quick-reply care responses in src/content.ts.
  - Persist active pet selection, adjusted pet weights, checked symptoms, daily medication dose check-offs, active video queue status, consult chat messages, and booked clinic appointments in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/triage, #/pets, #/consult, #/clinics), defaulting smoothly to #/triage when opened with no hash.

## Variables
- [BRAND] — Veterinary telehealth brand name (default: "VetKind Care"). Fictional veterinary clinic and tele-triage brand displayed in header and care summaries.
- [SERVICE_AREA] — Local service neighborhood (default: "Brookside & Cedar Park"). Fictional community area shown on the top bar and clinic distance map.
- [ER_CLINIC] — Nearest 24/7 emergency vet name (default: "Brookside 24/7 Vet ER"). Fictional emergency animal hospital displayed in the distance badge and map.
- [LEAD_VET] — On-duty lead veterinarian (default: "Dr. Maya Patel, DVM"). Fictional licensed vet displayed in the 24/7 video consult lobby and chat.
- [CONSULT_FEE] — Tele-triage consult price label (default: "$29 Video Triage"). Short transparent pricing tag shown on the consult queue card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/veterinary-telehealth-triage-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/veterinary-telehealth-triage-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/veterinary-telehealth-triage-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
