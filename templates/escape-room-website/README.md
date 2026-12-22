# Escape Room Website

> Cinematic escape room site with room cards, slot booking and team packages — all client-side.

<a href="https://vibefather.ai/templates/escape-room-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/escape-room-website/79e666fc-c903-4680-8325-c132a4026339/webp.71b758d941.webp" width="100%" alt="Escape Room Website — Escape Rooms with Slot Booking built by DeepSeek V4.1 Flash and GLM-5.3"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/escape-room-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This template builds a cinematic, single-page site for an escape room venue: near-black textured backgrounds, one glowing amber accent, and film-noir typography with wide letter spacing that sets the mood before a single word is read. The hero is a full-bleed photograph of a vault-like room lit by a single practical bulb, the brand name in tall tracked caps over a subtle glow, and slow dust motes drifting through the beam. It suits any business that sells atmosphere — escape rooms, ghost tours, mystery dinners, immersive theater — especially owners who want bookings without running a backend. Below the hero, four room cards each show a key prop photographed in the same noir light, with theme names, difficulty as one-to-five lock icons, player counts, one-line teasers and per-player pricing. A booking panel follows with sample weekday chips, evening time slots and a party-size stepper; the hold saves to the browser and says so honestly. A team-building section offers three invented package tiers around a photo of the briefing lounge, and a quiet accordion answers the questions first-timers ask. Everything is client-side: React and Tailwind under Motion, fonts self-hosted through Fontsource, photographs bundled with the project. Swap the brand, city, flagship room and rate through four variables and the copy rewrites itself from one content file. Reveals are slow, the amber glow pulses gently, and prefers-reduced-motion returns a fully static page. Six matching photographs come with the template, generated as one consistent shoot — dark rooms, a single light source, no faces, no readable text.

| | |
|---|---|
| Category | [Local Business & Services](../../README.md#local-business--services) |
| Site type | [Landing Page](../../types/landing-page.md) |
| Style | [Dark](../../styles/dark.md) |
| Effects | Micro-interactions, Scroll Animation |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="13" height="13" alt=""> [DeepSeek V4.1 Flash](../../models/deepseek-v4-1-flash.md) in DeepSeek Harness, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.3](../../models/glm-5-3.md) in ZCode |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/escape-room-website?case=79e666fc-c903-4680-8325-c132a4026339&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/escape-room-website/79e666fc-c903-4680-8325-c132a4026339/shot_desktop.1ecc6e6ce4.webp" width="100%" alt="Escape Room Website — Ghost tour company, built by DeepSeek V4.1 Flash in DeepSeek Harness"></a><br>
<b>Ghost tour company</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/deepseek.svg" width="12" height="12" alt="">&nbsp;DeepSeek V4.1 Flash in DeepSeek Harness · <a href="https://vibefather.ai/templates/escape-room-website?case=79e666fc-c903-4680-8325-c132a4026339&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/escape-room-website?case=0dca018b-154d-45ee-b2a6-d84549f501f9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/escape-room-website/0dca018b-154d-45ee-b2a6-d84549f501f9/shot_desktop.2982d6e0eb.webp" width="100%" alt="Escape Room Website — Downtown escape rooms, built by GLM-5.3 in ZCode"></a><br>
<b>Downtown escape rooms</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.3 in ZCode · <a href="https://vibefather.ai/templates/escape-room-website?case=0dca018b-154d-45ee-b2a6-d84549f501f9&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Venue name | Vault Nine |
| `[CITY]` | City | Portland, Oregon |
| `[SIGNATURE_ROOM]` | Flagship room | The Last Signal |
| `[RATE]` | Per-player rate | $38 |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add escape-room-website` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A ghost tour operator: set BRAND and CITY to your route, rename the room cards after your tours and swap difficulty locks for a scare level.
- A mystery dinner company: keep the booking panel, relabel rooms as themed evenings and use the team-building tiers for private party bookings.
- An immersive theater venue: set SIGNATURE_ROOM to your headline show, replace player counts with audience size and rewrite the FAQ for first-time attendees.
- A small event space: use the package section for corporate hire, set RATE to your hourly rate and link the phone number to your booking line.

## FAQ

### Is there a free escape room website template I can build with AI?
The Escape Room Website template on VibeFather is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and run the site yourself at no cost. Commercial use, client work and the demo source code need Pro. The template ships as one page with room cards, a client-side booking hold and team packages.

### How do I change the rooms, prices and city on the escape room template?
The Escape Room Website template keeps all copy and data in one content file and exposes four variables: BRAND, CITY, SIGNATURE_ROOM and RATE. Set BRAND to your venue name, CITY to your location, SIGNATURE_ROOM to your flagship room and RATE to your per-player price. The hero, room cards, booking total math and team-building intro rewrite from those values. Room names, teasers, player counts and difficulty locks are edited in the same content file.

### How does the booking panel work if there is no backend?
The Escape Room Website template holds a booking entirely in the browser. A visitor picks a weekday chip, an evening slot and a party size with the stepper, and the choice saves to localStorage under a key built from the brand name. The summary panel labels the hold honestly as saved on the device. There is no server, no database and no external API, so confirming a slot still happens by phone or your own booking system.

### What can I use the escape room template for besides an escape room?
The Escape Room Website template suits any business that sells atmosphere. Ghost tours, mystery dinners, immersive theater and small event venues can all use the same dark layout, room or experience cards, slot hold and package section. The live demos show it built as downtown escape rooms and as a ghost tour company. Change the brand, city, flagship experience and rate, then rewrite the room copy in the content file.

### What should I change first after generating the escape room site?
Start with the four variables: BRAND, CITY, SIGNATURE_ROOM and RATE. Then replace the six bundled photographs with your own shoot in the same noir grade, since the template's images are generated and show no real rooms. After that, edit the room cards, team-building packages and FAQ answers in the content file, and check the mobile menu and booking stepper on a phone.

### How do I build an escape room website template with AI?
Copy the prompt from this page or run npx vibefather add escape-room-website, replace [BRAND], [CITY], [SIGNATURE_ROOM] and [RATE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Escape Room Website template demo?
The Ghost tour company case was built by DeepSeek V4.1 Flash in DeepSeek Harness; the Downtown escape rooms case was built by GLM-5.3 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Escape Room Website template use?
Escape Room Website is a single-page website template tailored for bookings & reservations, built with React, Tailwind CSS and Motion and micro-interactions and scroll animation. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Escape Room Website template for a client or a business?
The Escape Room Website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Escape Room Website template work on mobile?
Yes. Every Escape Room Website build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Local Business & Services](../../README.md#local-business--services) · [Escape Room Website on VibeFather](https://vibefather.ai/templates/escape-room-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
