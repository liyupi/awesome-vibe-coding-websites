# Shared Powerbank Rental Map Mini-App <sup>PRO</sup>

> Frosted-daylight mobile mini-app for urban power-bank kiosk maps, animated slot-eject unlock, and live rental tracking.

<a href="https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/shared-powerbank-rental-map-mini-app/76d8cd0c-551c-42af-bbb6-420f9584122c/webp.e272ccaf91.webp" width="100%" alt="Shared Powerbank Rental Map Mini-App — Tonal Daylight Power Bank Rental Mini-App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Shared Powerbank Rental Map Mini-App is a mobile-first urban portable charging kiosk and instant QR unlock interface designed for micro-mobility operators, transit hub networks, and hospitality charging kiosks. On mobile screens at 640px and below, it runs edge-to-edge as a native mini-program with translucent floating headers, tactile bottom sheets, and a sticky four-tab bar with zero horizontal overflow. On desktop displays, it presents a clean daylight studio showcase pairing an unbranded frosted mobile viewport with an interactive quick-scenario control panel so visitors can jump directly into kiosk discovery, animated cabinet unlock, active rental telemetry, or nearby return matching. Styled in a tonal-expressive frosted-daylight palette of cool porcelain mist, translucent glass cards, volt emerald, and kinetic citrus amber, the app pairs Plus Jakarta Sans display typography with Inter controls and JetBrains Mono live telemetry counters. An interactive code-drawn SVG neighborhood map displays six live kiosk stations with color-coded battery and return-slot badges, walking route polylines, and zoom controls. Tapping any kiosk opens a frosted station sheet showing an eight-bay cabinet charge visualizer, transparent hourly cap pricing, and a two-stage QR scan and mechanical bay-eject unlock animation accompanied by optional Web Audio latch clicks. Active rentals tick in real time with running fare calculation, nearby return-bay recommendations, and localStorage persistence across trips and membership wallet balances—all with zero external APIs or image requests. Swap six variables to customize the mini-app for campus battery sharing, airport charging networks, or festival power kiosks.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Dynamic Tonal Pill UI](../../styles/tonal-expressive.md), [Frosted Daylight Product](../../styles/frosted-daylight.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?case=76d8cd0c-551c-42af-bbb6-420f9584122c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/shared-powerbank-rental-map-mini-app/76d8cd0c-551c-42af-bbb6-420f9584122c/shot_desktop.223a5c4018.webp" width="100%" alt="Shared Powerbank Rental Map Mini-App — Urban power-bank kiosk network, built by GPT-6.3 Astra in Codex"></a><br>
<b>Urban power-bank kiosk network</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?case=76d8cd0c-551c-42af-bbb6-420f9584122c&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Kiosk network brand name | VoltGo Kiosk |
| `[DISTRICT]` | Service neighborhood & city | Riverfront Quarter, Portland |
| `[PACK_CAPACITY]` | Battery pack spec label | 10,000 mAh · 65W PD |
| `[HOURLY_RATE]` | Base rental rate label | $1.50 / 30 min |
| `[PASS_NAME]` | Member pass tier name | VoltPass Commuter |
| `[KIOSK_COUNT]` | Active neighborhood kiosks | 28 Live Kiosks |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A campus battery-sharing operator: set the district to your campus, rename the pass to a student tier, and list library and dorm kiosks on the map.
- An airport charging network: point the district at terminal gates, raise the hourly rate label, and keep the return-bay matching for departing travelers.
- A festival power kiosk crew: swap the kiosk count for your stage-side stations, shorten the pack label, and use the scenario panel for staff demos.
- A micro-mobility product team: keep the frosted viewport as a pitch demo, rename the brand, and reset the wallet and trip receipts between client walkthroughs.

## FAQ

### How do I customize the Shared Powerbank Rental Map Mini-App for my own kiosk network?
The Shared Powerbank Rental Map Mini-App template is customized through six variables: brand name, service district, pack capacity label, hourly rate, member pass name, and kiosk count. All copy, station coordinates, cabinet slot arrays, and pricing rules sit in one content file, so you can swap the default Riverfront Quarter, Portland network for your own city without touching the map, unlock animation, or rental timer.

### Does the Shared Powerbank Rental Map Mini-App work without a backend or external APIs?
The Shared Powerbank Rental Map Mini-App runs entirely in the browser with no backend, server code, or external API calls. Kiosk stations, the eight-bay cabinet visualizer, the QR scan and slot-eject animation, and the live rental timer are all drawn in code, and rental state, wallet balance, pass minutes, and trip receipts persist in localStorage so a refresh keeps your active trip.

### What does the animated unlock and rental tracking flow show on the Shared Powerbank Rental Map Mini-App?
Tapping a kiosk on the Shared Powerbank Rental Map Mini-App opens a frosted station sheet with an eight-bay cabinet charge visualizer, transparent hourly cap pricing, and a two-stage QR scan and mechanical bay-eject unlock animation with optional Web Audio latch clicks. Once unlocked, the active rental ticks in real time with a running fare, nearby return-bay recommendations, and a simulated return flow that saves a completed trip receipt.

### Can I use the Shared Powerbank Rental Map Mini-App for client work or a commercial kiosk business?
Commercial and client use of the Shared Powerbank Rental Map Mini-App requires VibeFather Pro. The template's brief, stack, and variables are public, and Pro members get the full prompt plus the demo source code. The free prompts and every DESIGN.md are licensed for personal, non-commercial use, so a paid kiosk network should run on Pro.

### How do I add more kiosk stations or change the map to a different neighborhood?
Station data lives in the template's central content file, where each kiosk is defined with its coordinates, battery and return-slot badges, and eight-bay slot array. To cover a different neighborhood, update the district name and replace the station coordinates and street labels there; the code-drawn SVG map, walking route polylines, and zoom controls render from that data with no image files.

### How do I build a shared powerbank rental map Mini-App template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add shared-powerbank-rental-map-mini-app, replace [BRAND], [DISTRICT], [PACK_CAPACITY] and [HOURLY_RATE] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Shared Powerbank Rental Map Mini-App template demo?
The Urban power-bank kiosk network case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Shared Powerbank Rental Map Mini-App template use?
Shared Powerbank Rental Map Mini-App is a single-page website template tailored for bookings & reservations and product demo, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Shared Powerbank Rental Map Mini-App template free to use?
Shared Powerbank Rental Map Mini-App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Shared Powerbank Rental Map Mini-App template work on mobile?
Yes. Every Shared Powerbank Rental Map Mini-App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Shared Powerbank Rental Map Mini-App on VibeFather](https://vibefather.ai/templates/shared-powerbank-rental-map-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
