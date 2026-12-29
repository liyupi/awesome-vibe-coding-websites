# Kids Chore Allowance Family Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first family chore checklist and kids allowance jar companion app for [BRAND] ([FAMILY_NAME]). Runs edge-to-edge on mobile (<=640px) and inside a sleek neutral framed mobile showcase with scenario controls on desktop (1440x900). Features playful chore cards with star-burst completion animations and cheerful Web Audio chimes, three animated Spend / Save / Give SVG coin jars with split-ratio payouts, a wish-list goal progress bar for [GOAL_ITEM], and a live Kid View vs Parent Approval mode switcher persisted to localStorage.

- Audience: Parents teaching children daily routines and allowance habits, indie makers launching family utility PWAs, and designers prototyping playful tonal consumer mobile apps.
- Goal: Deliver an immediately joyful, ultra-readable, zero-friction chore and allowance app where completing chores, approving payouts, dropping coins into visual jars, and boosting wish-list goals feel tactile and celebratory with zero external assets.
- Tone: Sunny, encouraging, warm-humanist, and delightfully tactile — crystal-clear for young readers and calm, structured, and trustworthy for parents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fredoka (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts.
  - Import @fontsource/fredoka (500, 600, 700), @fontsource/plus-jakarta-sans (500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) locally in src/main.tsx.
  - Centralize variables ([BRAND], [BRAND_SLUG], [FAMILY_NAME], [KID_NAME], [GOAL_ITEM]), 2 sibling profiles ([KID_NAME] and Poppy), 6 pre-populated daily chores (2 approved, 2 waiting approval, 2 ready to complete), 3 coin jar balances, 3 wish-list goals, and split-rule presets in src/content.ts.
  - Create src/components/JarArt.tsx containing bespoke code-drawn SVG artwork: the friendly smiling acorn-and-coin emblem, 2 cute kid character avatar badges, 3 animated translucent glass coin jars (Spend in Coral, Save in Cobalt, Give in Mint) with layered gold coins and gentle liquid fill waves, multi-particle star-burst celebration SVG, chore topic stickers (bed, pet bowl, backpack, book, dishes, art desk), and 4 wish-list goal illustrations (cruiser bike, telescope, art chest, skate deck).
  - Create src/utils/chimes.ts using the Web Audio API to synthesize a cheerful ascending marimba star-burst chime on chore completion, crisp metallic coin-drop clinks on jar payout, and a joyful 3-note fanfare on wish-list goal completion, starting only after the first user gesture with an always-visible Mute/Unmute toggle.
  - Persist sibling profiles, chore statuses, jar balances, split ratios, wish-list goals, and active Kid/Parent mode in localStorage under [BRAND_SLUG]_family_v1 with a Reset Demo button.

## Variables
- [BRAND] — App name (default: "Acorn Jar"). Playful fictional name for the family chore and allowance companion app.
- [BRAND_SLUG] — Storage & app slug (default: "acorn-jar"). Lowercase identifier used for localStorage keys.
- [FAMILY_NAME] — Household label (default: "The Parkers"). Fictional family name shown in the family tab and desktop stage header.
- [KID_NAME] — Primary child name (default: "Milo"). Fictional child's first name shown in the chore greeting and jar ownership.
- [GOAL_ITEM] — Featured wish-list goal (default: "Forest Cruiser Bike"). Headline savings wish-list reward tracked in the goal progress card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kids-chore-allowance-family-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Sunny Cream Canvas `#FFFBF2` — Primary warm mobile app surface and main viewport backdrop
- Warm Buttercream Stage `#F6EFE0` — Desktop studio showcase background and subtle tonal strip tint
- Crisp Chalk Card `#FFFFFF` — Elevated chore cards, wish-list goal cards, and slide-up sheets
- Honey Sand Hairline `#E6DAC4` — Soft tactile card outlines, divider rules, and neutral desktop frame border
- Deep Cocoa Ink `#1F2430` — Chunky high-contrast WCAG AAA headlines, chore titles, and jar amounts
- Slate Pebble Muted `#5C6475` — Secondary helper text, chore time labels, and split-rule explanations
- Joyful Cobalt `#2563EB` — Primary hero accent: Save Jar fill, active navigation pill, and main action buttons
- Cobalt Mist Tint `#E4EEFF` — Tonal Save Jar container and selected filter pill background
- Tangy Coral `#F05A3E` — Secondary hero accent: Spend Jar fill, Parent Approval badges, and streak flame
- Coral Peach Tint `#FFE9E3` — Tonal Spend Jar container and pending parent approval banner
- Fresh Mint Leaf `#15996D` — Tertiary hero accent: Give Jar fill, approved chore checkmarks, and goal progress
- Mint Dew Tint `#DFF6EC` — Tonal Give Jar container and completed chore card highlight
- Marigold Coin Gold `#F4B41A` — Animated SVG coins, chore reward pills, and star-burst completion sparkles

### Typography
- Chunky friendly display headings, jar titles, and greeting: Fredoka (OFL), weights 500/600/700
- Warm humanist chore labels, buttons, and parent controls: Plus Jakarta Sans (OFL), weights 500/600/700
- Allowance dollar amounts, jar totals, and split percentages: JetBrains Mono (OFL), weights 500/600/700

### Layout & motion
- Spacing: Dual responsive mobile-app layout: on mobile (<=640px, verified at 390x844), edge-to-edge full-viewport native shell (w-full min-h-[100dvh], 16px side padding, zero outer frame, zero horizontal overflow, 86px bottom clearance above chunky fixed tab bar); on desktop (>=641px, verified at 1440x900), centered studio composition pairing a sleek 396x812px (max-h-[calc(100vh-48px)]) neutral architectural showcase frame with a 340px companion Scenario Control Rail separated by a 40px gap.
- Radius: 32px outer neutral showcase frame on desktop (0px edge-to-edge on mobile <=640px), 24px chunky chore and jar cards, 18px tonal inset chips, 9999px pill buttons, mode switches, and coin badges.
- Motion: Playful star-burst SVG radial explosion (360ms cubic-bezier(0.22, 1, 0.36, 1)) around completed chore checkmarks.
- Motion: Animated coin-drop bounce (420ms staggered spring drop) into Spend, Save, and Give SVG jars when chores are approved or payday is triggered.
- Motion: Smooth pill glide (220ms) on Kid View / Parent Approval mode toggle and wish-list progress bar fill; degrades gracefully under prefers-reduced-motion.
- Imagery: 100% pure code-drawn SVG illustrations in JarArt.tsx: smiling acorn-and-coin emblem, 2 expressive sibling avatars, 3 animated translucent glass coin jars with stacked gold coins and gently waving color fills, multi-star completion bursts, 6 playful chore stickers, and 4 wish-list item illustrations. Zero external images or stock photos.

## Pages & Sections
### [BRAND] — Kids Chore & Allowance Companion (`index.html`)
1. **Dual-Mode Mobile Shell & Desktop Scenario Stage** — Responsive shell built for touch first and effortless desktop previewing. On mobile (<=640px): renders strictly edge-to-edge (`w-full min-h-[100dvh]`) on Sunny Cream (`#FFFBF2`) with zero outer bezel; features a sticky compact header showing `[BRAND]` smiling acorn SVG mark, an instant tactile **`Kid` / `Parent` segmented toggle**, and a Web Audio chime mute button, paired with a chunky fixed bottom tab bar (`Chores`, `Jars`, `Goals`, `Family`) with `>=48px` touch targets and pill active indicators. On desktop (>=641px): presents a Warm Buttercream (`#F6EFE0`) studio stage with subtle cobalt and peach ambient washes, placing the live interactive mobile app inside a sleek neutral architectural showcase frame (`396px` wide, `1.5px` `#E6DAC4` border, crisp light top mini-status strip — strictly NO iPhone notch, NO Dynamic Island, NO commercial smartphone hardware silhouette) next to a clean `340px` Scenario Control Rail. The Scenario Rail offers `[BRAND]` + `[FAMILY_NAME]` title card, 4 one-click scenario presets (`Kid Chore Checklist`, `Parent Approval Queue`, `Payday Coin Drop`, `Wish-List 92% Almost There`), tab sync pills, sound chime toggle, `Reset Demo` action, and subtle `[CREDIT]` link.
   Layout: Mobile <=640px: full-bleed column (`100vw`, `overflow-x-hidden`). Desktop >=641px: centered studio flex (`min-h-screen items-center justify-center gap-10 px-8 py-6`) cleanly framed inside 1440x900.
   Motion: 220ms spring glide on mode switch and tab pills; zero layout shift when switching Kid vs Parent mode.
2. **Chores View — Playful Chore Cards, Star-Burst & Kid/Parent Switch (Default Screen)** — Opens immediately vibrant and pre-populated inside the mobile screen. Top hero card adapts instantly to the active mode: in **Kid View**, displays `[KID_NAME]`'s SVG avatar, chunky Fredoka greeting (`Let's Earn Stars, [KID_NAME]!`), `5-Day Streak` coral badge, `+$11.50 Earned` coin pill, and a playful progress strip (`4 of 6 Done Today`); in **Parent Approval Mode**, shifts smoothly to a Coral Peach (`#FFE9E3`) approval header showing `2 Chores Waiting for Your Check` with an instant **`Approve All (+$4.00)`** cobalt pill button. Below sit time-of-day filter pills (`All`, `Morning`, `After School`, `Evening`) and 6 chunky rounded white chore cards (`#FFFFFF` with `#E6DAC4` border) featuring custom SVG topic stickers and bold monospace reward tags: *Make Bed & Fluff Pillows* (`$1.50 · Approved`), *Feed Cinnamon the Dog* (`$2.00 · Approved`), *Pack Backpack & Bottle* (`$1.50 · Pending Parent`), *20-Min Reading Corner* (`$2.50 · Pending Parent`), *Rinse Dinner Plates* (`$2.00 · Tap to Complete`), and *Tidy Drawing Desk* (`$2.50 · Tap to Complete`). In Kid View, tapping an open chore fires an animated SVG star-burst right over the button, plays a joyful marimba chime, and moves it to `Waiting for Parent`. In Parent View, tapping `Approve` drops its reward automatically into the 3 coin jars and triggers a celebratory confirmation toast.
   Layout: Generous vertical chore card stack (`12px` gaps, `16px` horizontal padding) with large >=48px thumb-friendly completion buttons.
   Motion: 360ms multi-star SVG burst + button scale pop on completion; crisp green checkmark settle on approval.
3. **Jars View — Three Animated Spend / Save / Give Coin Jars** — Accessible via the `Jars` tab. Features a unified total-balance header (`$66.00 Total in [KID_NAME]'s Jars`) and the hero centerpiece: **3 visual interactive SVG glass coin jars** arranged in a crisp 3-column showcase row (`Spend` in Tangy Coral `#F05A3E` with `$14.50`, `Save` in Joyful Cobalt `#2563EB` with `$42.00`, `Give` in Fresh Mint `#15996D` with `$9.50`). Each SVG jar displays glass specular reflections, a gently rippling colored level fill, stacked shiny marigold coins (`#F4B41A`) whose count updates dynamically with the balance, and its split percentage pill (`50%`, `35%`, `15%`). Directly beneath sit tactile action buttons: **`Drop $5 Payday`** (triggers animated falling coins into all 3 jars simultaneously with synthesized coin-clink chimes), **`Transfer Coins`** (opens a clean bottom sheet to move money between jars or log a fun spend treat), and interactive **Split Rule Chips** (`50/35/15 Balanced`, `30/60/10 Super Saver`, `40/35/25 Big Giver`). Bottom section lists recent dateless jar activity (`Approved: Feed Dog +$2.00`, `Weekly Payday Split +$8.00`, `Save Jar Boost +$5.00`).
   Layout: 3-column proportional SVG jar stage (`grid-cols-3 gap-2.5`) sized crisply for 390px mobile without text wrapping, above stacked split-rule and activity cards.
   Motion: 420ms staggered falling SVG coin bounce into each jar + smooth animated fill height glide.
4. **Goals View — Wish-List Goal Progress Bar & Reward Milestones** — Accessible via the `Goals` tab. Anchored by a standout Cobalt Mist (`#E4EEFF`) **Featured Wish-List Card** for `[GOAL_ITEM]` (`$42.00 / $60.00 · 70% Funded · $18.00 to go`), paired with a bespoke SVG cruiser-bike illustration, a chunky rounded progress bar marked with 4 star milestone ticks (`25%`, `50%`, `75%`, `Goal!`), and a prominent **`Boost +$5 from Save Jar`** button that transfers real funds from the Save Jar, animates the progress bar forward, and triggers a full star-burst fanfare once 100% funded. Below sit 2 additional wish-list cards (`Glow Planetarium Kit · $24.00` funded from Save, and `Shelter Puppy Treats · $15.00` funded from the Mint Give Jar!) with `Make Star Goal` toggles, plus a chunky **`+ Add Wish`** button opening a slide-up sheet where kids choose an SVG illustration (Bike, Telescope, Art Chest, Skate Deck), name, target cost, and jar source.
   Layout: Hero goal card with integrated SVG art + progress bar above a compact list of secondary wish cards and full-width '+ Add Wish' pill.
   Motion: 320ms elastic progress bar fill transition and star-confetti burst at 100%.
5. **Family View — Sibling Switcher & Parent Chore Studio** — Accessible via the `Family` tab. Top card shows `[FAMILY_NAME]` sibling switcher pills (**[KID_NAME]** · Age 8 and **Poppy** · Age 6) with distinct custom SVG character avatars — switching kids loads that child's own chore list, jar balances, and wish-list goals live! Below sits the **Parent Quick-Add Chore Card** (chore title input, time-of-day pills, reward selector `$1.00 / $1.50 / $2.00 / $3.00`, and sticker picker) allowing parents to immediately add a new task to the active child's board. Footer utility card provides Allowance Split summary, Sound Chimes toggle, and `Reset Demo Data` action.
   Layout: 2-column sibling avatar selector cards above a clean rounded Parent Chore Creator card and compact settings strip.
   Motion: Smooth 200ms profile transition and instant confirmation pill when adding a chore.

## Assets
- font: Install @fontsource/fredoka, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono via npm and import locally in src/main.tsx. Zero CDN links.
- icon: Use lucide-react (ISC) for bottom navigation tabs, sound mute toggle, star/sparkle markers, lock/shield parent mode icons, and transfer arrows.
- image: All smiling acorn brand art, sibling character avatars, animated Spend/Save/Give SVG glass coin jars, falling coins, star-burst particle sprays, chore topic stickers, and wish-list item illustrations are drawn purely as inline SVG in src/components/JarArt.tsx. Zero external images or audio files.

## Don'ts
- NEVER draw a recognizable commercial smartphone hardware silhouette (no iPhone notch, no Dynamic Island, no hardware side buttons, no trademarked home-bar clone) — on desktop use a clean neutral architectural showcase frame paired with interactive scenario controls; on mobile <=640px render 100% edge-to-edge native shell with zero outer frame.
- NEVER display calendar years or specific calendar month/day dates anywhere on the frontend UI, chore history, or allowance ledger; use only relative time-of-day groups (Morning, After School, Evening) and streak counters.
- Zero external network requests: no stock images, no CDN fonts, no external audio MP3/WAV files, and no backend API calls.
- Never mention real family-banking apps, kids debit card brands, fintech services, or competitor names anywhere.
- Never start with empty chore lists, zeroed jars, or empty goals; pre-populate both sibling profiles, 6 realistic chores (including pending approvals), active Spend/Save/Give jar balances, and wish-list goals immediately.
- Never hide elements behind opacity: 0 scroll triggers; ensure zero horizontal overflow at 390x844 and clean balanced framing at 1440x900.
- Build minified static output into dist/ with base: './', sourcemap: false, and zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/kids-chore-allowance-family-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
