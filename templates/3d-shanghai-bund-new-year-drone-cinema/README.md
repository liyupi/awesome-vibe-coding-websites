# 3D Shanghai Bund New Year Drone Cinema <sup>PRO</sup>

> Interactive Three.js 3D riverfront 500-drone New Year light show with custom 3D sky text, live countdown, Web Audio, and WebM/PNG export.

<a href="https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema/638930cf-5641-4dfd-950d-ac512119dfc3/webp.f6c001f96e.webp" width="100%" alt="3D Shanghai Bund New Year Drone Cinema — 3D Riverfront Drone Show &amp; New Year Studio built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

An interactive Three.js 3D New Year riverfront drone light show studio built around twin illuminated skylines facing across shimmering nocturnal water. Designed for creators, event directors, hospitality brands, and holiday greeting senders, the experience pairs neoclassical stone waterfront architecture on one bank with original luminous glass spires across the channel, framed in a warm obsidian, champagne gold, and festive vermilion editorial palette. Five hundred individually lit instanced 3D drones choreograph seamlessly across five sculptural formations: dynamic countdown numerals, a soaring golden phoenix, an imperial palace lantern, blossoming chrysanthemum bursts, and custom visitor-typed messages sampled live into glowing 3D sky voxels. A real-time countdown calculates the upcoming midnight transition dynamically from the browser clock without hardcoded calendar years, accompanied by a one-click Rehearse Midnight button that triggers a ten-second sky countdown, sweeping searchlights, and a procedural Web Audio midnight gong. Four director camera rigs, gliding illuminated river cruise boats, and three lighting moods let visitors frame the vista from promenade to aerial altitude. Built with Vite, React, TypeScript, Tailwind CSS, and Three.js with all copy centralized in src/content.ts, the studio supports shareable URL hash wishes, instant 2x PNG keepsake posters, and offline 60fps WebM video capture.

| | |
|---|---|
| Category | [More Landing Pages](../../categories/landing.md) |
| Site type | [Interactive](../../types/interactive.md) |
| Style | [Cinematic](../../styles/cinematic.md), [Dark](../../styles/dark.md), [Contemporary Oriental Neo-Zen](../../styles/neo-chinese.md) |
| Effects | 3D / WebGL, Generative / Canvas, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 3.4 + three + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?case=638930cf-5641-4dfd-950d-ac512119dfc3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema/638930cf-5641-4dfd-950d-ac512119dfc3/shot_desktop.ad5951e454.webp" width="100%" alt="3D Shanghai Bund New Year Drone Cinema — Harbor Lantern Gala, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Harbor Lantern Gala</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?case=638930cf-5641-4dfd-950d-ac512119dfc3&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?case=caa7069d-d7f9-44cf-8980-a3892f04613f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/3d-shanghai-bund-new-year-drone-cinema/caa7069d-d7f9-44cf-8980-a3892f04613f/shot_desktop.f5ead263d2.webp" width="100%" alt="3D Shanghai Bund New Year Drone Cinema — Jade Bund Lumiere, built by GPT-6.3 Astra in Codex"></a><br>
<b>Jade Bund Lumiere</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?case=caa7069d-d7f9-44cf-8980-a3892f04613f&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Event or studio title shown in the top bar and exported poster | Jade Bund Lumiere |
| `[SKY_GREETING]` | Default custom text spelled in 3D sky drones (up to 16 uppercase characters) | HAPPY NEW YEAR |
| `[SENDER_NAME]` | Sender or studio dedication name on share links and posters | Lin & River Studio |
| `[WISH_NOTE]` | Personal New Year keepsake blessing | May warm lantern light and golden skies guide every horizon ahead. |
| `[RIVER_DISTRICT]` | Waterfront promenade subtitle | Golden Bend Promenade |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A boutique hotel's New Year gala: set BRAND to the property, RIVER_DISTRICT to your waterfront, and SKY_GREETING to your event name for guests to share.
- A creative studio sending client greetings: use SENDER_NAME and WISH_NOTE for a personal dedication, then export the 2x PNG poster for email.
- A city tourism board promoting a riverside festival: swap the skyline copy for your own district and let visitors type a message and share the #wish= link.
- A wedding or anniversary celebration: change SKY_GREETING to the couple's names and WISH_NOTE to a short blessing, then record the WebM show as a keepsake.

## FAQ

### How do I spell my own message in the sky with the drone formation?
The 3D Shanghai Bund New Year Drone Cinema template includes a Sky Text formation that samples any message you type, up to 16 uppercase characters, into glowing 3D sky voxels across the night sky. Visitors type into the studio drawer and the 500 instanced drones morph into their message live. You can also set a default in the SKY_GREETING variable so the show opens with your own greeting.

### Can visitors share a personalised New Year wish link with friends?
Yes. The 3D Shanghai Bund New Year Drone Cinema template serialises each wish into a compact #wish= URL hash, so a friend who opens the link sees the custom sky message, the sender's name and the keepsake wish ribbon restored on load. Set SENDER_NAME and WISH_NOTE to control the dedication text that travels with shared links and appears on the exported poster.

### Can I export a video or poster from the drone light show?
The 3D Shanghai Bund New Year Drone Cinema template exports both. A one-click download produces a crisp 2x high-DPI framed PNG keepsake poster with your brand, sender name and wish note, and an offline 60fps WebM cinema recording captures the live show through the browser's MediaRecorder, with no external service involved. Both are useful for social posts and event recaps.

### How does the midnight countdown work without a hardcoded year?
The 3D Shanghai Bund New Year Drone Cinema template reads the browser clock and calculates the remaining days, hours, minutes and seconds until the next local midnight, so no calendar year is ever printed and the countdown stays correct whenever you run it. A Rehearse Midnight button triggers a ten-second sky countdown with searchlights, a drone greeting reveal and a synthesised bronze gong on demand.

### What can I customise in the 3D Shanghai Bund New Year Drone Cinema template?
Five variables drive the 3D Shanghai Bund New Year Drone Cinema template: BRAND for the event or studio title, SKY_GREETING for the default message spelled by the drones, SENDER_NAME and WISH_NOTE for the dedication ribbon and poster, and RIVER_DISTRICT for the waterfront subtitle. All copy sits in one content file, so you can rewrite headlines and labels without touching the scene, lighting moods or camera rigs.

### How do I build a 3D shanghai bund new year drone cinema website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add 3d-shanghai-bund-new-year-drone-cinema, replace [BRAND], [SKY_GREETING], [SENDER_NAME] and [WISH_NOTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the 3D Shanghai Bund New Year Drone Cinema website template demo?
The Harbor Lantern Gala case was built by Claude Opus 5.6 in Claude Code; the Jade Bund Lumiere case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the 3D Shanghai Bund New Year Drone Cinema website template use?
3D Shanghai Bund New Year Drone Cinema is a single-page website template tailored for holidays & gifts and fun & play, built with React, Tailwind CSS and Three.js and 3d / webgl, generative / canvas and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the 3D Shanghai Bund New Year Drone Cinema website template free to use?
3D Shanghai Bund New Year Drone Cinema is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the 3D Shanghai Bund New Year Drone Cinema website template work on mobile?
Yes. Every 3D Shanghai Bund New Year Drone Cinema build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More More Landing Pages](../../categories/landing.md) · [3D Shanghai Bund New Year Drone Cinema on VibeFather](https://vibefather.ai/templates/3d-shanghai-bund-new-year-drone-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
