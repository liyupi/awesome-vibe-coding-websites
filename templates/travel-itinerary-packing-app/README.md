# Travel Itinerary & Packing App <sup>PRO</sup>

> Sunlit 5-day coastal trip companion PWA with timeline stops, FX budget converter, and packing list.

<a href="https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/travel-itinerary-packing-app/0590ecb8-9808-4d3e-bf63-f074eaa34d37/webp.adfed24f61.webp" width="100%" alt="Travel Itinerary &amp; Packing App — Coastal Trip Itinerary &amp; Packing List PWA built by MiniMax M4 and GLM-5.4"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Travel Itinerary & Packing App is a sunlit, editorial trip companion PWA pre-seeded with a fictional 5-day coastal getaway itinerary along Cala Sol. Built with true three-breakpoint responsiveness and zero fake phone frames, mobile screens under 768px navigate cleanly through a fixed bottom four-tab bar (Itinerary, Budget, Packing, Places), while desktop screens expand into a full-height sidebar and a split schedule timeline paired with a stylized coastal route map, expandable booking details, and live packing readiness summary. Six cohesive golden-hour coastal photographs bring the destination to life across Day 1 through Day 5 stops covering flights, boutique cliffside check-in, seaside dining, coastal hikes, and sunset sails. Travelers can add new stops, edit or reorder existing schedule blocks, inspect confirmation details, track trip spending across a live multi-currency mock converter (USD, EUR, JPY, GBP), check off categorized packing items with a live progress bar, and curate saved places with tags and notes—all persisted in localStorage. Anchored in sunlit sand (#FDFBF7) and ocean ink (#0F2537) with Mediterranean teal (#0D9488) and sunset coral (#F97316), it self-hosts Fraunces, Plus Jakarta Sans, and JetBrains Mono. Customize the app brand, destination, traveler names, and trip budget inside src/content.ts.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../categories/saas-ai-apps.md) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/minimax.svg" width="13" height="13" alt=""> [MiniMax M4](../../models/minimax-m4.md) in MiniMax Code, <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="13" height="13" alt=""></picture> [GLM-5.4](../../models/glm-5-4.md) in ZCode |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=0590ecb8-9808-4d3e-bf63-f074eaa34d37&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/travel-itinerary-packing-app/0590ecb8-9808-4d3e-bf63-f074eaa34d37/shot_desktop.4beced3ee6.webp" width="100%" alt="Travel Itinerary &amp; Packing App — 5-day Mediterranean coastal getaway, built by MiniMax M4 in MiniMax Code"></a><br>
<b>5-day Mediterranean coastal getaway</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/minimax.svg" width="12" height="12" alt="">&nbsp;MiniMax M4 in MiniMax Code · <a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=0590ecb8-9808-4d3e-bf63-f074eaa34d37&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=58a7f4ca-414d-46d1-9e2b-89983bce7605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/travel-itinerary-packing-app/58a7f4ca-414d-46d1-9e2b-89983bce7605/shot_desktop.8e15764629.webp" width="100%" alt="Travel Itinerary &amp; Packing App — Island hopping summer ferry trip, built by GLM-5.4 in ZCode"></a><br>
<b>Island hopping summer ferry trip</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/zcode.svg"><img src="https://vibefather.ai/icons/tools/zcode.svg" width="12" height="12" alt=""></picture>&nbsp;GLM-5.4 in ZCode · <a href="https://vibefather.ai/templates/travel-itinerary-packing-app?case=58a7f4ca-414d-46d1-9e2b-89983bce7605&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Travel app name | CovePass |
| `[DESTINATION]` | Coastal destination | Cala Sol Coast |
| `[TRAVELERS]` | Travelers label | Elena & Marco |
| `[TRIP_BUDGET]` | Trip budget cap | $2,800 |
| `[TRIP_DURATION]` | Trip duration tag | 5 Days · 4 Nights |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A couple planning a Greek island honeymoon: set DESTINATION to your islands, TRAVELERS to your names, and swap the seeded stops for ferry hops and sunset dinners.
- A solo backpacker: set TRAVELERS to yourself, lower TRIP_BUDGET, and replace the boutique check-in with hostels while keeping the packing progress bar for gear.
- A small travel planner selling client trips: set BRAND to your studio, seed each client's itinerary, and use the Places tab for restaurant and excursion shortlists.
- A family road trip organizer: set DESTINATION to your coast or park, TRIP_DURATION to your nights, and rewrite Day 1 to Day 5 stops for drives, hikes and picnic stops.

## FAQ

### How do I customize the destination, travelers and trip budget in the Travel Itinerary & Packing App?
The Travel Itinerary & Packing App template keeps its editable copy in one content file, so you set BRAND, DESTINATION, TRAVELERS, TRIP_BUDGET and TRIP_DURATION in a single place and rewrite the headlines and labels to match. The seeded five-day itinerary, expenses, packing items and saved places live in a separate trip seed file, and every change a traveler makes is saved in the browser with localStorage.

### Can I use the Travel Itinerary & Packing App template for a client travel brand?
Commercial and client use of the Travel Itinerary & Packing App template needs a Pro plan. Pro templates show the brief, stack and variables publicly, and Pro members get the full prompt plus the demo source code. Free templates' prompts and every DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so client work is not covered by the free route.

### What does the packing list and budget converter actually do in the Travel Itinerary & Packing App?
The Travel Itinerary & Packing App template includes categorized packing items with checkboxes and a live progress bar, so travelers see packing readiness at a glance. A mock multi-currency converter tracks trip spending across USD, EUR, JPY and GBP against the TRIP_BUDGET cap, and the Places tab keeps saved coastal spots with tags and notes. All of it persists in localStorage with no backend.

### How do I add new stops or reorder the day-by-day schedule in the Travel Itinerary & Packing App?
Travelers using the Travel Itinerary & Packing App template can add new stops, edit existing schedule blocks and reorder them, then open expandable booking details to inspect confirmation references. The five seeded days cover flights, cliffside check-in, seaside dining, coastal hikes and sunset sails. To change the starting itinerary for your own trip, edit the trip seed data and the timeline picks up your stops.

### Can Claude Code or Cursor build the Travel Itinerary & Packing App from the published prompt?
The Travel Itinerary & Packing App template ships with a published prompt you can paste into an AI coding agent such as Claude Code, Cursor, Codex, Windsurf or Gemini CLI. The demo versions on the page were built by GLM-5.4 in ZCode and MiniMax M4 in MiniMax Code. The prompt specifies the Vite and React stack, Tailwind CSS styling, the mobile four-tab bar and the desktop sidebar layout.

### How do I build a travel itinerary & packing app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add travel-itinerary-packing-app, replace [BRAND], [DESTINATION], [TRAVELERS] and [TRIP_BUDGET] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demos were built from exactly that text.

### Which AI model built the Travel Itinerary & Packing App template demo?
The 5-day Mediterranean coastal getaway case was built by MiniMax M4 in MiniMax Code; the Island hopping summer ferry trip case was built by GLM-5.4 in ZCode. Each build used the published prompt with nothing added, so you can compare the models side by side.

### What tech stack and pages does the Travel Itinerary & Packing App template use?
Travel Itinerary & Packing App is a single-page website template tailored for bookings & reservations and fun & play, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Travel Itinerary & Packing App template free to use?
Travel Itinerary & Packing App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Travel Itinerary & Packing App template work on mobile?
Yes. Every Travel Itinerary & Packing App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All assets](../../README.md) · [More SaaS, AI & App Sites](../../categories/saas-ai-apps.md) · [Travel Itinerary & Packing App on VibeFather](https://vibefather.ai/templates/travel-itinerary-packing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
