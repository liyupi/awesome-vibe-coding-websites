# Coworking Space Website

> Coworking site with membership plans, an interactive floor map of desk and room availability, amenities, events and a tour booking form.

<a href="https://vibefather.ai/templates/coworking-space-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coworking-space-website/1a775efd-34f1-4de9-b6d6-ac537cfa24e0/webp.3884b835df.webp" width="100%" alt="Coworking Space Website — Coworking Site with Floor Map built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coworking-space-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A single-page website for a coworking space: a hero with the space's promise over a wide lounge photograph and desks-from pricing; the centerpiece — an interactive floor map drawn as clean architectural linework, where hot desks, dedicated desks and private rooms are hoverable (availability tooltips) and clickable (selecting a spot for the tour); three membership plans with monthly and day-pass pricing; an amenities grid; four community events (weekday-named, no dates) with client-side RSVP; an honest 'sounds like' strip answering the noise question; and a tour booking form that carries the map selection through to a client-side confirmation. The default content follows an invented 40-desk space in a converted print works, but the structure suits any shared workspace: change the name, city, desk count and price base and every plan, zone and event still reads true. Availability on the map is clearly-labeled sample state, seeded locally. The look is warm workplace modern: off-white with walnut ink and one coral accent, Sora headlines over Albert Sans, generous cards and calm reveals. Photography shows desks, lounges and booths with no people. To adapt it, swap the variables and rewrite the copy in one content file.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coworking-space-website?case=1a775efd-34f1-4de9-b6d6-ac537cfa24e0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coworking-space-website/1a775efd-34f1-4de9-b6d6-ac537cfa24e0/shot_desktop.de6650756b.webp" width="100%" alt="Coworking Space Website — Riverside studio coworking, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Riverside studio coworking</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/coworking-space-website?case=1a775efd-34f1-4de9-b6d6-ac537cfa24e0&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coworking-space-website?case=3a3bbd03-44b1-4e7b-b983-ff6a98b520ee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coworking-space-website/3a3bbd03-44b1-4e7b-b983-ff6a98b520ee/shot_desktop.b3676ad9d9.webp" width="100%" alt="Coworking Space Website — Forty-desk coworking space, built by GLM-5.3 in ZCode"></a><br>
<b>Forty-desk coworking space</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/coworking-space-website?case=3a3bbd03-44b1-4e7b-b983-ff6a98b520ee&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[SPACE]` | Space name | The Print Works |
| `[CITY]` | City | Philadelphia, Pennsylvania |
| `[DESKS]` | Desk count | 40 |
| `[VIBE]` | Vibe phrase | warm, plant-heavy and quietly busy |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add coworking-space-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A neighborhood studio for freelancers: set SPACE and CITY to your name and street, DESKS to your real count, and swap the private rooms for sound booths on the floor map.
- A converted warehouse shared office: use VIBE to describe the building honestly, rewrite the noise strip for your actual sound levels, and adjust the three plans to your day-pass and monthly rates.
- A small-team coworking loft: lower DESKS to your capacity so zone tooltips stay true, trim the amenities grid to what you really offer, and rewrite the events for your own community nights.
- A coworking brand opening a second location: keep the layout, set SPACE and CITY for the new site, and rewrite the hero and tour reassurance so each location page reads as its own space.

## FAQ

### Is there a free coworking space website template I can build with AI?
Yes. The Coworking Space Website template on VibeFather is free, and its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. You can run the prompt in an AI coding agent and get a single-page site with a floor map, membership plans, amenities, events and a tour form. Commercial or client work needs Pro.

### What is the interactive floor map and how does it work?
The Coworking Space Website template draws the floor as architectural linework where hot desks, dedicated desks and private rooms are hoverable and clickable. Hovering shows an availability tooltip such as how many desks in a zone are free, and clicking selects that zone, which carries through to the tour booking form. The availability shown is clearly labeled sample state, seeded locally in the browser, so you replace it with your own zone counts.

### How do I change the space name, city and desk count in this template?
Set the four variables: SPACE for the space name, CITY for the location, DESKS for the total desk count and VIBE for the lowercase atmosphere phrase. They feed the wordmark, page title, hero, map zone capacities, plan availability lines, events and footer, and the email address and saved tour state derive from the space name. Then rewrite the copy in the single content file so headlines match your real space.

### What sections does the Coworking Space Website template include?
The Coworking Space Website template is one page with a hero showing desks-from pricing over a lounge photograph, the interactive floor map, three membership plans with monthly and day-pass pricing, an amenities grid, four community events with client-side RSVP, a strip that answers the noise question honestly, and a tour booking form that confirms in the browser. Everything runs client-side with no backend or external APIs.

### Can visitors actually book a tour or RSVP through the site?
No booking reaches a server. The Coworking Space Website template keeps the tour form, day selection and event RSVPs in browser storage, so a visitor picks a day and gets a client-side confirmation, and an RSVP toggles to Going with a count that updates. Nothing is submitted anywhere, so connect the form and RSVP actions to your own scheduling or mailing tool before you take real tours.

### How do I build a coworking space website template with AI?
Copy the prompt from this page or run npx vibefather add coworking-space-website, replace [SPACE], [CITY], [DESKS] and [VIBE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Coworking Space Website template demo?
The Riverside studio coworking case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Forty-desk coworking space case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Coworking Space Website template use?
Coworking Space Website is a single-page website template tailored for bookings & reservations and lead generation, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Coworking Space Website template for a client or a business?
The Coworking Space Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Coworking Space Website template work on mobile?
Yes. Every Coworking Space Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Coworking Space Website on VibeFather](https://vibefather.ai/templates/coworking-space-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
