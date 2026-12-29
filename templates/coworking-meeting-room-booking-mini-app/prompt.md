# Coworking Meeting Room Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first coworking hot-desk, meeting room booking, and digital door key mini-app for [BRAND] ([BUILDING_WING]). Runs edge-to-edge as a native mini-program on mobile (<=640px) with zero horizontal overflow and inside a sleek architectural framed mobile stage with live workspace scenario controls on desktop (1440x900). Features a multi-floor interactive architectural SVG floorplan toggling desks, acoustic booths, and glass boardrooms with live sage-green and amber availability dots, a half-hour contiguous timeline slot picker, a one-tap NFC/QR door unlock pulse pad, and an interactive guest Wi-Fi and visitor pass generator.

- Audience: Resident coworking members, visiting teams, and independent creatives booking quiet desks, phone booths, and AV-equipped boardrooms from their phones.
- Goal: Let members spot open spaces on an architectural SVG floorplan, reserve half-hour slots with transparent credit accounting, unlock doors via one-tap NFC/QR, and issue visitor passes with localStorage persistence.
- Tone: Calm, architectural, disciplined Swiss grid clarity with crisp hairline precision and tactile workspace utility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/archivo (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static CDN subpath deployments resolve cleanly with no source maps.
  - Import @fontsource/archivo (600, 700), @fontsource/ibm-plex-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (500, 600) in src/main.tsx with zero external font links.
  - Centralize all brand variables, multi-floor architectural SVG room/desk/booth polygon coordinates, equipment specs, half-hour availability schedules, credit pricing, door zones, Wi-Fi credentials, and default visitor passes in src/content.ts.
  - Persist member credit balance, confirmed desk/room reservations, NFC unlock activity log, and minted visitor passes in localStorage under a brand-slug key, with a Reset Demo button in the desktop stage panel.
  - Implement hash-based client routing (#/, #/book, #/key, #/passes) synchronized with the 4-item mobile bottom navigation bar so every tab opens cleanly offline.

## Variables
- [BRAND] — Coworking workspace brand name (default: "Atrium Commons"). Fictional architectural coworking studio and flexible workspace name.
- [BUILDING_WING] — Building location & floors label (default: "East Annex · FL 03–04"). Compact building wing and floor range displayed in the top architectural bar.
- [PRIMARY_CTA] — Reserve space CTA label (default: "Book Time Slot"). Action button on the selected floorplan space card.
- [WIFI_SSID] — Studio member Wi-Fi network name (default: "Atrium-5G-Studio"). Fictional studio Wi-Fi network name shown in the Passes & Wi-Fi tab.
- [MEMBER_NAME] — Logged-in fictional member name (default: "Elena Lindholm"). Fictional resident member name printed on the digital door key and host line of visitor passes.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/coworking-meeting-room-booking-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/coworking-meeting-room-booking-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
