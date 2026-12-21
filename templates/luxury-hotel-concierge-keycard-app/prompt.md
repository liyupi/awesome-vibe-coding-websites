# Luxury Hotel Concierge Keycard App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a serene, ultra-tactile **Boutique Alpine Hotel Concierge Mobile App & 3D NFC Digital Keycard Studio** ('[HOTEL_NAME]') welcoming honored guest [GUEST_NAME] to '[SUITE_NUMBER]' with concierge note '[WELCOME_NOTE]'. Styled in warm travertine limestone, brushed champagne brass, and espresso walnut (`#F3ECE1` travertine stone canvas, `#E8DEC9` linen suite cards, `#231A15` dark roasted walnut ink, `#C89B49` brushed satin brass NFC keycard, `#1D4234` alpine evergreen badges, `#E58A3C` hearth ember glow), architect 24+ modular TypeScript files: (1) **Desktop Luxury Suite Stage + Native-Feel Mobile Concierge Handset** — on 1440px desktop, pair a luminous interactive **Animated Snowy Alpine Suite Window & Interactive 3D-Tilting Brushed-Brass NFC Keycard** on the left with a sleek, thumb-crafted **Mobile Concierge App Handset** (4 crisp tabs: `Keycard`, `Suite`, `Concierge`, `Dining`) on the right; on 390px mobile, render directly as the seamless full-screen mobile app!; (2) **Pointer-Reactive 3D Brushed-Brass NFC Keycard & Tap-to-Unlock Ritual** — finely brushed anisotropic metallic gold sheen shifting smoothly with tilt, embossed `[HOTEL_NAME]` crest, engraved `[GUEST_NAME]` & `[SUITE_NUMBER]`, NFC wireless icon; hold/tap `Unlock Suite Door` to emit concentric golden NFC waves + crisp **Web Audio electronic brass deadbolt unlock chime** switching status from `Ready to Tap` to `Suite Unlocked`; (3) **Live Synchronized Suite Canvas Controls** — dragging the `Linen Curtains` slider smoothly parts/closes tall sheer curtains revealing snow-capped peaks & gentle snowfall outside; adjusting `Warmth / Kelvin` shifts room glow from 2200K candlelight to crisp 4200K alpine morning; toggling `Fireplace` ignites flickering animated embers & cozy wood crackle; `Concierge` tab books Private Thermal Spa, Gondola Ski Pass & Airport Transfer with instant tactile confirmation cards; and (4) **Personalized VIP Guest Welcome Pass (`#gift=`), 2x Collector Brass Keycard PNG & App Demo `.webm` Export**!

- Audience: Mobile-app designers, hospitality brands, travel enthusiasts, and creators wanting a five-star luxury mobile UI showcase.
- Goal: Deliver the unmistakable tactile refinement of holding a heavy brass hotel keycard and effortlessly commanding a snowy alpine suite from a pocket app.
- Tone: Quiet five-star alpine luxury: warm travertine stone, brushed champagne brass, soft hearth glow, and crisp serene typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/hotel/ (conciergeData.ts spa/ski/dining offerings & alpine weather telemetry, SuiteWindowCanvas.tsx 60fps Canvas2D panoramic alpine window with sliding linen curtains, snowfall, Kelvin room tint & crackling hearth fire, BrassKeycard3D.tsx pointer-reactive anisotropic brushed-brass NFC card with tap-to-unlock ripple rings & engraving), src/audio/ (hotelAudio.ts Web Audio NFC unlock chime, brass latch click, soft fireplace crackle & serene alpine harp + MediaStreamDestination), src/store/ (hotelStore.ts with #gift= VIP pass codec), src/exporters/ (exportHotelCard.ts 2x Brass Keycard & Welcome Folio PNG + App Demo WebM), and src/components/ (HotelHeader.tsx, MobileConciergeApp.tsx, KeycardTab.tsx, SuiteControlTab.tsx, ConciergeServicesTab.tsx, DiningTab.tsx, GuestDrawer.tsx, ExportModal.tsx).
  - Open immediately in sunlit travertine luxury displaying the gleaming engraved brass keycard for `[GUEST_NAME]` (`[SUITE_NUMBER]`), the snowy alpine window with flickering hearth, and the active Mobile Concierge handset.
  - Ensure ZERO calendar years or dates on reservations (use timeless 'THIS EVENING · 19:30' / 'TOMORROW · 08:30'), zero console errors, and zero <a href='./'> links.

## Variables
- [HOTEL_NAME] — Boutique hotel name (default: "Chalet Belvedere"). Invented luxury alpine grand hotel
- [GUEST_NAME] — Suite guest name (default: "Elena"). Engraved onto the brass digital keycard
- [SUITE_NUMBER] — Suite designation (default: "Suite 408"). Suite number displayed on keycard & room controls
- [WELCOME_NOTE] — Concierge greeting (default: "Fresh powder on the summit. Your hearth and tea are ready."). Welcome note displayed on the VIP pass
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/luxury-hotel-concierge-keycard-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/luxury-hotel-concierge-keycard-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/luxury-hotel-concierge-keycard-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
