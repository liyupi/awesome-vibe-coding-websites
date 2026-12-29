---
name: "Sports Physio Recovery Book Mini-App"
rounded: "full"
colors:
  alpine_frost_mist: "#F1F5F9"
  frosted_clinical_glass: "#FFFFFF"
  sterile_hairline: "#DCE5EE"
  surgical_slate_ink: "#0F172A"
  diagnostic_steel: "#526277"
  clinical_cobalt: "#1D4ED8"
  cryo_glacier_cyan: "#0EA5E9"
  tension_coral: "#E11D48"
  recovery_mint: "#0D9488"
typography:
  clinic_wordmark_screen_headings_therapy_protocol_titles_and_primary_cta_labels: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  body_zone_symptoms_therapist_bios_pack_perks_and_clinical_prep_notes: { family: "Inter", weights: [400, 500, 600] }
  soreness_intensity_scores_7_10_cryo_temperatures_3_c_slot_times_pack_savings_and_pass_ids: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Crisp 4px clinical Swiss spacing inside the 390px viewport: 16px horizontal gutters, 12px vertical card rhythm, 14px glass card padding, and >=44px touch targets on every body-map zone button, Front/Back toggle, therapy filter pill, slot button, pack option, and bottom nav tab. On desktop (>640px), spacious 40px margins centering a 410px synchronized clinical intake rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px."
radius: "20px on frosted clinical glass cards and digital intake passes, 14px on therapy modality cards, therapist rows, and pack selectors, 9999px on soreness pills, cryo badges, and filter capsules, 24px top radius on intake sheets, and 36px clean outer corner radius on the desktop architectural mobile shell."
---

# Sports Physio Recovery Book Mini-App — Design System

## Overview
Build [BRAND], a mobile-first athletic physiotherapy, sports massage, and cold-plunge recovery booking mini-program at [CLINIC_SUITE], led by [LEAD_CLINICIAN], with [SESSION_RATE] standard 60-minute sessions and live [CRYO_TEMP] contrast suites. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist frosted architectural mobile viewport showcase beside a synchronized clinical intake overview rail. Core workflows include an interactive front/back SVG body-zone tension map selector with soreness sliders, targeted therapy cards (Deep Tissue / Mobility / Cryo) dynamically matched to selected zones, licensed therapist credentials with relative booking slots, and multi-session recovery pack checkout generating a digital check-in pass — all persisted to localStorage with zero backend calls and zero calendar dates.

- Audience: Runners, lifters, and recreational athletes booking targeted sports recovery, physiotherapy studios modernizing mobile intake, and clinical minimal UI builders.
- Tone: Clinical frosted daylight, Swiss-minimal athletic precision, calm high-trust medical clarity with sharp diagnostic visual anchors.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alpine Frost Mist** `#F1F5F9` — Primary crisp clinical frosted-daylight background for the mobile canvas and stage
- **Frosted Clinical Glass** `#FFFFFF` — Translucent daylight glass panels, therapy cards, clinician cards, and intake pass (90-96% opacity)
- **Sterile Hairline** `#DCE5EE` — Fine 1px clinical grid borders, anatomical guide lines, and recessed slider tracks
- **Surgical Slate Ink** `#0F172A` — Primary headings, protocol titles, tension numerals, and WCAG AAA clinical body text
- **Diagnostic Steel** `#526277` — Secondary clinician credentials, protocol durations, cryo metrics, and inactive tab labels
- **Clinical Cobalt** `#1D4ED8` — Primary booking CTAs, active navigation accents, and Deep Tissue modality badges
- **Cryo Glacier Cyan** `#0EA5E9` — Cold-plunge temperature pills, Cryo protocol accents, and frosted daylight ambient tint
- **Tension Coral** `#E11D48` — Active muscle soreness hotspots on the interactive SVG body map and high-tension score pills
- **Recovery Mint** `#0D9488` — Mobility protocol highlights, verified DPT license chips, and confirmed intake pass badges

## Typography
- **Clinic wordmark, screen headings, therapy protocol titles, and primary CTA labels** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Body-zone symptoms, therapist bios, pack perks, and clinical prep notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Soreness intensity scores (7/10), cryo temperatures (3°C), slot times, pack savings, and pass IDs** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp 4px clinical Swiss spacing inside the 390px viewport: 16px horizontal gutters, 12px vertical card rhythm, 14px glass card padding, and >=44px touch targets on every body-map zone button, Front/Back toggle, therapy filter pill, slot button, pack option, and bottom nav tab. On desktop (>640px), spacious 40px margins centering a 410px synchronized clinical intake rail and a 390px minimalist frosted architectural mobile viewport shell separated by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% custom code-drawn clinical frosted-daylight SVG artwork and Lucide icons with zero external image fetches. Includes a crisp kinetic-pulse geometric emblem for [BRAND], a refined anatomical Front & Back SVG Athletic Silhouette with 8 interactive clickable muscle/joint tension hotspots and subtle clinical measurement ticks, minimalist vector icons for Deep Tissue, Mobility, Cryo Cold Plunge, and Decompression therapies, geometric clinical clinician emblem avatars, and a deterministic SVG clinical check-in QR matrix.

