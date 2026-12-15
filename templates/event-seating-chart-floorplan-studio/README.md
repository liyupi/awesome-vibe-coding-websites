# Event Seating Chart Floorplan Studio <sup>PRO</sup>

> Warm-editorial venue seating floorplan studio with drag-to-seat tables, dietary/conflict rules, smart auto-seat and print manifests.

<a href="https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/event-seating-chart-floorplan-studio/e150bf22-4066-4c6e-9f7f-2bbe76d3653b/webp.85b5ad8260.webp" width="100%" alt="Event Seating Chart Floorplan Studio — Venue Floorplan &amp; Guest Seating Studio built by GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

A refined warm-editorial hospitality floorplan and guest seating assignment studio for galas, weddings, and executive conferences. Features an interactive scaled venue blueprint canvas populated with draggable and rotatable round banquet tables (6–12 seats), rectangular estate tables, head table, stage, dance floor, bar, and greenery with snap-to-grid and aisle clearance rulers. Synchronized with a rich 96-guest RSVP roster supporting group tags (VIP, Family, Engineering, Press, Partners), dietary flags (Standard, Vegetarian, Vegan, Gluten-Free, Nut Allergy), keep-together and keep-apart constraint alerts, direct drag-or-click guest-to-seat assignment, and a one-click constraint-aware Smart Auto-Seat solver. Includes a live Kitchen Meal & Dietary Tally view, three curated venue presets (Conservatory Gala, Executive Summit Dinner, Courtyard Reception), Undo/Redo with localStorage persistence, and true offline export to high-DPI Table Map PNG/SVG, printable alphabetical Escort Card Lists and Table-by-Table Kitchen Dietary Manifests (`@media print` PDF), and CSV.

| | |
|---|---|
| Category | [Events & Communities](../../README.md#events--communities) |
| Site type | [Event](../../types/event.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Editorial](../../styles/editorial.md), [Luxury](../../styles/luxury.md), [Minimal](../../styles/minimal.md) |
| Effects | Drag & Physics, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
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

- A wedding coordinator: set [EVENT_NAME] to the couple's names and [VENUE_NAME] to the reception hall, then load the Courtyard Reception preset and replace the roster with the real guest list.
- A conference producer: use the Executive Summit Dinner preset, rename the groups to sponsor, speaker and press tiers, and print the table manifest for the venue's catering team.
- A boutique hotel banquet team: set [BRAND] to the hotel, keep the Conservatory Gala preset as your house layout, and swap the 96 sample guests for each booking's RSVP list.
- A gala fundraiser: set [CAPACITY_NOTE] to your donor count, tag major donors as VIP, add keep-apart notes for rival tables, and export the escort list for the welcome desk.

## FAQ

### How do I turn the Event Seating Chart Floorplan Studio into a seating chart for my own wedding?
The Event Seating Chart Floorplan Studio is built around four variables: [BRAND], [EVENT_NAME], [VENUE_NAME] and [CAPACITY_NOTE]. Set [BRAND] to your planning name, [EVENT_NAME] to your wedding, [VENUE_NAME] to your hall and [CAPACITY_NOTE] to your guest and table count, then rewrite the headlines and labels in the content file to match. The 96-guest roster, groups, dietary flags and keep-together and keep-apart notes are sample data you replace with your own guest list.

### Can the seating studio catch dietary requirements and guests who must not sit together?
The Event Seating Chart Floorplan Studio flags dietary needs with Standard, Vegetarian, Vegan, Gluten-Free and Nut Allergy indicators on every seat, and it raises terracotta conflict alerts when a Keep Apart pair lands at the same table or a Keep Together couple or VIP group is split. The live Kitchen Meal and Dietary Tally then counts meals and allergies table by table, so the kitchen manifest and the seating plan stay in agreement.

### What does the Smart Auto-Seat button actually do in the floorplan studio?
Smart Auto-Seat places the guests who are still unseated while honoring your Keep Together pairs and avoiding your Keep Apart conflicts. It works on top of whatever you have already arranged by hand, so you can seat VIPs and family yourself, run auto-seat for the rest, then drag or click any guest to a different open chair. Undo and redo cover every change, and the layout persists in the browser between visits.

### How do I export and print the seating chart, escort cards and kitchen manifest?
The Event Seating Chart Floorplan Studio exports the venue map as a high-DPI SVG or PNG, the guest and table roster as CSV, and uses a dedicated print stylesheet to produce an alphabetical escort card list plus a table-by-table kitchen dietary manifest as a PDF. All exports work offline from the browser, with the interface chrome hidden on print, so you can hand the manifest to the kitchen and the escort list to the front desk.

### Can I use the Event Seating Chart Floorplan Studio for client events if I am an event planner?
Yes, with Pro. The Event Seating Chart Floorplan Studio is a Pro template: the brief, stack and variables are public, the full prompt is for Pro members, and the source code of the demos comes with Pro, which covers commercial and client work. Free template prompts and every DESIGN.md are licensed for personal, non-commercial use only. Planners can rebrand it per client through the variables and content file.

### How do I build an event seating chart floorplan studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add event-seating-chart-floorplan-studio, replace [BRAND], [EVENT_NAME], [VENUE_NAME] and [CAPACITY_NOTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Event Seating Chart Floorplan Studio website template demo?
The TableCraft — Conservatory Gala (96 Guests) case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added.

### What tech stack and pages does the Event Seating Chart Floorplan Studio website template use?
Event Seating Chart Floorplan Studio is a single-page website template tailored for showcasing work and bookings & reservations, built with React and Tailwind CSS and drag & physics and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Event Seating Chart Floorplan Studio website template free to use?
Event Seating Chart Floorplan Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Event Seating Chart Floorplan Studio website template work on mobile?
Yes. Every Event Seating Chart Floorplan Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Events & Communities](../../README.md#events--communities) · [Event Seating Chart Floorplan Studio on VibeFather](https://vibefather.ai/templates/event-seating-chart-floorplan-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
