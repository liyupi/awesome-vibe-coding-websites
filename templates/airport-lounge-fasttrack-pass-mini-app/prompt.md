# Airport Lounge FastTrack Pass Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first airport VIP lounge directory, shower suite queue manager, fast-track security pass, and brushed metallic QR check-in mini-program for [BRAND] inside [TERMINAL]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a native mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a dark editorial architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: International frequent flyers, business travelers, and aviation hospitality teams seeking real-time lounge occupancy visibility, effortless shower suite booking, fast-track security time savings, and an elevated digital entry pass.
- Goal: Let travelers filter terminal lounges by live occupancy and amenities, inspect boarding-gate walking time on a vector concourse diagram, book a private shower suite or quiet pod with custom preparation requests, activate a fast-track security voucher, and present a metallic QR entry pass with full localStorage persistence.
- Tone: Refined, serene, unhurried, and architectural—like an invitation-only international departures sanctuary engineered with Swiss instrument clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset loads cleanly over relative paths without source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all terminal metadata, boarding gate strip details, lounge occupancy feeds, suite floorplan cabins, preparation add-ons, fast-track security lanes, pass member info, and recent visit records inside src/content.ts keyed by section.
  - Add a clean Web Audio API chime utility (src/sound.ts) producing a warm muted brass two-tone lounge welcome chime on pass scan or suite booking after user interaction, paired with a visible mute/unmute toggle.
  - Persist selected lounge, amenity filters, active shower/pod reservation, preparation toggles, active fast-track lane voucher, guest pass count, and visit log in localStorage under a namespace derived from [BRAND], with a Reset Demo State control on desktop.
  - Respect prefers-reduced-motion across metallic sheen sweeps, scan lasers, and bottom-sheet slide animations.

## Variables
- [BRAND] — Lounge pass brand name (default: "SkyHaven Pass"). Fictional airport lounge and fast-track membership brand.
- [TERMINAL] — Airport & terminal name (default: "Northstar Intl · Terminal 3"). Fictional international airport and terminal displayed in headers.
- [FLAGSHIP_LOUNGE] — Signature lounge name (default: "The Meridian Terrace"). Primary VIP sanctuary featured first in the terminal directory.
- [BOARDING_GATE] — Active flight & gate badge (default: "Flight SH-408 · Gate B14"). Fictional departure flight code and gate used for walk-time badges.
- [TIER_NAME] — Membership card tier (default: "Reserve Obsidian"). Metallic membership tier embossed on the QR entry pass.
- [GUEST_ALLOWANCE] — Included guest quota (default: "2 Complimentary Guests"). Guest privilege indicator shown on the Pass screen.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/airport-lounge-fasttrack-pass-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/airport-lounge-fasttrack-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/airport-lounge-fasttrack-pass-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
