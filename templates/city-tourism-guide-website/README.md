# City Tourism Guide Website

> A sun-bright city guide with color-block categories, day itineraries, and a browser-saved trip shortlist.

<a href="https://vibefather.ai/templates/city-tourism-guide-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/city-tourism-guide-website/2d52b8ce-7c52-4b72-95d7-d1840e01eba3/webp.857c7d11fe.webp" width="100%" alt="City Tourism Guide Website — City Guide with Trip Planner built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/city-tourism-guide-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

City Tourism Guide Website is a magazine-bright destination guide for a fictional coastal city. It suits tourism marketers, city magazines, and travel creators who want a guide that reads like a print feature and works like a tool. The first screen is anchored by a colorful street photograph under a giant editorial headline, with warm paper tones below and bold coral, teal and sunflower-yellow blocks dividing the city into moods: eat, see, do and relax. Each block carries a photo and five opinionated stops, and every stop can be saved with one tap. The page continues with an illustrated neighborhood map drawn as hand-inked SVG beside four area cards, ready-made one, two and three-day itineraries with numbered stops, and a season-labeled events marquee. A trip-planner shortlist docks to the bottom of the screen and opens a drawer that groups saved stops by category; everything persists in the browser through localStorage and says so plainly. Visually the template pairs chunky Fraunces headlines with Karla text on warm paper, sharp color blocks, and one consistent sunny photographic grade across six generated photos. Motion is restrained: scroll reveals, a pausable marquee, and small plus-to-check pops. Adaptation happens through four variables — city name, what it is known for, who visits, and the signature seasonal event — with all copy kept in one content file. The alternate case reworks the same layout for a surf town, showing how the structure survives a different city and audience. No real dates appear anywhere: events carry season labels only, keeping the guide evergreen.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Editorial](../../styles/editorial.md), [Playful](../../styles/playful.md) |
| Effects | Scroll Animation, Marquee, Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/city-tourism-guide-website?case=2d52b8ce-7c52-4b72-95d7-d1840e01eba3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/city-tourism-guide-website/2d52b8ce-7c52-4b72-95d7-d1840e01eba3/shot_desktop.7cc033c94a.webp" width="100%" alt="City Tourism Guide Website — Surf-town city guide, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Surf-town city guide</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/city-tourism-guide-website?case=2d52b8ce-7c52-4b72-95d7-d1840e01eba3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/city-tourism-guide-website?case=75d52f3e-f439-466d-8b12-bbcb66b90e20&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/city-tourism-guide-website/75d52f3e-f439-466d-8b12-bbcb66b90e20/shot_desktop.38eba24f3e.webp" width="100%" alt="City Tourism Guide Website — Coastal city guide, built by GLM-5.3 in ZCode"></a><br>
<b>Coastal city guide</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/city-tourism-guide-website?case=75d52f3e-f439-466d-8b12-bbcb66b90e20&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | City name | Solmara |
| `[KNOWN_FOR]` | Known for | citrus groves, fishing piers and a lighthouse point |
| `[AUDIENCE]` | Who visits | weekend wanderers, food lovers and young families |
| `[SIGNATURE_EVENT]` | Signature event | Marigold Lantern Regatta |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add city-tourism-guide-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A regional tourism board: set BRAND to your county, rewrite KNOWN_FOR for local landmarks, and swap the four stop blocks for your own eat, see, do and relax picks.
- A city magazine launching a visitor guide: keep the editorial Fraunces headlines, replace the neighborhood cards with your districts, and label the events marquee with seasons only.
- A travel creator covering one surf town: use the alternate case as a starting point, set AUDIENCE to surfers and families, and rewrite the itineraries around tides and breaks.
- A boutique hotel or guesthouse: set BRAND to the property's town, keep the trip planner as a guest shortlist, and rewrite the one, two and three-day itineraries around your concierge recommendations.

## FAQ

### Is there a free city tourism guide website template I can build with AI?
The City Tourism Guide Website template on VibeFather is free. Its published prompt and the DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and run the guide for yourself. Commercial or client use needs Pro, which also gives you the source code of the demos. The page includes a live coastal city demo and a surf-town variant.

### How do the trip shortlist and saved stops work on the City Tourism Guide Website?
The City Tourism Guide Website saves stops in the browser with localStorage under the key trip-shortlist.v1. Every stop row has a Plus button that flips to a Check with a small pop and a toast reading Saved to your shortlist. A shortlist pill appears in the header with a coral count badge, and a drawer docks to the bottom of the screen and groups saved stops by category.

### What do I change first to make the City Tourism Guide Website about my own city?
Start with the four variables: BRAND for the city name, KNOWN_FOR for what it is famous for, AUDIENCE for who visits, and SIGNATURE_EVENT for its headline seasonal event. All copy lives in one content file, so rewriting the stops, neighborhoods, itineraries and events there updates the whole guide. The block copy is written for the default coastal city, so rewrite every headline and one-liner to fit your place.

### Can I edit the City Tourism Guide Website prompt before giving it to Claude Code or Cursor?
Yes. The published prompt is written to be edited: replace the BRAND, KNOWN_FOR, AUDIENCE and SIGNATURE_EVENT values with your own, then hand the full prompt to an AI coding agent such as Claude Code, Codex, Cursor or Windsurf. The demos were built by GLM-5.3 in ZCode and DeepSeek V4.1 Flash in DeepSeek Harness, and the model comparison pages show how different agents handled the same brief.

### Does the City Tourism Guide Website need a backend or a database to run?
No. The City Tourism Guide Website builds to static files with Vite and React, with no backend, server code or external APIs. The shortlist runs on React state plus localStorage, so saved stops stay in the visitor's own browser and nothing is sent anywhere. You can host the built files on any static host, and the guide keeps working without accounts or a database.

### How do I build a city tourism guide website template with AI?
Copy the prompt from this page or run npx vibefather add city-tourism-guide-website, replace [BRAND], [KNOWN_FOR], [AUDIENCE] and [SIGNATURE_EVENT] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the City Tourism Guide Website template demo?
The Surf-town city guide case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Coastal city guide case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the City Tourism Guide Website template use?
City Tourism Guide Website is a single-page website template tailored for trip planning, built with React, Tailwind CSS and Motion and scroll animation, marquee and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the City Tourism Guide Website template for a client or a business?
The City Tourism Guide Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the City Tourism Guide Website template work on mobile?
Yes. Every City Tourism Guide Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [City Tourism Guide Website on VibeFather](https://vibefather.ai/templates/city-tourism-guide-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
