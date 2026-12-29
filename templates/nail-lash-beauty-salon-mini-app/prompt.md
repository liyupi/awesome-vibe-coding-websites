# Nail & Lash Beauty Salon Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first boutique nail art, gel manicure, and lash studio lookbook and artist booking mini-app located in [STUDIO_DISTRICT], led by Art Director [ART_DIRECTOR], offering [MEMBER_TIER] savings and a transparent [DEPOSIT_POLICY] checkout. At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it presents a clean minimalist framed interactive mobile showcase beside a synchronized editorial overview rail. Core interactive experiences include a filterable nail finish and color-palette lookbook grid (Glazed Pearl, Velvet Cat-Eye, Sheer Blush, and Lash Sets) with live nail-shape silhouette switching, a nail and lash artist tier selector with geometric portrait medallions, a relative-day appointment slot matrix with optional add-ons, and a member deposit checkout that generates a persistent digital booking pass in localStorage with zero external network calls.

- Audience: Boutique nail salon and lash studio clients booking custom gel finishes on mobile, independent beauty studio owners, and hospitality-grade mobile UX designers.
- Goal: Let clients visually explore pearlescent and velvet gel finishes, match their preferred nail silhouette and artist tier, lock an appointment slot, and complete a clear member deposit reservation in under a minute.
- Tone: Luminous, unhurried, editorial, tactile, and boutique-luxury without clutter or pushy sales urgency.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths work reliably with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure serif, sans, and mono font families in tailwind.config.ts.
  - Centralize all brand variables, curated lookbook finishes (with custom gradient tokens, shimmer types, duration minutes, base prices, and care notes), nail shapes, artist tiers (with specialty tags, surcharges, and completed set counts), add-on treatments, relative day slot matrices, and member perk math in src/content.ts.
  - Persist selected look, preferred nail shape, bookmarked look IDs, chosen artist ID, selected relative day and time slot, toggled add-ons, member perk toggle, and confirmed appointment passes in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/lookbook, #/artists, #/book, #/pass), defaulting cleanly to #/lookbook when opened without a hash.

## Variables
- [BRAND] — Nail and lash studio brand name (default: "Lustre Studio"). Fictional boutique nail and lash salon name shown in header, pass card, and overview rail.
- [STUDIO_DISTRICT] — Studio neighborhood address (default: "Willow Quarter, Atelier 4A"). Fictional boutique studio location displayed on the top bar and digital check-in pass.
- [ART_DIRECTOR] — Lead nail art director name (default: "Soraia Vance"). Fictional Master Art Director featured at the top of the artist tier selector.
- [MEMBER_TIER] — Membership savings perk label (default: "Studio Pearl Member (15% Off)"). Short loyalty perk name displayed on the deposit checkout toggle.
- [DEPOSIT_POLICY] — Booking deposit rule label (default: "20% Refundable Deposit"). Transparent deposit requirement shown in the booking drawer and confirmation pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nail-lash-beauty-salon-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/nail-lash-beauty-salon-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/nail-lash-beauty-salon-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
