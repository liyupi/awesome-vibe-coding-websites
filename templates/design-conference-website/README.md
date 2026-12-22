# Design Conference Website

> Poster-type conference site with a cursor-reactive variable headline and a filterable two-day schedule.

<a href="https://vibefather.ai/templates/design-conference-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/overprint/03a1262c-d246-44b0-8991-7234b0e8cebb/webp.395c80713e.webp" width="100%" alt="Design Conference Website — Design Conference Website with Schedule built by Claude Opus 5.5"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/design-conference-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Overprint is a two-page website for a small, two-day conference: a home page that works like a printed poster and a schedule page people actually use on the day. It suits independent organizers of design meetups, developer summits, festivals and community events who want a site with a strong visual voice that still answers the practical questions: who is speaking, when, where, and how much a ticket costs.

The look comes from Swiss event posters. Warm paper off-white, near-black ink and a single vermilion accent, hard 2px rules, numbered sections and big tabular times. The hero headline is the event name set in a variable font with weight and width axes; each letter grows heavier and wider as the pointer gets close, and on touch screens a slow virtual pointer sweeps across the word instead. A vermilion disc sits behind the headline with a multiply blend, like a second ink printed over the first.

Below the hero, a marquee of event facts leads into an about statement, a speaker grid with abstract geometric portraits generated from each speaker's name (no photos), a venue section with a street map drawn by hand in SVG that draws itself in on scroll, three ticket tiers with a stamped sold-out state, and a single-open FAQ accordion. The schedule page has day tabs and track filter chips that filter the session list in the browser, with an empty state and a live session count.

Everything ships as static files: Vite, React, Tailwind and Motion, self-hosted open-source fonts, no images to license. To adapt it, change the brand, topic, city, dates and audience variables; all copy, speakers, sessions and prices live in one content file, so a different event only means editing data, not components.

| | |
|---|---|
| Category | [Events & Communities](../../README.md#events--communities) |
| Site type | [Event](../../types/event.md) |
| Style | [Swiss](../../styles/swiss.md), [Editorial](../../styles/editorial.md) |
| Effects | Text Animation, Cursor Effects, Marquee |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 2 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.5](../../models/claude-opus-5-5.md) in Cursor |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/design-conference-website?case=03a1262c-d246-44b0-8991-7234b0e8cebb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/overprint/03a1262c-d246-44b0-8991-7234b0e8cebb/shot_desktop.ce08edf227.webp" width="100%" alt="Design Conference Website — Web design conference, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Web design conference</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/design-conference-website?case=03a1262c-d246-44b0-8991-7234b0e8cebb&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/design-conference-website?case=bbf63e45-2cf3-4d9d-ac6d-4bdca1bfcee4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/overprint/bbf63e45-2cf3-4d9d-ac6d-4bdca1bfcee4/shot_desktop.a91e597060.webp" width="100%" alt="Design Conference Website — Food systems summit, built by Claude Opus 5.5 in Cursor"></a><br>
<b>Food systems summit</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.5 in Cursor · <a href="https://vibefather.ai/templates/design-conference-website?case=bbf63e45-2cf3-4d9d-ac6d-4bdca1bfcee4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Event name (used as the giant poster headline) | Kernfolk |
| `[EVENT_TOPIC]` | What the conference is about | independent web design |
| `[CITY]` | Host city (invented or real, no real venue names) | Port Ellery |
| `[EVENT_DATES]` | The two event days | June 11–12 |
| `[AUDIENCE]` | Who attends | designers and front-end developers who still hand-build the web |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add design-conference-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent design meetup: set BRAND to your event, EVENT_TOPIC to your theme and EVENT_DATES to your two days, then swap the speaker grid and session list for your own line-up.
- A developer summit: point AUDIENCE at your attendees and rewrite the about statement and ticket tiers to match your tracks, keeping the day tabs and filter chips for the schedule.
- A community festival: set CITY to your location and replace the venue map labels and ticket tiers with your site details and price bands, leaving the poster headline and marquee as the visual voice.
- A small creative conference for a client: change BRAND, EVENT_TOPIC and EVENT_DATES, then edit the FAQ accordion and sold-out tier to reflect their real ticket policy.

## FAQ

### Is there a free conference website template I can build with an AI coding agent?
The Design Conference Website template on VibeFather is free to use: its prompt and DESIGN.md are available for personal, non-commercial use under CC BY-NC 4.0. You paste the published prompt into an AI coding agent such as Cursor or Claude Code, replace the brand, topic, city, dates and audience variables, and the agent builds the two-page site as static files.

### What sections does the Design Conference Website template include?
The Design Conference Website template has a home page and a schedule page. The home page includes a cursor-reactive poster headline, a marquee of event facts, an about statement, a speaker grid with generated geometric portraits, a venue section with a hand-drawn SVG map, three ticket tiers with a sold-out state, and a single-open FAQ accordion. The schedule page has day tabs, track filter chips, an empty state and a live session count.

### How do I change the conference name, city, dates and topic in the template?
The Design Conference Website template keeps all event details in one content file. Set BRAND to your event name, EVENT_TOPIC to what the conference covers, CITY to the host city, EVENT_DATES to your two days and AUDIENCE to who attends. The poster headline, nav, marquee, speakers, sessions, ticket tiers and FAQ all read from that file, so a different event means editing data, not components.

### How does the filterable two-day schedule work for attendees?
The schedule page of the Design Conference Website template has day tabs for Day 1 and Day 2 plus track filter chips that filter the session list in the browser. A live count shows how many sessions match the current filters, and an empty state appears when nothing does. No backend is needed, so attendees can check the schedule on their phone during the event.

### What should I watch out for when adapting the poster headline to my event name?
The Design Conference Website template sets the event name as a giant variable-font headline whose letters grow heavier and wider near the pointer. One word of five to ten letters works best for the per-letter effect, and the headline is sized to fit the container without wrapping. If your brand is longer or has several words, expect to adjust the copy and check the fit on mobile.

### How do I build a design conference website template with AI?
Copy the prompt from this page or run npx vibefather add design-conference-website, replace [BRAND], [EVENT_TOPIC], [CITY] and [EVENT_DATES] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Design Conference Website template demo?
The Web design conference case was built by Claude Opus 5.5 in Cursor; the Food systems summit case was built by Claude Opus 5.5 in Cursor. Each build used the published prompt with nothing added.

### What tech stack and pages does the Design Conference Website template use?
Design Conference Website is a 2-page website template tailored for bookings & reservations and creative, built with React, Tailwind CSS and Motion and text animation, cursor effects and marquee. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Design Conference Website template for a client or a business?
The Design Conference Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Design Conference Website template work on mobile?
Yes. Every Design Conference Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Events & Communities](../../README.md#events--communities) · [Design Conference Website on VibeFather](https://vibefather.ai/templates/design-conference-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
