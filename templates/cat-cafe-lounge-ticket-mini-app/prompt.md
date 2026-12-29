# Cat Cafe Lounge Ticket Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first boutique cat cafe lounge session booking, resident feline guide, artisanal matcha plus cat-treat bundle cart, and check-in QR pass mini-app located at [NEIGHBORHOOD], hosted by [CAT_STEWARD], with [LOUNGE_RATE] hourly sunroom admission and signature [SIGNATURE_BUNDLE] pairings. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist architectural mobile viewport showcase beside a synchronized lounge overview rail. All favorited resident cats, hourly lounge slot bookings, sunroom seating preferences, matcha and cat-treat cart quantities, and scalloped QR check-in passes persist to localStorage with zero external network calls.

- Audience: Cat lovers visiting boutique feline lounges, independent cat cafe and tea room owners modernizing mobile check-in, and playful hospitality UX designers.
- Goal: Let visitors meet the resident cats with live energy and affection badges, reserve a quiet hourly sunroom slot, pair artisanal matcha drinks with cat-safe treats, and unlock an instant check-in QR ticket pass in seconds.
- Tone: Warm-paper tactile, pastel playful, gentle boutique hospitality, cozy sunlit storybook charm with crisp mobile legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [NEIGHBORHOOD], [CAT_STEWARD], [LOUNGE_RATE], [SIGNATURE_BUNDLE]), 6 fictional resident cats with mood tags, energy/affection scores (1-5), petting tips, and favorite treats, 4 interactive sunroom seating zones with SVG coordinates, 6 relative hourly booking slots, and 6 artisanal matcha drinks and cat-safe treat items in src/content.ts.
  - Persist favorited cats, selected lounge seating zone, guest count, duration, hourly time slot, quiet-hour socks preference, matcha and treat bundle cart quantities, active check-in QR pass, and loyalty paw stamps in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/cats, #/lounge, #/treats, #/pass), defaulting smoothly to #/cats when opened with no hash.

## Variables
- [BRAND] — Boutique cat cafe name (default: "PurrParlor"). Fictional boutique cat cafe and matcha lounge brand shown in header, ticket stub, and pass.
- [NEIGHBORHOOD] — Cafe street & sunroom tag (default: "Maple Alley · Sunroom 2F"). Short fictional neighborhood address displayed in the top bar and digital lounge ticket.
- [CAT_STEWARD] — Resident feline steward name (default: "Hana Sato, Cat Host"). Fictional head lounge caretaker featured on the resident cat guide and sunroom welcome note.
- [LOUNGE_RATE] — Hourly lounge ticket price (default: "$18/hr"). Transparent per-guest hourly admission badge displayed on slot cards and ticket summary.
- [SIGNATURE_BUNDLE] — Signature matcha & cat-treat bundle (default: "Ceremonial Matcha + Salmon Trio"). Featured human-plus-cat bundle highlighted at the top of the treat cart.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cat-cafe-lounge-ticket-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cat-cafe-lounge-ticket-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cat-cafe-lounge-ticket-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
