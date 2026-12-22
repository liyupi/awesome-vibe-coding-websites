# Offline Flight Boarding Pass Trip Wallet <sup>PRO</sup>

> Zero-bezel offline mobile boarding pass wallet PWA with perforated passes, interactive cabin seat map, and layover timeline.

<a href="https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/offline-flight-boarding-pass-trip-wallet/5da2e8be-d6dc-4e46-b95c-0cfd83d2eae1/webp.cbcd9a0b1f.webp" width="100%" alt="Offline Flight Boarding Pass Trip Wallet — Zero-Bezel Offline Flight Pass Wallet PWA built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A zero-bezel mobile-first aviation boarding pass and offline trip wallet PWA dressed in Deep Aviation Navy, Crisp Boarding Card White, Runway Amber, and Gate Emerald. Designed for frequent travelers and indie mobile app builders, it renders natively full-bleed without any artificial phone-frame chrome, featuring a tactile stack of scalloped perforated multi-leg boarding passes with deterministic SVG PDF417/QR barcodes, a live Flight & Layover Gate Countdown Timeline with terminal transfer walking time and dual-timezone clock, an interactive 2D Cabin Seat Map Explorer highlighting your assigned seat with window/aisle/exit-row indicators, an interactive Carry-On & Baggage Weight Checklist, offline Destination Quick-Phrase Flashcards, and an Add-New-Flight drawer persisted cleanly in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md), [WebApp](../../types/webapp.md) |
| Style | [Minimal](../../styles/minimal.md), [Editorial](../../styles/editorial.md), [Modern](../../styles/modern.md) |
| Effects | Interactive Controls, Local Storage, PWA |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?case=5da2e8be-d6dc-4e46-b95c-0cfd83d2eae1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/offline-flight-boarding-pass-trip-wallet/5da2e8be-d6dc-4e46-b95c-0cfd83d2eae1/shot_desktop.f3b7d32fb0.webp" width="100%" alt="Offline Flight Boarding Pass Trip Wallet — GatePocket — Offline Flight Pass Wallet, built by Gemini 4 Neon in Antigravity"></a><br>
<b>GatePocket — Offline Flight Pass Wallet</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?case=5da2e8be-d6dc-4e46-b95c-0cfd83d2eae1&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Flight wallet app name | GatePocket |
| `[BRAND_SLUG]` | LocalStorage key prefix | gatepocket |
| `[TRIP_NAME]` | Active multi-leg trip title | Kyoto -> Copenhagen Autumn Run |
| `[PRIMARY_ROUTE]` | Lead flight header tag | KIX -> CPH · Flight AX 408 |
| `[TRAVELER_NAME]` | Boarding pass passenger name | SORA TAKAHASHI |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- For a frequent-flyer travel blogger: set [BRAND] to your newsletter name, [TRIP_NAME] to your current trip, and swap the quick-phrase flashcards for your destination guides.
- For an indie developer building a travel companion app: keep the perforated pass stack and seat map, change [PRIMARY_ROUTE] to a demo itinerary, and connect the add-flight drawer to your own route data.
- For a corporate travel manager: rename [BRAND] to your company, set [TRAVELER_NAME] to an employee, and use the baggage checklist as a packing policy reminder.
- For a digital nomad community: brand the wallet for your group, preload a shared [TRIP_NAME], and repurpose the layover timeline as a meetup schedule between flights.

## FAQ

### What does the Offline Flight Boarding Pass Trip Wallet template include?
The Offline Flight Boarding Pass Trip Wallet template is a single-page mobile-first travel wallet PWA. It includes a stack of perforated multi-leg boarding passes with SVG barcodes, a flight and layover gate countdown timeline with walking time and a dual-timezone clock, an interactive cabin seat map, a baggage weight checklist, destination quick-phrase flashcards, and an add-new-flight drawer that saves to localStorage.

### Can I use the Offline Flight Boarding Pass Trip Wallet template for a travel app client project?
Commercial and client work with the Offline Flight Boarding Pass Trip Wallet template requires a Pro membership, which also gives you the full prompt and the source code of the demos. Free prompts and every DESIGN.md are licensed for personal, non-commercial use only under CC BY-NC 4.0.

### How do I change the sample passenger, route and trip name in the Offline Flight Boarding Pass Trip Wallet template?
Set the [TRAVELER_NAME], [PRIMARY_ROUTE] and [TRIP_NAME] variables in the prompt before building, or edit the content file afterward. The default copy uses SORA TAKAHASHI on KIX to CPH, Flight AX 408, inside the Kyoto to Copenhagen Autumn Run trip. The [BRAND] variable sets the wallet name and [BRAND_SLUG] sets the localStorage key prefix.

### Does the Offline Flight Boarding Pass Trip Wallet template work without an internet connection?
The Offline Flight Boarding Pass Trip Wallet template is built as a PWA with no backend and no external APIs, and user-added flights, baggage checklist state and seat selection persist in localStorage. That makes the wallet usable in airplane mode once the page is loaded, with the boarding passes, timeline, seat map and phrase flashcards rendered from local data.

### How do I add a new flight to the Offline Flight Boarding Pass Trip Wallet template?
The Offline Flight Boarding Pass Trip Wallet template ships with an Add-New-Flight drawer. Open it to enter the route, flight number and passenger details, and the new pass joins the perforated stack and the layover timeline. Entries are saved in localStorage under the [BRAND_SLUG]_wallet_v1 key, and a reset-demo option clears them.

### How do I build an offline flight boarding pass trip wallet website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add offline-flight-boarding-pass-trip-wallet, replace [BRAND], [BRAND_SLUG], [TRIP_NAME] and [PRIMARY_ROUTE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Offline Flight Boarding Pass Trip Wallet website template demo?
The GatePocket — Offline Flight Pass Wallet case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Offline Flight Boarding Pass Trip Wallet website template use?
Offline Flight Boarding Pass Trip Wallet is a single-page website template tailored for utility and travel, built with React, Tailwind CSS and Vite and interactive controls, local storage and pwa. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Offline Flight Boarding Pass Trip Wallet website template free to use?
Offline Flight Boarding Pass Trip Wallet is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Offline Flight Boarding Pass Trip Wallet website template work on mobile?
Yes. Every Offline Flight Boarding Pass Trip Wallet build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Offline Flight Boarding Pass Trip Wallet on VibeFather](https://vibefather.ai/templates/offline-flight-boarding-pass-trip-wallet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
