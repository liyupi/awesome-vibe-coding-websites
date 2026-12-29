# Museum Audio Guide Map Mini-App <sup>PRO</sup>

> Editorial museum audio guide mini-app with gallery wing map, 3-digit exhibit keypad, and synced transcripts.

<a href="https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/museum-audio-guide-map-mini-app/c900ae16-29e1-48ad-ac18-7cfda0b0d3e4/webp.a53a5b74bb.webp" width="100%" alt="Museum Audio Guide Map Mini-App — Editorial Warm-Paper Museum Guide Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This cultural institution mini-program blends gallery limestone paper surfaces, sumi charcoal editorial serif typography, and cinnabar vermilion wayfinding into an interactive museum companion. Designed for art museums, architecture pavilions, cultural curators, and mobile UX builders, it opens edge-to-edge as a tranquil native mini-app on mobile devices (390x844 with zero horizontal overflow) and unfolds on desktop (1440x900) as a limestone-framed interactive showcase flanked by instant scenario controls. Visitors explore four architectural wings around a central courtyard on a bespoke inline SVG floorplan with clickable numbered pins (101 through 108), enter any 3-digit gallery stop on a ceramic-tactile exhibit keypad with subtle Web Audio feedback, and listen to synthesized ambient narration soundscapes paired with animated waveforms and tap-to-seek synchronized transcripts. Every fictional exhibit carries an original inline SVG artwork study, curatorial notes, wing wayfinding directions, and bookmarking, while a curated 45-minute highlight route tracks visited stops and remaining listening time with full localStorage persistence. Zero external image or audio requests are needed, and every museum name, wing, artwork, and transcript lives cleanly in one TypeScript content file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Warm Paper](../../styles/warm-paper.md), [Contemporary Oriental Neo-Zen](../../styles/neo-chinese.md) |
| Effects | Micro-interactions, Tactile Sound, Generative / Canvas |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/museum-audio-guide-map-mini-app?case=c900ae16-29e1-48ad-ac18-7cfda0b0d3e4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/museum-audio-guide-map-mini-app/c900ae16-29e1-48ad-ac18-7cfda0b0d3e4/shot_desktop.194ddb82a3.webp" width="100%" alt="Museum Audio Guide Map Mini-App — Pavilion of Forms museum guide, built by GPT-6.3 Astra in Codex"></a><br>
<b>Pavilion of Forms museum guide</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/museum-audio-guide-map-mini-app?case=c900ae16-29e1-48ad-ac18-7cfda0b0d3e4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Museum or pavilion name | Pavilion of Forms |
| `[EXHIBITION_TITLE]` | Featured exhibition title | Quiet Vessels & Carved Light |
| `[ROUTE_LABEL]` | Curated route name | 45-Minute Curated Highlight Route |
| `[WING_SUITE]` | Four museum gallery wings | East Courtyard · Ceramic & Bronze Hall · Stone & Shadow Rotunda · Paper & Ink Pavilion |
| `[STAGE_SUBTITLE]` | Desktop stage subtitle | Interactive gallery wing floorplan, tactile 3-digit exhibit keypad, and ambient narration guide. |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A university art gallery: set the brand to your gallery, rename the four wings to your rooms, and rewrite the eight stops with student work notes and short transcripts.
- A heritage architecture pavilion: use the wing suite for courtyards and halls, replace the artwork studies with inline SVG elevations, and keep the 45-minute route as a self-guided tour.
- A design educator: publish the guide as a teaching example, swapping the exhibits for your own case studies so students see how a keypad, transcript and route fit together.
- A cultural festival curator: rename the wings to festival venues, set the route label to a short evening trail, and link each stop's notes to your programme.

## FAQ

### Can the Museum Audio Guide Map Mini-App run without an internet connection inside a gallery?
Yes. The Museum Audio Guide Map Mini-App makes zero external image or audio requests: each exhibit's artwork study is an inline SVG, and the narration is generated in the browser with the Web Audio API. Fonts are bundled at build time, and visited stops and bookmarks are saved in localStorage, so a visitor who loads the page once can keep browsing the floorplan, keypad and transcripts with no connection.

### How do I replace the fictional exhibits and gallery wings with my own museum's collection?
All museum identity lives in one TypeScript content file. Change the brand name, exhibition title, route label and the four wing names, then rewrite the eight exhibit entries: each one holds a stop number from 101 to 108, an inline SVG artwork study, curatorial notes, wayfinding directions and timed transcript lines. The floorplan pins, keypad and route tracker read from that same file, so nothing else needs editing.

### How does the 3-digit exhibit keypad and the 45-minute highlight route actually work?
Visitors punch a stop number from 101 to 108 on a ceramic-style keypad, which plays a soft woodblock click through the Web Audio engine and opens that exhibit's narration and synced transcript. The curated highlight route lists the stops in order, marks each one as visited, and shows remaining listening time. Progress and bookmarks persist in localStorage, so a visitor can close the page and pick the route up again.

### Can I use the Museum Audio Guide Map Mini-App for a client's exhibition or a paid museum project?
Commercial and client use of the Museum Audio Guide Map Mini-App needs VibeFather Pro. The template is a Pro template, so the brief, stack and variables are public while the full prompt and the demo source code come with Pro membership. Free templates on VibeFather are limited to personal, non-commercial use. The demo was built by GPT-6.3 Astra in Codex.

### What should I change first to turn this guide into a site for my own pavilion?
Start with the brand name, exhibition title and the four wing names, because they appear in the header, floorplan legend and wing filter chips. Then swap the eight exhibit entries for your real stops, keeping the 101 to 108 numbering so the keypad and pins still match. Finally edit the desktop stage subtitle and the route label so the surrounding copy describes your own exhibition.

### How do I build a museum audio guide map Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add museum-audio-guide-map-mini-app, replace [BRAND], [EXHIBITION_TITLE], [ROUTE_LABEL] and [WING_SUITE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Museum Audio Guide Map Mini-App template demo?
The Pavilion of Forms museum guide case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Museum Audio Guide Map Mini-App template use?
Museum Audio Guide Map Mini-App is a single-page website template tailored for teaching & explaining and showcasing work, built with React and Tailwind CSS and micro-interactions, tactile sound and generative / canvas. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Museum Audio Guide Map Mini-App template free to use?
Museum Audio Guide Map Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Museum Audio Guide Map Mini-App template work on mobile?
Yes. Every Museum Audio Guide Map Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Museum Audio Guide Map Mini-App on VibeFather](https://vibefather.ai/templates/museum-audio-guide-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
