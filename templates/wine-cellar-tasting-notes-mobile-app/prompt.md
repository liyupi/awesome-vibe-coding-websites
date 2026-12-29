# Wine Cellar Tasting Notes Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first personal wine cellar rack inventory, 5-axis tasting radar journal, food-pairing matcher, and drinking-window companion app for [COLLECTOR_NAME]'s [CELLAR_ROOM] held at [VAULT_CLIMATE] ([SOMMELIER_NOTE]). At viewports <=640px it runs completely edge-to-edge as a native mobile shell; on desktop (>640px) it renders a clean minimalist framed interactive mobile showcase beside a synchronized sommelier overview rail. Core workflows include an interactive 4x6 cellar rack slot visualizer (A1–D6) with color-coded bottle capsules, an interactive SVG 5-axis tasting profile radar (Body, Tannin, Acidity, Fruit, Oak) with live sliders and aroma tags, interactive food-pairing chips with custom glassware SVG silhouettes and seasonal drinking windows ('Peak Window: Ready Now' / 'Hold 2–4 Seasons' — zero calendar years), and a slide-up bottle tasting log drawer backed by localStorage with zero external network calls.

- Audience: Private wine collectors tracking cellar racks at home, sommelier enthusiasts recording structured tasting notes, and hospitality mobile UX teams.
- Goal: Let collectors locate any bottle by rack slot in seconds, log structured 5-axis flavor profiles on warm-paper tasting cards, choose the right ready-to-drink bottle for tonight's dish, and keep cellar counts current without ever touching a spreadsheet.
- Tone: Refined, cellar-quiet, tactile, scholarly yet inviting — blending a dark subterranean vault with warm cotton-paper tasting notes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly with zero source maps.
  - Import @fontsource/playfair-display (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables, 14 pre-seeded fictional cellar bottles mapped across a 4x6 rack grid (slots A1–D6, with wine style Red/White/Sparkling/Amber, fictional estate name, parcel lot designation with zero calendar years, drinking window status 'Peak Window: Ready Now' / 'Hold 2–4 Seasons' / 'Hold 4–6 Seasons', serving temp, decant minutes, 5-axis scores Body/Tannin/Acidity/Fruit/Oak, aroma chips, 100-pt personal score, and tasting prose), food-pairing catalog with pairing rules, and glassware SVG metadata in src/content.ts.
  - Persist cellar rack inventory, active selected bottle slot, custom 5-axis radar edits, toggled aroma notes, custom tasting entries, and consumed/added bottle counts in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/cellar, #/tasting, #/pairings, #/journal), defaulting cleanly to #/cellar when opened without a hash.

## Variables
- [BRAND] — Wine cellar companion brand name (default: "CellarLedger"). Fictional personal wine cellar and tasting notes app name shown in header and overview rail.
- [CELLAR_ROOM] — Personal wine cellar label (default: "Vault Reserve · 24-Slot Rack"). Fictional vault subtitle displayed under the brand header and on the cellar overview.
- [VAULT_CLIMATE] — Cellar temperature and humidity pill (default: "12.8°C · 68% RH"). Optimal wine storage telemetry pill displayed in the top bar.
- [COLLECTOR_NAME] — Cellar owner display name (default: "Clara Vance"). Fictional private collector credited on the tasting journal ledger.
- [SOMMELIER_NOTE] — Subheading motto on desktop showcase (default: "Parcel Lot & Peak Window Journal"). Short editorial caption shown on the desktop overview rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/wine-cellar-tasting-notes-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/wine-cellar-tasting-notes-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/wine-cellar-tasting-notes-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
