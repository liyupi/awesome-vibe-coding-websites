# Mobile Interactive Seat Mini Selector <sup>PRO</sup>

> Zero-chrome dark mobile theater and rail seat matrix with curved screen arc, spring seat pills, VIP tiers, and live total bar.

<a href="https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-interactive-seat-mini-selector/61f4d46c-3b79-49e2-a6cb-54783cf2c855/webp.254b6fb0ed.webp" width="100%" alt="Mobile Interactive Seat Mini Selector — Dark Mobile Interactive Seat Matrix UI built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Interactive Seat Mini Selector is a standalone, zero-chrome ticketing component crafted for mobile cinema bookings, boutique concert halls, and express rail apps. Centered on a deep obsidian studio canvas with zero outer navigation or marketing clutter, the card opens in an immediately recognizable active state with a luminous curved SVG screen arc casting a subtle glow over a precision dark seat matrix. Distinct visual tiers separate Standard seats, Amber VIP Lounge seats, Occupied seats, and Electric Cobalt selected seats, each responding to taps with crisp spring scale feedback and optional browser-synthesized Web Audio pops. As seats are picked or toggled off, animated seat code pills pop smoothly into the live selection tray alongside an automatically updated total price bar and interactive seat-hold confirmation state. A compact bottom-right Controls and Code pill lets designers and frontend engineers switch between Theater Hall and Express Rail seat layouts, adjust the maximum selectable seat limit, toggle tactile sound, or copy clean React and Tailwind source code directly into production mobile projects with zero horizontal overflow at 390px.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dark](../../styles/dark.md), [Precision Dark SaaS](../../styles/precision-dark-saas.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?case=61f4d46c-3b79-49e2-a6cb-54783cf2c855&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-interactive-seat-mini-selector/61f4d46c-3b79-49e2-a6cb-54783cf2c855/shot_desktop.0d0b76f2c5.webp" width="100%" alt="Mobile Interactive Seat Mini Selector — Lumenhall Cinema Seat Map, built by GPT-6.3 Astra in Codex"></a><br>
<b>Lumenhall Cinema Seat Map</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?case=61f4d46c-3b79-49e2-a6cb-54783cf2c855&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Venue or transit brand name | Lumenhall |
| `[EVENT_TITLE]` | Screening or route title | Nocturne in 70mm |
| `[SESSION_TAG]` | Session time & hall badge | 19:45 · Hall 04 |
| `[STANDARD_PRICE]` | Standard seat unit price (USD) | 16 |
| `[VIP_PRICE]` | VIP seat unit price (USD) | 22 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique concert hall: set [BRAND] to the venue, [EVENT_TITLE] to the performance, and [VIP_PRICE] to your lounge ticket, keeping the Amber VIP tier.
- An express rail operator: switch to the Express Rail layout, set [EVENT_TITLE] to the route and [SESSION_TAG] to the coach, then reprice Standard seats.
- A festival cinema programmer: set [STANDARD_PRICE] and [VIP_PRICE] per screening, rename the hall badge, and lower the maximum selectable seats for small rooms.
- A product designer demoing a booking flow: keep the default brand, adjust the seat limit and sound toggle, and copy the React and Tailwind source into a prototype.

## FAQ

### How do I change the seat prices and venue name in the Mobile Interactive Seat Mini Selector?
The Mobile Interactive Seat Mini Selector keeps every editable default in one content file. Set [BRAND] to your venue or transit name, [EVENT_TITLE] to your screening or route, [SESSION_TAG] to the time and hall badge, then set [STANDARD_PRICE] and [VIP_PRICE] to your dollar amounts. The seat matrix, tiers, selected pills and live total bar all read from those values, so the price bar updates automatically.

### Can I switch the seat map between a theater hall and a train carriage layout?
Yes. The Mobile Interactive Seat Mini Selector ships with two seat layouts: a theater hall grid and a narrower express rail layout. The Controls pill in the bottom-right corner switches between Theater Hall and Express Rail, lets you adjust the maximum number of selectable seats, and toggles the tactile sound. Both layouts stay inside the mobile frame with no horizontal overflow at 390px.

### Does the seat selector make sound when someone taps a seat?
The Mobile Interactive Seat Mini Selector synthesizes its own audio with the browser Web Audio API, so there are no sound files to host. Standard seat picks, VIP Lounge picks, deselections and occupied-seat taps each get a distinct short tone, unlocked on the first tap. You can switch the sound off entirely from the Controls pill if you want a silent booking flow.

### Can I use the seat selector inside my own ticketing app or client project?
The Mobile Interactive Seat Mini Selector is a Pro template, so commercial and client use is covered with Pro membership, which also includes the full prompt and the demo source code. The component is self-contained and the Controls pill copies clean React and Tailwind CSS source you can paste into a production mobile project. Free templates and every DESIGN.md are for personal, non-commercial use only.

### What do I change first to make this seat selector look like my own cinema or rail brand?
Start with [BRAND], [EVENT_TITLE] and [SESSION_TAG] in the content file so the header reads as your venue, then set [STANDARD_PRICE] and [VIP_PRICE] to your real ticket prices. After that, adjust the tier colors so Standard, Amber VIP Lounge, occupied and selected seats match your palette, and confirm the seat count and maximum selectable limit suit your room or carriage.

### How do I build a mobile interactive seat mini selector website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-interactive-seat-mini-selector, replace [BRAND], [EVENT_TITLE], [SESSION_TAG] and [STANDARD_PRICE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Interactive Seat Mini Selector website template demo?
The Lumenhall Cinema Seat Map case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Interactive Seat Mini Selector website template use?
Mobile Interactive Seat Mini Selector is a single-page website template tailored for bookings & reservations and selling online, built with React, Tailwind CSS and Motion and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Interactive Seat Mini Selector website template free to use?
Mobile Interactive Seat Mini Selector is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Interactive Seat Mini Selector website template work on mobile?
Yes. Every Mobile Interactive Seat Mini Selector build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Interactive Seat Mini Selector on VibeFather](https://vibefather.ai/templates/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
