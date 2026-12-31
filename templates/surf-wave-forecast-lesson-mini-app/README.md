# Surf Wave Forecast & Lesson App <sup>PRO</sup>

> Surf forecast mini-app with tide-swell SVG curves, wind compass, board liter calculator, and lesson booking.

<a href="https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/surf-wave-forecast-lesson-mini-app/901a6bbb-1254-41d9-befd-00cb1c516f7b/webp.2a2e2995fd.webp" width="100%" alt="Surf Wave Forecast &amp; Lesson App — Editorial Surf Swell &amp; Coaching Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Surf Wave Forecast & Lesson App is an editorial, cinematic mobile-first web application crafted for independent surf clubs, coastal board rental sheds, and private surf coaches. Opening directly into a live swell telemetry workspace, it pairs a deep pelagic-navy instrument deck with clean sea-mist editorial layouts across every breakpoint without relying on a fake smartphone frame. At the center of the forecast view sits an interactive 24-hour dual-axis procedural SVG chart plotting primary swell height alongside the sinusoidal tide curve, complete with dawn-patrol golden-hour bands, high and low tide callouts, metric and imperial unit switching, and a clickable or draggable hourly crosshair scrubber. Synchronized beside it, a procedural 360-degree wind and swell compass dial visualizes the coastal break orientation, offshore versus onshore sectors, rotating wind vector arrow, swell period wedge, and wetsuit water-temperature readout for any scrubbed hour. Beyond live ocean conditions, visitors can dial in their ideal surfboard liter volume using an interactive calculator weighted by body mass, skill tier, paddle fitness, wave energy, and wetsuit thickness, updating a live procedural surfboard plan-shape SVG outline and ranking matching boards from the rental rack. Dedicated views for coaching lessons and the board quiver let surfers book private or small-group sessions tied directly to each time window's forecast conditions and add rental boards into a unified session bag persisted in localStorage. All breaks, swell models, coaches, boards, and pricing live inside one clean content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md), [Dashboard](../../types/dashboard.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md), [Cinematic](../../styles/cinematic.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?case=901a6bbb-1254-41d9-befd-00cb1c516f7b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/surf-wave-forecast-lesson-mini-app/901a6bbb-1254-41d9-befd-00cb1c516f7b/shot_desktop.117419e02b.webp" width="100%" alt="Surf Wave Forecast &amp; Lesson App — Coastal Surf Club, built by GPT-6.3 Astra in Codex"></a><br>
<b>Coastal Surf Club</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?case=901a6bbb-1254-41d9-befd-00cb1c516f7b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Surf club brand name | Swellline Surf Club |
| `[HOME_BREAK]` | Primary home surf break | Saltpoint Reef |
| `[COAST_REGION]` | Coastal region label | North Cove Coast |
| `[PASS_PREFIX]` | Check-in pass prefix | SL |
| `[PROMO_CODE]` | Club member promo code | DAWN15 |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A coastal board rental shed: set [BRAND] and [HOME_BREAK], replace the quiver catalog with your own boards and sizes, and keep the liter calculator ranking your rack.
- A private surf coach: swap the coach roster for your own sessions and pricing, tie lesson slots to the forecast time windows, and set [PASS_PREFIX] to your initials.
- A traveling-surfer hostel: point [COAST_REGION] at your stretch of coast, add your local breaks to the forecast tables, and use the session bag for board and lesson reservations.
- A surf club with members: set [PROMO_CODE] to your club code, adjust the wetsuit add-ons and pricing, and rename the brand and home break to match your club.

## FAQ

### How do I add my own surf breaks, swell forecast data and coaches to the Surf Wave Forecast & Lesson App?
The Surf Wave Forecast & Lesson App keeps every break, 24-hour swell, tide and wind table, the board quiver, coach roster, wetsuit add-ons and seed reservations in one content file. Replace the fictional breaks and forecast rows with your own spots and hourly readings, then edit the coaches, boards and pricing in the same file. Nothing else in the layout needs to change, and the forecast view, compass dial and rental ranking all read from that data.

### How does the surfboard liter calculator work for choosing a rental board?
The Surf Wave Forecast & Lesson App calculator asks for body mass, skill tier, paddle fitness, wave energy and wetsuit thickness, then returns a suggested surfboard liter volume. A live surfboard plan-shape outline redraws as you change the inputs, and the calculator ranks matching boards from the rental rack so a surfer can add the right size to the session bag before booking.

### Can surfers book a private lesson and rent a board in the same session?
Surfers on the Surf Wave Forecast & Lesson App can book a private or small-group coaching session tied to a specific time window's forecast conditions, then add rental boards from the quiver view into one session bag. The bag, confirmed bookings and selected break persist in the browser, so a surfer who returns later finds their picks still there.

### Can I use the Surf Wave Forecast & Lesson App for my surf school or board rental business?
Commercial and client use of the Surf Wave Forecast & Lesson App requires Pro. Pro members see the full prompt, and the demo source code comes with Pro. With Pro you can rebrand the app for a surf club, rental shed or private coach by changing the brand name, home break, coast region, check-in pass prefix and member promo code, then swap the forecast tables and quiver for your own.

### Does the Surf Wave Forecast & Lesson App need a backend or a live swell API?
The Surf Wave Forecast & Lesson App builds to static files with no backend, no server code and no external APIs. Forecast tables for the breaks are stored in the content file, and bookings, the session bag, unit preference and sound mute are saved in the browser with localStorage. To publish it, upload the static build to any host that serves files, and update the forecast data in the content file when conditions change.

### How do I build a surf wave forecast & lesson app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add surf-wave-forecast-lesson-mini-app, replace [BRAND], [HOME_BREAK], [COAST_REGION] and [PASS_PREFIX] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Surf Wave Forecast & Lesson App template demo?
The Coastal Surf Club case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Surf Wave Forecast & Lesson App template use?
Surf Wave Forecast & Lesson App is a 4-page website template tailored for bookings & reservations and data & metrics, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Surf Wave Forecast & Lesson App template free to use?
Surf Wave Forecast & Lesson App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Surf Wave Forecast & Lesson App template work on mobile?
Yes. Every Surf Wave Forecast & Lesson App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Surf Wave Forecast & Lesson App on VibeFather](https://vibefather.ai/templates/surf-wave-forecast-lesson-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
