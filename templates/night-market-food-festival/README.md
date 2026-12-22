# Night Market Food Festival

> Neon night-market page with a filterable vendor map, two-stage schedule, and token ticket tiers.

<a href="https://vibefather.ai/templates/night-market-food-festival?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/night-market-food-festival/8718dc13-d6ec-42cb-b2bf-a894c6a1525c/webp.9022dedcac.webp" width="100%" alt="Night Market Food Festival — Night Market with Vendor Map built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/night-market-food-festival?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Night Market Food Festival is a neon-night single-page template for an invented street-food market. The first screen is all atmosphere: a lantern-lit stall photograph after dusk under a deep indigo sky, a headline with one amber-glow word, and the market's hours and yard spelled out in chips. From there the page does a festival's real work — helping visitors plan a night and helping cooks apply for a stall.

The centerpiece is a code-drawn vendor map: a stylized top-down layout of the yard with two stages and eighteen numbered stalls, filterable by eight cuisine chips. Pins dim and glow as filters change, and tapping one opens a card with the vendor's signature dish and token price. A two-stage schedule lays out a typical weekend in weekday-pattern time blocks, a tickets section explains the three pass tiers and the token economy, and a vendor application form validates and saves locally with an honest demo note.

The look is one consistent dusk grade across six photographs: deep indigo ground, lantern amber, restrained neon pink, cream type, and CSS glow used sparingly on accents only. Bricolage Grotesque headlines over Plus Jakarta Sans body keep the night friendly rather than cyberpunk.

This template suits night markets, food-truck rallies, lantern festivals, and cultural street fairs. Swap the brand, city, venue, and hours to retune it; vendors, stalls, and the schedule are records in one content file. The stack is Vite, React, Tailwind, and Motion with self-hosted fonts, static output, no payments, no submissions, and nothing tied to a real calendar.

| | |
|---|---|
| Category | [Events & Communities](../../README.md#events--communities) |
| Site type | [Event](../../types/event.md), [Landing Page](../../types/landing-page.md) |
| Style | [Dark](../../styles/dark.md), [Playful](../../styles/playful.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 6 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/night-market-food-festival?case=8718dc13-d6ec-42cb-b2bf-a894c6a1525c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/night-market-food-festival/8718dc13-d6ec-42cb-b2bf-a894c6a1525c/shot_desktop.369bbb05fc.webp" width="100%" alt="Night Market Food Festival — Winter street-food market, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Winter street-food market</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/night-market-food-festival?case=8718dc13-d6ec-42cb-b2bf-a894c6a1525c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/night-market-food-festival?case=41a9fe20-4116-4101-afb8-1377e94718e4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/night-market-food-festival/41a9fe20-4116-4101-afb8-1377e94718e4/shot_desktop.2eeb9a4e11.webp" width="100%" alt="Night Market Food Festival — Lantern Row Night Market, built by GLM-5.3 in ZCode"></a><br>
<b>Lantern Row Night Market</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/night-market-food-festival?case=41a9fe20-4116-4101-afb8-1377e94718e4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Festival name | Lantern Row Night Market |
| `[CITY]` | City | Ashport |
| `[VENUE]` | Venue | the Old Cannery Yard |
| `[HOURS]` | Hours pattern | Fridays & Saturdays, 5 PM till late |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add night-market-food-festival` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A food-truck rally organizer: set [BRAND] and [VENUE], replace the eighteen stall records with your trucks, and swap cuisine chips for your lineup.
- A lantern or cultural street fair: keep the dusk palette, retune [CITY] and [HOURS], and rewrite vendor cards around craft stalls and performances.
- A neighborhood market association: use the two-stage schedule for music and demos, and point the vendor application at your own intake form.
- A seasonal pop-up market: change [HOURS] to your pattern, trim the ticket tiers to your entry model, and rewrite the FAQ for first-time visitors.

## FAQ

### How does the vendor map and cuisine filter work on the Night Market Food Festival template?
The Night Market Food Festival template draws its map in code: a stylized top-down view of the yard with two labeled stages and numbered pins for eighteen stalls, plus a tokens booth and first aid. Eight cuisine chips filter the pins — matches keep full opacity with an amber glow ring, non-matches fade to 25%, and tapping a pin opens a card with the vendor's signature dish and token price.

### Can I change the vendors, stalls and schedule to match my own market?
Vendors, stalls and schedule blocks are records in one content file, so you can rewrite names, cuisines, signature dishes, token prices and stall numbers without touching the layout. The two-stage schedule uses weekday-pattern time blocks for both stages. Change the brand, city, venue and hours variables and the dependent copy, storage key and map intro follow.

### What are the token ticket tiers and does the template take payments?
The Night Market Food Festival template explains three pass tiers and a token economy in a tickets section, with token prices shown on each vendor card. It is a static page: there are no payments, no submissions and nothing tied to a real calendar, so visitors read the tiers and plan their night rather than buying online.

### How does the vendor application form work if there is no backend?
The vendor application form validates entries and saves them to the browser's local storage under a key derived from the brand name, with an honest demo note on the page. Nothing is sent anywhere. To collect real applications you would connect the form to your own form service or mailing list after adapting the template.

### Is the Night Market Food Festival template free, and what do I need to run it?
The Night Market Food Festival template is free, and its prompt and DESIGN.md are licensed for personal, non-commercial use under CC BY-NC 4.0. Commercial or client use needs Pro, which also includes the demo source code. It builds to static files with Vite, React, Tailwind CSS and Motion, so it can be hosted anywhere that serves static sites.

### How do I build a night market food festival website template with AI?
Copy the prompt from this page or run npx vibefather add night-market-food-festival, replace [BRAND], [CITY], [VENUE] and [HOURS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Night Market Food Festival website template demo?
The Winter street-food market case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Lantern Row Night Market case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Night Market Food Festival website template use?
Night Market Food Festival is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Night Market Food Festival website template for a client or a business?
The Night Market Food Festival website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Night Market Food Festival website template work on mobile?
Yes. Every Night Market Food Festival build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Events & Communities](../../README.md#events--communities) · [Night Market Food Festival on VibeFather](https://vibefather.ai/templates/night-market-food-festival?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
