# Spatial Glass Calendar Booking Widget

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade standalone UI component for [BRAND]: a refractive frosted-daylight spatial glass calendar booking widget featuring a host session sidebar with duration pills and live timezone switcher, tactile month day grid (month name + day numbers only, zero 4-digit years), spring-selectable time slots, and an in-card instant booked confirmation slip. Present ONLY this single centered component on a pure uniform cool-daylight studio backdrop (#F5F5F7) with zero headers, navigation bars, marketing copy, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Founders, independent studios, product teams, and frontend engineers building tactile scheduling flows and frosted-glass booking widgets.
- Goal: Deliver an unmistakably tactile, optical-glass calendar booking card (max-width 760px) that opens directly with a selected date and active time slot ready to confirm, recalculates time zones smoothly, transitions effortlessly to a booked confirmation slip, stays crisp at 390px mobile, and provides copyable TSX inside its corner drawer.
- Tone: Luminous, calm optical clarity, precise tactile daylight glass.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for subpath-safe static hosting without source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize host details, session durations, timezone offsets, month layouts (October, November, December without any 4-digit year), and base UTC slot schedules in src/content.ts so switching timezones or durations recalculates slot times deterministically.
  - Keep the subtle refractive daylight ambient light aura strictly localized behind the centered card (radial-gradient container tightly bounded inside the component wrapper, fading to 0% before the outer viewport margins) so the outer studio canvas stays pure uniform #F5F5F7 while the frosted glass card exhibits genuine backdrop-filter blur and specular rim highlights.
  - Synthesize soft Web Audio API glass-like chime/detent ticks in src/sound.ts strictly after user gesture, controllable via the mute button inside the corner chrome pill.

## Variables
- [BRAND] — Studio or host brand (default: "Linden Studio"). Fictional studio or advisory name displayed beside the host profile.
- [HOST_NAME] — Host full name (default: "Clara Lindholm"). Fictional host name shown in the left booking column and confirmation slip.
- [SESSION_TITLE] — Meeting session title (default: "Design System Architecture Review"). Concise meeting title displayed in the booking card and confirmation slip.
- [DEFAULT_TIMEZONE] — Default timezone label (default: "America/New_York"). Initial timezone selected on load (America/New_York, Europe/London, Asia/Tokyo, America/Los_Angeles, or UTC).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/spatial-glass-calendar-booking-widget in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/spatial-glass-calendar-booking-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/spatial-glass-calendar-booking-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
