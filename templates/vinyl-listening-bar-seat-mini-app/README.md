# Vinyl Listening Bar Seat Mini-App <sup>PRO</sup>

> Acoustic sweet-spot seating map, live Web Audio spinning vinyl deck, LP crate tokens, and QR door pass.

<a href="https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/vinyl-listening-bar-seat-mini-app/dc527b0d-c14f-42ca-9ea2-624de0691241/webp.b9202356db.webp" width="100%" alt="Vinyl Listening Bar Seat Mini-App — Japanese Hi-Fi Vinyl Bar Booking Mini-App built by Claude Opus 5.6 and GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Vinyl Listening Bar Seat Mini-App is a responsive Tokyo-inspired hi-fi audiophile lounge booking and turntable request application designed for jazz kissaten, vinyl bars, and acoustic listening salons. Built as a genuine three-breakpoint web application with zero fake phone frames, it presents a tactile frosted bottom tab bar and slide-up booking sheets on mobile while expanding on tablets and desktops into a sumi-ink left navigation rail beside a multi-column listening workspace and live turntable session rail. The default experience showcases Kissa Analog, a fictional Shimokitazawa listening room pairing deep roasted hinoki-walnut dark architecture with warm washi-paper album sleeves, glowing 300B vacuum-tube amber telemetry, and vermilion obi accents. At the center of the app sits a live animated spinning vinyl turntable deck complete with a pivoting tonearm, stroboscope platter ring, dual analog VU meters, and a pure Web Audio API synthesizer generating warm lo-fi jazz and ambient chord voicings with optional subtle vinyl crackle. Below it, an interactive acoustic sweet-spot seating map plots twin cedar horn speakers, stereo triangle wavefront dispersion, imaging scores, and fourteen selectable seats across sweet-spot armchairs, counter stools, and quiet reading alcoves. Guests can dig through ten original procedural-sleeve LP records, spend analog request tokens to queue vinyl for the selector booth, attach craft Japanese highballs or nel-drip coffee to their seat tab, and unlock a printable warm-paper QR door pass persisted entirely in localStorage and configured via one src/content.ts file.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Warm Paper](../../styles/warm-paper.md), [Japanese](../../styles/japanese.md), [Dark](../../styles/dark.md) |
| Effects | Tactile Sound, Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?case=dc527b0d-c14f-42ca-9ea2-624de0691241&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/vinyl-listening-bar-seat-mini-app/dc527b0d-c14f-42ca-9ea2-624de0691241/shot_desktop.cbfbd3882a.webp" width="100%" alt="Vinyl Listening Bar Seat Mini-App — Kyoto listening salon &amp; tea bar, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Kyoto listening salon &amp; tea bar</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?case=dc527b0d-c14f-42ca-9ea2-624de0691241&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?case=47e8e3f4-fa51-44d2-824e-0cbde3a4fb3e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/vinyl-listening-bar-seat-mini-app/47e8e3f4-fa51-44d2-824e-0cbde3a4fb3e/shot_desktop.491473e4c4.webp" width="100%" alt="Vinyl Listening Bar Seat Mini-App — Tokyo hi-fi vinyl listening bar, built by GPT-6.3 Astra in Codex"></a><br>
<b>Tokyo hi-fi vinyl listening bar</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?case=47e8e3f4-fa51-44d2-824e-0cbde3a4fb3e&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Vinyl listening bar name | Kissa Analog |
| `[DISTRICT]` | Neighborhood & city | Shimokitazawa, Tokyo |
| `[TAGLINE]` | Listening room tagline | Custom cedar horn acoustics, sweet-spot seating & deep-cut vinyl requests |
| `[ADDRESS]` | Listening bar street address | 2-14-8 Kitazawa Alley, B1F |
| `[LISTENING_HOURS]` | Relative evening session hours | Tonight · 6:00 PM – 1:00 AM |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A jazz kissaten opening in a new neighborhood: set BRAND and DISTRICT to your room, replace the ten LP entries with your own pressings and adjust LISTENING_HOURS to your evening sessions.
- A listening salon that sells tea and coffee: swap the highball and small-plates menu for your tea list and nel-drip coffees, keeping the same warm-paper cards and seat tabs.
- A record shop hosting listening nights: keep the crate-digging catalog, rename the request tokens to listening-night credits and point the QR door pass at your event entry.
- A hospitality founder prototyping a venue app: change BRAND and TAGLINE to a fictional concept, then edit the fourteen seats and cover charges to match the room you are pitching.

## FAQ

### How do I add a wine club signup to a winery website built with AI?
The Vinyl Listening Bar Seat Mini-App template does not include a wine club signup, but its booking flow shows how to add one. The template keeps the guest name, seat reservation, session window, drink order and remaining request tokens in browser storage, so a signup form can be built the same way and wired to your mailing list. Rename the highball menu to wine flights and the request tokens to club credits.

### Can I use the Vinyl Listening Bar Seat Mini-App for a client's venue?
Commercial and client use of the Vinyl Listening Bar Seat Mini-App needs a VibeFather Pro membership. The template is a Pro template, so the brief, stack and the five variables are public while the full prompt and the demo source code come with Pro. Free templates' prompts and every DESIGN.md are licensed for personal, non-commercial use only.

### Where do I change the bar name, address and opening hours?
Change BRAND, DISTRICT, TAGLINE, ADDRESS and LISTENING_HOURS in the single content file the prompt specifies, then rewrite the headlines and labels that mention the default venue. BRAND appears in the navigation crest, the turntable plinth and the door pass, DISTRICT in the location pill and acoustic header, and ADDRESS at the foot of the desktop rail and on the printed pass.

### Does the turntable actually play music or is it only an animation?
The Vinyl Listening Bar Seat Mini-App turntable deck plays real sound: a Web Audio synthesizer generates warm electric-piano chord voicings, upright bass pulses and soft brushed percussion, with optional vinyl crackle, and drives the dual VU meters. No audio files are shipped. Playback starts only after a visitor clicks, because browsers block audio until a user gesture, so the first tap is part of the design.

### How does the seating map and QR door pass work without a backend?
The Vinyl Listening Bar Seat Mini-App plots fourteen seats across sweet-spot armchairs, counter stools and quiet reading alcoves, each with a zone, stereo angle, imaging score and cover charge. A chosen seat, guest name, drink order and request queue are saved in browser storage, and the warm-paper QR door pass is generated from that saved state and printed with the print stylesheet. Nothing is sent to a server.

### How do I build a vinyl listening bar seat Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add vinyl-listening-bar-seat-mini-app, replace [BRAND], [DISTRICT], [TAGLINE] and [ADDRESS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Vinyl Listening Bar Seat Mini-App template demo?
The Kyoto listening salon & tea bar case was built by Claude Opus 5.6 in Claude Code; the Tokyo hi-fi vinyl listening bar case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Vinyl Listening Bar Seat Mini-App template use?
Vinyl Listening Bar Seat Mini-App is a 4-page website template tailored for bookings & reservations and selling online, built with React and Tailwind CSS and tactile sound, micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Vinyl Listening Bar Seat Mini-App template free to use?
Vinyl Listening Bar Seat Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Vinyl Listening Bar Seat Mini-App template work on mobile?
Yes. Every Vinyl Listening Bar Seat Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Vinyl Listening Bar Seat Mini-App on VibeFather](https://vibefather.ai/templates/vinyl-listening-bar-seat-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
