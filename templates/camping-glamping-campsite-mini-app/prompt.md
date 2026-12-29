# Camping & Glamping Campsite Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first forest glamping dome, riverside pitch, and campfire gear rental booking mini-app located in [VALLEY_REGION] at [ELEVATION]. On viewports <=640px it runs as a full-bleed edge-to-edge native mobile shell; on desktop (>640px) it presents a refined framed interactive mobile showcase paired with a synchronized field-guide overview rail. Core experiences include an interactive vector campsite meadow SVG map separating lakeside pitches, pine groves, and geodesic domes, campfire and stargazing gear bundle add-ons (Grill Kit, Telescope, Firewood), a dark-sky stargazing weather forecast, slide-up trip checkout, and a digital perforated gate check-in pass persisted in localStorage.

- Audience: Weekend campers, stargazers, couples booking boutique glamping domes, and independent campground hosts offering curated gear rentals.
- Goal: Let guests inspect and pick a specific lakeside or pine pitch on an illustrated meadow map, toggle campfire and telescope gear bundles, check Bortle sky clarity, confirm a stay, and open an offline gate pass.
- Tone: Warm, tactile, grounded, editorial field-guide clarity with serene woodland craft and zero loud promotional clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets work on any static subpath.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external font links.
  - Centralize all campground variables, 6 meadow pitches with map SVG coordinates, 6 gear bundle add-ons, stargazing hourly telemetry, and gate pass details in src/content.ts.
  - Persist selected pitch, stay nights, guest count, gear rental quantities, active booking pass, and campfire checklist in localStorage keyed from [BRAND].
  - Sync active tab views via hash routes (#/map, #/gear, #/sky, #/pass), defaulting to #/map when opened without a hash.

## Variables
- [BRAND] — Campground brand name (default: "Pinecrest Camp"). Fictional forest glamping and campsite name shown in the masthead and gate pass.
- [VALLEY_REGION] — Forest valley or basin (default: "Alder Creek Valley"). Fictional valley name displayed in the top location pill and meadow cartography.
- [ELEVATION] — Campground elevation (default: "1,420 m"). Elevation metric shown beside the valley title and in the stargazing weather card.
- [RANGER_HOST] — Camp host or ranger name (default: "Clara Jensen"). Fictional on-site camp host listed on the sky advisory and gate check-in pass.
- [TRAILHEAD_ROAD] — Access road address (default: "740 Old Mill Creek Rd"). Invented trailhead access road printed on the digital gate pass and check-in note.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/camping-glamping-campsite-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/camping-glamping-campsite-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/camping-glamping-campsite-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
