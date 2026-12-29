# Mobile Address Picker Cascader Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Mobile 3-Level Region/City/District Cascading Address Picker Sheet UI component centered on a calm frosted-daylight studio backdrop (#F5F7FA). The component features smooth horizontal sliding column tabs (Region -> City -> District) with a spring-animated active underline, instant full-path fuzzy search with substring highlighting, quick recent-location shortcut chips, postal/delivery zone metadata, an animated check confirmation pill state, synthesized Web Audio tactile ticks, and a compact floating Controls/Code pill at fixed bottom-4 right-4 marked with data-vf-stage-chrome.

- Audience: Mobile web developers, checkout engineers, and design-system architects building fast hierarchical location pickers in React.
- Goal: Deliver a Pro-grade, drop-in 3-level mobile cascading picker with butter-smooth directional column transitions, zero-latency path search, and copyable typed TSX code.
- Tone: Calm, structured, precise, and effortlessly scannable—prioritizing clarity, spatial orientation, and single-thumb speed.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so the static bundle runs cleanly from any subpath without shipping source maps.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource/jetbrains-mono in src/main.tsx with zero external CDN links.
  - Keep all copy, hierarchical 3-level Region -> City -> District geographic datasets (6 regions, 18+ cities, 75+ districts with postal codes and service tags), recent-location shortcuts, and copyable TSX snippets centralized in src/content.ts.
  - Implement synthesized Web Audio subtle step ticks, clear pops, and a crisp two-note confirmation chime in src/lib/sound.ts unlocked strictly on first user gesture.
  - Build the reusable primitive in src/components/AddressCascaderSheet.tsx with clean typed props (regions, value, onChange, onConfirm, recentLocations, density) matching the Code drawer snippet.

## Variables
- [BRAND] — Fictional commerce or logistics brand name (default: "Parcelia Market"). Shown subtly in the sheet context badge and confirmation receipt.
- [SHEET_TITLE] — Primary header inside the address picker sheet (default: "Select Delivery Area"). Concise 2-4 word title at the top of the sheet.
- [SEARCH_PLACEHOLDER] — Placeholder inside the instant path search input (default: "Search region, city, or district..."). Guides instant full-path filtering.
- [CTA_LABEL] — Label on the primary confirmation button (default: "Confirm Delivery Area"). Triggered once all 3 levels are chosen.
- [ZONE_BADGE] — Positive zone status tag shown on express districts (default: "Same-Day Zone"). Short non-dated delivery capability tag.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-address-picker-cascader-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-address-picker-cascader-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-address-picker-cascader-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
