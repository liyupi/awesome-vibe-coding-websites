# Smart Vitamin & Pill Tracker App

> Serene warm-paper daily vitamin and pill tracker with refill alerts, 30-day heatmap, and printable summary.

<a href="https://vibefather.ai/templates/smart-medication-vitamin-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/smart-medication-vitamin-tracker-app/dfb95d78-a30a-4258-8151-22855b35904a/webp.cc5c2ebae8.webp" width="100%" alt="Smart Vitamin &amp; Pill Tracker App — Warm Paper Daily Vitamin &amp; Pill Tracker App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/smart-medication-vitamin-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Smart Vitamin & Pill Tracker App is a calm, warm-paper mobile-first web application crafted for anyone managing daily vitamins, supplements, or routine medications without noisy clinical clutter. Designed around tactile ceramic surfaces, linen ivory paper tones, botanical sage completion accents, and apothecary terracotta low-supply warnings, the layout adapts natively from a phone bottom tab bar to a tablet icon rail and desktop workspace with zero fake smartphone frames. The opening screen presents today's segmented ritual across Morning, Midday, Evening, and Bedtime blocks, complete with code-drawn SVG pill, capsule, softgel, and amber dropper icons, physical spring checkmark detents, and optional soft Web Audio click feedback. Checking off a dose automatically updates the daily progress ring, deducts from that bottle's inventory in the Apothecary Cabinet, triggers refill countdown notices when supply drops to seven days or fewer, and syncs directly with the rolling 30-day adherence heatmap. When a slot runs late, a calm missed-dose guidance sheet offers practical spacing notes and lets users log a late intake or safely skip without shame. A dedicated Clinician Summary view compiles the full active regimen, timing notes, and 30-day consistency table with a clean print stylesheet for one-click PDF handoffs alongside local JSON and CSV backups. All seed formulas, adherence history, and copy reside in a single src/content.ts module backed by localStorage persistence.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Minimal](../../styles/minimal.md), [Warm Paper](../../styles/warm-paper.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/smart-medication-vitamin-tracker-app?case=dfb95d78-a30a-4258-8151-22855b35904a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/smart-medication-vitamin-tracker-app/dfb95d78-a30a-4258-8151-22855b35904a/shot_desktop.6030b8d1e9.webp" width="100%" alt="Smart Vitamin &amp; Pill Tracker App — Daily Wellness Vitamin Routine, built by GPT-6.3 Astra in Codex"></a><br>
<b>Daily Wellness Vitamin Routine</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/smart-medication-vitamin-tracker-app?case=dfb95d78-a30a-4258-8151-22855b35904a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App brand name | Verve Dose |
| `[BRAND_SLUG]` | Lowercase identifier slug | verve-dose |
| `[MEMBER_NAME]` | Profile holder name | Clara Lin |
| `[CLINIC_LABEL]` | Printable summary subtitle | Annual Wellness Visit Summary |
| `[DAILY_GOAL_NOTE]` | Short daily routine intention | Steady energy, bone support, and restful sleep |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add smart-medication-vitamin-tracker-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A caregiver managing a parent's routine: set MEMBER_NAME to them, add their prescriptions to the Apothecary Cabinet and print the Clinician Summary before appointments.
- A sports nutrition coach: rename the brand, swap the seed supplements for your athletes' stack and use the 30-day heatmap as a shared consistency check.
- A small apothecary or supplement shop: set BRAND and DAILY_GOAL_NOTE to your store's voice and list your own products with realistic bottle counts and refill thresholds.
- A designer building a health app portfolio piece: keep the warm-paper palette, change MEMBER_NAME and CLINIC_LABEL, and add a few custom doses to show the missed-dose guidance sheet.

## FAQ

### How does the Smart Vitamin & Pill Tracker App handle refill alerts and supply counts?
The Smart Vitamin & Pill Tracker App deducts one dose from a bottle's remaining count each time you check off a supplement in the Today routine, and the Apothecary Cabinet view shows each bottle's fill level. When a bottle drops to seven days of supply or fewer, a terracotta refill countdown badge appears, and restocking buttons add 30, 60 or 90 doses to that bottle.

### What is the 30-day adherence heatmap and how is it calculated?
The adherence view in the Smart Vitamin & Pill Tracker App shows a rolling 30-day grid of day tiles shaded from empty paper to full botanical sage, with a saffron tier for partial days. Each tile reflects the doses you checked off or skipped, so the heatmap and the daily progress ring always agree because both read the same stored routine history.

### Can I print or export a summary to bring to my doctor?
The Smart Vitamin & Pill Tracker App includes a Clinician Summary view that compiles your active regimen, timing notes and a 30-day consistency table, styled with a print stylesheet so it fits cleanly on letter or A4 paper as a PDF. The same view offers local JSON and CSV backups, and the subtitle is set by the CLINIC_LABEL variable.

### Where is my supplement data stored, and can I reset it?
The Smart Vitamin & Pill Tracker App keeps everything in your browser's localStorage under a key based on BRAND_SLUG, with no backend, accounts or external APIs. Taken and skipped doses, bottle counts, added supplements and the sound preference persist between visits, and a one-click reset restores the default seed routine and adherence history.

### Is the Smart Vitamin & Pill Tracker App free, and what do I change first to make it my own?
The Smart Vitamin & Pill Tracker App is a free template whose prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, while commercial or client use needs Pro. Start by editing the brand name, BRAND_SLUG, MEMBER_NAME, CLINIC_LABEL and DAILY_GOAL_NOTE, then replace the seed supplements and guidance copy in the single content module.

### How do I build a smart vitamin & pill tracker app template with AI?
Copy the prompt from this page or run npx vibefather add smart-medication-vitamin-tracker-app, replace [BRAND], [BRAND_SLUG], [MEMBER_NAME] and [CLINIC_LABEL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Smart Vitamin & Pill Tracker App template demo?
The Daily Wellness Vitamin Routine case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Smart Vitamin & Pill Tracker App template use?
Smart Vitamin & Pill Tracker App is a 4-page website template tailored for data & metrics and health, built with React and Tailwind CSS and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Smart Vitamin & Pill Tracker App template for a client or a business?
The Smart Vitamin & Pill Tracker App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Smart Vitamin & Pill Tracker App template work on mobile?
Yes. Every Smart Vitamin & Pill Tracker App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Smart Vitamin & Pill Tracker App on VibeFather](https://vibefather.ai/templates/smart-medication-vitamin-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
