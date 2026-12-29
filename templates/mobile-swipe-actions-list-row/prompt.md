# Mobile Swipe Actions List Row

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile Swipe Actions List Row UI component for [BRAND] centered on a pure solid light studio canvas (#F6F7F9). The centerpiece is a single crisp mobile list card displaying [LIST_TITLE] with 4 sleek inbox and order rows separated by razor-thin 1px dividers. Dragging left reveals spring-expanding amber Pin, indigo [SECONDARY_SWIPE_ACTION], and vivid coral [PRIMARY_SWIPE_ACTION] pills with a full-swipe elastic snap threshold; dragging right reveals an emerald Read/Done and gold Starred tray. Includes a floating Undo toast pill, a Restore Demo button, and a compact floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Frontend engineers, mobile web builders, and interaction designers looking for a tactile, drop-in swipe-to-act list row component with crisp spring physics and zero external dependencies.
- Goal: Showcase a museum-grade mobile swipe gesture list open in its signature high-recognition state on a pure zero-chrome studio stage, supporting smooth mouse and touch dragging, elastic threshold snaps, reversible undo recovery, live physics tuning, and one-click TSX code copy.
- Tone: Calm daylight precision — whisper-clean white surfaces, razor-thin 1px hairline dividers, and vivid coral, amber, and emerald gesture trays.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so dist/ serves cleanly from any static subpath.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize the 4 default inbox/order rows, variable bindings ([BRAND], [LIST_TITLE], [PRIMARY_SWIPE_ACTION], [SECONDARY_SWIPE_ACTION]), action metadata, and spring presets in src/content.ts.
  - Implement the standalone reusable component in src/components/SwipeActionsList.tsx using unified Pointer Events with setPointerCapture, touch-action: pan-y, damped horizontal resistance curves, proportional action-pill expansion, full-swipe elastic threshold detection, and single-open accordion coordination across sibling rows.
  - Synthesize subtle tactile click, threshold detent, and soft undo pop feedback via Web Audio API in src/audio.ts (starts only after user gesture, toggleable inside Controls).
  - Provide a clean copyable standalone TSX component source string in src/codeSnippet.ts for the bottom-right Code drawer.

## Variables
- [BRAND] — Fictional workspace label (default: "Kestrel Relay"). Used in the page <title> and inside the Code drawer header comment.
- [LIST_TITLE] — Compact card list heading (default: "Dispatch Inbox"). Displayed in the minimal top strip of the standalone list card.
- [PRIMARY_SWIPE_ACTION] — Destructive full-swipe left action label (default: "Delete"). Short 1-word label for the vivid coral full-swipe action pill.
- [SECONDARY_SWIPE_ACTION] — Middle left-tray action label (default: "Archive"). Short 1-word label for the cool indigo secondary left-tray action pill.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-swipe-actions-list-row in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Daylight `#F6F7F9` — Pure solid full-viewport zero-chrome studio canvas backdrop
- Porcelain Surface `#FFFFFF` — Standalone mobile list card surface and foreground swipeable rows
- Hairline Mist `#E6E9EF` — Razor-thin 1px horizontal row dividers and card border
- Graphite Ink `#0F172A` — Primary sender names, unread titles, and floating Undo toast surface
- Slate Muted `#64748B` — Message snippets, order codes, and relative time stamps
- Vivid Coral `#F43F5E` — Left-swipe Delete action pill and full-swipe elastic takeover tray
- Warm Amber `#F59E0B` — Left-swipe Pin action pill and pinned row indicator badge
- Indigo Tray `#4F46E5` — Left-swipe Archive action pill and unread dot accent
- Emerald Done `#10B981` — Right-swipe Read/Done reveal tray and completion confirmation

### Typography
- Card list header & row sender titles: Plus Jakarta Sans (OFL), weights 500/600/700
- Message snippets, action pill labels & controls popover: Inter (OFL), weights 400/500/600
- Order reference codes, relative times & TSX code snippet: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-viewport centered studio stage (min-h-screen w-full flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) with ZERO outer headers, navbars, or footers. Standalone list card measures w-full max-w-[440px] (358px wide on 390px mobile with 0px horizontal overflow), with a 48px compact internal card strip, four 84px–88px tall swipeable rows divided by 1px #E6E9EF hairlines, and a dedicated 52px slot cleanly below the card for the floating Undo toast pill.
- Radius: List card shell 20px, floating action pills inside reveal trays 12px (or flush 0px in Flush Trays mode), sender monogram badges 12px, Undo toast pill 9999px, corner Controls & Code pills 9999px, Code modal 18px.
- Motion: 1:1 pointer-tracked horizontal row translation with smooth damped rubber-band resistance beyond 82% of card width.
- Motion: Left-swipe action pills (Pin #F59E0B, Archive #4F46E5, Delete #F43F5E) expand proportionally with drag offset and spring-settle to their open reveal width (-192px on desktop, -176px on narrow mobile viewports) when released past -68px.
- Motion: Full-swipe elastic threshold (default 58% left drag): crossing the threshold snaps the coral Delete pill to fill the entire revealed tray width with a subtle 1.08x icon scale pop and Web Audio detent tick; releasing commits the action and collapses row height smoothly over 260ms.
- Motion: Right-swipe reveal uncovers emerald Read/Done (#10B981) and gold Star (#D97706) actions; dragging past 46% right triggers instant Read/Done toggle with crisp spring snap-back.
- Motion: All transitions respect prefers-reduced-motion by disabling elastic overshoot and collapsing state updates to crisp 120ms fades.
- Imagery: 100% code-drawn UI surfaces, soft geometric monogram badges, razor-thin hairline dividers, and Lucide vector icons—zero external images, photos, or CDN requests.

## Pages & Sections
### [BRAND] — Mobile Swipe Actions List Row (`index.html`)
1. **Zero-Chrome Pure Studio Daylight Stage** — A clean pure solid light studio canvas (#F6F7F9) filling the full viewport with generous breathing room around the standalone interactive list component. Contains ZERO outer page header, hero title, marketing paragraph, navbar, fake phone bezel, or footer—showing strictly the standalone swipeable list component centered on stage.
   Layout: Full-viewport centered flex column (min-h-screen w-full bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-x-hidden) fitting cleanly at 1440x900 desktop and 390x844 mobile with 0px horizontal overflow.
   Motion: Static calm studio backdrop so every eye-catching motion comes exclusively from the swipeable rows, expanding color trays, and floating Undo toast.
2. **Standalone Swipe-to-Act List Card** — A crisp pure white (#FFFFFF) standalone mobile list card (w-full max-w-[440px], rounded-[20px], 1px solid rgba(15,23,42,0.08), layered soft studio shadow). Includes a compact 48px internal list header showing [LIST_TITLE] ('Dispatch Inbox'), a live unread count pill ('2 unread'), and a subtle Restore Demo button (RotateCcw icon) whenever any row has been modified or dismissed. Below a razor-thin 1px #E6E9EF divider sit 4 fictional inbox/order rows separated strictly by 1px #E6E9EF hairlines (never showing calendar dates or years—only monospace order codes and relative durations): (1) Maren Lind · #4082 · 'Studio parcel ready at bay four' · 'Courier confirmed fragile crate seal and signed intake sheet.' · '2m' (unread cobalt dot); (2) Tomas Vega · #4079 · 'Revised sample swatches dispatched' · 'Matte linen and stoneware trims packed for morning courier.' · '14m' (unread, opens in its signature pre-revealed left-swipe showcase position on initial load so the amber Pin, indigo [SECONDARY_SWIPE_ACTION], and vivid coral [PRIMARY_SWIPE_ACTION] pills are immediately visible and unmistakable on first paint); (3) Hana Sato · #4071 · 'Warehouse pickup slot confirmed' · 'Dock B cleared for pallet handoff ahead of midday cutoff.' · '1h' (read, starred); (4) Devon Brooks · #4064 · 'Customs clearance checklist signed' · 'Commercial invoice verified and attached to freight manifest.' · '3h' (read). Each row supports smooth mouse and touch horizontal dragging: left reveals Pin (#F59E0B), [SECONDARY_SWIPE_ACTION] (#4F46E5), and [PRIMARY_SWIPE_ACTION] (#F43F5E) with full-swipe elastic takeover; right reveals emerald Read/Done (#10B981) and gold Star (#D97706). Dragging any row closes any other open row. Dismissing all 4 rows reveals a tidy inline empty state with a prominent 'Restore Demo' button.
   Layout: Centered w-full max-w-[440px] card with overflow-hidden on each row shell so translated foreground rows and proportional behind-row action trays never spill outside card bounds or cause horizontal scroll on 390px screens.
   Motion: Real-time 1:1 drag tracking, proportional pill width expansion, spring overshoot release settle, elastic full-swipe tray expansion past threshold, and smooth height-collapse exit.
3. **Floating Undo Toast Pill** — Directly below the list card (16px gap) sits a reserved space for a sleek high-contrast dark floating Undo toast pill (#0F172A background, crisp white copy, colored status dot matching the action, e.g. 'Deleted #4079 · Tomas Vega', plus a tactile 'Undo' button and a slim animated countdown bar). Clicking Undo immediately restores the dismissed or archived row to its original position with spring expansion. Also exposes a secondary quick 'Restore Demo' link when multiple rows are gone.
   Layout: Centered below the list card (w-full max-w-[440px] h-12 flex items-center justify-center mt-4) keeping clear vertical separation from the fixed bottom-4 right-4 chrome pills.
   Motion: 180ms upward spring entrance (translateY 8px -> 0, scale 0.96 -> 1) and smooth fade-out upon expiry or undo.
4. **Floating Bottom-Right Controls & Code Pill** — Minimal studio chrome strictly pinned to fixed bottom-4 right-4 and wrapped in a single element carrying the exact attribute data-vf-stage-chrome so thumbnail and hover-video capture hides it automatically. Contains ONLY two compact frosted daylight pills: (1) 'Controls' (SlidersHorizontal icon) opening an upward frosted popover with Spring Feel selector (Snappy / Bouncy / Fluid), Full-Swipe Threshold slider (45%–75%), Action Tray Style toggle (Rounded Pills / Flush Trays), Web Audio tactile sound toggle, quick demo triggers ('Peek Row 2', 'Restore All Rows'), and a quiet 11px [CREDIT] link tucked cleanly at the bottom inside the Controls popover; (2) 'Code' (Code2 icon) opening a clean modal with syntax-styled copyable standalone SwipeActionsList.tsx React + Tailwind code and one-click Copy confirmation.
   Layout: Fixed bottom-4 right-4 z-50 flex items-center gap-2 wrapper tagged with data-vf-stage-chrome; Controls popover and Code modal stay strictly inside viewport width on 390px mobile.
   Motion: Crisp 160ms upward scale-fade popover entrance and checkmark confirmation swap on code copy.

## Assets
- icon: Installed via lucide-react (ISC): Pin, Archive, Trash2, Check, CheckCheck, Star, RotateCcw, Undo2, SlidersHorizontal, Code2, Copy, X, Volume2, VolumeX, Inbox.
- font: Self-hosted OFL fonts bundled via @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono; zero external font CDN calls.

## Don'ts
- Do NOT render any outer page header, hero title, description text, navigation bar, sidebar, or visible page footer outside the standalone list card—keep the #F6F7F9 studio canvas 100% zero-chrome.
- Do NOT forget the exact attribute data-vf-stage-chrome on the fixed bottom-4 right-4 Controls & Code pill wrapper, and keep the optional [CREDIT] link inside the Controls popover rather than floating directly on the stage.
- Do NOT draw fake phone hardware bezels, status bars, notches, or OS frames around the list card.
- Do NOT mention real brand names, mail apps, or operating systems (no Apple, iOS, Gmail, Outlook, WhatsApp, etc.).
- Do NOT display any calendar dates, month/day stamps, or years anywhere in the UI—use only relative durations like 2m, 14m, 1h, 3h and order codes.
- Do NOT leave all 4 rows closed on initial paint—start Row 2 smoothly pre-revealed to the left so the amber Pin, indigo Archive, and vivid coral Delete swipe pills read unmistakably in static frames and live preview.
- Do NOT allow horizontal overflow on 390x844 mobile viewports; clamp reveal tray widths cleanly inside the card width with overflow-hidden on every row.
- Do NOT load external CDN fonts, images, or audio files; bundle fonts via Fontsource, synthesize optional tactile clicks via Web Audio API, set base: './' and sourcemap: false in vite.config.ts, and document packages in ASSETS.md.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-swipe-actions-list-row · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
