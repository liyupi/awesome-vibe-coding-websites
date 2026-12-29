# Coworking Meeting Room Booking Mini-App <sup>PRO</sup>

> Swiss architectural coworking mini-app with interactive SVG floorplan, half-hour slot booking, NFC door key, and visitor pass.

<a href="https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/coworking-meeting-room-booking-mini-app/208d9af4-f96c-4e5c-afcc-4b3aeae49ad2/webp.61dda71af6.webp" width="100%" alt="Coworking Meeting Room Booking Mini-App — Swiss Coworking Floorplan &amp; Room Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This mobile-first coworking hot-desk, meeting room booking, and digital door access mini-app is crafted for independent design studios, architectural shared offices, and boutique member workspaces that value quiet Swiss grid precision. On mobile viewports at or below 640px, the app runs edge-to-edge as a native mini-program with crisp 1px grid rules, tap-friendly bottom sheets, and a four-tab navigation bar with zero horizontal overflow. On desktop viewports (1440x900), the interactive mobile viewport sits inside a clean architectural framed stage beside a live scenario control rail so evaluators can switch building floors, filter desks versus boardrooms, trigger the NFC unlock sequence, or test guest pass generation without commercial smartphone bezels. Styled in stone white, deep slate ink, sage green availability dots, warm amber ending-soon indicators, and blueprint cobalt selection highlights, the default Atrium Commons workspace draws its entire multi-floor architectural SVG floorplan, rotating geometric QR access badges, and NFC ripple animations purely in code with zero external network calls. Members can inspect live desk, booth, and boardroom availability directly on the vector blueprint, reserve contiguous half-hour time slots with live credit accounting, unlock glass doors via a one-tap NFC pulse pad, copy studio Wi-Fi credentials, and mint shareable visitor passes persisted across sessions in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Calm Modular Workspace](../../styles/calm-workspace.md), [Swiss](../../styles/swiss.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?case=208d9af4-f96c-4e5c-afcc-4b3aeae49ad2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/coworking-meeting-room-booking-mini-app/208d9af4-f96c-4e5c-afcc-4b3aeae49ad2/shot_desktop.e4752a48c9.webp" width="100%" alt="Coworking Meeting Room Booking Mini-App — Architectural coworking studio, built by GPT-6.3 Astra in Codex"></a><br>
<b>Architectural coworking studio</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?case=208d9af4-f96c-4e5c-afcc-4b3aeae49ad2&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Coworking workspace brand name | Atrium Commons |
| `[BUILDING_WING]` | Building location & floors label | East Annex · FL 03–04 |
| `[PRIMARY_CTA]` | Reserve space CTA label | Book Time Slot |
| `[WIFI_SSID]` | Studio member Wi-Fi network name | Atrium-5G-Studio |
| `[MEMBER_NAME]` | Logged-in fictional member name | Elena Lindholm |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An independent design studio: set [BRAND] to your studio name and [BUILDING_WING] to your floor, then rewrite the boardroom equipment specs and credit pricing.
- A boutique hotel with meeting rooms: rename [PRIMARY_CTA] to Reserve Room, swap the floorplan polygons for your suites and link the visitor pass to reception.
- A shared office for startups: set [MEMBER_NAME] and [WIFI_SSID] to your space, and adjust the half-hour schedules and door zones to match your access points.
- A photography or podcast studio: replace the desk and booth labels with studio bays, keep the NFC unlock pad for door access and mint passes for visiting clients.

## FAQ

### What does the Coworking Meeting Room Booking Mini-App include for members?
The Coworking Meeting Room Booking Mini-App includes an interactive multi-floor architectural SVG floorplan with desks, acoustic booths and glass boardrooms marked by sage-green and amber availability dots, a half-hour contiguous slot picker with live credit accounting, a one-tap NFC door unlock pulse pad, studio Wi-Fi credentials, and a visitor pass generator. Reservations, credit balance, unlock history and minted passes persist in localStorage across sessions.

### How do I change the brand, building wing and member name in the coworking mini-app?
Set [BRAND], [BUILDING_WING], [PRIMARY_CTA], [WIFI_SSID] and [MEMBER_NAME] in the content file, replacing the defaults Atrium Commons, East Annex · FL 03–04, Book Time Slot, Atrium-5G-Studio and Elena Lindholm. All floorplan coordinates, room equipment specs, half-hour schedules, credit pricing and door zones live in the same file, so rewrite the headlines and labels to match your workspace name and keep the layout, colors and motion as they are.

### Can I use the Coworking Meeting Room Booking Mini-App for a client workspace or a paid project?
Commercial and client use of the Coworking Meeting Room Booking Mini-App requires Pro. The template is a Pro template: the brief, stack and variables are public, the full prompt and the demo source code come with Pro membership. Free templates' prompts and every DESIGN.md on VibeFather are free for personal, non-commercial use under CC BY-NC 4.0.

### Does the coworking booking mini-app need a backend or external APIs?
The Coworking Meeting Room Booking Mini-App needs no backend, no server code and no external APIs. The floorplan, rotating QR access badges and NFC ripple animations are drawn in code, and reservations, credit balance, unlock log and visitor passes are saved in localStorage under a brand-slug key. The build outputs static files, so it deploys to any static host, with a Reset Demo button in the desktop stage panel to clear test data.

### How do I run the Coworking Meeting Room Booking Mini-App locally or deploy it?
Add the Coworking Meeting Room Booking Mini-App to your project with npx vibefather add coworking-meeting-room-booking-mini-app, then run the dev server to preview it. The build produces static files in dist with relative base paths, so it resolves cleanly on a CDN subpath. On desktop the app sits inside a framed mobile stage beside a scenario control rail for switching floors, filtering desks and boardrooms, and testing the NFC unlock and guest pass flows.

### How do I build a coworking meeting room booking Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add coworking-meeting-room-booking-mini-app, replace [BRAND], [BUILDING_WING], [PRIMARY_CTA] and [WIFI_SSID] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Coworking Meeting Room Booking Mini-App template demo?
The Architectural coworking studio case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Coworking Meeting Room Booking Mini-App template use?
Coworking Meeting Room Booking Mini-App is a 4-page website template tailored for bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Coworking Meeting Room Booking Mini-App template free to use?
Coworking Meeting Room Booking Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Coworking Meeting Room Booking Mini-App template work on mobile?
Yes. Every Coworking Meeting Room Booking Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Coworking Meeting Room Booking Mini-App on VibeFather](https://vibefather.ai/templates/coworking-meeting-room-booking-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