## Shapes
- Border radius: 20px on frosted clinical glass cards and digital intake passes, 14px on therapy modality cards, therapist rows, and pack selectors, 9999px on soreness pills, cryo badges, and filter capsules, 24px top radius on intake sheets, and 36px clean outer corner radius on the desktop architectural mobile shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Clinical Showcase (Mobile <=640px: full-viewport flex column with sticky 58px frosted clinical header, independently scrollable active screen, and fixed 68px frosted bottom tab bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably fitting within 1440x900.)
- Sticky Frosted Clinical Header & Live Cryo Status Pill (58px sticky frosted header (bg-white/90 backdrop-blur-md border-b border-[#DCE5EE]) with crisp tabular badges and zero wrap at 390px.)
- Interactive SVG Body-Zone Tension Map Selector (#/bodymap) (Frosted top 252px interactive SVG anatomical silhouette card with Front/Back segmented pill and quick-tap zone chips, active zone soreness slider cards, and bold Cobalt recommendation CTA.)
- Targeted Therapy Cards: Deep Tissue, Mobility & Cryo (#/therapies) (Horizontal filter capsules, 12px-spaced frosted glass therapy cards (rounded-[20px], p-4, border-[#DCE5EE]) with crisp modality icons and cobalt selection rings, plus add-on toggle strip.)
- Therapist Credentials & Relative Arrival Slot Picker (#/team) (Stacked frosted clinician credential cards with crisp Recovery Mint license tags and specialty chips, followed by a 2-column >=48px relative arrival slot grid and primary CTA.)
- Recovery Session Pack Checkout & Clinical Check-In Pass (#/packs) (3-tier stacked pack selector cards with tabular savings pills, clean itemized intake ledger, confirm CTA, and crisp frosted QR check-in pass card.)

## Do's and Don'ts
- Don't: Do NOT use any real physiotherapy clinic chains, sports medicine franchises, commercial cryotherapy or percussive massage hardware brands; keep every clinic, clinician, and therapy protocol 100% fictional.
- Don't: Do NOT draw a fake commercial smartphone bezel, notch, Dynamic Island, or hardware brand logo on the desktop showcase shell; keep desktop framing a clean minimalist frosted architectural viewport container, and render 100% edge-to-edge with zero outer chrome at <=640px.
- Don't: Do NOT display any calendar years, calendar dates, or copyright years anywhere in the UI (use strictly relative labels like 'Today 15:30', 'Tomorrow 09:00').
- Don't: Do NOT make any external network requests, CDN font links, external image fetches, or backend API calls; bundle everything locally and persist state in localStorage.
- Don't: Do NOT emit source maps in dist/ or cause any horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app content other than the optional [CREDIT] attribution.

## Motion
- Switching between Front and Back views on the interactive SVG body-zone tension map cross-fades the anatomical figure and relocates active Tension Coral zone rings smoothly in 240ms.
- Tapping any anatomical hotspot pulses its circular diagnostic beacon in 180ms and dynamically updates the recommended therapy count badge.
- Adjusting a zone's soreness slider (1-10) scales its Tension Coral ring opacity and updates severity labels (Mild / Moderate / High Load) instantaneously.
- Selecting a 1-, 3-, or 6-session recovery pack highlights savings tags in Recovery Mint and slides the per-visit rate over 200ms.
- All diagnostic pulse beacons and glass transitions strictly respect prefers-reduced-motion: reduce.

## Imagery
100% custom code-drawn clinical frosted-daylight SVG artwork and Lucide icons with zero external image fetches. Includes a crisp kinetic-pulse geometric emblem for [BRAND], a refined anatomical Front & Back SVG Athletic Silhouette with 8 interactive clickable muscle/joint tension hotspots and subtle clinical measurement ticks, minimalist vector icons for Deep Tissue, Mobility, Cryo Cold Plunge, and Decompression therapies, geometric clinical clinician emblem avatars, and a deterministic SVG clinical check-in QR matrix.

## Tone
Clinical frosted daylight, Swiss-minimal athletic precision, calm high-trust medical clarity with sharp diagnostic visual anchors.

---
— Prompt by VibeFather · https://vibefather.ai/t/sports-physio-recovery-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
