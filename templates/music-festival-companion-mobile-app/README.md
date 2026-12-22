# Music Festival Companion Mobile App

> Zero-bezel mobile-first festival PWA with multi-stage timetable, clash detector, My Lineup builder, SVG grounds map, and offline save.

<a href="https://vibefather.ai/templates/music-festival-companion-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/music-festival-companion-mobile-app/d2162bc7-92d2-46aa-803e-a0c26ccdd886/webp.a4cb6b71a0.webp" width="100%" alt="Music Festival Companion Mobile App — Mobile-First Music Festival Schedule PWA built by MiniMax M4 and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/music-festival-companion-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A vibrant, zero-bezel mobile-first progressive web app built for multi-day live music festivals. Styled in high-voltage Midnight Stage Indigo, Acid Lime, and Hot Coral for effortless readability in outdoor festival lighting, it opens straight into a pre-populated 3-day lineup across 4 stages with live 'Playing Now' indicators, one-tap My Lineup hearting with automatic set-time clash detection, an interactive pinch/filter SVG festival grounds map with water/stage/medical pins, real-time festival alerts, and seamless localStorage offline persistence.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Neon Dark](../../styles/neon-dark.md), [Bold](../../styles/bold.md), [Vibrant](../../styles/vibrant.md) |
| Effects | Interactive Map, Local Storage, Responsive PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/music-festival-companion-mobile-app?case=d2162bc7-92d2-46aa-803e-a0c26ccdd886&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/music-festival-companion-mobile-app/d2162bc7-92d2-46aa-803e-a0c26ccdd886/shot_desktop.7e54cd9d16.webp" width="100%" alt="Music Festival Companion Mobile App — HarborPulse — Waterfront Indie &amp; Electronic, built by MiniMax M4 in MiniMax Code"></a><br>
<b>HarborPulse — Waterfront Indie &amp; Electronic</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/music-festival-companion-mobile-app?case=d2162bc7-92d2-46aa-803e-a0c26ccdd886&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/music-festival-companion-mobile-app?case=86f61d3f-0645-4868-be6d-855bd047d2c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/music-festival-companion-mobile-app/86f61d3f-0645-4868-be6d-855bd047d2c4/shot_desktop.ea0f8f3f21.webp" width="100%" alt="Music Festival Companion Mobile App — Solstice Sound — 3-Day Desert Music Fest, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Solstice Sound — 3-Day Desert Music Fest</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/music-festival-companion-mobile-app?case=86f61d3f-0645-4868-be6d-855bd047d2c4&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Festival name | Solstice Sound |
| `[FEST_CITY]` | Venue & city label | Red Mesa Amphitheater · Santa Fe |
| `[STAGE_PRIMARY]` | Main headline stage name | Helios Mainstage |
| `[STAGE_SECONDARY]` | Second electronic/indie stage | Mirage Dome |
| `[PASS_TIER]` | Attendee wristband badge | 3-Day Weekend Pass |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add music-festival-companion-mobile-app` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A city jazz weekend: set BRAND to the festival name, FEST_CITY to the venue, and rename the four stages to match your rooms and outdoor bandstand.
- A promoter running a single-venue club night: swap the three-day timetable for one night and keep the clash detector for overlapping room sets.
- A wedding or private party planner: reuse the My Lineup hearts as guest picks and the SVG map for seating, bar and exit pins.
- A conference or trade show: relabel stages as tracks, keep PASS_TIER as the badge type, and use the map pins for halls and first-aid points.

## FAQ

### How does the clash detector work in the Music Festival Companion Mobile App?
The Music Festival Companion Mobile App compares the set times of every act you heart into My Lineup and flags any overlap in a Hot Coral banner. The demo lineup arrives with one intentional clash pair so you can see the alert straight away, and each clash offers three resolutions: keep set A, keep set B, or split the half-set. Saved sets and reminders persist in localStorage.

### Does the festival app keep working without a signal at the venue?
The Music Festival Companion Mobile App stores your lineup, reminders and meet-up pin in localStorage, so the schedule you saved stays readable when the network drops. It is a static Vite build with no backend and no external APIs, and the header shows an Offline Cache Ready indicator. The site is served as a progressive web app, but the prompt does not add a service worker.

### What can attendees do on the interactive SVG festival grounds map?
The Music Festival Companion Mobile App draws the whole site as a vector map covering four colour-coded stages, free hydration refill stations, the food court, medical tent, merch pavilion, lockers and the main entrance, joined by dotted walking paths. Filter chips narrow the pins to stages, water, food or safety, zoom switches between 1x and 1.4x, and tapping a pin opens the current act, a crowd density bar and walking minutes from the main gate.

### How do I change the festival name, city and stage names in this template?
The Music Festival Companion Mobile App is driven by five variables: BRAND for the festival name, FEST_CITY for the venue and city pill, PASS_TIER for the wristband badge, and STAGE_PRIMARY plus STAGE_SECONDARY for the two headline stages. Set them in the prompt before you hand it to your agent, then rewrite the headlines, artist names and alert copy in the content file so nothing still reads Solstice Sound.

### Is the Music Festival Companion Mobile App template free to use?
The Music Festival Companion Mobile App is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and run your own copy at no cost. Commercial use, client work and the demo source code need Pro membership. The brief, stack and variables stay public either way.

### How do I build a music festival companion mobile app template with AI?
Copy the prompt from this page or run npx vibefather add music-festival-companion-mobile-app, replace [BRAND], [FEST_CITY], [STAGE_PRIMARY] and [STAGE_SECONDARY] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Music Festival Companion Mobile App template demo?
The HarborPulse — Waterfront Indie & Electronic case was built by MiniMax M4 in MiniMax Code; the Solstice Sound — 3-Day Desert Music Fest case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Music Festival Companion Mobile App template use?
Music Festival Companion Mobile App is a single-page website template tailored for events and schedule, built with React, Tailwind CSS and Vite and interactive map, local storage and responsive pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Music Festival Companion Mobile App template for a client or a business?
The Music Festival Companion Mobile App template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Music Festival Companion Mobile App template work on mobile?
Yes. Every Music Festival Companion Mobile App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Music Festival Companion Mobile App on VibeFather](https://vibefather.ai/templates/music-festival-companion-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
