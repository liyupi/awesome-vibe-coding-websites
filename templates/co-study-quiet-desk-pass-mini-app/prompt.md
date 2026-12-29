# Co-Study Quiet Desk Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first 24-hour quiet self-study cabin and focus desk reservation mini-app for [MEMBER_NAME] at [BRANCH_NAME] ([QUIET_HOURS], pricing in [CURRENCY_SYMBOL]). On viewports <=640px it renders 100% edge-to-edge as a native mobile mini-app with zero outer frame; on desktop (>640px) it presents a clean architectural framed mobile showcase (zero commercial phone bezel, notch, or hardware side buttons) alongside a synchronized live study-space overview rail. Core workflows include an interactive architectural SVG quiet-zone floorplan map with window, 100W USB-C power, and 4K monitor filter badges plus instant desk booking, tactile hourly and night-owl pass cards, a deterministic code-drawn SVG QR door unlock pass with live Pomodoro focus timer, and a masked-to-revealed 4-digit personal locker PIN manager — all persisted locally in localStorage with zero backend calls and zero calendar dates.

- Audience: Graduate students, remote deep-workers, exam candidates, independent researchers, and operators of 24-hour quiet study rooms or calm workspace booking apps.
- Goal: Let members inspect quiet-zone desk availability on a tactile architectural floorplan, reserve a window or dual-monitor cabin in two taps, manage hourly or night-owl passes, unlock the studio door via QR, and retrieve their personal locker PIN without friction.
- Tone: Serene library minimalism and tactile warm-paper craft: architectural clarity, unhurried editorial serif warmth, crisp tabular precision, zero visual noise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as serif/display, sans, and mono.
  - Centralize all brand variables ([BRAND], [BRANCH_NAME], [MEMBER_NAME], [QUIET_HOURS], [CURRENCY_SYMBOL]), 2 branches (North Loft and Cedar Annex), 18 quiet-zone desk records with exact architectural SVG coordinates, zone type (Window Bay, Monitor Desk, Deep Cabin, Standing Alcove), availability status, noise rating in dB, hourly rate, and amenity flags (window, power100w, monitor4k, taskLamp), 5 study pass tiers, 6 personal lockers, and quiet etiquette rules in src/content.ts.
  - Persist active branch, selected desk ID, confirmed reservation (desk ID, duration hours, check-in status, remaining session minutes), active pass tier, study hour balance, QR session nonce, assigned locker ID, and custom 4-digit locker PIN in localStorage keyed by [BRAND].
  - Synchronize the 4 mini-app screens via hash routes (#/map, #/passes, #/unlock, #/locker), defaulting cleanly to #/map when opened with no hash.

## Variables
- [BRAND] — Quiet study room brand name (default: "DeskHaven"). Fictional 24-hour quiet self-study cabin brand shown in the header, QR door pass, and desktop rail.
- [BRANCH_NAME] — Primary studio branch label (default: "Maple Library · North Loft"). Fictional branch name and wing displayed in the header selector and booking confirmation.
- [MEMBER_NAME] — Member profile name (default: "Claire Sato"). Fictional active member displayed on the digital entry pass and personal locker card.
- [QUIET_HOURS] — Studio hours and quiet policy (default: "Open 24/7 · Silent After 22:00"). Compact operating hours and acoustic note shown in the header and overview rail.
- [CURRENCY_SYMBOL] — Currency symbol for passes and rates (default: "$"). Currency symbol prefixed to hourly desk rates and study pass prices.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/co-study-quiet-desk-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/co-study-quiet-desk-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/co-study-quiet-desk-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
