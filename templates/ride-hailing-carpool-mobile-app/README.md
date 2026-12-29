# Ride-Hailing & Carpool Mobile App <sup>PRO</sup>

> Monochrome obsidian-and-white ride-hailing and carpool mobile app with interactive vector map, fare sheet, and live driver tracking.

<a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/ride-hailing-carpool-mobile-app/8158aea4-447e-4adf-a3aa-18cba35d28aa/webp.3e8d7e026c.webp" width="100%" alt="Ride-Hailing &amp; Carpool Mobile App — Monochrome Ride-Hailing &amp; Carpool Mobile App built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

This mobile-first urban ride-hailing and commuter carpool application is designed for electric mobility startups, city transit collectives, and shared-commute platforms that prioritize stark utility clarity and fast thumb-driven booking. On mobile screens at or below 640px, the app renders edge-to-edge with a full-bleed vector street map, floating origin and destination controls, an expandable fare comparison bottom sheet, and a compact four-tab navigation bar with zero horizontal overflow. On desktop viewports (1440x900), the interactive mobile viewport sits cleanly inside a sleek architectural studio stage paired with a live scenario dispatch rail so product reviewers can test route presets, carpool matching, driver approach phases, and safety sharing without commercial phone bezels. Styled around crisp monochrome obsidian and porcelain white with an electric emerald route polyline and cobalt transit accents, the default MetroGlide showcase draws its entire interactive city street grid, patrolling vehicles, route path, and driver tracking markers purely in inline SVG with zero external map tile requests. Commuters can tap quick neighborhood presets, compare transparent Eco, Comfort, and Carpool fares with ETA and carbon savings, request a matched driver with a live approaching vehicle animation and four-digit boarding PIN, send quick pickup messages, toggle live trip safety sharing with trusted contacts, and review saved places and receipts persisted in localStorage.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [Mobile App](../../types/mobile-app.md) |
| Style | [Stark Monolith Grid](../../styles/stark-grid.md), [Calm Modular Workspace](../../styles/calm-workspace.md), [Minimal](../../styles/minimal.md) |
| Effects | Micro-interactions, Page Transitions |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 4 |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=8158aea4-447e-4adf-a3aa-18cba35d28aa&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/ride-hailing-carpool-mobile-app/8158aea4-447e-4adf-a3aa-18cba35d28aa/shot_desktop.83874822ad.webp" width="100%" alt="Ride-Hailing &amp; Carpool Mobile App — Urban EV mobility app, built by GPT-6.3 Astra in Codex"></a><br>
<b>Urban EV mobility app</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?case=8158aea4-447e-4adf-a3aa-18cba35d28aa&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Mobility app brand name | MetroGlide |
| `[CITY_ZONE]` | Operating city district | Harbor Metro Core |
| `[PRIMARY_CTA]` | Confirm ride CTA label | Confirm Ride |
| `[DEFAULT_PICKUP]` | Default pickup landmark | Cedar Loft · 412 Pine Ave |
| `[SAFETY_CONTACT]` | Default trusted safety contact | Claire Lin |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- An electric shuttle operator: set the brand to your service, rename the city zone to your district and replace the neighborhood presets with your real stop names.
- A commuter carpool collective: point the Carpool fare tier at your corridor rules and rewrite the safety contact to your group's coordinator.
- A mobility startup founder pitching investors: change the brand and city zone, then use the desktop dispatch rail to walk through matching, tracking and safety sharing live.
- A city transit pilot: swap the default pickup landmark for a station entrance and edit the saved places to list park-and-ride lots and transit hubs.

## FAQ

### Does the Ride-Hailing & Carpool Mobile App template need a real map API or backend to work?
No. The Ride-Hailing & Carpool Mobile App template draws its entire city street grid, patrolling vehicles, route path and driver markers in inline SVG, so it makes no external map tile requests. Everything runs in the browser with no backend and no server code. Active ride state, saved places, quick messages and completed receipts are kept in localStorage under a brand key, and a Reset Demo button in the desktop stage panel clears them.

### How do I change the brand name, city district and default pickup address in this ride-hailing template?
Set the brand name, operating city zone, confirm-ride button label, default pickup landmark and trusted safety contact in the template's variables. The Ride-Hailing & Carpool Mobile App ships with MetroGlide, Harbor Metro Core, Confirm Ride, Cedar Loft · 412 Pine Ave and Claire Lin as defaults. If your values differ, rewrite the headlines, labels and paragraphs that mention them so the copy stays consistent with your brand.

### Can I use the Ride-Hailing & Carpool Mobile App template for a client project or a commercial mobility startup?
Commercial and client use of the Ride-Hailing & Carpool Mobile App template requires Pro. Pro templates publish their brief, stack and variables to everyone, while the full prompt and the demo source code are available to Pro members. Free templates on VibeFather, along with every DESIGN.md, are licensed for personal, non-commercial use.

### What does the desktop view of the Ride-Hailing & Carpool Mobile App template show?
On desktop viewports the Ride-Hailing & Carpool Mobile App places the interactive mobile viewport inside an architectural studio stage beside a live scenario dispatch rail. The rail lets reviewers test route presets, carpool matching, driver approach phases and safety sharing without phone bezels. On screens at or below 640px the app renders edge-to-edge with the full-bleed vector map, floating origin and destination controls, and a four-tab bottom navigation bar.

### Which AI tools can build a mobile ride-hailing app from this prompt?
The live demo of the Ride-Hailing & Carpool Mobile App was built by GPT-6.3 Astra in Codex from the published prompt. The prompt is plain instruction text, so you can hand it to other coding agents such as Claude Code, Cursor, GitHub Copilot or Windsurf. VibeFather's model comparison pages show how different models handled the same prompts if you want to pick a tool before starting.

### How do I build a Ride-Hailing & carpool mobile app template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add ride-hailing-carpool-mobile-app, replace [BRAND], [CITY_ZONE], [PRIMARY_CTA] and [DEFAULT_PICKUP] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Ride-Hailing & Carpool Mobile App template demo?
The Urban EV mobility app case was built by GPT-6.3 Astra in Codex. Each build used the published prompt with nothing added.

### What tech stack and pages does the Ride-Hailing & Carpool Mobile App template use?
Ride-Hailing & Carpool Mobile App is a 4-page website template tailored for bookings & reservations, built with React and Tailwind CSS and micro-interactions and page transitions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Ride-Hailing & Carpool Mobile App template free to use?
Ride-Hailing & Carpool Mobile App is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Ride-Hailing & Carpool Mobile App template work on mobile?
Yes. Every Ride-Hailing & Carpool Mobile App build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Ride-Hailing & Carpool Mobile App on VibeFather](https://vibefather.ai/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
