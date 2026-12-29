# Mobile Step Vertical Parcel Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Shipment & Courier Transit Progress Card UI component for [BRAND] tracking [TRACKING_ID] ([PARCEL_ITEM]) from [ORIGIN_HUB] to [DEST_AREA], centered cleanly on a bright clean studio canvas (#F5F7FA). Features an animated route progress bar with pulsing active-hub beacon, a 3-state carrier status switcher (In Transit / Out for Delivery / Delivered), an expandable Swiss vertical checkpoint timeline, a live ticking ETA countdown pill, one-tap copy tracking number button with floating toast, and ONE compact bottom-right Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile product designers, e-commerce frontend engineers, and design-system teams building clean daylight order-tracking cards and vertical status steppers.
- Goal: Present one singular, museum-grade standalone frosted-daylight Swiss mobile parcel tracking card at authentic reusable UI proportions, opening directly in its signature active Out for Delivery state with zero surrounding page chrome and instant TSX/CSS code export.
- Tone: Frosted daylight clarity, Swiss editorial typography, minimalist precision, high-trust courier telemetry, and crisp tactile spring motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and map them in tailwind.config.ts.
  - Centralize all configurable defaults ([BRAND], [TRACKING_ID], [ORIGIN_HUB], [DEST_AREA], [PARCEL_ITEM]), the 3 carrier status presets (In Transit, Out for Delivery, Delivered with route progress %, ETA countdown seconds, live hub note, and 5 vertical checkpoint scan nodes using strictly relative timestamps like 'Just now', '18m ago', '2h ago'), accent overrides, and clean copyable TSX & CSS code snippets inside src/content.ts.
  - Build the animated SVG/CSS horizontal route corridor with pulsing concentric active-hub beacon in src/components/RouteProgressBeacon.tsx, the expandable Swiss vertical checkpoint stepper in src/components/VerticalCheckpointList.tsx, the unified standalone parcel tracker card in src/components/ParcelTrackerCard.tsx, and the floating bottom-right Controls/Code chrome (tagged strictly with data-vf-stage-chrome) in src/components/StageControls.tsx.

## Variables
- [BRAND] — Invented express carrier name (default: "ParcelArc Express"). Fictional express courier name displayed in the card header beside its geometric parcel emblem.
- [TRACKING_ID] — Sample parcel tracking code (default: "ARC-8492-7104"). Monospace alphanumeric shipment code copied on one-tap click.
- [ORIGIN_HUB] — Departure sorting hub (default: "Portland Depot"). Short fictional origin hub shown at the start of the route progress rail.
- [DEST_AREA] — Destination drop-off area (default: "Cedar Heights · Apt 6C"). Short fictional delivery destination displayed at the end of the route rail.
- [PARCEL_ITEM] — Parcel summary & weight (default: "Espresso Grinder · 3.2 kg"). Concise fictional shipment contents and weight shown in the compact header strip.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-step-vertical-parcel-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-step-vertical-parcel-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-step-vertical-parcel-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
