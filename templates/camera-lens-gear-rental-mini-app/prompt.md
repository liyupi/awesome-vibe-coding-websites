# Camera Lens Gear Rental Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first filmmaker and photographer camera body, cinema prime lens, and gimbal rental mini-program operating out of [STUDIO_HUB] with [DEFAULT_MOUNT] flagship kits starting at [BODY_DAILY_RATE]/day and 24/7 automated locker pickup at [LOCKER_CODE]. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist dark architectural mobile viewport container beside a synchronized production kit manifest rail. Core workflows include an E/RF/L/PL mount-compatibility filter, live kit weight and gimbal payload gauge, multi-day shoot-day duration calculator, one-tap accidental damage-waiver toggle, relative pickup window selector, and deterministic SVG studio locker pickup QR pass — all persisted to localStorage with zero external requests and zero calendar dates.

- Audience: Cinematographers, commercial photographers, indie filmmakers reserving cinema primes and camera kits, rental houses building self-serve locker booking apps, and dark industrial UI builders.
- Goal: Let a filmmaker verify mount compatibility across camera bodies and cinema primes, check combined kit weight against gimbal payload limits, calculate multi-day shoot totals with optional damage waiver, and generate a studio locker pickup QR in under sixty seconds.
- Tone: Monochrome obsidian industrial hardware precision, anodized matte black metal with crisp etched technical engravings, tabular telemetry clarity, and restrained cinema tally-amber highlights.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [STUDIO_HUB], [DEFAULT_MOUNT], [BODY_DAILY_RATE], [LOCKER_CODE]), 8 fictional cinema gear items across E/RF/L/PL and Universal mounts with exact weights and daily rates, 3 quick-add rig accessories, multi-day shoot pricing tiers, relative pickup windows, and locker bay specs in src/content.ts.
  - Persist selected mount filter, active gear kit items and quantities, shoot-day duration (1-14 days), damage-waiver toggle state, chosen relative pickup window, and issued studio locker pickup pass in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/catalog, #/kit, #/schedule, #/locker), defaulting cleanly to #/catalog when opened with no hash.

## Variables
- [BRAND] — Camera gear rental brand name (default: "FocalVault"). Fictional cinema camera, lens, and gimbal rental house name shown in header and locker pass.
- [STUDIO_HUB] — Studio prep hub & bay location (default: "Docklands Stage 4 · Vault B"). Short fictional studio locker location shown in the sticky header and QR pass.
- [DEFAULT_MOUNT] — Featured native lens mount (default: "PL-Mount"). Primary cinema lens mount highlighted on the default flagship rig.
- [BODY_DAILY_RATE] — Flagship cinema body daily rate (default: "$185"). Base single shoot-day rental rate for the lead cinema camera body.
- [LOCKER_CODE] — Assigned smart locker bay label (default: "Bay 04B"). Automated studio pickup locker bay shown on the QR access pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/camera-lens-gear-rental-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/camera-lens-gear-rental-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/camera-lens-gear-rental-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
