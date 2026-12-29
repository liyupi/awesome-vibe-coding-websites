# Swipe-to-Act Notification Inbox

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform crisp porcelain solid canvas (#F7F8FA) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE tactile floating frosted-porcelain notification center popover card featuring 'All / Unread / Mentions' segmented tabs with a sliding pill indicator, a live unread pill count badge, and a 'Mark all read' cascading sweep trigger. Each of the 6 realistic workspace notification rows supports genuine pointer drag/swipe left (revealing an amber Archive action tray) or right (revealing an emerald Mark-Read/Unread action tray) PLUS crisp desktop quick hover action buttons, smooth collapse-out height animation on archive, an inline bottom undo banner ('Archived · Undo'), and soft gesture-gated Web Audio tactile ticks. Mute toggle, Controls popover (Simulate Incoming Alert, Show Swipe Hint, Reset Inbox), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Product designers, SaaS builders, and frontend engineers crafting gesture-native notification popovers and tactile triage lists in React and Tailwind CSS.
- Goal: Deliver one porcelain-glass floating notification center centered on a pure #F7F8FA studio stage where real pointer swipe-left Archive and swipe-right Mark-Read gestures, quick hover buttons, smooth collapse-out motion, inline 'Archived · Undo' banner, 'Mark all read' sweep, and soft tactile ticks feel native and unmistakably crisp.
- Tone: Crisp porcelain minimalism, frosted tactile glass, featherweight spring physics, and high-signal workspace clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx; zero external CDN links.
  - Structure into clean modular files: src/content.ts, src/types/inbox.ts, src/lib/tactileAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/SwipeNotificationRow.tsx, src/components/UndoBanner.tsx, src/components/SwipeNotificationInbox.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding the Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS put the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so thumbnails and hover videos cleanly hide corner chrome while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F7F8FA with zero viewport-wide radial gradients, blurred backdrop blobs touching edges, or vignette borders!
  - Populate src/content.ts with 6 realistic fictional workspace notifications for [BRAND] (using invented teammate names, monochrome/tinted monogram + clean geometric category badges — zero external avatar images and ZERO calendar years/dates, only relative timestamps '2m', '14m', '38m', '1h', '3h', '5h'): 4 unread items on load (including 2 Mentions with '@you' pill tag) and 2 already-read items so the live unread pill count reads '4' on initial render and switching between 'All', 'Unread', and 'Mentions' immediately filters meaningfully.
  - Build the header inside the floating porcelain-glass card: top bar with '[INBOX_TITLE]' + live numeric unread count pill ('4' in crisp indigo/slate tint that updates live and hides gracefully at 0) on the left and the tactile 'Mark all read' action button (disabled cleanly when unreadCount === 0) on the right; directly below sits the segmented tab rail ('All', 'Unread', 'Mentions') with a smooth spring-sliding frosted white active indicator thumb and per-tab subtle counts.
  - Build src/components/SwipeNotificationRow.tsx with true pointer-captured horizontal drag physics (onPointerDown/Move/Up/Cancel with deadzone detection so vertical touch scroll still works cleanly, and rubber-band resistance beyond 130px): dragging left beyond 78px arms the warm amber Archive tray (#FEF3C7 fill, #D97706 icon/label scaling smoothly with pull ratio and firing a soft tactile threshold tick); dragging right beyond 78px arms the emerald Mark-Read / Mark-Unread tray (#D1FAE5 fill, #059669 icon/label). Releasing past threshold commits the action smoothly; releasing below threshold springs the row back to 0px.
  - Also include crisp desktop quick hover/focus-within action buttons floating subtly over the right edge of each notification row (Mark Read/Unread Check button + Archive button with >=36px hit target and tooltips) so mouse and keyboard users can act without dragging.
  - Animate archived rows out smoothly: slide the card off left (200ms) while collapsing its wrapper max-height/grid-rows to 0px (240ms cubic-bezier(0.22, 1, 0.36, 1)) so neighboring rows glide upward smoothly with zero snap.
  - Show src/components/UndoBanner.tsx docked cleanly inside the bottom of the popover card whenever an item is archived ('Archived · Undo') or 'Mark all read' runs ('Marked all read · Undo'), with a subtle animated 5.5s countdown progress bar; clicking 'Undo' restores the archived row(s) or prior unread states smoothly into place.
  - Implement the 'Mark all read' sweep: clicking 'Mark all read' cascades a 55ms staggered emerald highlight wave down every unread row as its unread indicator dot fades out cleanly, paired with soft ascending tactile Web Audio ticks.
  - Build src/lib/tactileAudio.ts using pure Web Audio API (zero external audio files, strictly gesture-gated on first user interaction): synthesize soft tactile micro-ticks (subtle 640Hz wooden detent when crossing the swipe commit threshold, muted 420Hz slide-settle on archive, crisp 880Hz emerald ping on mark-read, 740Hz light click on segmented tab switches, and a delicate cascading marimba-like sweep on Mark all read).
  - Keep SwipeNotificationInbox.tsx cleanly decoupled from StageCornerChrome so the Code drawer exports a copy-ready standalone shadcn/Tailwind + React TypeScript snippet.

## Variables
- [BRAND] — Fictional Collaborative SaaS Brand (default: "Vesper Desk"). Invented product workspace used in document title, notification items, and exported TSX header.
- [INBOX_TITLE] — Popover Header Heading (default: "Notifications"). Concise title displayed at the top-left of the floating notification popover.
- [WORKSPACE_TAG] — Active Workspace Pill Label (default: "design-systems"). Subtle monospace workspace context pill shown inside the inbox footer or header metadata.
- [SWIPE_HINT] — Subtle Footer Gesture Hint (default: "Swipe left to archive · right to mark read"). Compact tactile gesture legend shown quietly at the base of the popover when no undo banner is active.
- [EMPTY_LABEL] — Empty Tab Copy (default: "All caught up in this view"). Calm zero-state message displayed when a filtered tab or inbox has no remaining items.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swipe-to-act-notification-inbox in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/swipe-to-act-notification-inbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swipe-to-act-notification-inbox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
