# Electric Commuter Bicycle Launch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 Scandinavian urban electric bicycle launch & Series A keynote deck for [BRAND] unveiling [MODEL_NAME] ([CITY_HUB]). Architectural Nordic mobility palette: poured concrete mist (#E8EAEB), crisp alabaster (#F6F7F8), deep asphalt ink (#121518), brushed titanium (#8C959E), and amber matrix LED (#F59E0B), anchored by 4 real Nano Banana photographs downloaded from https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/. 12 focused 16:9 slides with Scandinavian negative space: (01) Studio Launch Cover using ebike-hero-profile-studio.webp (matte-titanium bike on right concrete studio wall, crisp monumental [BRAND] + [MODEL_NAME] typography on calm concrete left + keyboard cue); (02) The Urban Commute Shift (3 scannable European/North American micro-mobility stats + SVG modal split chart); (03) Zero-Maintenance Belt & Direct Hub Teardown featuring ebike-belt-drive-hub-macro.webp + 30,000km belt rating callouts; (04) Flush Integrated Cockpit & Matrix Telemetry featuring ebike-cockpit-integrated-led.webp + theft-lock / GPS / torque-sensor callouts; (05) Interactive City Range & Assist Telemetry Simulator (GENUINELY INTERACTIVE: live selectors for Assist Level Eco/City/Boost, Average Hill Grade 0%-8%, and Rider+Cargo Mass 65-115kg dynamically recalculating Real-World City Range km, Average Commute Speed, Charge Cycles/Week, and Annual CO2 Saved vs Compact Car with live SVG range-curve bars); (06) Field Architecture & Everyday Utility featuring ebike-dawn-bridge-architecture.webp in full-bleed Nordic harbor dawn framing with concise 15.8kg weight callout; (07) Direct-to-Rider Unit Economics & Gross Margin (Hardware BoM, Assembly, Logistics, Connected Subscription LTV SVG waterfall); (08) Competitive Mobility Positioning Matrix (Weight kg vs Maintenance-Free Range SVG scatter plot using generic market archetypes); (09) Pre-Order Velocity & Test-Ride Hub Conversion (waitlist & flagship city showroom funnel); (10) Production Ramp & Supply Chain Readiness (Phase 01-04 European frame welding & assembly milestones, zero calendar years); (11) Series A Capital Allocation & Expansion Hubs ([RAISE_TARGET] allocation across Tooling, Service Vans, Nordic/DACH hubs); (12) Closing Test-Ride & Investor Briefing Contact ([CONTACT_EMAIL]). Full presentation controls: keyboard (Left/Right/Space/Home/End), touch swipe, subtle amber progress rail + 01/12 counter, G thumbnail grid, N speaker notes + live timer, F fullscreen, and dedicated @media print 1-slide-per-page PDF export.

- Audience: Electric mobility founders, industrial vehicle studios, climate-tech investors, and direct-to-consumer hardware launch teams.
- Goal: Deliver an unmistakably Scandinavian, investor-ready 16:9 e-bike launch keynote pairing crisp concrete studio photography with a live city-range simulator and clean PDF export.
- Tone: Architectural, effortless, climate-forward, precise — Copenhagen industrial mobility clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 mobility photographs from https://media.vibefather.ai/assets/62cd2a0c-25d6-4795-9482-ab9ba6c68339/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } printing exactly 1 clean 16:9 slide per page with controls hidden.
  - Centralize all 12 slides, range physics formulas, unit economics, and presenter notes in src/content.ts.

## Variables
- [BRAND] — Urban mobility brand name (default: "Vind Mobility"). Fictional Scandinavian urban e-bike brand
- [MODEL_NAME] — Commuter e-bike model (default: "Strata S1"). Fictional minimalist e-bike model name
- [CITY_HUB] — Flagship design city (default: "Copenhagen · Nordic Studio"). Mobility HQ city
- [RAISE_TARGET] — Series A raise size (default: "€12M"). Funding target
- [CONTACT_EMAIL] — Investor & press email (default: "briefing@vindmobility.example"). Fictional contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/electric-commuter-bicycle-launch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/electric-commuter-bicycle-launch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/electric-commuter-bicycle-launch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
