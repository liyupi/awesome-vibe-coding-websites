# Metro Rail Commuter Pass Mini-App

> Swiss frosted-daylight city metro arrival, 6-car crowding meter, interchange schematic map, and brightness-boost QR pass mini-app.

<a href="https://vibefather.ai/templates/metro-rail-commuter-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/metro-rail-commuter-pass-mini-app/134eca60-4ec1-44d9-a400-263ef82aa60c/webp.ef513ff3a1.webp" width="100%" alt="Metro Rail Commuter Pass Mini-App — Swiss Frosted Metro &amp; Rail Commuter App built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/metro-rail-commuter-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A mobile-first city metro and commuter rail live arrival, interchange route planner, and NFC/QR transit gate pass mini-app built with crisp Swiss International Typographic clarity and luminous frosted-daylight surfaces. Dressed in alpine porcelain, translucent white glass cards, railway carbon ink, and bold signal vermilion, harbor cobalt, and ring emerald transit line accents, the interface stays scannable in half a second on a busy platform. On viewports at 640px and below, the app runs edge-to-edge as a native thumb-friendly mini-program with sticky frosted headers and a four-tab bottom bar. On desktop viewports, the same interactive mobile viewport sits inside a clean minimalist architectural frame next to a synchronized transit telemetry rail mirroring your selected station, next train countdown, active transfer route, pass balance, and monthly fare-cap savings. Everything operates offline with localStorage persistence and zero external API requests: watch live next-train countdown pills with an interactive 6-car crowding meter showing which car has open seats; tap stations directly on a geometric octagonal SVG metro map to calculate cross-platform transfers and optimal boarding doors; toggle Gate Brightness Boost on a deterministic SVG NFC/QR commuter pass and simulate live turnstile tap-ins; and track monthly fare-cap savings with a clean weekday ride chart. Customize the fictional network brand, metro city, home station, commuter pass tier, and base fare in one central content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Swiss](../../styles/swiss.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/metro-rail-commuter-pass-mini-app?case=134eca60-4ec1-44d9-a400-263ef82aa60c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/metro-rail-commuter-pass-mini-app/134eca60-4ec1-44d9-a400-263ef82aa60c/shot_desktop.3b222214dc.webp" width="100%" alt="Metro Rail Commuter Pass Mini-App — LinePulse Harbor Metro commuter pass, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>LinePulse Harbor Metro commuter pass</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/metro-rail-commuter-pass-mini-app?case=134eca60-4ec1-44d9-a400-263ef82aa60c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Metro & commuter rail app brand | LinePulse |
| `[NETWORK_CITY]` | Fictional metro network subtitle | Harbor Metro · 3 Lines |
| `[HOME_STATION]` | Default home commuter station | Central Pier |
| `[PASS_TIER]` | Commuter pass tier badge | All-Zone Cap Pass |
| `[BASE_FARE]` | Standard single-ride metro fare | $2.40 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add metro-rail-commuter-pass-mini-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A regional transit authority: set the brand, network city and home station to your own, rewrite the three lines and station nodes, and keep the crowding meter, map and cap savings.
- A civic mobility team prototyping a pilot: swap the pass tier and base fare for your fare structure, then use the weekday ride chart and gate tap log to demo the concept offline.
- A university shuttle or campus bus service: rename the lines to campus routes, replace the station nodes with your stops, and set the home station to the main gate.
- A ferry or light-rail operator: keep the arrival cards and QR pass, and rework the octagonal map into your pier or coastal stops with transfer hubs marked as double rings.

## FAQ

### Is the Metro Rail Commuter Pass Mini-App template free, and what do I get with it?
The Metro Rail Commuter Pass Mini-App template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, and the brief, stack and variables are public. Commercial or client use needs Pro, which also unlocks the full prompt and the source code of the live demo built with Claude Code.

### Does the Metro Rail Commuter Pass Mini-App need a backend or live transit API?
The Metro Rail Commuter Pass Mini-App needs no backend and makes zero external API requests. Next-train countdowns, the 6-car crowding meter, the octagonal interchange map, the QR gate pass and the fare-cap savings all run offline, with your selected station, pinned lines, pass balance and simulated taps stored in localStorage keyed by your brand name.

### How do I change the metro brand, city, home station, pass tier and fare in the template?
All brand values live in one central content file. Set the brand, network city, home station, pass tier and base fare to your own, then rewrite every headline, label and route hint to match. The three fictional lines, the schematic station nodes, the initial departures and the pre-populated trip logs sit in the same file, so nothing else needs touching.

### What does the desktop version of the Metro Rail Commuter Pass Mini-App show?
On wide screens the Metro Rail Commuter Pass Mini-App keeps the 390px mobile viewport inside a minimalist architectural shell and adds a synchronized transit overview rail beside it. That rail mirrors your selected station and next-train countdown, the active transfer route, your pass balance and brightness mode, and monthly fare-cap savings, alongside the four view switcher pills and a Reset Demo button.

### How does the crowding meter and Gate Brightness Boost work in the commuter pass demo?
Tapping an arrival card expands a 6-car crowding schematic that colour-codes each car by load, so you can see which car has open seats and which boarding door to use. On the pass view, Gate Brightness Boost switches the SVG QR matrix into high-luminance scan mode with a white halo, and simulated turnstile taps deduct the base fare and log the ride.

### How do I build a metro rail commuter pass Mini-App template with AI?
Copy the prompt from this page or run npx vibefather add metro-rail-commuter-pass-mini-app, replace [BRAND], [NETWORK_CITY], [HOME_STATION] and [PASS_TIER] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Metro Rail Commuter Pass Mini-App template demo?
The LinePulse Harbor Metro commuter pass case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Metro Rail Commuter Pass Mini-App template use?
Metro Rail Commuter Pass Mini-App is a single-page website template tailored for data & metrics and bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Metro Rail Commuter Pass Mini-App template for a client or a business?
The Metro Rail Commuter Pass Mini-App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Metro Rail Commuter Pass Mini-App template work on mobile?
Yes. Every Metro Rail Commuter Pass Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Metro Rail Commuter Pass Mini-App on VibeFather](https://vibefather.ai/templates/metro-rail-commuter-pass-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
