---
name: "Veterinary Telehealth Triage Mini-App"
rounded: "full"
colors:
  frosted_sage_daylight: "#F1F5F2"
  porcelain_glass_card: "#FFFFFF"
  warm_oat_sand: "#F5ECE0"
  deep_spruce_ink: "#152B28"
  soft_cedar_slate: "#556A65"
  care_teal_emerald: "#0F7A68"
  triage_amber: "#D97706"
  urgent_coral_rose: "#D64545"
typography:
  view_titles_pet_names_and_urgency_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  checklist_symptoms_care_instructions_and_chat_bubbles: { family: "Inter", weights: [400, 500, 600] }
  pet_weight_kg_lb_medication_dosages_queue_eta_and_clinic_km_distance: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Calm, breathable 4px mobile spacing inside the 390px viewport: 16px screen horizontal gutters, 12px vertical card rhythm, 14px card internal padding, and >=44px tap targets on every symptom checkbox, pet switcher pill, weight stepper, and bottom tab item. On desktop (>640px), generous 40px viewport padding centering a 410px architectural rail and 390px framed mobile shell separated by 52px."
radius: "20px on primary frosted triage cards and dosing cards, 14px on symptom toggles and clinic rows, 9999px on pet switcher chips, urgency badges, and emergency distance pills, 24px top corners on booking/care sheets, and 36px clean outer radius on the desktop showcase shell."
---

# Veterinary Telehealth Triage Mini-App — Design System

## Overview
Build [BRAND], a mobile-first veterinary clinic appointment booking, pet symptom urgency triage checklist, and 24/7 vet video-consult mini-app serving [SERVICE_AREA] with emergency routing to [ER_CLINIC], on-duty care led by [LEAD_VET], and transparent [CONSULT_FEE] telehealth sessions. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Key workflows include an interactive symptom urgency triage engine, a multi-pet weight and medication dosing calculator card, a nearest 24/7 emergency vet distance badge with vector clinic map and appointment booking, and an instant 24/7 vet video-consult queue room — all backed by localStorage with zero external network calls.

- Audience: Dog and cat owners checking sudden pet symptoms at home, independent veterinary clinics offering after-hours tele-triage, and digital pet-health product teams.
- Tone: Warm, calm, clinically grounded, empathetic, and immediately scannable without alarming clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Sage Daylight** `#F1F5F2` — Primary calming frosted daylight background for the mobile canvas and desktop stage
- **Porcelain Glass Card** `#FFFFFF` — Elevated translucent frosted cards, symptom chips, and sheets (86-96% opacity with subtle blur)
- **Warm Oat Sand** `#F5ECE0` — Warm humanist surface highlight for pet profile medallions, comfort tips, and active care cards
- **Deep Spruce Ink** `#152B28` — Primary headings, medication dosage figures, vet names, and high-contrast copy
- **Soft Cedar Slate** `#556A65` — Secondary guidance notes, clinic distances, pet breed labels, and inactive tabs
- **Care Teal Emerald** `#0F7A68` — Primary trustworthy clinical CTA, online vet indicator, safe routine tier, and confirmed slots
- **Triage Amber** `#D97706` — Moderate same-day video consult urgency tier and dose reminder accents
- **Urgent Coral Rose** `#D64545` — Immediate ER red-flag triage banner, emergency distance pin, and high-priority symptom indicator

## Typography
- **View titles, pet names, and urgency headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Checklist symptoms, care instructions, and chat bubbles** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Pet weight kg/lb, medication dosages, queue ETA, and clinic km distance** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Calm, breathable 4px mobile spacing inside the 390px viewport: 16px screen horizontal gutters, 12px vertical card rhythm, 14px card internal padding, and >=44px tap targets on every symptom checkbox, pet switcher pill, weight stepper, and bottom tab item. On desktop (>640px), generous 40px viewport padding centering a 410px architectural rail and 390px framed mobile shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn warm minimalist SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke paw-heart-cross geometric SVG emblem for [BRAND], charming original warm-vector pet profile medallions (a Golden Retriever and a Shorthair Cat), a serene geometric veterinarian portrait medallion for [LEAD_VET], a layered SVG neighborhood emergency-clinic route map, and a subtle animated audio-waveform studio graphic inside the simulated video room.

## Shapes
- Border radius: 20px on primary frosted triage cards and dosing cards, 14px on symptom toggles and clinic rows, 9999px on pet switcher chips, urgency badges, and emergency distance pills, 24px top corners on booking/care sheets, and 36px clean outer radius on the desktop showcase shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Architectural Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted header, independently scrollable main view, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 cleanly fitting inside 1440x900.)
- Sticky Clinic Top Bar & Nearest Emergency Vet Distance Badge (58px sticky frosted header (bg-white/85 backdrop-blur-md border-b border-[#152B28]/8) plus compact 16px-inset emergency distance strip with crisp tabular JetBrains Mono km/min metrics.)
- Interactive Symptom Urgency Triage Checklist (#/triage) (Top live Urgency Assessment Card with 3-segment SVG severity meter, followed by compact 2-column / stacked symptom toggle pills (>=44px height) with clear severity dot cues.)
- Pet Weight & Medication Dosing Card (#/pets) (Horizontal 2-card pet switcher row, elevated frosted Weight & Dosing Card with tabular JetBrains Mono readouts, and stacked daily routine checkboxes.)
- 24/7 Vet Video-Consult Queue & Care Chat (#/consult) (Top Queue / Simulated Video studio card (compact 240px height), followed by scrollable frosted chat stream, quick-prompt chips, and message composer input.)
- Nearest Emergency Vet Map & Clinic Booking (#/clinics) (205px crisp SVG neighborhood clinic map with floating distance badge, selectable clinic cards, slot picker grid, and confirmation pass banner.)

## Do's and Don'ts
- Don't: Do NOT use any real veterinary chains, animal hospital brands, trademarked pet medications, or third-party super-app names; keep every clinic, vet, pet, and supplement 100% fictional.
- Don't: Do NOT make any external network requests, external map fetches, camera/microphone permission prompts, CDN font links, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT render a fake commercial smartphone bezel, notch, Dynamic Island, or hardware logo on the desktop showcase frame; keep the desktop container a clean minimalist architectural viewport shell, and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (use relative labels like 'Today 14:30', 'Tomorrow 09:30', '6 min drive', 'Morning 08:00').
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Toggling symptom checkboxes smoothly transitions the Live Urgency Meter bar and badge color (Teal -> Amber -> Coral) over 260ms ease-out without layout shift.
- Adjusting pet weight via stepper or slider immediately interpolates the calculated dosage values with a crisp 160ms highlight wash.
- Entering the simulated 24/7 Video Consult Room cross-fades the lobby card into a live studio view with gentle SVG voice-activity waveform bars.
- Bottom tab indicator glides smoothly in 220ms cubic-bezier(0.22, 1, 0.36, 1) with crisp 160ms view fade.
- All animated meters, waveforms, and pulse indicators honor prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn warm minimalist SVG artwork and Lucide iconography with zero external image requests. Includes a bespoke paw-heart-cross geometric SVG emblem for [BRAND], charming original warm-vector pet profile medallions (a Golden Retriever and a Shorthair Cat), a serene geometric veterinarian portrait medallion for [LEAD_VET], a layered SVG neighborhood emergency-clinic route map, and a subtle animated audio-waveform studio graphic inside the simulated video room.

## Tone
Warm, calm, clinically grounded, empathetic, and immediately scannable without alarming clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/veterinary-telehealth-triage-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
