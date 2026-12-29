# Mobile Travel Packing Checklist App

> Calm frosted-daylight travel packing mini-app with climate/duration presets, live carry-on kg bar & quick-add.

<a href="https://vibefather.ai/templates/mobile-travel-packing-checklist-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-travel-packing-checklist-app/d33dcd7c-b18a-477a-b4b0-511233736604/webp.096a495726.webp" width="100%" alt="Mobile Travel Packing Checklist App — Calm Frosted Travel Packing &amp; Weight App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-travel-packing-checklist-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A mobile-first smart trip packing checklist and carry-on weight planner styled in a calm frosted-daylight minimal aesthetic. Crafted for frequent flyers, remote workers, weekend travelers, and utility mobile app makers, it pairs airy alabaster-sky surfaces, translucent frosted white cards, and razor-thin hairline borders with serene nordic-sky blue, eucalyptus-packed green, and warm carry-on caution amber cues. On viewports of 640px and below, the app fills the screen edge-to-edge as a thumb-friendly native mobile checklist with zero outer frame, sticky header, and a four-tab bottom navigation bar. On desktop viewports, the same interactive checklist sits inside a minimalist frosted architectural mobile viewport container alongside a synchronized carry-on weight overview rail mirroring active trip climate and duration presets, live packed count, remaining kilogram headroom, and cabin readiness. All interactions persist locally in localStorage with zero external network calls or calendar dates: switch trip-climate and duration preset chips to recalibrate clothing counts and target weight; monitor an animated segmented carry-on kilogram weight bar against selectable 7 kg, 10 kg, or 12 kg allowances; tap satisfying category cards across Clothing, Tech, Docs, and Toiletries to check off items or adjust quantities; inspect an interactive SVG packing cube weight blueprint with one-tap heavy-item trimming; and add custom items with instant gram presets. Swap the fictional app name, trip label, carry-on weight ceiling, climate tag, and cabin bag label from one content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-travel-packing-checklist-app?case=d33dcd7c-b18a-477a-b4b0-511233736604&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-travel-packing-checklist-app/d33dcd7c-b18a-477a-b4b0-511233736604/shot_desktop.f83e8ef83b.webp" width="100%" alt="Mobile Travel Packing Checklist App — PackLite minimalist carry-on planner, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>PackLite minimalist carry-on planner</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-travel-packing-checklist-app?case=d33dcd7c-b18a-477a-b4b0-511233736604&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Travel packing app brand name | PackLite |
| `[TRIP_NAME]` | Active fictional trip title | Kyoto Autumn Sprint |
| `[CARRYON_LIMIT]` | Default cabin carry-on weight limit | 10.0 kg |
| `[CLIMATE_PRESET]` | Default trip climate label | Temperate 16°C |
| `[BAG_SHELL]` | Default carry-on luggage label | 38L Cabin Roller |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add mobile-travel-packing-checklist-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A one-bag travel blogger: set the brand to your site name, rename the trip title to your next route and add your own gear as custom items with real gram weights.
- A remote work consultancy: relabel the trip title as a client deployment, keep the Tech category and swap the climate presets for office and travel modes.
- A hiking or trekking guide service: replace the cabin bag label with your pack name, set the weight allowance to your own limit and edit the add-ons for trail gear.
- A packing-list creator selling their own system: change the brand and climate presets, rewrite the category copy and use the custom item form to list your recommended kit.

## FAQ

### What can I change in the Mobile Travel Packing Checklist App without editing the layout?
The Mobile Travel Packing Checklist App template keeps its content in one content file. You can swap the brand name, trip title, default carry-on weight ceiling, climate preset and cabin bag label, along with the pre-populated packing items and their gram weights, climate and duration presets, the 7 kg, 10 kg and 12 kg allowance options and the common travel add-ons. Layout, colors, type and motion stay as described.

### How does the carry-on weight bar work in the Mobile Travel Packing Checklist App?
The Mobile Travel Packing Checklist App shows a segmented carry-on kilogram weight bar split by Clothing, Tech, Docs and Toiletries. You pick a 7 kg, 10 kg or 12 kg allowance, and each segment recalculates as you check items off or change quantities. The bar turns to a caution amber pill when you pass 85% of the limit and an overweight coral alert past 100%, with a trim suggestion to cut heavy items.

### Does the Mobile Travel Packing Checklist App save my packing list between visits?
The Mobile Travel Packing Checklist App stores everything locally in the browser, so packed items, quantities, custom added items, the active climate and duration presets, the chosen weight allowance, the bag tare weight mode and the Hide Packed toggle all come back when you reopen the page. It makes no external network calls and uses no calendar dates, so the list stays exactly as you left it.

### Can I add my own gear to the packing checklist?
Yes. The Mobile Travel Packing Checklist App has a quick-add screen where you name an item, choose a category and set a weight in grams, with instant gram presets for common gear. Custom items join the Clothing, Tech, Docs or Toiletries cards and count toward the carry-on weight bar and packed ratio just like the pre-populated items. There are also one-tap common travel add-ons for fast entry.

### Is the Mobile Travel Packing Checklist App template free to use?
The Mobile Travel Packing Checklist App template is free, and its prompt and design document are available for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs VibeFather Pro, which also gives you the full prompt and the source code of the live demo. The demo was built with Claude Opus 5.6 in Claude Code.

### How do I build a mobile travel packing checklist app template with AI?
Copy the prompt from this page or run npx vibefather add mobile-travel-packing-checklist-app, replace [BRAND], [TRIP_NAME], [CARRYON_LIMIT] and [CLIMATE_PRESET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Travel Packing Checklist App template demo?
The PackLite minimalist carry-on planner case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Travel Packing Checklist App template use?
Mobile Travel Packing Checklist App is a single-page website template tailored for data & metrics, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Mobile Travel Packing Checklist App template for a client or a business?
The Mobile Travel Packing Checklist App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Mobile Travel Packing Checklist App template work on mobile?
Yes. Every Mobile Travel Packing Checklist App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Travel Packing Checklist App on VibeFather](https://vibefather.ai/templates/mobile-travel-packing-checklist-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
