# Boutique Car Detailing Booking Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark, architectural luxury minimal mobile-first detailing, ceramic coating, and paint-protection booking companion app for [BRAND] in [CITY]. Clients configure their vehicle silhouette (Coupe, Sedan, SUV, Performance) and modular protection packages (highlighted by [SIGNATURE_COAT]) with live bay hours and pricing, book intake windows, monitor active curing progress inside [BAY_LABEL], and carry a digital Vehicle Care Passport with a procedural SVG QR drop-off pass persisted in localStorage.

- Audience: Discerning vehicle owners booking ceramic coating, paint correction, and detailing from mobile devices, plus studio concierges reviewing estimates on tablets and desktops.
- Goal: Translate high-ticket paint protection and ceramic engineering into a serene, transparent, ultra-tactile digital atelier from package configuration to live workshop bay telemetry and contactless QR key drop-off.
- Tone: Architectural, precision-engineered dark minimalism — calm optical clarity, Swiss-watch restraint, and confident technical craftsmanship without loud car-wash hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load reliably from any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Register custom dark luxury tokens (obsidian, slate, carbon, titanium, alabaster, pewter, bronze, quartz, emerald) and precision hover/press transitions in tailwind.config.ts and src/index.css, honoring @media (prefers-reduced-motion: reduce).
  - Centralize all studio branding, vehicle silhouette classes, modular service packages, bundle tiers, relative bay slots, initial active bay telemetry, paint micron panel readings, specialist logs, and care passport data in a single clean src/content.ts file driven by template variables.
  - Create a dedicated procedural SVG library in src/components/VehicleSilhouette.tsx rendering clean, original geometric vector silhouettes (side profile and top-down protection zone map) for Coupe, Sedan, SUV, and Performance classes with interactive highlighted zones and an optional optical gloss-reflection comparison scrubber, plus src/components/QrMatrix.tsx rendering a crisp deterministic SVG QR code matrix purely in code.
  - Implement a lightweight Web Audio API feedback helper in src/lib/audio.ts initialized lazily on first user gesture for subtle machined tactile ticks and soft booking chimes, paired with a clearly accessible mute/unmute icon button in the header.
  - Persist selected vehicle class, configured service modules, coating tiers, custom vehicle profile, active reservation slot, workshop bay stage progress, specialist chat notes, and sound mute state in localStorage under a key derived from the brand slug, with a Reset Studio Demo control.

## Variables
- [BRAND] — Detailing studio brand name (default: "Obsidian Gloss Lab"). Invented boutique automotive detailing and ceramic studio name used across the monogram, header, and care passport.
- [CITY] — Studio city (default: "Zurich"). City displayed in the studio rail, intake location, and digital pass.
- [BAY_LABEL] — Active cleanroom bay identifier (default: "Bay 02 · Cleanroom"). Workshop bay designation shown in the live progress tracker and telemetry bar.
- [SIGNATURE_COAT] — Flagship ceramic coating name (default: "9H Quartz Ceramic Matrix"). Name of the studio's flagship ceramic coating module and passport certification badge.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Prefix for all package prices, vehicle multipliers, valet fees, and totals.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/boutique-car-detailing-book-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/boutique-car-detailing-book-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/boutique-car-detailing-book-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
