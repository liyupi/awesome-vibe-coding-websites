# Pharmacy Rx Refill Delivery Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first neighborhood pharmacy OTC storefront and prescription refill delivery mini-app serving [DISTRICT] with [COURIER_WINDOW] express courier delivery. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a clean framed interactive mobile showcase beside a synchronized architectural control rail. Core workflows include symptom quick-filter chips, one-tap Rx refills, an interactive pill dosage reminder schedule, a live 30-minute courier ETA bar with an SVG neighborhood route map, pharmacist care chat preview, and slide-up express checkout, all backed by localStorage with zero external network requests.

- Audience: Neighborhood residents managing routine prescriptions, parents ordering urgent cold or allergy relief, and independent pharmacy operators launching a calm mobile-first delivery experience.
- Goal: Let users filter OTC remedies by symptom, queue prescription refills, check off daily pill reminders, monitor an express courier ETA, message a pharmacist, and complete a simulated contactless checkout in seconds.
- Tone: Calm, clinically trustworthy, reassuring, crisp, and effortlessly scannable without cold hospital sterility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve relatively on any subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; zero external font links.
  - Centralize all brand variables, OTC remedies, standing prescriptions, pill schedule seeds, courier route stops, and pharmacist quick-reply presets in src/content.ts.
  - Persist cart items, refill toggles, checked dosage slots, added custom reminders, active courier stage, and chat messages in localStorage under a namespace key derived from [BRAND].
  - Use hash-based view synchronization (#/store, #/reminders, #/delivery, #/chat) that defaults cleanly to #/store when opened with no hash.

## Variables
- [BRAND] — Pharmacy brand name (default: "VelaRx Pharmacy"). Fictional neighborhood pharmacy name shown in header, showcase panel, and order seals.
- [DISTRICT] — Delivery neighborhood zone (default: "Harborview & Cedar Hills"). Local delivery area shown in the top location pill and dispatch banner.
- [COURIER_WINDOW] — Express courier ETA window (default: "28 min"). Short delivery promise label displayed on the top bar and live ETA ribbon.
- [PHARMACIST_NAME] — Lead pharmacist name (default: "Dr. Hannah Lin, PharmD"). Fictional pharmacist displayed in the Care Chat header and verified Rx cards.
- [STORE_ADDRESS] — Local dispensary address (default: "418 Alderbrook Ave, Suite B"). Invented street address used on the SVG courier route map and pickup label.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pharmacy-rx-refill-delivery-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pharmacy-rx-refill-delivery-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pharmacy-rx-refill-delivery-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
