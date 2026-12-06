# Event Ticket Digital Invite Studio

> 3D-tilting VIP conference pass & digital invite studio with 5 art styles, live SVG QR code and 2x PNG/PDF export.

<a href="https://vibefather.ai/templates/event-ticket-digital-invite-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/event-ticket-digital-invite-studio/b355f0ed-8e5e-41e6-9fbb-71abe7379359/webp.7e120bada8.webp" width="100%" alt="Event Ticket Digital Invite Studio — 3D Event Ticket &amp; Digital Invite Maker built by GPT-6.2 Sol and Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/event-ticket-digital-invite-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Event Ticket Digital Invite Studio is a tactile browser-based generator for crafting conference VIP passes, architectural gallery passes, concert stubs, hackathon badges and editorial wedding invitations. Paired with a clean left-hand live editor, the centered stage showcases a physically proportioned, 3D pointer-tilting ticket card with specular foil sheen, perforated tear-stub geometry and a deterministic auto-generated SVG QR code that updates live as you type. Five richly art-directed visual styles—defaulting to a bright, collector-grade Vinyl Concert Stub / Gallery Pass aesthetic rather than generic dark purple, alongside Holographic Tech Pass, Editorial Wedding Invite, Minimal Gallery Pass and Neon Hackathon Badge—let hosts customize event title, attendee name, role/tier, seat/gate, date, venue and accent color in seconds. Clicking 'Download 2x PNG' draws the complete pass natively on an offscreen HTML5 Canvas with zero CORS tainting, while 'Print Sheet' outputs a clean @media print cut-out sheet.

| | |
|---|---|
| Category | [More Landing Pages](../../README.md#more-landing-pages) |
| Site type | [Landing Page](../../types/landing-page.md), [Generator](../../types/generator.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.2 Sol](../../models/gpt-6-2-sol.md) in Codex, <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-ticket-digital-invite-studio?case=b355f0ed-8e5e-41e6-9fbb-71abe7379359&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-ticket-digital-invite-studio/b355f0ed-8e5e-41e6-9fbb-71abe7379359/shot_desktop.927f632158.webp" width="100%" alt="Event Ticket Digital Invite Studio — Botanical gallery opening invite, built by GPT-6.2 Sol in Codex"></a><br>
<b>Botanical gallery opening invite</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.2 Sol in Codex · <a href="https://vibefather.ai/templates/event-ticket-digital-invite-studio?case=b355f0ed-8e5e-41e6-9fbb-71abe7379359&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/event-ticket-digital-invite-studio?case=d078b1bd-f390-4900-b2ef-5cd3942bda65&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/event-ticket-digital-invite-studio/d078b1bd-f390-4900-b2ef-5cd3942bda65/shot_desktop.8449fea9cd.webp" width="100%" alt="Event Ticket Digital Invite Studio — Design summit VIP pass generator, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Design summit VIP pass generator</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/event-ticket-digital-invite-studio?case=d078b1bd-f390-4900-b2ef-5cd3942bda65&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[STUDIO_NAME]` | Studio app name | PassForge |
| `[EVENT_TITLE]` | Default event title | Systems & Craft Summit |
| `[ATTENDEE_NAME]` | Default attendee name | Elena Vance |
| `[PASS_TIER]` | Default pass badge | SPEAKER · ALL ACCESS |
| `[VENUE_LINE]` | Venue & hall line | Pier 27 Pavilion · San Francisco |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add event-ticket-digital-invite-studio` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A conference organizer: set EVENT_TITLE and VENUE_LINE to your summit, then use the Neon Hackathon Badge style and the vertical lanyard layout for speaker passes.
- A wedding planner: switch to Editorial Wedding Invite, set ATTENDEE_NAME to each guest and PASS_TIER to their table, then export a 2x PNG per invite.
- A gallery or museum: use Minimal Gallery Pass with the cobalt accent, put the exhibition name in EVENT_TITLE and the opening time in the schedule field.
- An indie venue or record shop: pick Vinyl Concert Stub, set the venue line to your address and randomize the serial for each show night.

## FAQ

### What art styles and ticket formats does the Event Ticket Digital Invite Studio template include?
The Event Ticket Digital Invite Studio template ships with five art styles: Minimal Gallery Pass (the default warm cream stock), Holographic Tech Pass, Editorial Wedding Invite, Vinyl Concert Stub and Neon Hackathon Badge. You can switch between a horizontal ticket stub and a vertical lanyard badge, and the live stage shows the pass with perforated tear notches, a foil seal, a barcode strip and a generated QR code.

### How does the QR code on the event pass get generated?
The Event Ticket Digital Invite Studio template draws the QR code itself: a deterministic 21x21 SVG matrix built from the ticket serial and attendee string, with proper corner finder squares. It updates live as you type in the editor and needs no external API, which is also why the 2x PNG export never breaks on cross-origin image errors. Change the serial or attendee name and the pattern changes with it.

### How do I export a pass as a PNG or print a sheet of tickets?
Click Download PNG (2x) in the top toolbar and the Event Ticket Digital Invite Studio template redraws the exact active ticket on an offscreen HTML5 Canvas at double resolution, then downloads it with a confirmation toast. Print Sheet instead outputs a clean cut-out sheet through the print stylesheet, so you can print multiple passes and trim them along the perforation.

### What can I change in the editor of the Event Ticket Digital Invite Studio template?
The left editor rail holds three groups: five art style cards, six accent foil color swatches, and event details covering event title, attendee name, pass tier, seat or gate, schedule and venue line. The template's variables PASS_TIER, VENUE_LINE, EVENT_TITLE, STUDIO_NAME and ATTENDEE_NAME set the starting values, so you can bake in your own event before handing the site to hosts.

### Is the Event Ticket Digital Invite Studio free, and can I run it for a paid event?
The Event Ticket Digital Invite Studio template is free. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0; commercial and client use, including paid events, needs Pro, which also gives you the source code of the demos. You can install it with the VibeFather command line and run it on any static host.

### How do I build an event ticket digital invite studio with AI?
Copy the prompt from this page or run npx vibefather add event-ticket-digital-invite-studio, replace [STUDIO_NAME], [EVENT_TITLE], [ATTENDEE_NAME] and [PASS_TIER] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Event Ticket Digital Invite Studio demo?
The Botanical gallery opening invite case was built by GPT-6.2 Sol in Codex; the Design summit VIP pass generator case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Event Ticket Digital Invite Studio template use?
Event Ticket Digital Invite Studio is a single-page site built with React and Tailwind CSS, with micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Event Ticket Digital Invite Studio template for a client or a business?
The Event Ticket Digital Invite Studio prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Event Ticket Digital Invite Studio template work on mobile?
Yes. Every Event Ticket Digital Invite Studio build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More More Landing Pages](../../README.md#more-landing-pages) · [Event Ticket Digital Invite Studio on VibeFather](https://vibefather.ai/templates/event-ticket-digital-invite-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
