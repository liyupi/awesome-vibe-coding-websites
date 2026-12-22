# Event Venue Website

> Single-page venue site with capacity tables, an interactive seating floor plan, gallery, packages and an availability enquiry.

<a href="https://vibefather.ai/templates/event-venue-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/event-venue-website/55deb35d-c175-4ce3-9130-c3c37a4b1d17/webp.b52df9cc21.webp" width="100%" alt="Event Venue Website — Event Venue with Floor Plan built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/event-venue-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page website for an event venue: the main hall set for dinner as the hero with the venue promise and an enquiry CTA; three spaces with capacity tables per configuration (banquet, theater, cocktail) and specs; an interactive virtual floor plan whose seating-mode switcher (banquet / classroom / cocktail) redraws table layouts live with capacity counts updating; a gallery of six photographs of the spaces set and empty; three packages with inclusions and hourly minimums; an availability enquiry (date-free window chips, guests stepper, event type) confirming client-side; a venue-manager portrait (AI-generated fictional person); and a logistics strip covering parking, accessibility, load-in and the noise curfew. The default content follows an invented converted-warehouse venue, but the structure suits any event space. The look is gallery modern: warm gallery-white and charcoal with a champagne accent, elegant serif headlines over a clean sans, drawn floor plans and generous spacing. Guest faces never appear — the rooms are photographed empty or artfully set. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Luxury](../../styles/luxury.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-venue-website?case=55deb35d-c175-4ce3-9130-c3c37a4b1d17&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-venue-website/55deb35d-c175-4ce3-9130-c3c37a4b1d17/shot_desktop.f7e843ca61.webp" width="100%" alt="Event Venue Website — Garden estate venue, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Garden estate venue</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/event-venue-website?case=55deb35d-c175-4ce3-9130-c3c37a4b1d17&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-venue-website?case=52beb175-42c7-4ba2-b6de-7cf4ab5a779a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-venue-website/52beb175-42c7-4ba2-b6de-7cf4ab5a779a/shot_desktop.b1c851bb0e.webp" width="100%" alt="Event Venue Website — Converted-warehouse venue, built by GLM-5.3 in ZCode"></a><br>
<b>Converted-warehouse venue</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/event-venue-website?case=52beb175-42c7-4ba2-b6de-7cf4ab5a779a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[VENUE]` | Venue name | The Foundry Hall |
| `[CITY]` | City | Providence, Rhode Island |
| `[STYLE_NOTE]` | Style note | warehouse light and long dinners |
| `[CURFEW]` | Noise curfew | midnight |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add event-venue-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A converted warehouse: set VENUE and CITY, keep the mezzanine line in the Main Hall plan, and rewrite the three spaces for your rooms and real capacity figures.
- A garden estate: set STYLE_NOTE to your grounds, swap the six gallery photos for lawn and marquee shots, and change the curfew line to your outdoor music cutoff.
- A corporate conference center: rename the three spaces to meeting rooms, replace the packages with day-delegate rates, and keep the classroom floor plan mode as the default.
- A pop-up events space: set CURFEW to your licence limit, shorten the packages to hourly hire, and update the logistics strip with your load-in and parking details.

## FAQ

### What does an event venue website template include?
The Event Venue Website template is a single page with three spaces, each with capacity tables for banquet, theater and cocktail setups, an interactive floor plan that redraws table layouts per seating mode, a six-photo gallery with lightbox, three packages with inclusions and hourly minimums, an availability enquiry form, a venue-manager note and a logistics strip covering parking, accessibility, load-in and the noise curfew.

### How does the interactive seating floor plan work?
The Event Venue Website floor plan is drawn inline as an SVG to scale for each space. Switching between banquet, classroom and cocktail modes glides the table blocks to new positions and the capacity readout counts up or down to the new headcount, so a planner can check whether their 120 guests fit before enquiring.

### What should I change first in the Event Venue Website template?
Set VENUE, CITY, STYLE_NOTE and CURFEW in the content file, then rewrite the headlines and paragraphs for your own rooms. Replace the capacity numbers, package inclusions and hourly minimums with your real figures, and swap the six gallery photographs for your own spaces. The layout, colors and motion stay as designed.

### How do I add a venue enquiry form that actually sends?
The Event Venue Website enquiry form confirms in the browser only and submits nothing. To receive enquiries, connect the form to your own form handler or mailing list, keeping the date-free window chips, guests stepper and event type fields. The form state already saves to local storage, so visitors keep their selections if they reload.

### Where can I see event space website examples built from this template?
Two live demos of the Event Venue Website template are published: a converted-warehouse venue built with GLM-5.3 in ZCode, and a garden estate venue built with DeepSeek V4.1 Flash in DeepSeek Harness. Both show the capacity tables, floor plan modes, gallery, packages and enquiry form working in a browser.

### How do I build an event venue website template with AI?
Copy the prompt from this page or run npx vibefather add event-venue-website, replace [VENUE], [CITY], [STYLE_NOTE] and [CURFEW] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Event Venue Website template demo?
The Garden estate venue case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Converted-warehouse venue case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Event Venue Website template use?
Event Venue Website is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Event Venue Website template for a client or a business?
The Event Venue Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Event Venue Website template work on mobile?
Yes. Every Event Venue Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Event Venue Website on VibeFather](https://vibefather.ai/templates/event-venue-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
