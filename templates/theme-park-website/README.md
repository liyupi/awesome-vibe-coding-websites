# Theme Park Website

> A candy-colored theme park site with a filterable illustrated map and a plan-your-day checklist.

<a href="https://vibefather.ai/templates/theme-park-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/theme-park-website/0cc7257f-810d-4e76-8c56-b2266bd8db0c/webp.bdba2c1ef3.webp" width="100%" alt="Theme Park Website — Theme Park with Ride Map built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/theme-park-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A theme park site built entirely from flat, candy-colored code — no photographs anywhere. Cream ground, bubblegum pink, sky blue, lemon and mint zones, chunky rounded Fredoka headlines, and grape-ink text. The hero is the park itself: an illustrated map drawn in SVG with four colored districts, flat-vector landmarks — a wheel, a looping coaster, a carousel — and fourteen ride dots that pop in on load. Filters for thrill level and height requirement sit on the map and re-light the dots and the ride list together; clicking a dot opens a ride card with its zone, thrill meter, height chip and an add-to-my-day button. The ride list mirrors the map in chunky cards with tiny drawn icons; tickets compare a day pass, a season pass (flagged the pick) and a family four, with demo buy buttons that say plainly that no ticketing is connected. A sample hours-and-shows strip runs parade and stunt-dive times as static copy, and the plan-your-day checklist turns tapped rides and shows into a saved, reorderable itinerary with a small confetti pop — local storage only, honestly noted. Every height requirement, hour and show time is labeled sample data. Motion is bouncy but polite — springy reveals, popping dots, one confetti burst per add — with calm fallbacks under prefers-reduced-motion and keyboard-operable filters. Swap park name, town, day-pass price and ride count in one content file; the second demo case turns the park into a water park with splash zones.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Playful](../../styles/playful.md), [Bento Grid](../../styles/bento.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/theme-park-website?case=0cc7257f-810d-4e76-8c56-b2266bd8db0c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/theme-park-website/0cc7257f-810d-4e76-8c56-b2266bd8db0c/shot_desktop.1043596bd8.webp" width="100%" alt="Theme Park Website — Water park, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Water park</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/theme-park-website?case=0cc7257f-810d-4e76-8c56-b2266bd8db0c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/theme-park-website?case=bf2e8074-0d03-4681-82dc-4207924654cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/theme-park-website/bf2e8074-0d03-4681-82dc-4207924654cb/shot_desktop.67919e204d.webp" width="100%" alt="Theme Park Website — Theme park, built by GLM-5.3 in ZCode"></a><br>
<b>Theme park</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/theme-park-website?case=bf2e8074-0d03-4681-82dc-4207924654cb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Park name | Jubilee Junction |
| `[CITY]` | Town | Fernhollow |
| `[TICKET_DAY]` | Day pass price | $58 |
| `[RIDES]` | Ride count | 24 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add theme-park-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A family fun center: set BRAND to your venue, swap the coaster and wheel rides for go-karts, mini golf and arcade, and keep the height filter for younger guests.
- A seasonal fair or carnival: use the four zones as grounds, set the hours strip to your gate and show times, and point the day pass at your gate price.
- A water park: rename the zones to splash areas, replace ride icons with slides and pools, and rewrite the thrill levels for wave pool and drop slides.
- A resort with attractions: add your hotel and dining to the shows strip, set TICKET_DAY to a resort day pass, and keep the saved itinerary as a guest planner.

## FAQ

### Is there a free theme park website template I can build with AI?
Yes. The Theme Park Website on VibeFather is a free template, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. It builds a single-page park site with an illustrated SVG map, filterable ride dots, ticket comparison, a shows strip and a saved plan-your-day checklist. Commercial or client work needs Pro.

### How do I change the park name, town, ticket price and ride count on this theme park site?
Set BRAND to your park name, CITY to your town, TICKET_DAY to your day-pass price and RIDES to your total ride count in the single content file. The wordmark, hero headline, page title, footer, hero stat row and tickets comparison all read from those values, so one edit updates the whole page.

### Can I turn this theme park template into a water park website?
Yes. The second live demo shows the same template built as a water park by DeepSeek V4.1 Flash in DeepSeek Harness, with splash zones in place of the four ride districts. You keep the map, filters, ticket comparison and plan-your-day checklist, and rewrite the zone names, ride names, blurbs and ticket copy in the content file to match.

### How does the filterable park map and plan-your-day checklist work?
The map is one illustrated SVG with four colored zones and fourteen ride dots. Thrill level and height requirement filters dim non-matching dots and ride cards together, and tapping a dot opens a ride card with its zone, thrill meter, height chip and add-to-my-day button. Added rides and shows become a reorderable itinerary saved in local storage, with a confetti pop per add.

### Are the ride heights, show times and ticket buttons real on this theme park website?
No. Every height requirement, hour and show time is labeled sample data, and the ticket buttons are demo buttons that say plainly no ticketing is connected. The plan-your-day checklist saves only to local storage in the visitor's browser. Replace the sample values in the content file with your real ones before the page goes in front of guests.

### How do I build a theme park website template with AI?
Copy the prompt from this page or run npx vibefather add theme-park-website, replace [BRAND], [CITY], [TICKET_DAY] and [RIDES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Theme Park Website template demo?
The Water park case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Theme park case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Theme Park Website template use?
Theme Park Website is a single-page website template tailored for selling online and fun & play, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Theme Park Website template for a client or a business?
The Theme Park Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Theme Park Website template work on mobile?
Yes. Every Theme Park Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Theme Park Website on VibeFather](https://vibefather.ai/templates/theme-park-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
