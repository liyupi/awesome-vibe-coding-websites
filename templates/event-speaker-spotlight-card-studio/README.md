# Event Speaker Spotlight Card Studio <sup>PRO</sup>

> Swiss editorial speaker card studio with 6 layouts, geometric portraits, and offline PNG & SVG export.

<a href="https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/event-speaker-spotlight-card-studio/c4a33bb9-6d99-4ed4-8980-85773e12cf57/webp.c44d9b9cd2.webp" width="100%" alt="Event Speaker Spotlight Card Studio — Swiss Speaker Card Studio with PNG Export built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Event Speaker Spotlight Card Studio is a browser-based graphic generator built for conference organizers, developer advocates, community hosts, and event marketing teams who need consistent speaker announcement cards across every social format without opening desktop design software. Working inside a Swiss drafting workbench with a live speaker roster on the left, a scaled high-precision canvas in the center, and a structured three-tab inspector on the right, users can edit speaker names, roles, affiliations, talk titles, track labels, and session time slots while watching the artwork update in real time. Six distinct editorial layouts—Split Editorial, Poster Duotone, Ticket Stub, Typographic Stamp, Keynote Banner, and Schedule Strip—reorganize the visual hierarchy for different announcement moments, paired with five print-inspired ink-and-paper themes including Swiss Vermilion Paper, Obsidian Ink-Foil, Cobalt Blueprint, Forest Linen Press, and Ochre Poster. Cards switch instantaneously across 1:1 square, 16:9 widescreen, 4:5 social portrait, and 9:16 vertical story dimensions with live crop-guide toggles. Each speaker can use one of six built-in geometric Bauhaus-style SVG portraits or an uploaded local photograph framed inside five geometric masks with focal zoom and pan controls. Because all typography is bundled locally and all artwork renders through clean SVG and Canvas 2D pipelines, offline 2x PNG, 3x PNG, vector SVG downloads, and batch print contact sheets run directly in the browser with zero server calls. Swap the studio brand, event title, edition line, footer handle, and featured track variables to tailor the entire studio and pre-populated six-speaker roster to any summit, festival, or workshop series.

| | |
|---|---|
| Category | [Events & Communities](../../README.md#events--communities) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Event](../../types/event.md) |
| Style | [Swiss](../../styles/swiss.md), [Editorial](../../styles/editorial.md) |
| Effects | Micro-interactions, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-speaker-spotlight-card-studio?case=c4a33bb9-6d99-4ed4-8980-85773e12cf57&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-speaker-spotlight-card-studio/c4a33bb9-6d99-4ed4-8980-85773e12cf57/shot_desktop.7415931780.webp" width="100%" alt="Event Speaker Spotlight Card Studio — Systems design summit, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Systems design summit</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/event-speaker-spotlight-card-studio?case=c4a33bb9-6d99-4ed4-8980-85773e12cf57&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio Brand Name | KartaPress |
| `[EVENT_NAME]` | Conference Name | MONOGRID SUMMIT |
| `[EVENT_EDITION]` | Edition & Venue Line | AUTUMN EDITION · ZURICH HALL |
| `[EVENT_URL]` | Event Domain or Handle | monogrid.conf |
| `[PRIMARY_TRACK]` | Featured Track Label | SYSTEMS ARCHITECTURE |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A developer relations team: set the featured track to your platform name and the roster to your advocates, then export 9:16 story cards for each talk.
- A community meetup organizer: shorten the edition line to the venue and swap the six layouts for the two that read best on a phone screen.
- A design studio pitching event branding: replace the studio brand with your own and use the printed contact sheet as a client proof.
- A workshop series host: use the Schedule Strip layout with session time slots filled in to announce each day's speakers as a single batch.

## FAQ

### How do I export speaker cards as PNG or SVG from the Event Speaker Spotlight Card Studio?
The Event Speaker Spotlight Card Studio renders every card as a single SVG, so the download buttons produce a 2x PNG, a 3x PNG or a standalone vector SVG directly in the browser. The PNG export scales an offscreen canvas after the bundled fonts have loaded, so type stays crisp, and the SVG carries inline font declarations and embedded portrait images. Nothing is sent to a server, and a batch contact sheet can be printed.

### What speaker layouts and aspect ratios does the card studio include?
The Event Speaker Spotlight Card Studio ships six editorial layouts, Split Editorial, Poster Duotone, Ticket Stub, Typographic Stamp, Keynote Banner and Schedule Strip, and switches instantly between 1:1 square, 16:9 widescreen, 4:5 social portrait and 9:16 vertical story dimensions with live crop guides. Five ink-and-paper themes, from Swiss Vermilion Paper to Ochre Poster, change the palette without touching the layout.

### Can I use my own speaker photos and names instead of the sample roster?
Yes. The Event Speaker Spotlight Card Studio starts with a six-speaker roster you can edit for names, roles, affiliations, talk titles, track labels and session time slots, and the artwork updates as you type. Each speaker can use one of six built-in geometric SVG portraits or an uploaded local photograph framed inside five geometric masks with focal zoom and pan controls. Uploaded photos stay in the browser.

### How do I brand the card studio for my own conference or summit?
The Event Speaker Spotlight Card Studio keeps its copy in one content file, so you change the studio brand, conference name, edition and venue line, event domain or handle, and featured track label, and the whole workbench plus the pre-populated roster follows. Layouts, themes, colors and type stay as described. The default studio brand is KartaPress and the sample event is MONOGRID SUMMIT, both easy to replace.

### Does the Event Speaker Spotlight Card Studio need a backend or internet connection to generate cards?
The Event Speaker Spotlight Card Studio is a static browser app with no backend, no server code and no external APIs. Fonts are bundled locally, artwork renders through SVG and Canvas 2D pipelines, and portrait uploads are read from the local machine, so exports and batch contact sheets work offline once the built site is loaded. That makes it practical for event teams working from a laptop on site.

### How do I build an event speaker spotlight card studio website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add event-speaker-spotlight-card-studio, replace [BRAND], [EVENT_NAME], [EVENT_EDITION] and [EVENT_URL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Event Speaker Spotlight Card Studio website template demo?
The Systems design summit case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Event Speaker Spotlight Card Studio website template use?
Event Speaker Spotlight Card Studio is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and micro-interactions and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Event Speaker Spotlight Card Studio website template free to use?
Event Speaker Spotlight Card Studio is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Event Speaker Spotlight Card Studio website template work on mobile?
Yes. Every Event Speaker Spotlight Card Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Events & Communities](../../README.md#events--communities) · [Event Speaker Spotlight Card Studio on VibeFather](https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
