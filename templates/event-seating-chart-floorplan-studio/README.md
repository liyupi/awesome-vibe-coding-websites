# Event Seating Chart Floorplan Studio <sup>PRO</sup>

> Warm-editorial venue seating floorplan studio with drag-to-seat tables, dietary/conflict rules, smart auto-seat and print manifests.

<a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/event-seating-chart-floorplan-studio/3bdd6e80-76b3-4aac-a0c0-20688140d8b0/webp.e2cb55843d.webp" width="100%" alt="Event Seating Chart Floorplan Studio — Venue Floorplan &amp; Guest Seating Studio built by GPT-6.3 Astra and GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A refined warm-editorial hospitality floorplan and guest seating assignment studio for galas, weddings, and executive conferences. Features an interactive scaled venue blueprint canvas populated with draggable and rotatable round banquet tables (6–12 seats), rectangular estate tables, head table, stage, dance floor, bar, and greenery with snap-to-grid and aisle clearance rulers. Synchronized with a rich 96-guest RSVP roster supporting group tags (VIP, Family, Engineering, Press, Partners), dietary flags (Standard, Vegetarian, Vegan, Gluten-Free, Nut Allergy), keep-together and keep-apart constraint alerts, direct drag-or-click guest-to-seat assignment, and a one-click constraint-aware Smart Auto-Seat solver. Includes a live Kitchen Meal & Dietary Tally view, three curated venue presets (Conservatory Gala, Executive Summit Dinner, Courtyard Reception), Undo/Redo with localStorage persistence, and true offline export to high-DPI Table Map PNG/SVG, printable alphabetical Escort Card Lists and Table-by-Table Kitchen Dietary Manifests (`@media print` PDF), and CSV.

| | |
|---|---|
| Category | [Events & Communities](../../README.md#events--communities) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Event](../../types/event.md) |
| Style | [Editorial](../../styles/editorial.md), [Luxury](../../styles/luxury.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?case=3bdd6e80-76b3-4aac-a0c0-20688140d8b0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-seating-chart-floorplan-studio/3bdd6e80-76b3-4aac-a0c0-20688140d8b0/shot_desktop.dcd6f18c70.webp" width="100%" alt="Event Seating Chart Floorplan Studio — Salle &amp; Seat — Executive Summit Dinner, built by GPT-6.3 Astra in Codex"></a><br>
<b>Salle &amp; Seat — Executive Summit Dinner</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?case=3bdd6e80-76b3-4aac-a0c0-20688140d8b0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?case=e150bf22-4066-4c6e-9f7f-2bbe76d3653b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-seating-chart-floorplan-studio/e150bf22-4066-4c6e-9f7f-2bbe76d3653b/shot_desktop.68bbeac1a8.webp" width="100%" alt="Event Seating Chart Floorplan Studio — TableCraft — Conservatory Gala (96 Guests), built by GLM-5.4 in ZCode"></a><br>
<b>TableCraft — Conservatory Gala (96 Guests)</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?case=e150bf22-4066-4c6e-9f7f-2bbe76d3653b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Seating studio brand name | TableCraft |
| `[EVENT_NAME]` | Default event name | Botanical Conservatory Gala |
| `[VENUE_NAME]` | Hall or venue name | Glasshouse Pavilion |
| `[CAPACITY_NOTE]` | Summary capacity badge | 96 Guests · 10 Tables |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A wedding coordinator: set BRAND to your planning studio, then load the Conservatory Gala preset and swap the sample guests for the couple's real RSVP list and dietary notes.
- A boutique hotel banqueting team: use VENUE_NAME for your ballroom, keep the Executive Summit preset and adjust the round table sizes to match your room's fixed capacity.
- A conference organizer: relabel the group tags for your tracks and sponsors, then use the Keep Apart notes for competing exhibitors and the Kitchen Tally for speaker dietary needs.
- A freelance event designer: keep the Courtyard Reception preset as a portfolio piece, replace EVENT_NAME and CAPACITY_NOTE with a past client event and export the map for your case study.

## FAQ

### How does the Smart Auto-Seat solver handle guests who must sit together or stay apart?
The Event Seating Chart Floorplan Studio reads the Keep Together and Keep Apart notes in the guest roster, then places unseated guests at open chairs while honoring those pairs. A split couple or a VIP pair that cannot be grouped is flagged in terracotta so you can move a chair or swap a guest. You can still drag or click any guest to a seat yourself after the solver runs.

### Can I print a kitchen dietary manifest and escort cards from the seating chart?
Yes. The Event Seating Chart Floorplan Studio includes a print stylesheet that outputs the venue map, an alphabetical guest escort list and a table-by-table kitchen dietary manifest, with the editing controls hidden. You can also export the table map as a high-DPI PNG or SVG, and download the guest and table roster as CSV, all without a network connection.

### What do I change first to make this seating studio my own event brand?
Set BRAND to your studio or venue name, EVENT_NAME to the gala or dinner title, VENUE_NAME to the room label on the floorplan, and CAPACITY_NOTE to your guest and table count. Those four variables sit in the content file, so the headlines, floorplan label and capacity badge update together. After that, replace the sample guest roster and the three venue presets with your own tables and guests.

### Which venue layouts come with the Event Seating Chart Floorplan Studio template?
The Event Seating Chart Floorplan Studio ships with three complete presets: Conservatory Gala, Executive Summit Dinner and Courtyard Reception. Each preset includes a full room layout with round banquet tables, a head table, stage, dance floor, bar and greenery, plus a populated guest roster. You can switch between presets to see how the same seating rules behave in a different room shape.

### Can I use the Event Seating Chart Floorplan Studio for client weddings and galas?
Commercial and client use of the Event Seating Chart Floorplan Studio needs a Pro membership, which also gives you the full prompt and the demo source code. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only. With Pro, a planner can rebrand the studio for each client event and export the maps, escort lists and kitchen manifests to hand over.

### How do I build an event seating chart floorplan studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add event-seating-chart-floorplan-studio, replace [BRAND], [EVENT_NAME], [VENUE_NAME] and [CAPACITY_NOTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Event Seating Chart Floorplan Studio website template demo?
The Salle & Seat — Executive Summit Dinner case was built by GPT-6.3 Astra in Codex; the TableCraft — Conservatory Gala (96 Guests) case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Event Seating Chart Floorplan Studio website template use?
Event Seating Chart Floorplan Studio is a single-page website template tailored for bookings & reservations and showcasing work, built with React and Tailwind CSS and drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Event Seating Chart Floorplan Studio website template free to use?
Event Seating Chart Floorplan Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Event Seating Chart Floorplan Studio website template work on mobile?
Yes. Every Event Seating Chart Floorplan Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Events & Communities](../../README.md#events--communities) · [Event Seating Chart Floorplan Studio on VibeFather](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
