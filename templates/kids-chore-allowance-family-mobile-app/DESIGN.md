---
name: "Kids Chore Allowance Family Mobile App"
rounded: "none"
colors:
  sunny_cream_canvas: "#FFFBF2"
  warm_buttercream_stage: "#F6EFE0"
  crisp_chalk_card: "#FFFFFF"
  honey_sand_hairline: "#E6DAC4"
  deep_cocoa_ink: "#1F2430"
  slate_pebble_muted: "#5C6475"
  joyful_cobalt: "#2563EB"
  cobalt_mist_tint: "#E4EEFF"
  tangy_coral: "#F05A3E"
  coral_peach_tint: "#FFE9E3"
  fresh_mint_leaf: "#15996D"
  mint_dew_tint: "#DFF6EC"
  marigold_coin_gold: "#F4B41A"
typography:
  chunky_friendly_display_headings_jar_titles_and_greeting: { family: "Fredoka", weights: [500, 600, 700] }
  warm_humanist_chore_labels_buttons_and_parent_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  allowance_dollar_amounts_jar_totals_and_split_percentages: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Dual responsive mobile-app layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px side padding, zero outer frame, zero horizontal overflow, 86px bottom clearance above chunky fixed tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural showcase frame with a 340px companion Scenario Control Rail separated by a 40px gap."
radius: "32px outer neutral showcase frame on desktop (0px edge-to-edge on mobile <=640px), 24px chunky chore and jar cards, 18px tonal inset chips, 9999px pill buttons, mode switches, and coin badges."
---

# Kids Chore Allowance Family Mobile App — Design System

## Overview
An interactive mobile-first family chore checklist and kids allowance jar companion app for [BRAND] ([FAMILY_NAME]). Runs edge-to-edge on mobile (<=640px) and inside a sleek neutral framed mobile showcase with scenario controls on desktop (1440x900). Features playful chore cards with star-burst completion animations and cheerful Web Audio chimes, three animated Spend / Save / Give SVG coin jars with split-ratio payouts, a wish-list goal progress bar for [GOAL_ITEM], and a live Kid View vs Parent Approval mode switcher persisted to localStorage.

- Audience: Parents teaching children daily routines and allowance habits, indie makers launching family utility PWAs, and designers prototyping playful tonal consumer mobile apps.
- Tone: Sunny, encouraging, warm-humanist, and delightfully tactile — crystal-clear for young readers and calm, structured, and trustworthy for parents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunny Cream Canvas** `#FFFBF2` — Primary warm mobile app surface and main viewport backdrop
- **Warm Buttercream Stage** `#F6EFE0` — Desktop studio showcase background and subtle tonal strip tint
- **Crisp Chalk Card** `#FFFFFF` — Elevated chore cards, wish-list goal cards, and slide-up sheets
- **Honey Sand Hairline** `#E6DAC4` — Soft tactile card outlines, divider rules, and neutral desktop frame border
- **Deep Cocoa Ink** `#1F2430` — Chunky high-contrast WCAG AAA headlines, chore titles, and jar amounts
- **Slate Pebble Muted** `#5C6475` — Secondary helper text, chore time labels, and split-rule explanations
- **Joyful Cobalt** `#2563EB` — Primary hero accent: Save Jar fill, active navigation pill, and main action buttons
- **Cobalt Mist Tint** `#E4EEFF` — Tonal Save Jar container and selected filter pill background
- **Tangy Coral** `#F05A3E` — Secondary hero accent: Spend Jar fill, Parent Approval badges, and streak flame
- **Coral Peach Tint** `#FFE9E3` — Tonal Spend Jar container and pending parent approval banner
- **Fresh Mint Leaf** `#15996D` — Tertiary hero accent: Give Jar fill, approved chore checkmarks, and goal progress
- **Mint Dew Tint** `#DFF6EC` — Tonal Give Jar container and completed chore card highlight
- **Marigold Coin Gold** `#F4B41A` — Animated SVG coins, chore reward pills, and star-burst completion sparkles

