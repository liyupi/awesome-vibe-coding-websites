# Mobile Swipeable Inbox Action Row

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Dual-Threshold Swipeable Inbox Action Row stack component for [BRAND] ('[INBOX_TITLE]') centered cleanly on a crisp-white minimalist studio canvas (#FFFFFF). Five warm-paper tactile message rows support bidirectional Pointer Event swiping with logarithmic rubber-band spring resistance, two-stage progressive threshold color reveals (right: [STAGE1_RIGHT_LABEL] -> [STAGE2_RIGHT_LABEL]; left: [STAGE1_LEFT_LABEL] -> Delete) with snapping icon scale pops, smooth height-collapse dismissal, and an instant floating Undo toast pill — paired with ONE compact collapsed floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile interaction designers, and frontend developers building native-feeling swipe-to-triage list gestures, rubber-band spring rows, and tactile warm-paper UI components in React, TypeScript, and Tailwind CSS.
- Goal: Deliver one singular, museum-grade minimal warm-paper dual-threshold swipeable inbox row stack at realistic mobile touch proportions with zero outer chrome, authentic rubber-band drag damping, snapping threshold icon pops, silky height-collapse dismissal with Undo restoration, and copyable React/Tailwind/shadcn TSX code.
- Tone: Minimalist tactile warm-paper stationery precision — crisp off-white linen cards on a pure white studio stage, calibrated semantic action hues, weighty spring mechanics, and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so the static bundle runs cleanly under any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map sans and mono font families in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [INBOX_TITLE], [STAGE1_RIGHT_LABEL], [STAGE2_RIGHT_LABEL], [STAGE1_LEFT_LABEL]), five rich fictional inbox threads with warm duotone monogram badges, strictly relative timestamps ('2m', '14m', '38m', '1h', '3h' — zero calendar years/dates), spring physics presets (Crisp, Bouncy, Weighted), and clean copyable React/Tailwind/shadcn SwipeableInboxRow TSX & CSS snippets inside src/content.ts.
  - Implement the standalone SwipeableInboxRow and InboxStack components in src/components/SwipeableInboxRow.tsx using Pointer Events (pointerdown, pointermove, pointerup, pointercancel) with setPointerCapture and touch-action: pan-y so horizontal swipes track at 60fps on desktop mouse and mobile touch. Enforce directional lock after 8px horizontal travel, apply smooth logarithmic rubber-band damping beyond 180px, crossfade the revealed action rail cleanly at Stage 1 (default 60px) and Stage 2 (default 148px) with a crisp spring icon scale pop (1.0 -> 1.32 -> 1.06), and execute a two-phase slide-out plus 280ms CSS grid-template-rows / height collapse on dismissal.
  - Implement a zero-dependency Web Audio API tactile tick synthesizer in src/lib/swipeAudio.ts (strictly muted until the user clicks the audio toggle): crisp soft detent click on Stage 1 threshold cross, resonant double-click snap on Stage 2 threshold cross, airy paper-slide sweep on dismiss, and gentle ascending chime on Undo restore.
  - Provide full keyboard accessibility on focused rows (P to toggle Pin, E to Archive, S to Snooze, Backspace/Delete to Delete, Cmd/Ctrl+Z to Undo) and honor @media (prefers-reduced-motion: reduce) with instant clean state transitions.

## Variables
- [BRAND] — Fictional editorial email or messaging product brand (default: "Vellum Post"). Short invented mail or dispatch brand name displayed subtly in the inbox card header.
- [INBOX_TITLE] — Inbox stack header title (default: "Priority Inbox"). Concise folder or stream title shown inside the standalone component header.
- [STAGE1_RIGHT_LABEL] — Short right-swipe stage 1 action label (default: "Pin"). First-threshold right-swipe label (keeps row in inbox with pinned badge).
- [STAGE2_RIGHT_LABEL] — Deep right-swipe stage 2 action label (default: "Archive"). Full-threshold right-swipe dismissive action label.
- [STAGE1_LEFT_LABEL] — Short left-swipe stage 1 action label (default: "Snooze"). First-threshold left-swipe deferral action label.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-swipeable-inbox-action-row in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipeable-inbox-action-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
