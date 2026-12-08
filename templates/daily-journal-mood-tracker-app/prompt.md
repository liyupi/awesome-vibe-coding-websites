# Daily Journal Mood Tracker App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene, warm-linen zero-bezel mobile-first Daily Reflection Journal & Mood Tracker PWA featuring a 5-mood & energy check-in composer, guided writing prompt shuffle, searchable Timeline feed, interactive 12-week SVG Mood Mosaic Heatmap, habit correlation insights, JSON export, and full localStorage persistence.

- Audience: Mindful daily journalers, indie wellness founders, and mobile web designers crafting warm, private offline-first personal utility PWAs.
- Goal: Make logging a 60-second daily reflection feel calm, tactile, and deeply rewarding as visual mood patterns emerge over weeks.
- Tone: Warm archival stationery—unhurried, human, serene botanical tones, and zero clinical dashboard coldness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Journal app name (default: "FolioDay"). Invented warm daily reflection & mood PWA
- [GREETING_NAME] — User first name (default: "Maya"). Name displayed in quiet daily greeting
- [DAILY_GOAL_WORDS] — Gentle writing cue (default: "80 words"). Soft reflection target badge
- [DEFAULT_PROMPT] — Initial reflection prompt (default: "What gave you quiet energy today, and what drained it?"). Starter guided reflection question
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/daily-journal-mood-tracker-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- linen-paper `#F7F4EE` — Warm archival stationery mobile canvas
- card-cream `#FFFFFF` — Elevated reflection cards, composer & bottom nav
- espresso-ink `#1E1B18` — Primary journal headings & prose
- taupe-muted `#6B645B` — Timestamps, word counts & secondary cues
- mood-sage `#4A7C59` — Radiant & Grounded positive botanical tokens
- mood-ochre `#C88A3B` — Reflective & warm sunset highlight
- mood-slate `#64748B` — Stretched & Weary soft cool tokens

### Typography
- Greeting, prompts & reflection entry titles: Fraunces (OFL), weights 400/500/600
- Journal prose, mood chips & navigation: Plus Jakarta Sans (OFL), weights 400/500/600
- Streak counts, word counters & relative day stamps: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: True zero-bezel mobile-first PWA filling 390x844 edge-to-edge and centered calmly at max-w-[440px] on 1440x900 desktop (NO fake iPhone border/notch), with 64px bottom tab bar and >= 44px touch targets.
- Radius: 16px soft paper cards, full pill mood & habit tags.
- Motion: Gentle spring highlight when tapping a botanical mood token
- Motion: Smooth tile selection preview when tapping any day cell on the 12-week SVG Mood Heatmap
- Imagery: Pure refined botanical editorial UI: 5 custom crisp SVG botanical mood glyphs, interactive 12-week SVG Mood Mosaic Grid (84 seeded + live cells), and clean horizontal habit-correlation bars. Zero external photos.

## Pages & Sections
### FolioDay — Daily Reflection Journal & Mood Tracker (`index.html`)
1. **Zero-Bezel App Shell & 4-Tab Bottom Dock** — Warm top header showing [BRAND], streak flame pill ('11-day streak'), and JSON Export button. Fixed bottom 4-tab bar: `Today`, `Timeline`, `Insights`, and `Prompts`.
   Layout: Edge-to-edge mobile layout on 390x844 and centered max-w-[440px] warm stationery column on desktop (zero fake phone bezel).
2. **Today Tab — 5-Mood Check-In, Habit Tags & Guided Reflection** — Quiet Fraunces greeting ('Evening, [GREETING_NAME]'), tactile 5-Mood horizontal selector (Radiant / Grounded / Reflective / Stretched / Weary with custom minimal SVG icons), Energy slider (1-5), multi-select Context Tags (Deep Work, Morning Walk, Reading, Good Sleep, Friends, Coffee, Outdoors, Creative), Shuffle Prompt card starting with [DEFAULT_PROMPT], freeform reflection textarea with live word counter vs [DAILY_GOAL_WORDS], and 'Save Today's Entry' button appending straight to localStorage.
   Layout: Calm single-column mobile card stack fitting naturally without cramped inputs.
3. **Timeline Tab — Searchable Journal Archive** — Live search input + mood filter chips over 10 richly written seeded journal entries plus all user-created entries (relative stamps like 'Today · Evening', 'Yesterday', '3 days ago' — zero calendar years), displaying mood pill, energy dots, tags, full reflection prose, and clean Delete / Favorite star toggle.
   Layout: Airy editorial vertical feed with crisp hairline dividers.
4. **Insights Tab & Prompt Library Tab** — Insights Tab features: (1) Interactive 12-Week SVG Mood Mosaic Heatmap (84 color-coded tiles—tapping any tile reveals its exact mood, energy, tags, and note snippet below!); (2) Mood Distribution bar chart; (3) Top Positive Factors correlation card showing which habits most strongly correlate with Radiant/Grounded days (computed dynamically from stored entries!). Prompts Tab lists 12 curated reflection prompts categorized by Clarity, Gratitude, and Unwinding with one-tap 'Write With This Prompt' jumping directly to Today.
   Layout: Clean mobile analytical cards with zero horizontal overflow.

## Assets
- font: Self-host @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/ibm-plex-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for PenLine, BookOpen, BarChart2, Sparkles, Search, Shuffle, Download, Star, Trash2, and Check

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- Do not render a fake iPhone bezel, notch, or status bar mockup—build a true zero-bezel edge-to-edge mobile PWA.
- Do not mention real journaling or mood-tracking apps (no Day One, Daylio, Stoic, Bearable, Reflectly, Apple Journal).
- Do not display specific calendar years in entry dates, heatmaps, or footers (use 'Today · Evening', 'Yesterday', 'Day 84').
- Do not leave the 12-week Mood Heatmap static—tapping tiles must inspect the day's mood/note and saving a Today entry must immediately update the latest heatmap tile and Insights counts.

---
— Prompt by VibeFather · https://vibefather.ai/t/daily-journal-mood-tracker-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