## Typography
- **Chunky friendly display headings, jar titles, and greeting** — Fredoka (OFL), weights 500/600/700. Self-host the font files.
- **Warm humanist chore labels, buttons, and parent controls** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Allowance dollar amounts, jar totals, and split percentages** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Dual responsive mobile-app layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px side padding, zero outer frame, zero horizontal overflow, 86px bottom clearance above chunky fixed tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural showcase frame with a 340px companion Scenario Control Rail separated by a 40px gap.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn SVG illustrations in JarArt.tsx: smiling acorn-and-coin emblem, 2 expressive sibling avatars, 3 animated translucent glass coin jars with stacked gold coins and gently waving color fills, multi-star completion bursts, 6 playful chore stickers, and 4 wish-list item illustrations. Zero external images or stock photos.

## Shapes
- Border radius: 32px outer neutral showcase frame on desktop (0px edge-to-edge on mobile <=640px), 24px chunky chore and jar cards, 18px tonal inset chips, 9999px pill buttons, mode switches, and coin badges. (token: `none`)

## Components
- Dual-Mode Mobile Shell & Desktop Scenario Stage (Mobile <=640px: full-bleed column (`100vw`, `overflow-x-hidden`). Desktop >=641px: centered studio flex (`min-h-screen items-center justify-center gap-10 px-8 py-6`) cleanly framed inside 1440x900.)
- Chores View — Playful Chore Cards, Star-Burst & Kid/Parent Switch (Default Screen) (Generous vertical chore card stack (`12px` gaps, `16px` horizontal padding) with large >=48px thumb-friendly completion buttons.)
- Jars View — Three Animated Spend / Save / Give Coin Jars (3-column proportional SVG jar stage (`grid-cols-3 gap-2.5`) sized crisply for 390px mobile without text wrapping, above stacked split-rule and activity cards.)
- Goals View — Wish-List Goal Progress Bar & Reward Milestones (Hero goal card with integrated SVG art + progress bar above a compact list of secondary wish cards and full-width '+ Add Wish' pill.)
- Family View — Sibling Switcher & Parent Chore Studio (2-column sibling avatar selector cards above a clean rounded Parent Chore Creator card and compact settings strip.)

## Do's and Don'ts
- Don't: NEVER draw a recognizable commercial smartphone hardware silhouette (no iPhone notch, no Dynamic Island, no hardware side buttons, no trademarked home-bar clone) — on desktop use a clean neutral architectural showcase frame paired with interactive scenario controls; on mobile <=640px render 100% edge-to-edge native shell with zero outer frame.
- Don't: NEVER display calendar years or specific calendar month/day dates anywhere on the frontend UI, chore history, or allowance ledger; use only relative time-of-day groups (Morning, After School, Evening) and streak counters.
- Don't: Zero external network requests: no stock images, no CDN fonts, no external audio MP3/WAV files, and no backend API calls.
- Don't: Never mention real family-banking apps, kids debit card brands, fintech services, or competitor names anywhere.
- Don't: Never start with empty chore lists, zeroed jars, or empty goals; pre-populate both sibling profiles, 6 realistic chores (including pending approvals), active Spend/Save/Give jar balances, and wish-list goals immediately.
- Don't: Never hide elements behind opacity: 0 scroll triggers; ensure zero horizontal overflow at 390x844 and clean balanced framing at 1440x900.
- Don't: Build minified static output into dist/ with base: './', sourcemap: false, and zero console errors.

## Motion
- Playful star-burst SVG radial explosion (360ms cubic-bezier(0.22, 1, 0.36, 1)) around completed chore checkmarks.
- Animated coin-drop bounce (420ms staggered spring drop) into Spend, Save, and Give SVG jars when chores are approved or payday is triggered.
- Smooth pill glide (220ms) on Kid View / Parent Approval mode toggle and wish-list progress bar fill; degrades gracefully under prefers-reduced-motion.

## Imagery
100% pure code-drawn SVG illustrations in JarArt.tsx: smiling acorn-and-coin emblem, 2 expressive sibling avatars, 3 animated translucent glass coin jars with stacked gold coins and gently waving color fills, multi-star completion bursts, 6 playful chore stickers, and 4 wish-list item illustrations. Zero external images or stock photos.

## Tone
Sunny, encouraging, warm-humanist, and delightfully tactile — crystal-clear for young readers and calm, structured, and trustworthy for parents.

---
— Prompt by VibeFather · https://vibefather.ai/t/kids-chore-allowance-family-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
