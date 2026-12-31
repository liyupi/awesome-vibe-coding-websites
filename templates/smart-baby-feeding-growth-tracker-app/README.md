# Baby Feeding & Growth Tracker App

> Gentle newborn feeding, 24h rhythm ring, live timers, SVG growth curves, and printable pediatrician brief.

<a href="https://vibefather.ai/templates/smart-baby-feeding-growth-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/smart-baby-feeding-growth-tracker-app/fdd3325c-137d-4a61-95ee-1a5871286ee7/webp.e9a908fec7.webp" width="100%" alt="Baby Feeding &amp; Growth Tracker App — Warm Minimalist Baby Feeding &amp; Growth App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/smart-baby-feeding-growth-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Smart Baby Feeding & Growth Tracker App is a soothing, one-handed newborn feeding, sleep rhythm, and infant growth percentile web app crafted for tired parents logging routines around the clock. Designed as a true responsive mobile web application with zero fake phone frames, it adapts effortlessly across every screen: phones under 768px get a thumb-friendly bottom tab bar, compact one-tap live timer tiles, and slide-up entry sheets, while tablets and desktop screens expand into a fixed left navigation rail with a balanced multi-column dashboard. Its warm oatmeal-paper canvas, tactile stationery cards, honey-apricot feeding accents, twilight-indigo sleep arcs, and optional low-glare nursery night mode keep late-night check-ins calm and legible. The home screen opens pre-populated with realistic infant care logs anchored by an interactive 24-hour circular SVG daily rhythm clock ring that plots sleep intervals, feeding sessions, and diaper changes around a single scannable dial. Parents can start live Left/Right nursing or nap stopwatches, record bottle volumes in milliliters or ounces, toggle gentle synthesized Web Audio tactile clicks, inspect smooth SVG weight and length percentile curves across weekly check-ins, and generate a structured, copyable, print-ready pediatrician visit summary with custom doctor questions. Every metric stays mathematically synchronized from a single localStorage state store, and all fictional names, milestones, and clinic details live in src/content.ts for effortless customization.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Minimal](../../styles/minimal.md), [Tactile](../../styles/tactile.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/smart-baby-feeding-growth-tracker-app?case=fdd3325c-137d-4a61-95ee-1a5871286ee7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/smart-baby-feeding-growth-tracker-app/fdd3325c-137d-4a61-95ee-1a5871286ee7/shot_desktop.d9534463f9.webp" width="100%" alt="Baby Feeding &amp; Growth Tracker App — Newborn Feeding &amp; Growth Log, built by GPT-6.3 Astra in Codex"></a><br>
<b>Newborn Feeding &amp; Growth Log</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/smart-baby-feeding-growth-tracker-app?case=fdd3325c-137d-4a61-95ee-1a5871286ee7&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | App Name | CradleNote |
| `[BABY_NAME]` | Baby Name | Milo Chen |
| `[BABY_AGE_WEEKS]` | Current Age in Weeks | 14 |
| `[PEDIATRICIAN_NAME]` | Pediatrician Name | Dr. Claire Morales, MD |
| `[CLINIC_NAME]` | Pediatric Practice Name | Meadowbrook Pediatrics |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add smart-baby-feeding-growth-tracker-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A postpartum doula or night nanny: set the brand to your practice, add each client's baby name and age, and print the visit summary as a hand-off sheet for parents.
- A pediatric clinic giving new families a logging tool: set the clinic and pediatrician names, then adjust the default doctor questions to match your intake routine.
- A twin or multi-caregiver household: rename the baby profile, add a second set of logs, and use the nursing and nap timers to track who fed last.
- A parenting app founder validating a concept: set the brand, replace the seeded logs with your own sample week, and test the rhythm ring and growth curves before building further.

## FAQ

### Is the Baby Feeding & Growth Tracker App template free to use?
The Baby Feeding & Growth Tracker App template is free to use for personal, non-commercial projects under CC BY-NC 4.0, and every DESIGN.md on VibeFather is free as well. Commercial and client work needs Pro, which also includes the full prompt and the demo source code. The template has 4 pages and the demo was built by GPT-6.3 Astra in Codex.

### Where do I change the baby name, brand and pediatrician in this tracker?
All variable-driven names live in one content file. Set the app name, baby name, current age in weeks, pediatrician name and clinic name in the variables block, then rewrite the seeded logs, weekly growth measurements and default doctor questions in the same file. The navigation, growth charts and printed visit summary all read from there, so one edit updates every view.

### How does the 24-hour rhythm ring show sleep, feeds and diapers?
The Today dashboard plots a circular SVG dial where sleep intervals appear as twilight-indigo arcs, nursing and bottle sessions as honey-apricot arcs and ticks, and diaper changes as sage green markers. Selecting a legend filter animates the arc opacity and highlight radius, and the center readout shows the detail for the selected event, all derived from the same stored logs.

### Can I print or share a pediatrician visit summary from the app?
The Pediatrician Visit Summary view builds a structured brief from the stored logs: total sleep, feed counts, nursing minutes, bottle volumes, diaper counts and the latest growth percentiles, plus any custom doctor questions you add. It is copyable and print-ready through a dedicated print stylesheet, so the sheet fits a page without the navigation rail.

### Does the tracker need a backend or account to store feeding and growth data?
The Baby Feeding & Growth Tracker App stores everything in the browser's localStorage, with no backend, server code or external APIs. Every daily total and growth curve is derived from that single state store, so the numbers stay consistent across the Today, log, growth and visit views. Clearing browser data clears the logs, so back up anything you want to keep.

### How do I build a baby feeding & growth tracker app template with AI?
Copy the prompt from this page or run npx vibefather add smart-baby-feeding-growth-tracker-app, replace [BRAND], [BABY_NAME], [BABY_AGE_WEEKS] and [PEDIATRICIAN_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Baby Feeding & Growth Tracker App template demo?
The Newborn Feeding & Growth Log case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Baby Feeding & Growth Tracker App template use?
Baby Feeding & Growth Tracker App is a 4-page website template tailored for data & metrics and health, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Baby Feeding & Growth Tracker App template for a client or a business?
The Baby Feeding & Growth Tracker App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Baby Feeding & Growth Tracker App template work on mobile?
Yes. Every Baby Feeding & Growth Tracker App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Baby Feeding & Growth Tracker App on VibeFather](https://vibefather.ai/templates/smart-baby-feeding-growth-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
